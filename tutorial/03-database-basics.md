# 第 03 章：数据库基础操作

## 数据库生命周期

### 初始化和连接

Drift 数据库的生命周期从创建数据库实例开始：

```dart
// 创建数据库实例
final database = AppDatabase();

// 数据库自动连接，无需显式打开
// Drift 在第一次查询时自动建立连接
```

### 资源管理

正确关闭数据库连接非常重要：

```dart
class MyApp extends StatefulWidget {
  @override
  _MyAppState createState() => _MyAppState();
}

class _MyAppState extends State<MyApp> {
  late AppDatabase database;

  @override
  void initState() {
    super.initState();
    database = AppDatabase();
  }

  @override
  void dispose() {
    database.close();  // 重要：释放数据库连接
    super.dispose();
  }
}
```

## 基本 CRUD 操作

### 创建（Insert）

Drift 提供了多种插入数据的方式：

#### 1. 使用 Companion 类

```dart
// 定义表
class Users extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get name => text()();
  TextColumn get email => text()();
}

// 插入数据
Future<int> insertUser(AppDatabase db, String name, String email) async {
  final companion = UsersCompanion(
    name: Value(name),        // Value 包装必需字段
    email: Value(email),
    // id 会自动生成，无需指定
  );

  return await db.into(db.users).insert(companion);
}
```

#### 2. 插入或替换

```dart
// 如果记录存在则替换，不存在则插入
await db.into(db.users).insertOnConflictUpdate(companion);
```

#### 3. 批量插入

```dart
await db.batch((batch) {
  batch.insertAll(db.users, [
    UsersCompanion(name: Value('Alice'), email: Value('alice@example.com')),
    UsersCompanion(name: Value('Bob'), email: Value('bob@example.com')),
  ]);
});
```

### 读取（Select）

#### 1. 基础查询

```dart
// 查询所有用户
Future<List<User>> getAllUsers(AppDatabase db) async {
  return await db.select(db.users).get();
}

// 流式查询（自动更新）
Stream<List<User>> watchAllUsers(AppDatabase db) {
  return db.select(db.users).watch();
}
```

#### 2. 条件查询

```dart
// 查询特定用户
Future<User?> getUserById(AppDatabase db, int id) async {
  return await (db.select(db.users)
    ..where((u) => u.id.equals(id)))
    .getSingleOrNull();
}

// 复杂条件查询
Future<List<User>> getActiveUsers(AppDatabase db) async {
  return await (db.select(db.users)
    ..where((u) => u.isActive.equals(true))
    ..orderBy([(u) => OrderingTerm.desc(u.createdAt)])
    ..limit(10))
    .get();
}
```

#### 3. 聚合查询

```dart
// 计数查询
Future<int> countUsers(AppDatabase db) async {
  final count = await db.users.count().getSingle();
  return count;
}

// 自定义聚合
Future<int> getAverageAge(AppDatabase db) async {
  final result = await (db.selectOnly(db.users)
    ..addColumns([db.users.age.avg()]))
    .getSingle();

  return result.read(db.users.age.avg())!;
}
```

### 更新（Update）

#### 1. 更新特定记录

```dart
Future<bool> updateUserName(AppDatabase db, int userId, String newName) async {
  return await (db.update(db.users)
    ..where((u) => u.id.equals(userId)))
    .write(UsersCompanion(
      name: Value(newName),
    ));
}
```

#### 2. 条件批量更新

```dart
Future<int> deactivateOldUsers(AppDatabase db) async {
  return await (db.update(db.users)
    ..where((u) => u.lastLogin.isSmallerThanValue(
        DateTime.now().subtract(Duration(days: 365)))))
    .write(UsersCompanion(
      isActive: Value(false),
    ));
}
```

### 删除（Delete）

#### 1. 删除特定记录

```dart
Future<int> deleteUser(AppDatabase db, int userId) async {
  return await (db.delete(db.users)
    ..where((u) => u.id.equals(userId)))
    .go();
}
```

#### 2. 条件删除

```dart
Future<int> deleteInactiveUsers(AppDatabase db) async {
  return await (db.delete(db.users)
    ..where((u) => u.isActive.equals(false)))
    .go();
}
```

## 查询构建器模式

### 链式调用

Drift 的查询构建器支持流畅的链式调用：

```dart
Future<List<User>> complexQuery(AppDatabase db) async {
  return await (db.select(db.users)
    // 筛选条件
    ..where((u) =>
        u.age.isBiggerOrEqualValue(18) &
        u.isActive.equals(true))

    // 排序
    ..orderBy([
      (u) => OrderingTerm.asc(u.name),
      (u) => OrderingTerm.desc(u.createdAt),
    ])

    // 分页
    ..limit(20, offset: 0))
    .get();
}
```

### 查询组合

```dart
// 使用 or 组合条件
..where((u) =>
    u.role.equals('admin') |
    u.role.equals('moderator'))

// 使用 not 取反
..where((u) => u.isBanned.not())

// 复杂组合
..where((u) =>
    (u.age.isBetween(18, 65) | u.isVip.equals(true)) &
    u.isActive.equals(true))
```

## 数据映射和转换

### 自定义映射

```dart
// 查询时进行数据转换
Future<List<UserDto>> getUserDtos(AppDatabase db) async {
  return await (db.select(db.users)
    ..orderBy([(u) => OrderingTerm.asc(u.name)]))
    .map((user) => UserDto(
      id: user.id,
      displayName: '${user.firstName} ${user.lastName}',
      isAdult: user.age >= 18,
    ))
    .get();
}
```

### 只选择特定列

```dart
// 只查询需要的列，提高性能
Future<List<String>> getUserNames(AppDatabase db) async {
  return await (db.selectOnly(db.users)
    ..addColumns([db.users.name])
    ..orderBy([OrderingTerm.asc(db.users.name)]))
    .map((row) => row.read(db.users.name)!)
    .get();
}
```

## 错误处理

### 基本错误处理

```dart
Future<User?> getUserSafe(AppDatabase db, int userId) async {
  try {
    return await (db.select(db.users)
      ..where((u) => u.id.equals(userId)))
      .getSingle();
  } on StateError {
    // 查询不到记录
    return null;
  } catch (e) {
    // 其他数据库错误
    print('Database error: $e');
    rethrow;
  }
}
```

### 事务中的错误处理

```dart
Future<void> transferMoney(AppDatabase db, int fromId, int toId, double amount) async {
  await db.transaction(() async {
    // 检查余额
    final fromUser = await (db.select(db.users)
      ..where((u) => u.id.equals(fromId)))
      .getSingle();

    if (fromUser.balance < amount) {
      throw InsufficientFundsException();
    }

    // 执行转账
    await (db.update(db.users)
      ..where((u) => u.id.equals(fromId)))
      .write(UsersCompanion(
        balance: Value(fromUser.balance - amount),
      ));

    await (db.update(db.users)
      ..where((u) => u.id.equals(toId)))
      .write(UsersCompanion(
        balance: Value(fromUser.balance + amount),
      ));
  });
}
```

## 性能优化

### 1. 使用索引

在表定义中添加索引：

```dart
class Users extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get email => text().unique()();  // 唯一索引
  TextColumn get name => text()();

  @override
  List<Set<Column>> get uniqueKeys => [
    {email},  // 唯一约束
  ];

  @override
  List<String> get customConstraints => [
    'CREATE INDEX idx_users_name ON users(name)',  // 自定义索引
  ];
}
```

### 2. 批量操作

```dart
// 使用 batch 进行批量操作
await db.batch((batch) {
  for (final user in usersToInsert) {
    batch.insert(db.users, user.toCompanion());
  }
});
```

### 3. 懒加载和分页

```dart
Stream<List<User>> watchUsersPage(AppDatabase db, int page, int pageSize) {
  return (db.select(db.users)
    ..orderBy([(u) => OrderingTerm.asc(u.id)])
    ..limit(pageSize, offset: page * pageSize))
    .watch();
}
```

## 总结

Drift 的基础操作提供了类型安全、高效的数据库访问接口：

- **CRUD 操作**：完整的创建、读取、更新、删除功能
- **查询构建器**：流畅的链式 API，支持复杂查询
- **数据映射**：灵活的结果转换和映射
- **错误处理**：完善的异常处理机制
- **性能优化**：索引、批量操作等优化手段

掌握这些基础操作后，你就可以构建功能完整的数据库应用了。

## 扩展阅读

- [表定义详解](../docs/content/dart_api/tables.md)
- [高级查询](../docs/content/dart_api/select.md)
- [数据迁移](../docs/content/migrations/index.md)

---

*本章介绍了数据库的核心操作，第 4 章将深入探讨表定义的各种选项。*
