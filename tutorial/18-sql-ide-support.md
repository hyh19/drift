# 第 18 章：SQL IDE 支持

## SQL IDE 支持概述

Drift 提供了丰富的 SQL 开发工具支持，包括语法高亮、错误检查、自动补全和调试功能，让 SQL 开发变得更加高效。

## 语法高亮和错误检查

### 编辑器集成

#### VS Code 扩展

```json
// settings.json
{
  "sqltools.connections": [
    {
      "name": "Drift Database",
      "driver": "SQLite",
      "database": "./database.db"
    }
  ],
  "sqltools.useNodeRuntime": true
}
```

#### IntelliJ IDEA 插件

- **SQLite 插件**：提供完整的 SQLite 支持
- **Database Tools**：可视化数据库管理
- **SQL 代码检查**：实时语法验证

### 语法高亮配置

```sql
-- 语法高亮示例
CREATE TABLE users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  username TEXT NOT NULL UNIQUE,
  email TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 关键字高亮
SELECT * FROM users WHERE active = 1;
INSERT INTO users (username, email) VALUES ('john', 'john@example.com');
UPDATE users SET last_login = CURRENT_TIMESTAMP WHERE id = 1;
DELETE FROM users WHERE created_at < '2020-01-01';
```

## 自动补全功能

### 表和列补全

```sql
-- 键入 "SELECT " 后会显示所有可用列
SELECT id, username, email FROM users;

-- 表名补全
SELECT * FROM users;  -- users 会自动补全

-- 连接补全
SELECT u.username, p.title
FROM users u
INNER JOIN posts p ON u.id = p.user_id;  -- JOIN 补全
```

### 关键字补全

```sql
-- SQL 关键字自动补全
SELECT DISTINCT column_name FROM table_name;
WHERE condition_expression;
ORDER BY column_name ASC|DESC;
GROUP BY column_name;
HAVING aggregate_condition;
LIMIT count OFFSET start;
```

### 函数补全

```sql
-- SQLite 函数补全
SELECT
  COUNT(*) as total,
  MAX(price) as max_price,
  MIN(price) as min_price,
  AVG(rating) as avg_rating,
  SUM(quantity) as total_quantity,
  GROUP_CONCAT(name, ', ') as names
FROM products;

-- 日期函数
SELECT
  strftime('%Y-%m-%d', created_at) as date,
  datetime(created_at, '+1 day') as tomorrow,
  date('now') as today
FROM events;
```

## 错误检测和修复

### 语法错误检查

```sql
-- 语法错误示例
SELECT * FROM users WHERE;  -- 语法错误：WHERE 后缺少条件

-- 修复建议：添加条件表达式
SELECT * FROM users WHERE active = 1;
```

### 类型检查

```sql
-- 类型不匹配错误
SELECT * FROM users WHERE age = 'twenty';  -- 类型错误：字符串不能与整数比较

-- 正确写法
SELECT * FROM users WHERE age = 20;
```

### 引用检查

```sql
-- 表不存在错误
SELECT * FROM nonexistent_table;  -- 错误：表不存在

-- 列不存在错误
SELECT nonexistent_column FROM users;  -- 错误：列不存在

-- 外键约束检查
INSERT INTO posts (user_id, title) VALUES (999, 'Test');  -- 可能违反外键约束
```

## 查询执行和调试

### 查询执行

```sql
-- 执行选定查询
EXPLAIN QUERY PLAN
SELECT * FROM users WHERE age > 18;

-- 查询结果预览
SELECT id, name, email FROM users LIMIT 10;

-- 执行计划分析
EXPLAIN SELECT * FROM users WHERE email LIKE '%@example.com%';
```

### 性能分析

```sql
-- 查询性能分析
.timer ON
SELECT COUNT(*) FROM large_table;

-- 索引使用分析
EXPLAIN QUERY PLAN
SELECT * FROM posts WHERE user_id = 1 AND created_at > '2024-01-01';

-- 慢查询识别
SELECT
  sql,
  execution_time,
  rows_returned
FROM query_log
WHERE execution_time > 1000  -- 超过1秒的查询
ORDER BY execution_time DESC;
```

## 数据库浏览器

### 表结构查看

```sql
-- 查看所有表
SELECT name FROM sqlite_master WHERE type='table';

-- 查看表结构
PRAGMA table_info(users);

-- 查看索引
PRAGMA index_list(users);
PRAGMA index_info(idx_users_email);

-- 查看外键
PRAGMA foreign_key_list(posts);
```

### 数据浏览

```sql
-- 分页浏览数据
SELECT * FROM users LIMIT 50 OFFSET 0;

-- 条件浏览
SELECT * FROM posts WHERE published = 1 ORDER BY created_at DESC LIMIT 20;

-- 聚合数据预览
SELECT
  status,
  COUNT(*) as count,
  AVG(amount) as avg_amount
FROM orders
GROUP BY status;
```

## 重构和重命名

### 安全重命名

```sql
-- 重命名表（需要谨慎）
ALTER TABLE users RENAME TO user_accounts;

-- 重命名列
ALTER TABLE users ADD COLUMN full_name TEXT;
UPDATE users SET full_name = first_name || ' ' || last_name;
ALTER TABLE users DROP COLUMN first_name;
ALTER TABLE users DROP COLUMN last_name;

-- 重命名索引
DROP INDEX IF EXISTS idx_users_email;
CREATE INDEX idx_user_accounts_email ON user_accounts(email);
```

### 影响分析

```sql
-- 查找所有引用特定表的查询
SELECT sql FROM sqlite_master
WHERE sql LIKE '%users%'
  AND type IN ('table', 'index', 'trigger');

-- 查找使用特定列的查询
SELECT name, sql FROM sqlite_master
WHERE sql LIKE '%email%'
  AND type = 'index';
```

## 代码生成

### SQL 到 Dart 转换

```sql
-- SQL 查询定义
getActiveUsers:
SELECT id, username, email, created_at
FROM users
WHERE is_active = 1
ORDER BY created_at DESC;
```

```dart
// 生成的 Dart 代码
Selectable<UserData> getActiveUsers() {
  return customSelect(
    'SELECT id, username, email, created_at FROM users WHERE is_active = 1 ORDER BY created_at DESC',
    readsFrom: {users},
  ).map((row) => UserData(
    id: row.read<int>('id'),
    username: row.read<String>('username'),
    email: row.read<String>('email'),
    createdAt: row.read<DateTime>('created_at'),
  ));
}
```

### 模式同步

```bash
# 生成数据库模式文件
dart run drift_dev schema dump lib/database.dart schema.json

# 验证模式兼容性
dart run drift_dev schema verify lib/database.dart schema.json

# 生成迁移脚本
dart run drift_dev schema steps lib/database.dart schema.json
```

## 版本控制集成

### SQL 文件版本控制

```text
drift/
├── migrations/
│   ├── 001_initial_setup.drift
│   ├── 002_add_user_profiles.drift
│   └── 003_add_indexes.drift
├── queries/
│   ├── users.drift
│   ├── posts.drift
│   └── analytics.drift
└── views/
    ├── user_stats.drift
    └── post_metrics.drift
```

### 变更追踪

```sql
-- 记录变更历史
CREATE TABLE schema_changes (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  version TEXT NOT NULL,
  description TEXT NOT NULL,
  applied_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  sql_changes TEXT NOT NULL
);

-- 记录每次迁移
INSERT INTO schema_changes (version, description, sql_changes)
VALUES ('1.2.0', 'Add user preferences', '
  ALTER TABLE users ADD COLUMN preferences TEXT;
  CREATE INDEX idx_users_preferences ON users(id) WHERE preferences IS NOT NULL;
');
```

## 最佳实践

### 开发环境设置

```json
// .vscode/settings.json
{
  "sqltools.connections": [
    {
      "name": "Development DB",
      "driver": "SQLite",
      "database": "${workspaceFolder}/dev.db"
    }
  ],
  "sqltools.queryParams": {
    "limit": 100
  }
}
```

### 代码规范

```sql
-- 使用一致的命名约定
CREATE TABLE user_accounts (     -- 使用下划线分隔
  user_id INTEGER PRIMARY KEY,   -- 明确的主键命名
  email_address TEXT UNIQUE,     -- 描述性列名
  created_timestamp DATETIME,    -- 完整的类型命名
  is_email_verified BOOLEAN      -- 清晰的布尔命名
);

-- 添加有意义的注释
-- 用户账户表，存储用户的基本信息和认证状态
CREATE TABLE user_accounts (
  user_id INTEGER PRIMARY KEY AUTOINCREMENT,
  email_address TEXT NOT NULL UNIQUE,  -- 用户邮箱地址，必须唯一
  password_hash TEXT NOT NULL,         -- 密码哈希值
  is_email_verified BOOLEAN DEFAULT FALSE, -- 邮箱是否已验证
  created_timestamp DATETIME DEFAULT CURRENT_TIMESTAMP -- 创建时间戳
);

-- 为常用查询创建索引
CREATE INDEX idx_user_accounts_email ON user_accounts(email_address);
CREATE INDEX idx_user_accounts_created ON user_accounts(created_timestamp DESC);
```

## 总结

SQL IDE 支持提供了完整的开发工具链：

- **语法高亮**：代码可读性提升
- **错误检查**：编译时发现问题
- **自动补全**：提高开发效率
- **查询执行**：即时结果查看
- **性能分析**：查询优化指导
- **重构支持**：安全代码修改
- **版本控制**：变更追踪管理

充分利用这些工具可以显著提升 SQL 开发的效率和质量。

## 扩展阅读

- [SQL API 基础](../docs/content/sql_api/index.md)
- [代码生成选项](../docs/content/generation_options/index.md)
- [开发工具集成](../docs/content/tools/index.md)

---

*本章介绍了 SQL IDE 支持，第 19 章将探讨数据迁移。*
