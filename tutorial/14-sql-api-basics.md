# 第 14 章：SQL API 基础

## SQL API 概述

Drift 的 SQL API 允许你直接在 SQL 中定义数据库架构和查询，同时保持类型安全和编译时验证。这对于熟悉 SQL 的开发者特别有用，可以直接编写 SQL 而不牺牲类型安全。

```mermaid
flowchart TD
    A["SQL API"] --> B[".drift 文件"]
    A --> C["编译时验证"]
    A --> D["类型安全生成"]

    B --> E["CREATE TABLE"]
    B --> F["SELECT 查询"]
    B --> G["INSERT/UPDATE/DELETE"]

    C --> H["SQL 语法检查"]
    C --> I["类型推断"]
    C --> J["约束验证"]

    D --> K["数据类生成"]
    D --> L["查询方法生成"]
    D --> M["伴生类生成"]
```

## 基础设置

### 创建 .drift 文件

SQL API 通过 `.drift` 文件实现，这些文件包含 SQL 语句并由 Drift 编译时处理：

```text
lib/
├── database.dart          # 数据库类
├── tables.drift          # SQL 定义文件
└── database.g.dart       # 生成的文件
```

### 数据库类配置

```dart
// database.dart
import 'package:drift/drift.dart';

part '../drift-documentation-explanation/database.g.dart';

@DriftDatabase(include: {'tables.drift'})
class AppDatabase extends _$AppDatabase {
  AppDatabase() : super(_openConnection());

  @override
  int get schemaVersion => 1;

  static QueryExecutor _openConnection() {
    return driftDatabase(name: 'app.db');
  }
}
```

### .drift 文件结构

```sql
-- tables.drift

-- 导入其他文件（可选）
import '../drift-documentation-explanation/other_tables.drift';

-- 定义表
CREATE TABLE todos (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  title TEXT NOT NULL,
  content TEXT,
  completed BOOLEAN NOT NULL DEFAULT FALSE,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- 定义查询
completedTodos:
SELECT * FROM todos WHERE completed = 1;

createTodo:
INSERT INTO todos (title, content) VALUES (?, ?);

deleteById:
DELETE FROM todos WHERE id = ?;
```

## 表定义

### 基本表创建

```sql
-- 完整的表定义示例
CREATE TABLE users (
  -- 主键
  id INTEGER PRIMARY KEY AUTOINCREMENT,

  -- 基本字段
  username TEXT NOT NULL UNIQUE,
  email TEXT NOT NULL UNIQUE,
  password_hash TEXT NOT NULL,

  -- 可选字段
  full_name TEXT,
  bio TEXT,

  -- 布尔字段
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  is_admin BOOLEAN NOT NULL DEFAULT FALSE,

  -- 日期时间
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

  -- 约束
  CHECK (length(username) >= 3),
  CHECK (email LIKE '%@%'),

  -- 唯一约束
  UNIQUE(username, email)
);

-- 外键关系
CREATE TABLE posts (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  content TEXT NOT NULL,
  published_at DATETIME,

  -- 复合唯一约束
  UNIQUE(user_id, title)
);
```

### 高级表特性

#### 生成列

```sql
CREATE TABLE products (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL,
  price REAL NOT NULL,
  discount_percent REAL DEFAULT 0,

  -- 计算列：折扣后价格
  discounted_price REAL GENERATED ALWAYS AS (price * (1 - discount_percent / 100)) STORED,

  -- 虚拟列：是否打折
  is_discounted BOOLEAN GENERATED ALWAYS AS (discount_percent > 0) VIRTUAL
);
```

#### 表继承

```sql
-- 基础表
CREATE TABLE content_items (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  title TEXT NOT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- 继承表
CREATE TABLE articles (
  content_type TEXT NOT NULL DEFAULT 'article',
  body TEXT NOT NULL,
  author_id INTEGER REFERENCES users(id),

  -- 继承所有字段
  FOREIGN KEY (id) REFERENCES content_items(id)
) INHERITS (content_items);

CREATE TABLE videos (
  content_type TEXT NOT NULL DEFAULT 'video',
  video_url TEXT NOT NULL,
  duration_seconds INTEGER,

  FOREIGN KEY (id) REFERENCES content_items(id)
) INHERITS (content_items);
```

## 查询定义

### 基本查询

```sql
-- 简单查询
allUsers:
SELECT * FROM users ORDER BY created_at DESC;

-- 带条件的查询
activeUsers:
SELECT id, username, email FROM users
WHERE is_active = 1
ORDER BY username;

-- 聚合查询
userStats:
SELECT
  COUNT(*) as total_users,
  COUNT(CASE WHEN is_admin THEN 1 END) as admin_count,
  AVG(created_at) as avg_registration_date
FROM users;
```

### 参数化查询

#### 位置参数

```sql
-- 使用 ? 作为位置参数
userById:
SELECT * FROM users WHERE id = ?;

usersByStatus:
SELECT * FROM users WHERE is_active = ? AND is_admin = ?;

-- 批量操作
deleteUsers:
DELETE FROM users WHERE id IN ?;  -- 会被转换为 id IN (?, ?, ...)
```

#### 命名参数

```sql
-- 使用 :name 作为命名参数
userByUsername:
SELECT * FROM users WHERE username = :username;

createPost:
INSERT INTO posts (user_id, title, content)
VALUES (:userId, :title, :content);

updateUser:
UPDATE users
SET full_name = :fullName, bio = :bio, updated_at = CURRENT_TIMESTAMP
WHERE id = :id;
```

#### 类型注解

```sql
-- 明确指定参数类型
searchUsers:
SELECT * FROM users
WHERE username LIKE :query TEXT  -- 明确指定为 TEXT 类型
  AND age >= :minAge INT         -- 明确指定为 INT 类型
  AND is_active = :active BOOL;   -- 明确指定为 BOOL 类型

-- 可空参数
optionalSearch:
SELECT * FROM users
WHERE (:name TEXT IS NULL OR username LIKE :name)
  AND (:minAge INT IS NULL OR age >= :minAge);
```

### 复杂查询

#### JOIN 查询

```sql
-- 内连接
userPosts:
SELECT
  u.username,
  u.email,
  p.title,
  p.content,
  p.created_at as post_date
FROM users u
INNER JOIN posts p ON u.id = p.user_id
ORDER BY p.created_at DESC;

-- 左连接
allUsersWithPosts:
SELECT
  u.username,
  COUNT(p.id) as post_count,
  MAX(p.created_at) as last_post_date
FROM users u
LEFT JOIN posts p ON u.id = p.user_id
GROUP BY u.id, u.username;
```

#### 子查询

```sql
-- 标量子查询
usersWithPosts:
SELECT * FROM users
WHERE id IN (
  SELECT DISTINCT user_id FROM posts
);

-- 聚合子查询
topContributors:
SELECT * FROM users
WHERE id IN (
  SELECT user_id
  FROM posts
  GROUP BY user_id
  HAVING COUNT(*) >= 5
);
```

#### CTE (公用表表达式)

```sql
-- 使用 CTE 进行复杂查询
userPostSummary:
WITH user_stats AS (
  SELECT
    user_id,
    COUNT(*) as post_count,
    MAX(created_at) as last_post_date
  FROM posts
  GROUP BY user_id
)
SELECT
  u.username,
  COALESCE(us.post_count, 0) as post_count,
  us.last_post_date
FROM users u
LEFT JOIN user_stats us ON u.id = us.user_id
ORDER BY us.post_count DESC NULLS LAST;
```

## 生成的 Dart API

### 数据类

对于每个表，Drift 会生成对应的数据类：

```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  username TEXT NOT NULL,
  email TEXT NOT NULL,
  is_active BOOLEAN NOT NULL DEFAULT TRUE
);
```

生成的 Dart 类：

```dart
class User {
  final int id;
  final String username;
  final String email;
  final bool isActive;

  const User({
    required this.id,
    required this.username,
    required this.email,
    required this.isActive,
  });

  // 其他生成的方法...
}
```

### 查询方法

对于定义的查询，生成对应的方法：

```sql
userById:
SELECT * FROM users WHERE id = ?;

createUser:
INSERT INTO users (username, email) VALUES (?, ?);
```

生成的 API：

```dart
// 查询方法
Selectable<User> userById(int id) {
  // 实现...
}

// 插入方法
Future<int> createUser(String username, String email) {
  // 实现...
}
```

## 编译时验证

### SQL 语法检查

Drift 在编译时验证 SQL 的正确性：

```sql
-- ✅ 正确的语法
validQuery:
SELECT id, name FROM users WHERE active = 1;

-- ❌ 编译时错误：列不存在
invalidQuery:
SELECT nonexistent_column FROM users;
```

### 类型推断

```sql
-- Drift 自动推断参数类型
userByStatus:
SELECT * FROM users WHERE is_active = ?;  -- 参数类型为 bool

searchByAge:
SELECT * FROM users WHERE age >= ?;  -- 参数类型为 int
```

### 约束验证

```sql
-- ✅ 正确的外键关系
CREATE TABLE posts (
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE
);

-- ❌ 编译时错误：引用不存在的表/列
CREATE TABLE comments (
  user_id INTEGER REFERENCES nonexistent_table(id)
);
```

## 使用模式

### 混合使用

可以将 SQL API 与 Dart API 混合使用：

```dart
@DriftDatabase(
  include: {'sql_tables.drift'},  // SQL 定义的表
  tables: [DartDefinedTable],     // Dart 定义的表
)
class AppDatabase extends _$AppDatabase {
  // 可以同时使用两种 API
  Future<List<User>> getUsers() => users.select().get();  // Dart API
  Selectable<Post> getPosts() => posts;  // SQL API
}
```

### 渐进迁移

可以逐步从 Dart API 迁移到 SQL API：

```sql
-- 第一阶段：只迁移查询
allUsersQuery:
SELECT * FROM users WHERE is_active = 1;

-- 第二阶段：迁移表定义
-- 保持 Dart 定义，但添加 SQL 查询
```

### 最佳实践

#### 1. 命名约定

```sql
-- 表名使用小写和下划线
CREATE TABLE user_profiles (
  -- 列名使用小写和下划线
  user_id INTEGER REFERENCES users(id),
  display_name TEXT,
  bio TEXT,
  avatar_url TEXT
);

-- 查询使用驼峰命名（Dart 风格）
userProfileById:
SELECT * FROM user_profiles WHERE user_id = ?;
```

#### 2. 索引优化

```sql
-- 为常用查询添加索引
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_active_created ON users(is_active, created_at);
CREATE INDEX idx_posts_user_created ON posts(user_id, created_at DESC);
```

#### 3. 视图定义

```sql
-- 定义视图简化复杂查询
CREATE VIEW active_user_posts AS
SELECT
  u.username,
  u.email,
  p.title,
  p.content,
  p.created_at
FROM users u
INNER JOIN posts p ON u.id = p.user_id
WHERE u.is_active = 1 AND p.published = 1;
```

## 总结

SQL API 提供了强大的 SQL 优先开发体验：

- **原生 SQL**：直接编写熟悉的 SQL 语法
- **编译时验证**：SQL 错误在编译时就被捕获
- **类型安全**：自动生成类型安全的 Dart API
- **灵活性**：支持复杂查询和高级 SQL 特性
- **渐进采用**：可以与现有 Dart API 混合使用

SQL API 特别适合：

- 有 SQL 经验的开发者
- 需要复杂查询的场景
- 希望充分利用 SQL 功能的项目

## 扩展阅读

- [Drift 文件详解](../docs/content/sql_api/drift_files.md)
- [自定义查询](../docs/content/sql_api/custom_queries.md)
- [类型转换器](../docs/content/type_converters.md)

---

*本章介绍了 SQL API 的基础概念，第 15 章将深入探讨自定义查询。*
