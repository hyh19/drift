# 第 07 章：写入操作详解

## 写入操作概述

Drift 提供了完整的 CRUD 操作支持，特别注重类型安全和性能优化。本章将详细介绍插入、更新、删除等写入操作的使用方法和最佳实践。

### 核心概念

写入操作主要涉及三个核心类：

1. **Companion 类**：处理部分数据更新，区分 `NULL` 和未设置的值
2. **Value 类**：包装字段值，表示存在/缺失/空值三种状态
3. **批量操作**：高效处理多条记录的写入

## 插入操作（INSERT）

### 基本插入

#### 使用 Companion 插入

```dart
Future<int> insertUser(AppDatabase db, String name, String email) async {
  final companion = UsersCompanion.insert(
    name: name,
    email: email,
    // isActive 和 createdAt 使用默认值
  );

  return await db.into(db.users).insert(companion);
}
```

#### 手动构建 Companion

```dart
Future<int> insertUserManual(AppDatabase db, String name, String email) async {
  final companion = UsersCompanion(
    name: Value(name),              // 必需字段
    email: Value(email),            // 必需字段
    isActive: Value(true),          // 可选：显式设置
    createdAt: Value.absent(),      // 可选：使用数据库默认值
  );

  return await db.into(db.users).insert(companion);
}
```

### 批量插入

#### 使用 insertAll

```dart
Future<void> insertMultipleUsers(AppDatabase db, List<UserData> userData) async {
  final companions = userData.map((data) => UsersCompanion.insert(
    name: data.name,
    email: data.email,
  )).toList();

  await db.batch((batch) {
    batch.insertAll(db.users, companions);
  });
}
```

#### 使用 batch 进行复杂批量操作

```dart
Future<void> bulkInsertWithRelations(AppDatabase db) async {
  await db.batch((batch) {
    // 插入用户
    final userIds = <int>[];
    for (final userData in users) {
      final userCompanion = UsersCompanion.insert(
        name: userData.name,
        email: userData.email,
      );
      final userId = batch.insert(db.users, userCompanion);
      userIds.add(userId);
    }

    // 插入相关数据
    for (var i = 0; i < userIds.length; i++) {
      batch.insert(db.profiles, ProfilesCompanion.insert(
        userId: userIds[i],
        bio: users[i].bio,
      ));
    }
  });
}
```

### Upsert 操作（插入或更新）

#### 基本 Upsert

```dart
// 如果主键冲突则更新，否则插入
Future<int> createOrUpdateUser(AppDatabase db, User user) async {
  return await db.into(db.users).insertOnConflictUpdate(user);
}
```

#### 自定义 Upsert 逻辑

```dart
// 自定义冲突处理
Future<int> upsertWord(AppDatabase db, String word) async {
  return await db.into(db.words).insert(
    WordsCompanion.insert(
      word: word,
      usages: 1,
    ),
    onConflict: DoUpdate((old) => WordsCompanion.custom(
      usages: old.usages + 1,  // 增加使用次数
    )),
  );
}
```

#### 指定冲突目标

```dart
// 使用非主键字段作为冲突检查
Future<int> upsertByEmail(AppDatabase db, String email, String name) async {
  return await db.into(db.users).insert(
    UsersCompanion.insert(
      email: email,
      name: name,
    ),
    onConflict: DoUpdate(
      (old) => UsersCompanion(
        name: Value(name),  // 更新姓名
      ),
      target: [db.users.email],  // 以邮箱作为冲突检查
    ),
  );
}
```

### 插入并返回

#### 使用 insertReturning

```dart
Future<User> createAndReturnUser(AppDatabase db, String name, String email) async {
  return await db.into(db.users).insertReturning(
    UsersCompanion.insert(
      name: name,
      email: email,
    ),
  );
}

// 处理自动生成的值
final newUser = await createAndReturnUser(db, 'Alice', 'alice@example.com');
print('Created user with ID: ${newUser.id}');  // ID 已自动设置
```

## 更新操作（UPDATE）

### 条件更新

#### 基本条件更新

```dart
Future<bool> updateUserName(AppDatabase db, int userId, String newName) async {
  return await (db.update(db.users)
    ..where((u) => u.id.equals(userId)))
    .write(UsersCompanion(
      name: Value(newName),
      updatedAt: Value(DateTime.now()),  // 更新时间戳
    ));
}
```

#### 复杂条件更新

```dart
Future<int> deactivateInactiveUsers(AppDatabase db) async {
  final thirtyDaysAgo = DateTime.now().subtract(Duration(days: 30));

  return await (db.update(db.users)
    ..where((u) =>
        u.lastLogin.isSmallerThanValue(thirtyDaysAgo) &
        u.isActive.equals(true)))
    .write(UsersCompanion(
      isActive: Value(false),
      deactivatedAt: Value(DateTime.now()),
    ));
}
```

### 使用 SQL 表达式更新

#### 数值字段的数学运算

```dart
// 增加积分
Future<void> incrementScore(AppDatabase db, int userId, int points) async {
  await (db.update(db.users)
    ..where((u) => u.id.equals(userId)))
    .write(UsersCompanion.custom(
      score: db.users.score + points,
    ));
}

// 重置所有用户的积分
Future<void> resetAllScores(AppDatabase db) async {
  await db.update(db.users).write(UsersCompanion.custom(
    score: 0,
  ));
}
```

#### 字符串操作

```dart
// 将所有用户名转换为小写
Future<void> lowercaseAllNames(AppDatabase db) async {
  await db.update(db.users).write(UsersCompanion.custom(
    name: db.users.name.lower(),
  ));
}

// 添加前缀
Future<void> addPrefixToNames(AppDatabase db, String prefix) async {
  await db.update(db.users).write(UsersCompanion.custom(
    name: '$prefix${db.users.name}',
  ));
}
```

### 使用完整对象更新

#### 使用 replace 方法

```dart
Future<void> updateUser(AppDatabase db, User updatedUser) async {
  await db.update(db.users).replace(updatedUser);
}

// 注意：replace 会根据主键匹配，只更新非主键字段
```

## 删除操作（DELETE）

### 条件删除

#### 基本条件删除

```dart
Future<int> deleteUser(AppDatabase db, int userId) async {
  return await (db.delete(db.users)
    ..where((u) => u.id.equals(userId)))
    .go();
}
```

#### 复杂条件删除

```dart
Future<int> deleteInactiveUsers(AppDatabase db) async {
  final ninetyDaysAgo = DateTime.now().subtract(Duration(days: 90));

  return await (db.delete(db.users)
    ..where((u) =>
        u.isActive.equals(false) &
        u.createdAt.isSmallerThanValue(ninetyDaysAgo)))
    .go();
}
```

### 级联删除

当存在外键约束时，可以配置级联删除：

```dart
class Posts extends Table {
  IntColumn get id => integer().autoIncrement()();
  IntColumn get authorId => integer().references(
    Users,
    #id,
    onDelete: KeyAction.cascade,  // 删除用户时级联删除文章
  )();
  TextColumn get title => text()();
}

// 删除用户时会自动删除所有相关文章
await db.delete(db.users).go();  // 这会级联删除相关数据
```

## 高级写入模式

### 插入选择（INSERT INTO SELECT）

```dart
// 从一个查询的结果插入到另一个表
Future<void> archiveOldPosts(AppDatabase db) async {
  final threeMonthsAgo = DateTime.now().subtract(Duration(days: 90));

  await db.into(db.archivedPosts).insertFromSelect(
    db.select(db.posts)
      ..where((p) => p.createdAt.isSmallerThanValue(threeMonthsAgo)),
    columns: {
      db.archivedPosts.id: db.posts.id,
      db.archivedPosts.title: db.posts.title,
      db.archivedPosts.content: db.posts.content,
      db.archivedPosts.archivedAt: currentDateAndTime,
    },
  );
}
```

### 条件写入

```dart
// 只在满足条件时才执行更新
Future<bool> updateIfExists(AppDatabase db, int userId, String newEmail) async {
  final exists = await (db.selectOnly(db.users)
    ..addColumns([db.users.id.count()])
    ..where((u) => u.id.equals(userId)))
    .getSingle();

  if (exists > 0) {
    return await (db.update(db.users)
      ..where((u) => u.id.equals(userId)))
      .write(UsersCompanion(email: Value(newEmail)));
  }

  return false;
}
```

## 事务和批量操作

### 使用事务确保一致性

```dart
Future<void> transferPoints(AppDatabase db, int fromId, int toId, int points) async {
  await db.transaction(() async {
    // 检查发送者积分
    final sender = await (db.select(db.users)
      ..where((u) => u.id.equals(fromId)))
      .getSingle();

    if (sender.points < points) {
      throw InsufficientPointsException();
    }

    // 执行转账
    await (db.update(db.users)
      ..where((u) => u.id.equals(fromId)))
      .write(UsersCompanion.custom(
        points: db.users.points - points,
      ));

    await (db.update(db.users)
      ..where((u) => u.id.equals(toId)))
      .write(UsersCompanion.custom(
        points: db.users.points + points,
      ));

    // 记录转账历史
    await db.into(db.transfers).insert(TransfersCompanion.insert(
      fromUserId: fromId,
      toUserId: toId,
      amount: points,
      timestamp: DateTime.now(),
    ));
  });
}
```

### 批量操作优化

```dart
class BulkOperations {
  final AppDatabase _db;

  Future<void> bulkUpdateUserStatus(List<int> userIds, bool isActive) async {
    await _db.batch((batch) {
      for (final userId in userIds) {
        batch.update(
          _db.users,
          UsersCompanion(isActive: Value(isActive)),
          where: (u) => u.id.equals(userId),
        );
      }
    });
  }

  Future<void> bulkDeleteUsers(List<int> userIds) async {
    await _db.batch((batch) {
      for (final userId in userIds) {
        batch.delete(
          _db.users,
          where: (u) => u.id.equals(userId),
        );
      }
    });
  }
}
```

## 错误处理

### 写入操作的错误处理

```dart
Future<bool> safeUpdateUser(AppDatabase db, int userId, String newName) async {
  try {
    return await (db.update(db.users)
      ..where((u) => u.id.equals(userId)))
      .write(UsersCompanion(name: Value(newName)));
  } on SqliteException catch (e) {
    // 处理数据库约束违反、外键约束等
    print('Database error: ${e.message}');
    return false;
  } catch (e) {
    // 处理其他错误
    print('Unexpected error: $e');
    return false;
  }
}
```

### 约束违反处理

```dart
Future<int> insertUserWithConstraints(AppDatabase db, String name, String email) async {
  try {
    return await db.into(db.users).insert(
      UsersCompanion.insert(name: name, email: email),
    );
  } on SqliteException catch (e) {
    if (e.isConstraintViolation) {
      // 处理唯一约束违反（如邮箱重复）
      if (e.message.contains('email')) {
        throw EmailAlreadyExistsException();
      }
    }
    rethrow;
  }
}
```

## 性能优化

### 1. 使用批量操作

```dart
// ✅ 高效：批量插入
await db.batch((batch) {
  batch.insertAll(db.users, companions);
});

// ❌ 低效：循环单条插入
for (final companion in companions) {
  await db.into(db.users).insert(companion);
}
```

### 2. 避免不必要的查询

```dart
// ✅ 高效：直接更新
await (db.update(db.users)
  ..where((u) => u.id.equals(userId)))
.write(UsersCompanion(isActive: Value(false)));

// ❌ 低效：先查询再更新
final user = await getUserById(userId);
final updated = user.copyWith(isActive: false);
await db.update(db.users).replace(updated);
```

### 3. 使用索引优化条件更新

```dart
class Users extends Table {
  @override
  List<String> get customConstraints => [
    'CREATE INDEX idx_users_status_updated ON users(is_active, updated_at)',
    'CREATE INDEX idx_users_email ON users(email)',
  ];
}
```

## 总结

Drift 的写入操作提供了：

- **类型安全**：通过 Companion 和 Value 类确保类型正确性
- **灵活性**：支持插入、更新、删除和 Upsert 操作
- **性能优化**：批量操作和事务支持
- **错误处理**：完善的异常处理机制
- **高级特性**：SQL 表达式更新、级联操作等

掌握这些写入操作将让你能够高效、安全地修改数据库数据。

## 扩展阅读

- [事务处理详解](../docs/content/dart_api/transactions.md)
- [数据迁移](../docs/content/migrations/index.md)
- [批量操作最佳实践](../docs/content/guides/bulk_operations.md)

---

*本章介绍了完整的写入操作，第 8 章将深入探讨表达式系统。*
