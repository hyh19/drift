# 第 08 章：表达式系统详解

## 表达式系统概述

表达式（Expressions）是 Drift 的核心概念之一，它允许你在 Dart 代码中构建 SQL 表达式，这些表达式会被转换为正确的 SQL 查询。表达式系统提供了类型安全、编译时检查和丰富的查询构建能力。

### 表达式基础概念

```mermaid
flowchart TD
    A["表达式系统"] --> B["比较表达式"]
    A --> C["布尔逻辑"]
    A --> D["算术表达式"]
    A --> E["聚合函数"]
    A --> F["子查询"]
    A --> G["自定义表达式"]

    B --> H["equals, isBiggerThan..."]
    C --> I["& | not"]
    D --> J["+ - * /"]
    E --> K["count, sum, avg..."]
    F --> L["标量子查询"]
    G --> M["CustomExpression"]
```

## 比较表达式

### 基本比较操作

```dart
// 相等比较
..where((user) => user.id.equals(42))
..where((user) => user.name.equals('Alice'))

// 表达式间比较
..where((user) => user.age.equalsExpr(otherUser.age))

// 数值比较
..where((user) => user.age.isBiggerThan(18))
..where((user) => user.age.isSmallerOrEqual(65))
..where((user) => user.score.isBetween(0, 100))

// 字符串比较
..where((user) => user.name.like('%John%'))        // 包含 'John'
..where((user) => user.name.startsWith('A'))       // 以 'A' 开头
..where((user) => user.name.endsWith('son'))       // 以 'son' 结尾

// 日期比较
..where((user) => user.createdAt.isAfter(DateTime.now().subtract(Duration(days: 7))))
```

### 空值检查

```dart
// 检查是否为 null
..where((user) => user.email.isNull())
..where((user) => user.deletedAt.isNotNull())

// 使用 coalesce 提供默认值
final displayName = user.nickname.coalesce(user.name);  // nickname ?? name
```

## 布尔逻辑表达式

### 逻辑运算符

```dart
// AND 操作（默认连接）
..where((user) =>
    user.age.isBiggerOrEqualValue(18) &
    user.isActive.equals(true))

// OR 操作
..where((user) =>
    user.role.equals('admin') |
    user.role.equals('moderator'))

// NOT 操作
..where((user) => user.isBanned.not())

// 复杂组合
..where((user) =>
    (user.age.isBetween(18, 65) | user.isVip.equals(true)) &
    user.isActive.equals(true) &
    user.email.isNotNull())
```

### 列表逻辑操作

```dart
// 多个条件之一匹配（OR）
final adminOrModerator = Expression.or([
  user.role.equals('admin'),
  user.role.equals('moderator'),
]);

// 多个条件全部匹配（AND）
final adultAndActive = Expression.and([
  user.age.isBiggerOrEqualValue(18),
  user.isActive.equals(true),
]);
```

## 算术表达式

### 基础算术运算

```dart
// 数值运算
final totalPrice = order.quantity * order.unitPrice;
final discountAmount = order.total * 0.1;
final finalPrice = order.total - discountAmount;

// 与常量运算
final nextYear = user.birthYear + 1;
final halfScore = user.score / 2;

// 字符串连接
final fullName = user.firstName + ' ' + user.lastName;
```

### 变量绑定

```dart
// 将 Dart 值绑定到表达式
final minAge = Variable<int>(18);
final userName = Variable<String>('Alice');

// 在查询中使用
..where((user) => user.age.isBiggerOrEqual(minAge))
..where((user) => user.name.equals(userName))
```

### 位运算（整数）

```dart
// 位运算
final flags = user.permissions.bitwiseAnd(0xFF);
final hasFlag = user.flags.bitwiseAnd(flagValue).equals(flagValue);

// 按位取反
final invertedFlags = ~user.flags;
```

### 大整数处理

```dart
// 强制转换为 BigInt（主要用于 Web 平台）
final bigResult = (user.score * user.multiplier).dartCast<BigInt>();

// 处理大数字运算
final largeSum = user.bigIntField + Variable<BigInt>(BigInt.from(1000));
```

## 日期时间表达式

### 日期字段提取

```dart
// 提取日期组件
..where((user) => user.createdAt.year.equals(2024))
..where((user) => user.createdAt.month.equals(1))
..where((user) => user.createdAt.day.isBiggerThan(15))

// 时间组件
..where((user) => user.createdAt.hour.isBetween(9, 17))  // 工作时间
..where((user) => user.createdAt.minute.isSmallerThan(30))
```

### 日期常量

```dart
// 当前日期和时间
final nowExpr = currentDateAndTime;
final todayExpr = currentDate;

// 使用常量
..where((user) => user.createdAt.isBiggerThan(nowExpr))
..where((user) => user.birthDate.isSmallerThan(todayExpr))
```

### 日期运算

```dart
// 日期加减
final oneWeekAgo = currentDateAndTime - Duration(days: 7);
final nextMonth = user.createdAt + Duration(days: 30);

// 复杂日期计算
..where((user) =>
    user.createdAt.isBiggerThan(currentDateAndTime - Duration(days: 30)))
```

### 日期修改

```dart
// 修改日期的特定部分
final startOfMonth = user.createdAt.modify((date) => date.copyWith(day: 1));
final nextMonday = user.createdAt.modifyAll((date) {
  final daysUntilMonday = (8 - date.weekday) % 7;
  return date.add(Duration(days: daysUntilMonday == 0 ? 7 : daysUntilMonday));
});

// 标准化时间（只保留日期部分）
final dateOnly = user.createdAt.modify((date) =>
    DateTime(date.year, date.month, date.day));
```

## 集合操作

### IN 和 NOT IN

```dart
// 值列表
final activeUsers = ['alice', 'bob', 'charlie'];
..where((user) => user.username.isIn(activeUsers))

// 排除列表
final bannedIds = [1, 2, 3, 4, 5];
..where((user) => user.id.isNotIn(bannedIds))

// 动态列表
final selectedRoles = Variable<List<String>>(['admin', 'moderator']);
..where((user) => user.role.isInQuery(selectedRoles))
```

### 子查询 IN

```dart
// 使用子查询作为 IN 的参数
final premiumUserIds = db.selectOnly(db.users)
  ..addColumns([db.users.id])
  ..where(db.users.isPremium.equals(true));

..where((order) => order.userId.isInQuery(premiumUserIds))
```

## 聚合函数

### 计数函数

```dart
// 基础计数
final totalUsers = await db.users.count().getSingle();

// 条件计数
final activeUsers = await (db.selectOnly(db.users)
  ..addColumns([db.users.id.count()])
  ..where(db.users.isActive.equals(true)))
  .getSingle();

// 去重计数
final uniqueEmails = await db.users.email.count(distinct: true).getSingle();

// 过滤计数
final adultUsers = await db.users.id.count(
  filter: db.users.age.isBiggerOrEqualValue(18),
).getSingle();
```

### 数值聚合

```dart
// 求和
final totalScore = await db.users.score.sum().getSingle();

// 平均值
final avgAge = await db.users.age.avg().getSingle();

// 最大最小值
final maxScore = await db.users.score.max().getSingle();
final minAge = await db.users.age.min().getSingle();

// 总数（与 sum 类似，但 NULL 安全）
final totalRevenue = await db.orders.amount.total().getSingle();
```

### 分组聚合

```dart
// 按部门统计
final deptStats = await (db.selectOnly(db.users)
  ..addColumns([
    db.users.department,
    db.users.id.count(),
    db.users.salary.avg(),
    db.users.salary.max(),
  ])
  ..groupBy([db.users.department]))
  .get();

// 处理分组结果
for (final row in deptStats) {
  final dept = row.read(db.users.department);
  final count = row.read(db.users.id.count());
  final avgSalary = row.read(db.users.salary.avg());
}
```

### 字符串聚合

```dart
// 连接字符串
final allNames = await (db.selectOnly(db.users)
  ..addColumns([db.users.name.groupConcat()])
  ..where(db.users.isActive.equals(true)))
  .getSingle();

// 自定义分隔符
final namesWithSemicolon = await (db.selectOnly(db.users)
  ..addColumns([db.users.name.groupConcat(separator: '; ')])
  ..where(db.users.isActive.equals(true)))
  .getSingle();
```

### 窗口函数

```dart
// 运行总计
final runningTotal = await (db.selectOnly(db.transactions)
  ..addColumns([
    db.transactions.amount,
    db.transactions.amount.sum().over(
      partitionBy: [db.transactions.userId],
      orderBy: [OrderingTerm.asc(db.transactions.timestamp)],
    ),
  ]))
  .get();

// 排名
final rankedUsers = await (db.selectOnly(db.users)
  ..addColumns([
    db.users.name,
    db.users.score,
    rowNumber().over(
      orderBy: [OrderingTerm.desc(db.users.score)],
    ),
  ]))
  .get();
```

## 子查询表达式

### 标量子查询

```dart
// 获取类别ID
final categoryId = db.selectOnly(db.categories)
  ..addColumns([db.categories.id])
  ..where(db.categories.name.equals('Important'));

// 在主查询中使用
..where((todo) => todo.category.equalsSubquery(categoryId))
```

### EXISTS 子查询

```dart
// 查找有任务的用户
..where((user) =>
    db.todos.userId.equals(user.id).existsQuery())

// 查找没有任务的类别
final emptyCategories = await (db.select(db.categories)
  ..where((category) =>
      db.todos.categoryId.equals(category.id).notExistsQuery()))
  .get();
```

### IN 子查询

```dart
// 查找活跃用户的订单
final activeUserIds = db.selectOnly(db.users)
  ..addColumns([db.users.id])
  ..where(db.users.isActive.equals(true));

final activeUserOrders = await (db.select(db.orders)
  ..where((order) => order.userId.isInQuery(activeUserIds)))
  .get();
```

## 自定义表达式

### 基础自定义表达式

```dart
// 内联 SQL 表达式
final customExpr = CustomExpression<String>(
  sql: "UPPER(SUBSTR(name, 1, 1)) || LOWER(SUBSTR(name, 2))",
  precedence: Precedence.function,
);

// 使用自定义表达式
..where((user) => customExpr.equals('Alice'))
```

### 实现自定义表达式类

```dart
// 行值表达式实现
class RowValueExpression implements Expression<(int, String)> {
  final Expression<int> first;
  final Expression<String> second;

  RowValueExpression(this.first, this.second);

  @override
  void writeInto(GenerationContext context) {
    context.buffer.write('(');
    first.writeInto(context);
    context.buffer.write(', ');
    second.writeInto(context);
    context.buffer.write(')');
  }

  @override
  int get precedence => Precedence.primary;
}

// 使用自定义表达式
final rowValue = RowValueExpression(user.id, user.name);
..where((other) =>
    rowValue.equalsExpr(RowValueExpression(other.id, other.name)))
```

## 数学函数和正则表达式

### 数学函数

```dart
// 三角函数（仅 NativeDatabase）
final sineValue = sin(user.angle);
final cosineValue = cos(user.angle);
final tangentValue = tan(user.angle);

// 其他数学函数
final absValue = abs(user.negativeNumber);
final sqrtValue = sqrt(user.positiveNumber);
final powerValue = pow(user.base, user.exponent);
```

### 正则表达式

```dart
// 正则匹配（仅 NativeDatabase）
..where((user) => user.email.regexp(r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'))

// 反向匹配
..where((user) => user.name.regexp(r'^(?!.*test).*$'))  // 不包含 'test'
```

## 表达式组合技巧

### 动态查询构建

```dart
SelectStatement<$UsersTable, User> buildUserQuery({
  String? nameFilter,
  int? minAge,
  bool? isActive,
  DateTime? registeredAfter,
}) {
  final query = db.select(db.users);

  if (nameFilter != null) {
    query.where((u) => u.name.like('%$nameFilter%'));
  }

  if (minAge != null) {
    query.where((u) => u.age.isBiggerOrEqualValue(minAge));
  }

  if (isActive != null) {
    query.where((u) => u.isActive.equals(isActive));
  }

  if (registeredAfter != null) {
    query.where((u) => u.createdAt.isAfter(registeredAfter));
  }

  return query;
}
```

### 表达式重用

```dart
class UserExpressions {
  static Expression<bool> isAdult($UsersTableTable user) {
    return user.age.isBiggerOrEqualValue(18);
  }

  static Expression<bool> isPremium($UsersTableTable user) {
    return user.score.isBiggerThan(100) | user.isVip.equals(true);
  }

  static Expression<String> displayName($UsersTableTable user) {
    return user.nickname.coalesce(user.name);
  }
}

// 使用重用表达式
final adults = await (db.select(db.users)
  ..where((u) => UserExpressions.isAdult(u)))
  .get();

final premiumUsers = await (db.select(db.users)
  ..where((u) => UserExpressions.isPremium(u)))
  .get();
```

## 性能优化

### 1. 表达式计算位置

```dart
// ✅ 在数据库中计算
..where((user) => (user.score * 1.1).isBiggerThan(100))

// ❌ 在 Dart 中计算（效率低）
final threshold = 100 / 1.1;
..where((user) => user.score.isBiggerThan(threshold))
```

### 2. 索引利用

```dart
// 确保表达式使用索引
class Users extends Table {
  @override
  List<String> get customConstraints => [
    'CREATE INDEX idx_users_age_active ON users(age, is_active)',
    'CREATE INDEX idx_users_score ON users(score)',
    'CREATE INDEX idx_users_email ON users(email)',
  ];
}
```

## 总结

Drift 的表达式系统提供了：

- **类型安全**：编译时检查表达式正确性
- **丰富功能**：支持比较、算术、聚合、子查询等
- **灵活性**：自定义表达式和扩展
- **性能优化**：数据库级别的计算和索引利用
- **可组合性**：表达式可以任意组合和重用

掌握表达式系统是构建复杂查询的基础。

## 扩展阅读

- [查询操作详解](../docs/content/dart_api/select.md)
- [写入操作详解](../docs/content/dart_api/writes.md)
- [SQL 函数参考](../docs/content/platforms/vm.md#drift-only-functions)

---

*本章深入介绍了表达式系统，第 9 章将探讨流式查询。*
