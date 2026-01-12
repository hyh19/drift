# 第 12 章：管理器 API 详解

## 管理器 API 概述

管理器 API 是 Drift 提供的一种高级查询接口，旨在简化最常见的数据库操作。它特别适合不熟悉 SQL 的开发者，或者从其他 ORM 迁移到 Drift 的开发者。管理器 API 提供了类型安全、流畅的接口来执行 CRUD 操作。

```mermaid
flowchart TD
    A["管理器 API"] --> B["查询构建器"]
    A --> C["过滤器系统"]
    A --> D["排序系统"]
    B --> E["类型安全"]
    C --> F["链式调用"]
    D --> G["多字段排序"]

    H["数据库表"] --> I["自动生成<br/>表管理器"]
    I --> A
```

## 基本概念

### 表管理器

每个数据库表都会自动生成一个对应的管理器，通过 `db.managers.tableName` 访问：

```dart
@DriftDatabase(tables: [Users, Posts, Comments])
class AppDatabase extends _$AppDatabase {
  // 自动生成的管理器访问器
  // UserManager get users => ...
  // PostManager get posts => ...
  // CommentManager get comments => ...
}

// 使用管理器
final userManager = db.managers.users;
final postManager = db.managers.posts;
```

### 管理器能力

管理器提供了完整的 CRUD 操作支持：

- **查询 (Select)**：获取数据和监听变化
- **创建 (Create)**：插入新记录
- **更新 (Update)**：修改现有记录
- **删除 (Delete)**：移除记录

## 查询操作

### 基本查询

```dart
// 获取所有用户
Future<List<User>> allUsers = db.managers.users.get();

// 监听所有用户变化
Stream<List<User>> userStream = db.managers.users.watch();

// 获取单个用户（如果存在）
Future<User?> singleUser = db.managers.users.getSingle();

// 监听单个用户
Stream<User?> singleUserStream = db.managers.users.watchSingle();
```

### 条件过滤

#### 基础过滤器

```dart
// 相等过滤
final activeUsers = await db.managers.users
  .filter((f) => f.isActive(true))
  .get();

// 不等过滤
final inactiveUsers = await db.managers.users
  .filter((f) => f.isActive.not(true))
  .get();

// 空值检查
final usersWithEmail = await db.managers.users
  .filter((f) => f.email.isNotNull())
  .get();
```

#### 数值过滤

```dart
// 数值比较
final adults = await db.managers.users
  .filter((f) => f.age.isBiggerOrEqualValue(18))
  .get();

final youngUsers = await db.managers.users
  .filter((f) => f.age.isBetween(13, 19))
  .get();

// 范围查询
final highScores = await db.managers.users
  .filter((f) => f.score.isBiggerThan(100))
  .get();
```

#### 字符串过滤

```dart
// 字符串匹配
final johns = await db.managers.users
  .filter((f) => f.name.contains('John'))
  .get();

// 前缀匹配
final admins = await db.managers.users
  .filter((f) => f.role.startsWith('admin'))
  .get();

// 后缀匹配
final devs = await db.managers.users
  .filter((f) => f.email.endsWith('@company.com'))
  .get();

// 精确匹配
final specificUser = await db.managers.users
  .filter((f) => f.username('john_doe'))
  .get();
```

#### 日期时间过滤

```dart
final now = DateTime.now();
final lastWeek = now.subtract(Duration(days: 7));

// 日期范围
final recentUsers = await db.managers.users
  .filter((f) => f.createdAt.isAfter(lastWeek))
  .get();

// 今天注册的用户
final todayUsers = await db.managers.users
  .filter((f) => f.createdAt.isSameDay(now))
  .get();
```

### 复合条件

```dart
// AND 条件（默认）
final activeAdults = await db.managers.users
  .filter((f) => f.isActive(true) & f.age.isBiggerOrEqualValue(18))
  .get();

// OR 条件
final adminsOrMods = await db.managers.users
  .filter((f) => f.role.equals('admin') | f.role.equals('moderator'))
  .get();

// 复杂组合
final complexQuery = await db.managers.users
  .filter((f) =>
    (f.age.isBetween(18, 65) | f.isVip(true)) &
    f.isActive(true) &
    f.email.isNotNull())
  .get();

// NOT 条件
final nonAdmins = await db.managers.users
  .filter((f) => f.role.equals('admin').not())
  .get();
```

## 排序操作

### 基本排序

```dart
// 升序排序
final usersByName = await db.managers.users
  .orderBy((o) => o.name.asc())
  .get();

// 降序排序
final newestFirst = await db.managers.users
  .orderBy((o) => o.createdAt.desc())
  .get();

// 多字段排序
final sortedUsers = await db.managers.users
  .orderBy((o) => o.lastName.asc() & o.firstName.asc())
  .get();
```

### 空值排序

```dart
// 空值排在前面
final nullsFirst = await db.managers.users
  .orderBy((o) => o.email.asc(nulls: NullsOrder.first))
  .get();

// 空值排在后面
final nullsLast = await db.managers.users
  .orderBy((o) => o.email.asc(nulls: NullsOrder.last))
  .get();
```

## 关联查询

### 引用其他表

```dart
// 定义表关系
class Posts extends Table {
  IntColumn get id => integer().autoIncrement()();
  IntColumn get userId => integer().references(Users, #id)();
  TextColumn get title => text()();
  TextColumn get content => text()();
}

class Users extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get name => text()();
  // ... 其他字段
}
```

### 基本关联查询

```dart
// 获取文章及其作者信息
final postsWithAuthors = await db.managers.posts
  .withReferences((prefetch) => prefetch.user)
  .get();

// 处理关联数据
for (final postWithRef in postsWithAuthors) {
  final post = postWithRef.entity;
  final author = postWithRef.refs.user;  // 引用的用户

  print('${post.title} by ${author.name}');
}
```

### 预取优化

```dart
// 预取关联数据（避免 N+1 查询问题）
final optimizedPosts = await db.managers.posts
  .withReferences((prefetch) {
    // 一次性加载所有关联的用户
    prefetch.user;
  })
  .get();
```

### 跨表过滤

```dart
// 过滤特定用户的文章
final userPosts = await db.managers.posts
  .filter((f) => f.user.id(42))  // 通过外键过滤
  .get();

// 按作者姓名过滤
final johnsPosts = await db.managers.posts
  .filter((f) => f.user.name.contains('John'))
  .get();
```

### 跨表排序

```dart
// 按作者姓名排序文章
final postsByAuthorName = await db.managers.posts
  .orderBy((o) => o.user.name.asc())
  .get();

// 多表复合排序
final complexOrder = await db.managers.posts
  .orderBy((o) => o.user.name.asc() & o.createdAt.desc())
  .get();
```

## 聚合和统计

### 计数操作

```dart
// 计数所有用户
final totalUsers = await db.managers.users.count().get();

// 条件计数
final activeUsers = await db.managers.users
  .filter((f) => f.isActive(true))
  .count()
  .get();

// 检查是否存在
final hasAdmins = await db.managers.users
  .filter((f) => f.role.equals('admin'))
  .exists()
  .get();
```

### 跨表计数

```dart
// 计算每个用户的文章数
final userPostCounts = await db.managers.users
  .withReferences((prefetch) {
    prefetch.postsRefs.count();  // 统计关联的文章数量
  })
  .get();

for (final userWithRefs in userPostCounts) {
  final user = userWithRefs.entity;
  final postCount = userWithRefs.refs.postsRefs.count;
  print('${user.name} has $postCount posts');
}
```

## 更新操作

### 条件更新

```dart
// 更新特定用户的状态
final updated = await db.managers.users
  .filter((f) => f.id(42))
  .update((u) => u.isActive(true))
  .go();

// 批量更新
final bulkUpdated = await db.managers.users
  .filter((f) => f.lastLogin.isSmallerThanValue(oneMonthAgo))
  .update((u) => u.isActive(false))
  .go();
```

### 替换记录

```dart
// 替换整个记录
final user = await db.managers.users
  .filter((f) => f.id(42))
  .getSingle();

final updatedUser = user.copyWith(name: 'New Name');
await db.managers.users.replace(updatedUser);

// 批量替换
final usersToUpdate = await db.managers.users
  .filter((f) => f.needsUpdate(true))
  .get();

for (final user in usersToUpdate) {
  final updated = user.copyWith(needsUpdate: false);
  await db.managers.users.replace(updated);
}
```

## 创建操作

### 插入单条记录

```dart
// 创建新用户
final newUser = await db.managers.users.create((c) => c(
  name: 'John Doe',
  email: 'john@example.com',
  isActive: true,
));

// 简化插入
final simpleUser = await db.managers.users.create((c) => c(
  name: 'Jane Doe',
  // 其他字段使用默认值
));
```

### 批量插入

```dart
// 批量创建用户
await db.managers.users.createBatch((batch) => [
  batch((c) => c(name: 'User 1', email: 'user1@example.com')),
  batch((c) => c(name: 'User 2', email: 'user2@example.com')),
  batch((c) => c(name: 'User 3', email: 'user3@example.com')),
]);
```

## 删除操作

### 条件删除

```dart
// 删除特定用户
await db.managers.users
  .filter((f) => f.id(42))
  .delete()
  .go();

// 删除非活跃用户
await db.managers.users
  .filter((f) => f.isActive(false))
  .delete()
  .go();

// 删除旧用户
await db.managers.users
  .filter((f) => f.createdAt.isSmallerThanValue(oldDate))
  .delete()
  .go();
```

## 计算字段和表达式

### 添加计算字段

```dart
// 定义计算字段
class Users extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get firstName => text()();
  TextColumn get lastName => text()();

  // 计算字段：全名
  @Computed(String)
  Expression<String> get fullName => firstName + ' ' + lastName;
}

// 使用计算字段进行过滤
final johns = await db.managers.users
  .filter((f) => f.fullName.contains('John'))
  .get();
```

### 聚合计算字段

```dart
class Posts extends Table {
  IntColumn get userId => integer().references(Users, #id)();
  IntColumn get likes => integer().clientDefault(() => 0)();

  @override
  List<String> get customConstraints => [
    'CREATE INDEX idx_posts_user_likes ON posts(user_id, likes)',
  ];
}

// 使用聚合查询
final userStats = await db.managers.users
  .withReferences((prefetch) {
    prefetch.postsRefs.likes.avg();    // 平均点赞数
    prefetch.postsRefs.likes.sum();    // 总点赞数
    prefetch.postsRefs.count();        // 文章数量
  })
  .get();

for (final userWithStats in userStats) {
  final user = userWithStats.entity;
  final stats = userWithStats.refs.postsRefs;

  print('${user.name}:');
  print('  Posts: ${stats.count}');
  print('  Avg Likes: ${stats.likes.avg}');
  print('  Total Likes: ${stats.likes.sum}');
}
```

## 高级用法

### 自定义过滤器

```dart
// 扩展过滤器
extension UserFilters on UsersManager {
  Future<List<User>> getPremiumUsers() {
    return filter((f) => f.isPremium(true) & f.subscriptionEnd.isAfter(DateTime.now()))
      .orderBy((o) => o.subscriptionEnd.desc())
      .get();
  }

  Future<List<User>> searchUsers(String query) {
    return filter((f) =>
      f.name.contains(query) |
      f.email.contains(query) |
      f.username(query))
      .get();
  }
}

// 使用扩展的过滤器
final premiumUsers = await db.managers.users.getPremiumUsers();
final searchResults = await db.managers.users.searchUsers('john');
```

### 复杂查询组合

```dart
class AdvancedUserQueries {
  final UsersManager _users;

  AdvancedUserQueries(this._users);

  // 复杂多条件查询
  Future<List<User>> getActiveUsersInAgeRange(int minAge, int maxAge) {
    return _users
      .filter((f) =>
        f.isActive(true) &
        f.age.isBetween(minAge, maxAge) &
        f.email.isNotNull())
      .orderBy((o) => o.age.asc() & o.name.asc())
      .get();
  }

  // 带统计的查询
  Future<UserStats> getUserStatistics() async {
    final total = await _users.count().get();
    final active = await _users.filter((f) => f.isActive(true)).count().get();
    final premium = await _users.filter((f) => f.isPremium(true)).count().get();

    return UserStats(total: total, active: active, premium: premium);
  }

  // 分页查询
  Future<List<User>> getUsersPage(int page, int pageSize) {
    return _users
      .orderBy((o) => o.createdAt.desc())
      .get()
      .then((users) {
        final start = page * pageSize;
        final end = start + pageSize;
        return users.sublist(start, end.clamp(0, users.length));
      });
  }
}
```

## 性能优化

### 索引利用

```dart
class Users extends Table {
  @override
  List<String> get customConstraints => [
    // 为常用查询创建索引
    'CREATE INDEX idx_users_active_created ON users(is_active, created_at)',
    'CREATE INDEX idx_users_email ON users(email)',
    'CREATE INDEX idx_users_name ON users(name)',
    'CREATE INDEX idx_users_age ON users(age)',
  ];
}
```

### 查询优化

```dart
// ✅ 好的做法：精确过滤
final specificUser = await db.managers.users
  .filter((f) => f.id(42))
  .getSingle();

// ❌ 避免：过度过滤
final user = await db.managers.users.get();  // 获取所有用户
final specificUser = user.firstWhere((u) => u.id == 42);  // 在内存中过滤
```

### 批量操作优化

```dart
// ✅ 批量操作
await db.transaction(() async {
  await db.managers.users
    .filter((f) => f.needsUpdate(true))
    .update((u) => u.needsUpdate(false))
    .go();
});

// ❌ 避免：循环单次操作
final usersToUpdate = await db.managers.users
  .filter((f) => f.needsUpdate(true))
  .get();

for (final user in usersToUpdate) {
  await db.managers.users
    .filter((f) => f.id(user.id))
    .update((u) => u.needsUpdate(false))
    .go();
}
```

## 测试管理器

```dart
void main() {
  late AppDatabase database;

  setUp(() async {
    database = AppDatabase(NativeDatabase.memory());
  });

  tearDown(() async {
    await database.close();
  });

  test('manager basic operations', () async {
    // 创建测试用户
    final user = await database.managers.users.create((c) => c(
      name: 'Test User',
      email: 'test@example.com',
    ));

    expect(user.name, equals('Test User'));

    // 查询验证
    final users = await database.managers.users
      .filter((f) => f.email('test@example.com'))
      .get();

    expect(users.length, equals(1));
    expect(users.first.name, equals('Test User'));
  });

  test('manager filtering and ordering', () async {
    // 创建多个用户
    await database.managers.users.createBatch((batch) => [
      batch((c) => c(name: 'Alice', age: 25)),
      batch((c) => c(name: 'Bob', age: 30)),
      batch((c) => c(name: 'Charlie', age: 20)),
    ]);

    // 测试过滤和排序
    final youngUsers = await database.managers.users
      .filter((f) => f.age.isSmallerThan(30))
      .orderBy((o) => o.name.asc())
      .get();

    expect(youngUsers.length, equals(2));
    expect(youngUsers[0].name, equals('Alice'));
    expect(youngUsers[1].name, equals('Charlie'));
  });
}
```

## 总结

管理器 API 提供了：

- **简化的查询接口**：无需编写 SQL
- **类型安全**：编译时检查查询正确性
- **链式调用**：流畅的查询构建体验
- **关联查询**：自动处理表间关系
- **性能优化**：自动生成高效的 SQL

管理器 API 特别适合：

- 不熟悉 SQL 的开发者
- 快速原型开发
- 简单到中等复杂度的查询
- 从其他 ORM 迁移的项目

对于复杂 SQL 查询或需要精细控制的情况，建议使用核心查询构建器。

## 扩展阅读

- [DAO 模式详解](../docs/content/dart_api/daos.md)
- [核心查询构建器](../docs/content/dart_api/select.md)
- [性能优化指南](../docs/content/guides/performance.md)

---

*本章介绍了管理器 API，第 13 章将探讨架构检查。*
