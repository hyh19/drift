# 第 04 章：表定义详解

## 表的基本结构

在 Drift 中，表的定义是数据库设计的起点。每个表都继承自 `Table` 类，并通过特定的语法定义列。

### 基本表定义

```dart
class Users extends Table {
  // 自动递增主键
  IntColumn get id => integer().autoIncrement()();

  // 必需的文本字段
  TextColumn get name => text()();

  // 可选的文本字段
  TextColumn get email => text().nullable()();

  // 布尔字段，默认值为 false
  BoolColumn get isActive => boolean().clientDefault(() => false)();

  // 整数字段，有默认值
  IntColumn get age => integer().clientDefault(() => 18)();

  // 日期时间字段
  DateTimeColumn get createdAt => dateTime().clientDefault(() => DateTime.now())();

  // 大整数字段（用于大数字）
  Int64Column get balance => int64().clientDefault(() => 0)();

  // 浮点数字段
  RealColumn get rating => real().nullable()();

  // 二进制数据字段
  BlobColumn get avatar => blob().nullable()();
}
```

## 列类型详解

### 基础数据类型

Drift 支持丰富的数据类型，每种类型都有对应的 SQL 存储方式：

| Dart 类型 | Drift 列类型 | SQL 类型 | 说明 |
|----------|-------------|----------|------|
| `int` | `integer()` | `INTEGER` | 标准整数 |
| `BigInt` | `int64()` | `INTEGER` | 64位大整数 |
| `String` | `text()` | `TEXT` | 文本字符串 |
| `bool` | `boolean()` | `INTEGER` | 布尔值（1/0） |
| `double` | `real()` | `REAL` | 浮点数 |
| `Uint8List` | `blob()` | `BLOB` | 二进制数据 |
| `DateTime` | `dateTime()` | `INTEGER/TEXT` | 日期时间 |
| `DriftAny` | `sqliteAny()` | `ANY` | 万能类型 |

### 特殊列类型

#### 枚举类型

Drift 提供了两种枚举处理方式：

```dart
enum UserRole { admin, moderator, user }

class Users extends Table {
  // 方式1：整数枚举（推荐）
  IntColumn get role => intEnum<UserRole>()();

  // 方式2：文本枚举
  TextColumn get roleText => textEnum<UserRole>()();
}
```

#### 自定义类型转换器

对于复杂类型，可以使用类型转换器：

```dart
class JsonTypeConverter extends TypeConverter<Map<String, dynamic>, String> {
  const JsonTypeConverter();

  @override
  Map<String, dynamic> fromSql(String fromDb) {
    return json.decode(fromDb);
  }

  @override
  String toSql(Map<String, dynamic> value) {
    return json.encode(value);
  }
}

class Users extends Table {
  TextColumn get preferences =>
      text().map(const JsonTypeConverter()).nullable()();
}
```

## 主键定义

### 自动递增主键

最常见的模式：

```dart
class Users extends Table {
  IntColumn get id => integer().autoIncrement()();
  // id 会自动成为主键
}
```

### 自定义主键

#### 单列主键

```dart
class Users extends Table {
  TextColumn get email => text()();

  @override
  Set<Column> get primaryKey => {email};
}
```

#### 复合主键

```dart
class UserRoles extends Table {
  TextColumn get userEmail => text()();
  TextColumn get roleName => text()();

  @override
  Set<Column> get primaryKey => {userEmail, roleName};
}
```

## 列约束和配置

### 可空性

```dart
class Users extends Table {
  TextColumn get name => text()();        // 非空（默认）
  TextColumn get nickname => text().nullable()();  // 可空
}
```

### 默认值

#### 客户端默认值（推荐）

```dart
class Users extends Table {
  BoolColumn get isActive => boolean().clientDefault(() => true)();
  IntColumn get age => integer().clientDefault(() => 18)();
  DateTimeColumn get createdAt => dateTime().clientDefault(() => DateTime.now())();
  TextColumn get status => text().clientDefault(() => 'active')();
}
```

#### 数据库默认值

```dart
class Posts extends Table {
  DateTimeColumn get createdAt =>
      dateTime().withDefault(currentDateAndTime)();

  BoolColumn get isPublished =>
      boolean().withDefault(const Constant(false))();
}
```

### 唯一约束

```dart
class Users extends Table {
  TextColumn get email => text().unique()();
  TextColumn get username => text().unique()();

  @override
  List<Set<Column>> get uniqueKeys => [
    {email},           // 单列唯一
    {username},        // 单列唯一
  ];
}
```

### 外键引用

#### 基础外键

```dart
class Posts extends Table {
  IntColumn get id => integer().autoIncrement()();
  IntColumn get userId => integer().references(Users, #id)();
  TextColumn get title => text()();
  TextColumn get content => text()();
}
```

#### 级联操作

```dart
class Posts extends Table {
  IntColumn get userId => integer().references(
    Users,
    #id,
    onUpdate: KeyAction.cascade,    // 更新时级联
    onDelete: KeyAction.setNull,    // 删除时设为 null
  )();
}
```

### 检查约束

```dart
class Products extends Table {
  IntColumn get price => integer().check(price.isBiggerThanValue(0))();
  IntColumn get discount => integer()
      .check(discount.isBetween(0, 100))  // 0-100 之间
      .clientDefault(() => 0)();
}
```

### 文本长度限制

```dart
class Users extends Table {
  TextColumn get username => text()
      .withLength(min: 3, max: 20)();  // 3-20 个字符
}
```

## 生成列

### 虚拟生成列

```dart
class Orders extends Table {
  IntColumn get quantity => integer()();
  RealColumn get price => real()();
  RealColumn get total => real().generatedAs(quantity * price)();
}
```

### 存储生成列

```dart
class Orders extends Table {
  RealColumn get total => real().generatedAs(
    quantity * price,
    stored: true,  // 存储在数据库中
  )();
}
```

## 表级配置

### 自定义表名

```dart
class UserProfiles extends Table {
  @override
  String get tableName => 'user_profiles';  // 自定义表名
}
```

### 自定义约束

```dart
class Users extends Table {
  @override
  List<String> get customConstraints => [
    'CHECK (age >= 0 AND age <= 150)',  // 年龄范围检查
    'CREATE INDEX idx_users_email ON users(email)',  // 自定义索引
  ];
}
```

### 表继承（Mixins）

```dart
mixin BaseTable on Table {
  IntColumn get id => integer().autoIncrement()();
  DateTimeColumn get createdAt => dateTime().clientDefault(() => DateTime.now())();
  DateTimeColumn get updatedAt => dateTime().clientDefault(() => DateTime.now())();
}

class Users extends Table with BaseTable {
  TextColumn get name => text()();
  TextColumn get email => text().unique()();
}

class Posts extends Table with BaseTable {
  IntColumn get authorId => integer().references(Users, #id)();
  TextColumn get title => text()();
  TextColumn get content => text()();
}
```

## 日期时间选项

Drift 提供了多种日期时间存储方式：

### Unix 时间戳（默认）

```dart
class Posts extends Table {
  DateTimeColumn get createdAt => dateTime()();  // 存储为 Unix 时间戳
}
```

### ISO 8601 字符串

```dart
class Posts extends Table {
  DateTimeColumn get publishedAt => dateTime().dateTime()();  // ISO 字符串
}
```

## 最佳实践

### 1. 合理的命名约定

```dart
class UserProfiles extends Table {
  // ✅ 好的命名
  IntColumn get userId => integer().references(Users, #id)();
  TextColumn get firstName => text()();
  TextColumn get lastName => text()();
  TextColumn get emailAddress => text().unique()();
  BoolColumn get isEmailVerified => boolean().clientDefault(() => false)();
  DateTimeColumn get createdAt => dateTime().clientDefault(() => DateTime.now)();
  DateTimeColumn get updatedAt => dateTime().clientDefault(() => DateTime.now)();

  // ❌ 不好的命名
  // IntColumn get userid => ...;  // 应该用驼峰命名
  // BoolColumn get email_verified => ...;  // 不一致的命名风格
}
```

### 2. 选择合适的列类型

```dart
class Products extends Table {
  // ✅ 为货币使用整数（分）而不是浮点数
  IntColumn get priceInCents => integer()();  // 1200 = $12.00

  // ✅ 为大数字使用 int64
  Int64Column get inventoryCount => int64()();

  // ✅ 为可空字段明确标记
  TextColumn get description => text().nullable()();
  BlobColumn get imageData => blob().nullable()();
}
```

### 3. 索引优化

```dart
class Orders extends Table {
  @override
  List<String> get customConstraints => [
    // 复合索引：用户+时间范围查询
    'CREATE INDEX idx_orders_user_date ON orders(user_id, created_at)',

    // 状态索引：状态筛选查询
    'CREATE INDEX idx_orders_status ON orders(status)',

    // 部分索引：只索引活跃订单
    'CREATE INDEX idx_active_orders ON orders(user_id) WHERE status = "active"',
  ];
}
```

### 4. 数据完整性

```dart
class FinancialTransactions extends Table {
  IntColumn get id => integer().autoIncrement()();
  IntColumn get accountId => integer().references(Accounts, #id)();
  RealColumn get amount => real().check(amount.notEquals(0))();  // 金额不能为0
  TextColumn get type => textEnum<TransactionType>()();
  DateTimeColumn get timestamp => dateTime().clientDefault(() => DateTime.now)();

  @override
  Set<Column> get primaryKey => {id};

  @override
  List<String> get customConstraints => [
    // 业务规则约束
    'CHECK (type IN ("debit", "credit"))',
    'CREATE INDEX idx_transactions_account_timestamp ON financial_transactions(account_id, timestamp DESC)',
  ];
}
```

## 常见问题

### 1. 列定义语法错误

```dart
// ❌ 错误：缺少括号
IntColumn get id => integer().autoIncrement;

// ✅ 正确：完整的括号
IntColumn get id => integer().autoIncrement()();
```

### 2. 主键冲突

```dart
// ❌ 错误：多个 autoIncrement
class BadTable extends Table {
  IntColumn get id1 => integer().autoIncrement()();
  IntColumn get id2 => integer().autoIncrement()();  // 会报错
}

// ✅ 正确：自定义主键
class GoodTable extends Table {
  IntColumn get userId => integer()();
  IntColumn get categoryId => integer()();

  @override
  Set<Column> get primaryKey => {userId, categoryId};
}
```

### 3. 外键循环引用

```dart
// ❌ 错误：循环引用
class A extends Table {
  IntColumn get id => integer().autoIncrement()();
  IntColumn get bId => integer().references(B, #id)();
}

class B extends Table {
  IntColumn get id => integer().autoIncrement()();
  IntColumn get aId => integer().references(A, #id)();  // 循环引用
}
```

## 总结

Drift 的表定义系统提供了丰富的配置选项：

- **数据类型**：支持 Dart 的所有基础类型
- **约束系统**：主键、唯一、外键、检查约束
- **默认值**：客户端和数据库默认值
- **索引优化**：自动和自定义索引
- **类型安全**：编译时验证和代码生成

合理使用这些特性可以构建出健壮、高效的数据库模式。

## 扩展阅读

- [类型转换器详解](../docs/content/type_converters.md)
- [数据迁移指南](../docs/content/migrations/index.md)
- [表达式系统](../docs/content/dart_api/expressions.md)

---

*本章详细介绍了表定义的各个方面，第 5 章将探讨生成的行类。*
