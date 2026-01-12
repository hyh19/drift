# 第 05 章：行对象类详解

## 行类和伴生类的概念

Drift 为每个表生成两个核心类，用于类型安全的数据操作：

1. **行类（Row Class）**：表示数据库中的完整行记录
2. **伴生类（Companion Class）**：表示部分行数据，用于插入和更新操作

这两个类构成了 Drift 类型安全的核心机制。

## 行类详解

### 自动生成的行类

对于每个表定义，Drift 会自动生成对应的行类：

```dart
// 表定义
class Users extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get name => text()();
  TextColumn get email => text().nullable()();
  BoolColumn get isActive => boolean().clientDefault(() => true)();
  DateTimeColumn get createdAt => dateTime().clientDefault(() => DateTime.now)();
}

// 生成的行类（简化版）
class User {
  final int id;
  final String name;
  final String? email;
  final bool isActive;
  final DateTime createdAt;

  const User({
    required this.id,
    required this.name,
    this.email,
    required this.isActive,
    required this.createdAt,
  });

  // 自动生成的便捷方法
  User copyWith({
    int? id,
    String? name,
    String? email,
    bool? isActive,
    DateTime? createdAt,
  }) {
    return User(
      id: id ?? this.id,
      name: name ?? this.name,
      email: email ?? this.email,
      isActive: isActive ?? this.isActive,
      createdAt: createdAt ?? this.createdAt,
    );
  }

  @override
  bool operator ==(Object other) {
    if (identical(this, other)) return true;
    return other is User &&
        other.id == id &&
        other.name == name &&
        other.email == email &&
        other.isActive == isActive &&
        other.createdAt == createdAt;
  }

  @override
  int get hashCode => Object.hash(id, name, email, isActive, createdAt);

  @override
  String toString() {
    return 'User(id: $id, name: $name, email: $email, isActive: $isActive, createdAt: $createdAt)';
  }
}
```

### 行类的特性

#### 1. 类型安全

行类的所有字段都与表定义完全对应：

- **非空字段**：对应非空的表列
- **可空字段**：对应可空的表列
- **正确类型**：自动应用类型转换器

#### 2. 值相等性

```dart
final user1 = User(id: 1, name: 'Alice', email: 'alice@example.com', isActive: true, createdAt: now);
final user2 = User(id: 1, name: 'Alice', email: 'alice@example.com', isActive: true, createdAt: now);

print(user1 == user2); // true
print(user1.hashCode == user2.hashCode); // true
```

#### 3. 复制和修改

```dart
final user = User(id: 1, name: 'Alice', email: 'alice@example.com', isActive: true, createdAt: now);

// 创建修改后的副本
final updatedUser = user.copyWith(
  name: 'Alice Smith',
  isActive: false,
);

// 只修改部分字段
final emailOnly = user.copyWith(email: 'new@example.com');
```

#### 4. 序列化支持

行类内置基本的序列化方法：

```dart
final user = User(id: 1, name: 'Alice', email: 'alice@example.com', isActive: true, createdAt: now);

// 转换为 Map（用于 JSON 序列化）
final jsonMap = user.toJson();

// 从 Map 创建实例
final fromJson = User.fromJson(jsonMap);
```

## 伴生类详解

### 伴生类的作用

伴生类用于表示**部分行数据**，主要用于：

1. **插入操作**：处理自动递增字段
2. **更新操作**：区分 `NULL` 和未设置的值
3. **部分数据操作**：只更新某些字段

### 自动生成的伴生类

```dart
// 生成的伴生类（简化版）
class UsersCompanion extends UpdateCompanion<User> {
  final Value<int> id;
  final Value<String> name;
  final Value<String?> email;
  final Value<bool> isActive;
  final Value<DateTime> createdAt;

  const UsersCompanion({
    this.id = const Value.absent(),
    this.name = const Value.absent(),
    this.email = const Value.absent(),
    this.isActive = const Value.absent(),
    this.createdAt = const Value.absent(),
  });

  // 便捷的插入构造函数
  UsersCompanion.insert({
    int? id,
    required String name,
    String? email,
    bool? isActive,
    DateTime? createdAt,
  }) : this(
    id: id == null ? const Value.absent() : Value(id),
    name: Value(name),
    email: email == null ? const Value.absent() : Value(email),
    isActive: isActive == null ? const Value.absent() : Value(isActive),
    createdAt: createdAt == null ? const Value.absent() : Value(createdAt),
  );

  // 便捷的更新构造函数
  UsersCompanion.update({
    int? id,
    String? name,
    String? email,
    bool? isActive,
    DateTime? createdAt,
  }) : this(
    id: id == null ? const Value.absent() : Value(id),
    name: name == null ? const Value.absent() : Value(name),
    email: email == null ? const Value.absent() : Value(email),
    isActive: isActive == null ? const Value.absent() : Value(isActive),
    createdAt: createdAt == null ? const Value.absent() : Value(createdAt),
  );
}
```

### Value 类的使用

`Value` 类是 Drift 的核心工具，用于表示字段的状态：

```dart
// 三种状态
Value.absent()     // 字段不存在（不参与操作）
Value(null)        // 字段存在但值为 null
Value('value')     // 字段存在且有值
```

#### 实际应用示例

```dart
// 1. 插入新用户（id 自动生成）
final newUser = UsersCompanion.insert(
  name: 'Alice',
  email: 'alice@example.com',
  // isActive 和 createdAt 使用默认值
);

// 等价于：
final newUser2 = UsersCompanion(
  name: Value('Alice'),
  email: Value('alice@example.com'),
  // 其他字段使用 Value.absent()
);

// 2. 更新用户信息
final updateData = UsersCompanion.update(
  name: 'Alice Smith',    // 只更新姓名
  // 其他字段保持不变
);

// 3. 设置字段为 null
final setEmailNull = UsersCompanion.update(
  email: null,  // 显式设为 null
);
```

## 使用模式

### 插入数据

#### 使用伴生类插入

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

#### 使用伴生类批量插入

```dart
Future<void> insertMultipleUsers(AppDatabase db, List<UserData> userData) async {
  await db.batch((batch) {
    for (final data in userData) {
      final companion = UsersCompanion.insert(
        name: data.name,
        email: data.email,
      );
      batch.insert(db.users, companion);
    }
  });
}
```

### 查询数据

#### 获取完整行对象

```dart
Future<List<User>> getAllUsers(AppDatabase db) async {
  return await db.select(db.users).get();
}

// 获取单个用户
Future<User?> getUserById(AppDatabase db, int id) async {
  return await (db.select(db.users)
    ..where((u) => u.id.equals(id)))
    .getSingleOrNull();
}
```

#### 流式查询

```dart
Stream<List<User>> watchActiveUsers(AppDatabase db) {
  return (db.select(db.users)
    ..where((u) => u.isActive.equals(true)))
    .watch();
}
```

### 更新数据

#### 使用伴生类更新

```dart
Future<bool> updateUserEmail(AppDatabase db, int userId, String newEmail) async {
  return await (db.update(db.users)
    ..where((u) => u.id.equals(userId)))
    .write(UsersCompanion(
      email: Value(newEmail),
    ));
}
```

#### 部分更新

```dart
Future<void> deactivateUser(AppDatabase db, int userId) async {
  await (db.update(db.users)
    ..where((u) => u.id.equals(userId)))
    .write(UsersCompanion(
      isActive: Value(false),
      // 其他字段保持不变
    ));
}
```

### 删除数据

```dart
Future<int> deleteUser(AppDatabase db, int userId) async {
  return await (db.delete(db.users)
    ..where((u) => u.id.equals(userId)))
    .go();
}
```

## 自定义行类

### 使用自定义类

有时你可能需要自定义行类来：

- 实现特定的接口
- 添加额外的方法
- 使用其他代码生成器（如 json_serializable）

```dart
// 自定义行类
@JsonSerializable()
class User implements Comparable<User> {
  final int id;
  final String name;
  final String? email;
  final bool isActive;
  final DateTime createdAt;

  const User({
    required this.id,
    required this.name,
    this.email,
    required this.isActive,
    required this.createdAt,
  });

  factory User.fromJson(Map<String, dynamic> json) => _$UserFromJson(json);
  Map<String, dynamic> toJson() => _$UserToJson(this);

  @override
  int compareTo(User other) => name.compareTo(other.name);

  bool get isAdult => DateTime.now().difference(createdAt).inDays > 365 * 18;
}

// 在表定义中使用
@UseRowClass(User)
class Users extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get name => text()();
  TextColumn get email => text().nullable()();
  BoolColumn get isActive => boolean().clientDefault(() => true)();
  DateTimeColumn get createdAt => dateTime().clientDefault(() => DateTime.now)();
}
```

### 使用记录（Records）

对于简单的场景，可以使用 Dart 记录：

```dart
@UseRowClass(UserRecord)
class Users extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get name => text()();
  TextColumn get email => text().nullable()();

  // 定义记录类型
  static const UserRecord = (int id, String name, String? email);
}
```

## 最佳实践

### 1. 正确使用伴生类

```dart
class UserService {
  // ✅ 好的做法：明确指定要更新的字段
  Future<void> activateUser(int userId) async {
    await (db.update(db.users)
      ..where((u) => u.id.equals(userId)))
      .write(UsersCompanion(
        isActive: Value(true),
      ));
  }

  // ❌ 坏的做法：使用 insert 构造函数进行更新
  Future<void> badActivateUser(int userId) async {
    await (db.update(db.users)
      ..where((u) => u.id.equals(userId)))
      .write(UsersCompanion.insert(
        isActive: true,  // 这会尝试设置所有字段！
      ));
  }
}
```

### 2. 避免不必要的对象创建

```dart
// ✅ 高效：重用查询
final userQuery = db.select(db.users)
  ..where((u) => u.isActive.equals(true))
  ..orderBy([(u) => OrderingTerm.asc(u.name)]);

Stream<List<User>> watchActiveUsers() => userQuery.watch();
Future<List<User>> getActiveUsers() => userQuery.get();

// ❌ 低效：每次都创建新查询
Stream<List<User>> badWatchActiveUsers() {
  return (db.select(db.users)
    ..where((u) => u.isActive.equals(true))
    ..orderBy([(u) => OrderingTerm.asc(u.name)]))
    .watch();
}
```

### 3. 类型安全的数据传输

```dart
// ✅ 类型安全的 DTO 转换
extension UserExtensions on User {
  UserDto toDto() => UserDto(
    id: id,
    displayName: name,
    email: email,
    isActive: isActive,
    accountAge: DateTime.now().difference(createdAt).inDays,
  );
}

// 在业务逻辑中使用
Future<List<UserDto>> getUserDtos() async {
  final users = await db.select(db.users).get();
  return users.map((user) => user.toDto()).toList();
}
```

## 常见问题

### 1. 编译错误："Missing concrete implementation"

```dart
// 错误：自定义行类缺少必需的构造函数参数
@UseRowClass(CustomUser)
class Users extends Table {
  // ...
}

class CustomUser {
  final int id;
  final String name;

  // ❌ 缺少 email 参数
  const CustomUser(this.id, this.name);
}

// ✅ 正确：包含所有必需参数
class CustomUser {
  final int id;
  final String name;
  final String? email;

  const CustomUser({
    required this.id,
    required this.name,
    this.email,
  });
}
```

### 2. 运行时错误："Value is absent but required"

```dart
// 错误：插入时缺少必需字段
final companion = UsersCompanion(
  name: Value('Alice'),
  // 缺少 email，但它是必需的
);

// ✅ 正确：使用 insert 构造函数
final companion = UsersCompanion.insert(
  name: 'Alice',
  email: 'alice@example.com',
);
```

## 总结

Drift 的行类和伴生类系统提供了强大的类型安全保证：

- **行类**：表示完整的数据记录，支持相等性比较和序列化
- **伴生类**：处理部分数据，支持插入和更新操作
- **Value 类**：精确控制字段状态（存在/缺失/null）
- **自定义扩展**：支持自定义行类和额外的业务逻辑

正确理解和使用这些类是掌握 Drift 的关键。

## 扩展阅读

- [表定义详解](../docs/content/dart_api/tables.md)
- [类型转换器](../docs/content/type_converters.md)
- [查询操作详解](../docs/content/dart_api/select.md)

---

*本章介绍了行类和伴生类的核心概念，第 6 章将深入探讨查询操作。*
