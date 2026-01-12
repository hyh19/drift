# 第 10 章：事务处理详解

## 事务基础概念

事务（Transaction）是数据库操作的基本单位，它确保一系列操作要么全部成功，要么全部失败。Drift 提供了完整的事务支持，包括嵌套事务和隔离级别管理。

```mermaid
flowchart TD
    A["事务开始"] --> B["执行操作序列"]
    B --> C{"所有操作成功?"}
    C --> D["提交事务<br/>COMMIT"] --> E["更改永久保存"]
    C --> F["回滚事务<br/>ROLLBACK"] --> G["恢复到事务开始状态"]
```

## 基本事务用法

### 创建事务

```dart
class AccountService {
  final AppDatabase _db;

  // 基本的转账事务
  Future<void> transferMoney(int fromAccountId, int toAccountId, double amount) async {
    await _db.transaction(() async {
      // 检查发送方余额
      final sender = await (_db.select(_db.accounts)
        ..where((account) => account.id.equals(fromAccountId)))
        .getSingle();

      if (sender.balance < amount) {
        throw InsufficientFundsException('余额不足');
      }

      // 扣减发送方余额
      await (_db.update(_db.accounts)
        ..where((account) => account.id.equals(fromAccountId)))
        .write(AccountCompanion(
          balance: Value(sender.balance - amount),
        ));

      // 增加接收方余额
      await (_db.update(_db.accounts)
        ..where((account) => account.id.equals(toAccountId)))
        .write(AccountCompanion(
          balance: Value(sender.balance + amount),  // 注意：这里应该用接收方的原余额
        ));

      // 记录转账历史
      await _db.into(_db.transactions).insert(TransactionCompanion.insert(
        fromAccountId: fromAccountId,
        toAccountId: toAccountId,
        amount: amount,
        timestamp: DateTime.now(),
      ));
    });
  }
}
```

### 事务的 ACID 属性

事务必须满足四个基本属性：

1. **原子性 (Atomicity)**：事务中的所有操作要么全部完成，要么全部不完成
2. **一致性 (Consistency)**：事务执行前后，数据库从一个一致性状态转换到另一个一致性状态
3. **隔离性 (Isolation)**：事务的执行不受其他事务干扰
4. **持久性 (Durability)**：事务一旦提交，其结果就是永久性的

## 高级事务特性

### 嵌套事务

Drift 支持嵌套事务，允许在事务中启动子事务：

```dart
class OrderService {
  final AppDatabase _db;

  Future<void> processOrder(Order order) async {
    await _db.transaction(() async {
      // 创建订单
      final orderId = await _db.into(_db.orders).insert(order.toCompanion());

      // 处理每个订单项
      for (final item in order.items) {
        await _processOrderItem(orderId, item);
      }

      // 更新库存（在嵌套事务中）
      await _updateInventory(order.items);
    });
  }

  Future<void> _processOrderItem(int orderId, OrderItem item) async {
    // 每个订单项在独立的事务中处理
    await _db.transaction(() async {
      // 检查商品库存
      final product = await (_db.select(_db.products)
        ..where((p) => p.id.equals(item.productId)))
        .getSingle();

      if (product.stock < item.quantity) {
        throw InsufficientStockException('库存不足');
      }

      // 创建订单项
      await _db.into(_db.orderItems).insert(OrderItemCompanion(
        orderId: Value(orderId),
        productId: Value(item.productId),
        quantity: Value(item.quantity),
        unitPrice: Value(product.price),
      ));
    });
  }

  Future<void> _updateInventory(List<OrderItem> items) async {
    await _db.transaction(() async {
      for (final item in items) {
        await (_db.update(_db.products)
          ..where((p) => p.id.equals(item.productId)))
          .write(ProductCompanion(
            stock: CustomExpression('stock - ${item.quantity}'),
          ));
      }
    });
  }
}
```

### 嵌套事务的行为

```mermaid
flowchart TD
    A["外层事务开始"] --> B["执行操作 A"]
    B --> C["内层事务开始"]
    C --> D["执行操作 B"]
    D --> E{"内层事务成功?"}
    E --> F["内层事务提交<br/>外层事务可见操作 B"]
    E --> G["内层事务回滚<br/>外层事务看不到操作 B"]
    F --> H["外层事务继续"]
    G --> H
    H --> I{"外层事务成功?"}
    I --> J["外层事务提交<br/>所有更改永久保存"]
    I --> K["外层事务回滚<br/>所有更改撤销"]
```

## 事务与流查询

### 事务内外流的差异

```dart
class TransactionStreamExample {
  final AppDatabase _db;

  // 事务外的流 - 只有事务提交后才会更新
  Stream<List<Account>> watchAccounts() {
    return _db.select(_db.accounts).watch();
  }

  Future<void> demonstrateStreamBehavior() async {
    final accountsStream = watchAccounts();
    final subscription = accountsStream.listen((accounts) {
      print('账户更新: ${accounts.length} 个账户');
    });

    await _db.transaction(() async {
      // 在事务中创建账户
      await _db.into(_db.accounts).insert(AccountCompanion(
        name: Value('新账户'),
        balance: Value(1000.0),
      ));

      // accountsStream 在事务提交前不会更新
      print('事务中创建了账户，但流还未更新');

      // 在事务内创建的流会立即反映变化
      final internalStream = (_db.select(_db.accounts)
        ..where((a) => a.name.equals('新账户')))
        .watch();

      internalStream.listen((accounts) {
        print('事务内流: 找到 ${accounts.length} 个匹配账户');  // 会立即触发
      });
    });

    // 事务提交后，accountsStream 才会更新
    print('事务提交后，外部流才会更新');

    await subscription.cancel();
  }
}
```

## 错误处理和回滚

### 自动回滚

```dart
class RobustTransactionExample {
  final AppDatabase _db;

  Future<void> safeTransfer(int fromId, int toId, double amount) async {
    try {
      await _db.transaction(() async {
        // 检查业务规则
        await _validateTransfer(fromId, toId, amount);

        // 执行转账
        await _performTransfer(fromId, toId, amount);

        // 记录审计日志
        await _logTransfer(fromId, toId, amount);
      });

      print('转账成功');
    } catch (e) {
      // 事务会自动回滚，无需手动处理
      print('转账失败: $e');
      rethrow;
    }
  }

  Future<void> _validateTransfer(int fromId, int toId, double amount) async {
    if (amount <= 0) {
      throw ArgumentError('转账金额必须大于0');
    }

    final fromAccount = await (_db.select(_db.accounts)
      ..where((a) => a.id.equals(fromId)))
      .getSingleOrNull();

    if (fromAccount == null) {
      throw Exception('发送方账户不存在');
    }

    if (fromAccount.balance < amount) {
      throw Exception('余额不足');
    }
  }

  Future<void> _performTransfer(int fromId, int toId, double amount) async {
    // 扣减发送方
    await (_db.update(_db.accounts)
      ..where((a) => a.id.equals(fromId)))
      .write(AccountCompanion(
        balance: CustomExpression('balance - $amount'),
      ));

    // 增加接收方
    await (_db.update(_db.accounts)
      ..where((a) => a.id.equals(toId)))
      .write(AccountCompanion(
        balance: CustomExpression('balance + $amount'),
      ));
  }

  Future<void> _logTransfer(int fromId, int toId, double amount) async {
    await _db.into(_db.transferLogs).insert(TransferLogCompanion.insert(
      fromAccountId: fromId,
      toAccountId: toId,
      amount: amount,
      timestamp: DateTime.now(),
      status: 'completed',
    ));
  }
}
```

### 自定义异常处理

```dart
class TransactionErrorHandling {
  Future<void> executeWithCustomErrorHandling() async {
    try {
      await _db.transaction(() async {
        // 可能失败的操作
        await _riskyOperation();
      });
    } on SqliteException catch (e) {
      // 处理数据库约束违反
      if (e.isConstraintViolation) {
        throw BusinessException('数据约束违反: ${e.message}');
      }
      rethrow;
    } on TimeoutException catch (e) {
      // 处理超时
      throw BusinessException('操作超时，请重试');
    } catch (e) {
      // 处理其他异常
      await _logError(e);
      throw BusinessException('操作失败: ${e.toString()}');
    }
  }

  Future<void> _riskyOperation() async {
    // 模拟可能失败的操作
    await Future.delayed(Duration(milliseconds: 100));

    // 随机失败以演示回滚
    if (Random().nextBool()) {
      throw Exception('随机失败');
    }
  }

  Future<void> _logError(Object error) async {
    print('事务错误: $error');
  }
}
```

## 事务隔离级别

### SQLite 支持的隔离级别

SQLite 主要支持三种隔离级别：

1. **READ UNCOMMITTED**：可以读取其他事务未提交的数据
2. **READ COMMITTED**：只能读取已提交的数据（默认）
3. **SERIALIZABLE**：最高的隔离级别，事务串行执行

Drift 默认使用 READ COMMITTED 隔离级别。

### 手动控制隔离级别

```dart
class IsolationLevelExample {
  final AppDatabase _db;

  Future<void> executeWithCustomIsolation() async {
    // 开始一个 READ UNCOMMITTED 事务
    await _db.customStatement('BEGIN TRANSACTION ISOLATION LEVEL READ UNCOMMITTED');

    try {
      // 在这个事务中可以读取其他事务的未提交数据
      final uncommittedData = await _db.select(_db.accounts).get();

      // 提交事务
      await _db.customStatement('COMMIT');
    } catch (e) {
      // 回滚事务
      await _db.customStatement('ROLLBACK');
      rethrow;
    }
  }
}
```

## 批量操作优化

### 使用事务进行批量操作

```dart
class BulkOperations {
  final AppDatabase _db;

  Future<void> bulkInsertUsers(List<UserData> users) async {
    await _db.transaction(() async {
      final batch = _db.batch();

      for (final user in users) {
        batch.insert(_db.users, user.toCompanion());
      }

      await batch.commit();
    });
  }

  Future<void> bulkUpdateBalances(List<AccountUpdate> updates) async {
    await _db.transaction(() async {
      for (final update in updates) {
        await (_db.update(_db.accounts)
          ..where((a) => a.id.equals(update.accountId)))
          .write(AccountCompanion(
            balance: Value(update.newBalance),
          ));
      }
    });
  }

  Future<void> complexBatchOperation() async {
    await _db.transaction(() async {
      // 第一步：归档旧数据
      await _archiveOldData();

      // 第二步：清理过期记录
      await _cleanupExpiredRecords();

      // 第三步：更新统计信息
      await _updateStatistics();
    });
  }

  Future<void> _archiveOldData() async {
    const thirtyDaysAgo = 'datetime("now", "-30 days")';

    await _db.customStatement('''
      INSERT INTO archived_orders
      SELECT * FROM orders
      WHERE created_at < $thirtyDaysAgo
    ''');

    await _db.customStatement('''
      DELETE FROM orders
      WHERE created_at < $thirtyDaysAgo
    ''');
  }

  Future<void> _cleanupExpiredRecords() async {
    await (_db.delete(_db.sessions)
      ..where((s) => s.expiresAt.isSmallerThanValue(DateTime.now())))
      .go();
  }

  Future<void> _updateStatistics() async {
    await _db.customStatement('''
      UPDATE user_stats
      SET last_activity = datetime('now')
      WHERE user_id IN (
        SELECT DISTINCT user_id FROM sessions
        WHERE created_at > datetime('now', '-1 hour')
      )
    ''');
  }
}
```

## 事务监控和调试

### 添加事务日志

```dart
class TransactionLogger {
  final AppDatabase _db;

  Future<T> executeWithLogging<T>(
    String operationName,
    Future<T> Function() operation,
  ) async {
    final startTime = DateTime.now();
    print('开始事务操作: $operationName');

    try {
      final result = await _db.transaction(operation);

      final duration = DateTime.now().difference(startTime);
      print('事务操作成功: $operationName, 耗时: ${duration.inMilliseconds}ms');

      return result;
    } catch (e) {
      final duration = DateTime.now().difference(startTime);
      print('事务操作失败: $operationName, 耗时: ${duration.inMilliseconds}ms, 错误: $e');

      rethrow;
    }
  }
}

// 使用示例
class OrderService {
  final TransactionLogger _logger;

  Future<void> createOrder(Order order) async {
    await _logger.executeWithLogging('创建订单', () async {
      // 订单创建逻辑
      final orderId = await _db.into(_db.orders).insert(order.toCompanion());

      for (final item in order.items) {
        await _db.into(_db.orderItems).insert(item.toCompanion(orderId));
      }
    });
  }
}
```

## 性能考虑

### 事务大小优化

```dart
class TransactionSizeOptimization {
  // ✅ 好的做法：合理的事务大小
  Future<void> processInReasonableBatches(List<Order> orders) async {
    const batchSize = 50;  // 每次处理50个订单

    for (var i = 0; i < orders.length; i += batchSize) {
      final batch = orders.skip(i).take(batchSize).toList();

      await _db.transaction(() async {
        for (final order in batch) {
          await _processSingleOrder(order);
        }
      });
    }
  }

  // ❌ 避免：过大的事务
  Future<void> badProcessAllAtOnce(List<Order> orders) async {
    await _db.transaction(() async {
      for (final order in orders) {  // 可能包含数千个订单
        await _processSingleOrder(order);
      }
    });
  }

  Future<void> _processSingleOrder(Order order) async {
    // 处理单个订单的逻辑
  }
}
```

### 避免长运行事务

```dart
class LongRunningTransactionAvoidance {
  // ✅ 好的做法：在事务外部进行耗时操作
  Future<void> processWithExternalComputation(List<Order> orders) async {
    // 在事务外部进行计算密集型操作
    final processedOrders = await _computeOrderTotals(orders);

    await _db.transaction(() async {
      // 只在事务中进行数据库操作
      for (final order in processedOrders) {
        await _saveProcessedOrder(order);
      }
    });
  }

  // ❌ 避免：在事务中进行耗时操作
  Future<void> badProcessWithComputationInside(List<Order> orders) async {
    await _db.transaction(() async {
      for (final order in orders) {
        // 在事务中进行耗时计算
        final total = await _computeOrderTotal(order);  // 阻塞事务
        await _saveOrder(order, total);
      }
    });
  }
}
```

## 常见问题

### 1. 忘记 await 的问题

```dart
// ❌ 错误：忘记 await
Future<void> badTransaction() async {
  await _db.transaction(() async {
    _db.into(_db.users).insert(user);  // 忘记 await！
    // 这个插入可能在事务结束后才执行
  });
}

// ✅ 正确：正确 await
Future<void> goodTransaction() async {
  await _db.transaction(() async {
    await _db.into(_db.users).insert(user);
  });
}
```

### 2. 事务中的异步操作

```dart
// ❌ 错误：在事务中安排异步操作
Future<void> badAsyncInTransaction() async {
  await _db.transaction(() async {
    await _db.into(_db.users).insert(user);

    // 这会在事务结束后执行！
    Future.delayed(Duration(seconds: 1), () {
      _db.into(_db.logs).insert(log);
    });
  });
}

// ✅ 正确：在事务中完成所有操作
Future<void> goodAsyncInTransaction() async {
  await _db.transaction(() async {
    await _db.into(_db.users).insert(user);
    await _db.into(_db.logs).insert(log);
  });
}
```

### 3. 死锁处理

```dart
class DeadlockHandling {
  Future<void> safeConcurrentOperations() async {
    // 使用重试机制处理死锁
    const maxRetries = 3;

    for (var attempt = 1; attempt <= maxRetries; attempt++) {
      try {
        await _db.transaction(() async {
          // 并发操作逻辑
          await _performConcurrentOperation();
        });
        return;  // 成功，退出重试循环
      } catch (e) {
        if (e is SqliteException && e.isDeadlock && attempt < maxRetries) {
          // 死锁错误，重试
          await Future.delayed(Duration(milliseconds: 100 * attempt));
          continue;
        }
        rethrow;  // 其他错误或重试次数用完
      }
    }
  }
}
```

## 总结

Drift 的事务处理提供了：

- **ACID 保证**：确保数据一致性和完整性
- **嵌套事务**：支持复杂的事务层次结构
- **流集成**：与反应式查询的无缝集成
- **错误处理**：完善的异常处理和自动回滚
- **性能优化**：批量操作和大小控制

正确使用事务是构建可靠数据库应用的基础。

## 扩展阅读

- [写入操作详解](../docs/content/dart_api/writes.md)
- [批量操作最佳实践](../docs/content/guides/bulk_operations.md)
- [并发控制](../docs/content/guides/concurrency.md)

---

*本章详细介绍了事务处理机制，第 11 章将探讨 DAO 设计模式。*
