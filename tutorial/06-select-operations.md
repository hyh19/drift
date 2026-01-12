# 第 06 章：查询操作详解

## 查询基础

Drift 提供了丰富的查询 API，支持从简单查询到复杂多表联查的所有场景。本章将详细介绍各种查询操作的使用方法和最佳实践。

### 基本查询结构

Drift 的查询基于流畅的链式调用：

```dart
// 基础查询模式
final results = await (database.select(table)
  ..where(condition)          // 筛选条件
  ..orderBy(ordering)         // 排序
  ..limit(count, offset: 0)   // 分页
  ..groupBy(grouping))        // 分组
.get();                       // 执行查询

// 流式查询
final stream = (database.select(table)
  ..where(condition))
.watch();                     // 返回 Stream
```

## 条件查询（WHERE）

### 基本比较操作

```dart
// 相等比较
..where((user) => user.id.equals(42))

// 不等比较
..where((user) => user.age.isBiggerThan(18))
..where((user) => user.age.isSmallerOrEqual(65))

// 范围比较
..where((user) => user.age.isBetween(18, 65))

// 空值检查
..where((user) => user.email.isNull())
..where((user) => user.email.isNotNull())

// 字符串匹配
..where((user) => user.name.like('%John%'))      // 包含 'John'
..where((user) => user.name.contains('John'))    // 包含 'John'
..where((user) => user.name.startsWith('J'))     // 以 'J' 开头
..where((user) => user.name.endsWith('n'))       // 以 'n' 结尾
```

### 逻辑组合

```dart
// AND 组合（默认）
..where((user) =>
    user.age.isBiggerOrEqualValue(18) &
    user.isActive.equals(true))

// OR 组合
..where((user) =>
    user.role.equals('admin') |
    user.role.equals('moderator'))

// NOT 取反
..where((user) => user.isBanned.not())

// 复杂组合
..where((user) =>
    (user.age.isBetween(18, 65) | user.isVip.equals(true)) &
    user.isActive.equals(true) &
    user.email.isNotNull())
```

### 列表操作

```dart
// IN 操作
..where((user) => user.role.isIn(['admin', 'moderator']))

// NOT IN 操作
..where((user) => user.id.isNotIn([1, 2, 3]))
```

### 日期时间查询

```dart
final now = DateTime.now();
final lastWeek = now.subtract(Duration(days: 7));

// 查询最近7天的用户
..where((user) => user.createdAt.isBiggerThan(lastWeek))

// 查询特定日期范围
..where((user) => user.createdAt.isBetween(startDate, endDate))

// 查询今天的数据
..where((user) => user.createdAt.day.equals(now.day) &
                  user.createdAt.month.equals(now.month) &
                  user.createdAt.year.equals(now.year))
```

## 排序（ORDER BY）

### 基本排序

```dart
// 单个字段升序
..orderBy([(user) => OrderingTerm.asc(user.name)])

// 单个字段降序
..orderBy([(user) => OrderingTerm.desc(user.createdAt)])

// 多字段排序
..orderBy([
  (user) => OrderingTerm.asc(user.lastName),
  (user) => OrderingTerm.asc(user.firstName),
])

// 混合排序
..orderBy([
  (user) => OrderingTerm.desc(user.priority),    // 优先级降序
  (user) => OrderingTerm.asc(user.createdAt),    // 创建时间升序
])
```

### 随机排序

```dart
// 随机排序（性能较差，不推荐用于大数据集）
..orderBy([(user) => OrderingTerm.asc(user.id.random())])
```

## 分页（LIMIT 和 OFFSET）

```dart
// 获取前10条记录
..limit(10)

// 分页查询：第2页，每页10条
..limit(10, offset: 10)

// 获取最新的5条记录
(db.select(table)
  ..orderBy([(t) => OrderingTerm.desc(t.createdAt)])
  ..limit(5))
.get()
```

## 聚合查询

### 基本聚合函数

```dart
// 计数
final count = await db.users.count().getSingle();

// 求和
final totalAge = await (db.selectOnly(db.users)
  ..addColumns([db.users.age.sum()]))
.getSingle();

// 平均值
final avgAge = await (db.selectOnly(db.users)
  ..addColumns([db.users.age.avg()]))
.getSingle();

// 最大值/最小值
final maxAge = await (db.selectOnly(db.users)
  ..addColumns([db.users.age.max()]))
.getSingle();

final minAge = await (db.selectOnly(db.users)
  ..addColumns([db.users.age.min()]))
.getSingle();
```

### 分组聚合（GROUP BY）

```dart
// 按部门统计员工数量
final departmentStats = await (db.selectOnly(db.users)
  ..addColumns([
    db.users.department,
    db.users.id.count(),
    db.users.salary.avg(),
  ])
  ..groupBy([db.users.department]))
.get();

// 结果处理
for (final row in departmentStats) {
  final department = row.read(db.users.department);
  final count = row.read(db.users.id.count());
  final avgSalary = row.read(db.users.salary.avg());
  print('$department: $count employees, avg salary: $avgSalary');
}
```

### HAVING 子句

```dart
// 查询平均薪资超过5000的部门
final highSalaryDepts = await (db.selectOnly(db.users)
  ..addColumns([
    db.users.department,
    db.users.salary.avg(),
  ])
  ..groupBy([db.users.department])
  ..having((columns) => columns.read(db.users.salary.avg()).isBiggerThanValue(5000)))
.get();
```

## 连接查询（JOIN）

### 内连接（INNER JOIN）

```dart
// 查询用户及其订单
final userOrders = await (db.select(db.users).join([
  innerJoin(db.orders, db.orders.userId.equalsExp(db.users.id)),
]) as SimpleSelectStatement<Users, User>)
  .get();

// 处理连接结果
for (final row in userOrders) {
  final user = row.readTable(db.users);
  final order = row.readTable(db.orders);
  print('${user.name} ordered ${order.productName}');
}
```

### 左外连接（LEFT OUTER JOIN）

```dart
// 查询所有用户及其可能的订单（包括没有订单的用户）
final allUsersWithOrders = await (db.select(db.users).join([
  leftOuterJoin(db.orders, db.orders.userId.equalsExp(db.users.id)),
]) as SimpleSelectStatement<Users, User>)
  .get();
```

### 多表连接

```dart
// 用户 -> 订单 -> 产品
final complexQuery = await (db.select(db.users).join([
  innerJoin(db.orders, db.orders.userId.equalsExp(db.users.id)),
  innerJoin(db.products, db.products.id.equalsExp(db.orders.productId)),
]) as SimpleSelectStatement<Users, User>)
  .get();

// 处理三表连接结果
for (final row in complexQuery) {
  final user = row.readTable(db.users);
  final order = row.readTable(db.orders);
  final product = row.readTable(db.products);
  // 处理数据...
}
```

## 子查询

### 标量子查询

```dart
// 查询有订单的用户
..where((user) =>
    db.orders.userId.equals(user.id).existsQuery())

// 查询订单数量超过5的用户
..where((user) =>
    db.orders.userId.count().isBiggerThanValue(5))

// 查询比平均年龄大的用户
final avgAge = db.users.age.avg();
..where((user) => user.age.isBiggerThan(avgAge))
```

### 表子查询

```dart
// 使用子查询进行连接
final topUsers = db.selectOnly(db.users)
  ..addColumns([db.users.id, db.users.name])
  ..orderBy([(u) => OrderingTerm.desc(u.score)])
  ..limit(10);

final topUserOrders = await (db.select(db.orders).join([
  innerJoin(topUsers, topUsers.read(db.users.id).equalsExp(db.orders.userId)),
]) as SimpleSelectStatement<Orders, Order>)
  .get();
```

## 特殊查询类型

### SELECT ONLY 查询

当只需要特定列时使用：

```dart
// 只查询用户名和邮箱
final userInfo = await (db.selectOnly(db.users)
  ..addColumns([db.users.name, db.users.email])
  ..where(db.users.isActive.equals(true)))
.get();

// 处理结果
for (final row in userInfo) {
  final name = row.read(db.users.name);
  final email = row.read(db.users.email);
  print('$name: $email');
}
```

### SELECT EXPRESSIONS 查询

完全不依赖表的查询：

```dart
// 检查表是否为空
final hasData = await db.selectExpressions([
  db.users.id.count().isBiggerThanValue(0),
]).getSingle();

// 获取当前时间戳
final currentTime = await db.selectExpressions([
  currentDateAndTime,
]).getSingle();
```

## 复合查询

### UNION 操作

```dart
// 合并两个查询结果
final Query1 = db.select(db.activeUsers);
final Query2 = db.select(db.vipUsers);

final allSpecialUsers = await db.selectExpressions([
  Query1.union(Query2),  // UNION（去重）
  Query1.unionAll(Query2),  // UNION ALL（保留重复）
]).get();
```

### EXCEPT 和 INTERSECT

```dart
// EXCEPT：差集
final Query1 = db.select(db.allUsers);
final Query2 = db.select(db.bannedUsers);
final goodUsers = Query1.except(Query2);

// INTERSECT：交集
final commonUsers = Query1.intersect(Query2);
```

## 查询优化

### 1. 使用索引

确保查询的 WHERE 和 ORDER BY 字段有适当的索引：

```dart
class Users extends Table {
  @override
  List<String> get customConstraints => [
    'CREATE INDEX idx_users_email ON users(email)',
    'CREATE INDEX idx_users_created_at ON users(created_at)',
    'CREATE INDEX idx_users_active_created ON users(is_active, created_at)',
  ];
}
```

### 2. 避免全表扫描

```dart
// ❌ 低效：没有索引的查询
db.select(db.users).get()

// ✅ 高效：使用索引的查询
(db.select(db.users)
  ..where((u) => u.isActive.equals(true))
  ..orderBy([(u) => OrderingTerm.desc(u.createdAt)]))
.get()
```

### 3. 批量操作

```dart
// ✅ 使用批量查询而不是多次单独查询
final userIds = [1, 2, 3, 4, 5];
final users = await (db.select(db.users)
  ..where((u) => u.id.isIn(userIds)))
.get();
```

### 4. 选择合适的列

```dart
// ✅ 只选择需要的列
final names = await (db.selectOnly(db.users)
  ..addColumns([db.users.name]))
.get();

// ❌ 避免选择不必要的列
final allData = await db.select(db.users).get();  // 可能包含大字段
```

## 高级查询模式

### 动态查询构建

```dart
SelectStatement<$UsersTable, User> buildUserQuery({
  String? nameFilter,
  bool? activeOnly,
  int? minAge,
  String? sortBy,
  bool? sortDesc,
}) {
  final query = db.select(db.users);

  // 动态添加条件
  if (nameFilter != null) {
    query.where((u) => u.name.like('%$nameFilter%'));
  }

  if (activeOnly == true) {
    query.where((u) => u.isActive.equals(true));
  }

  if (minAge != null) {
    query.where((u) => u.age.isBiggerOrEqualValue(minAge));
  }

  // 动态排序
  if (sortBy != null) {
    final ordering = sortDesc == true ? OrderingMode.desc : OrderingMode.asc;
    switch (sortBy) {
      case 'name':
        query.orderBy([(u) => OrderingTerm(ordering, u.name)]);
        break;
      case 'age':
        query.orderBy([(u) => OrderingTerm(ordering, u.age)]);
        break;
      case 'createdAt':
        query.orderBy([(u) => OrderingTerm(ordering, u.createdAt)]);
        break;
    }
  }

  return query;
}
```

### 查询重用

```dart
class UserQueries {
  final AppDatabase _db;

  UserQueries(this._db);

  // 基础查询
  SimpleSelectStatement<$UsersTable, User> _baseQuery() {
    return _db.select(_db.users)
      ..where((u) => u.isActive.equals(true));
  }

  // 活跃用户
  Future<List<User>> getActiveUsers() => _baseQuery().get();

  // 最新活跃用户
  Future<List<User>> getRecentActiveUsers() {
    return (_baseQuery()
      ..orderBy([(u) => OrderingTerm.desc(u.createdAt)])
      ..limit(10))
    .get();
  }

  // 活跃用户流
  Stream<List<User>> watchActiveUsers() => _baseQuery().watch();
}
```

## 总结

Drift 的查询 API 提供了：

- **类型安全**：编译时检查查询正确性
- **流畅接口**：链式调用构建复杂查询
- **丰富功能**：支持 JOIN、子查询、聚合等高级 SQL 特性
- **性能优化**：通过索引和查询优化提升性能
- **灵活性**：支持动态查询构建和查询重用

掌握这些查询操作将让你能够构建高效、复杂的数据库查询。

## 扩展阅读

- [表达式系统详解](../docs/content/dart_api/expressions.md)
- [流式查询](../docs/content/dart_api/streams.md)
- [性能优化指南](../docs/content/guides/performance.md)

---

*本章详细介绍了各种查询操作，第 7 章将探讨写入操作（插入、更新、删除）。*
