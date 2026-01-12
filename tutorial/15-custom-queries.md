# 第 15 章：自定义查询

## 自定义查询概述

Drift 的 SQL API 支持编写复杂的自定义查询，包括参数化查询、动态 SQL 片段、存储过程等高级功能。这些查询在编译时被验证，确保类型安全和运行时正确性。

## 参数化查询

### 位置参数

```sql
-- 使用 ? 作为占位符
userById:
SELECT * FROM users WHERE id = ?;

usersByIds:
SELECT * FROM users WHERE id IN ?;

-- 多个参数
searchUsers:
SELECT * FROM users
WHERE age BETWEEN ? AND ?
  AND is_active = ?;
```

生成的 Dart API：

```dart
// 单个参数
Selectable<User> userById(int id);

// 数组参数
Selectable<User> usersByIds(List<int> ids);

// 多个参数
Selectable<User> searchUsers(int minAge, int maxAge, bool isActive);
```

### 命名参数

```sql
-- 使用 :name 语法
createPost:
INSERT INTO posts (title, content, author_id, published_at)
VALUES (:title, :content, :authorId, :publishedAt);

updateProfile:
UPDATE users
SET full_name = :name, bio = :bio, updated_at = CURRENT_TIMESTAMP
WHERE id = :userId;

findPosts:
SELECT * FROM posts
WHERE author_id = :authorId
  AND published_at >= :since
ORDER BY published_at DESC;
```

### 参数类型注解

```sql
-- 明确指定参数类型
complexSearch:
SELECT * FROM users
WHERE (:name TEXT IS NULL OR username LIKE :name)
  AND (:minAge INT IS NULL OR age >= :minAge)
  AND (:isActive BOOL IS NULL OR is_active = :isActive)
  AND (:role TEXT IS NULL OR role = :role);

-- 可空参数
optionalFilter:
SELECT * FROM products
WHERE (:category TEXT IS NULL OR category = :category)
  AND (:minPrice REAL IS NULL OR price >= :minPrice)
  AND (:maxPrice REAL IS NULL OR price <= :maxPrice);
```

## 动态查询

### 条件查询构建

```sql
-- 使用条件逻辑
dynamicSearch:
SELECT * FROM products
WHERE 1=1
  /*IF :category != null*/ AND category = :category /*END*/
  /*IF :minPrice != null*/ AND price >= :minPrice /*END*/
  /*IF :maxPrice != null*/ AND price <= :maxPrice /*END*/
  /*IF :inStock != null*/ AND stock > 0 /*END*/
ORDER BY
  CASE :sortBy
    WHEN 'price' THEN price
    WHEN 'name' THEN name
    ELSE created_at
  END
  /*IF :sortDesc*/ DESC /*ELSE*/ ASC /*END*/;
```

### 分页查询

```sql
-- 标准分页
paginatedPosts:
SELECT * FROM posts
WHERE (:authorId INT IS NULL OR author_id = :authorId)
ORDER BY created_at DESC
LIMIT :limit OFFSET :offset;

-- 游标分页
cursorPaginatedPosts:
SELECT * FROM posts
WHERE (:cursor DATETIME IS NULL OR created_at < :cursor)
  AND (:authorId INT IS NULL OR author_id = :authorId)
ORDER BY created_at DESC
LIMIT :limit;
```

## 聚合查询

### 统计查询

```sql
-- 用户统计
userStatistics:
SELECT
  COUNT(*) as total_users,
  COUNT(CASE WHEN is_active THEN 1 END) as active_users,
  COUNT(CASE WHEN is_admin THEN 1 END) as admin_users,
  AVG(age) as average_age,
  MIN(created_at) as first_user_date,
  MAX(created_at) as last_user_date
FROM users;

-- 分类统计
categoryStats:
SELECT
  c.name as category_name,
  COUNT(p.id) as post_count,
  AVG(p.likes) as avg_likes,
  MAX(p.created_at) as latest_post
FROM categories c
LEFT JOIN posts p ON c.id = p.category_id
GROUP BY c.id, c.name
HAVING COUNT(p.id) > 0
ORDER BY post_count DESC;
```

### 时间序列聚合

```sql
-- 按日统计
dailyStats:
SELECT
  DATE(created_at) as date,
  COUNT(*) as registrations,
  COUNT(CASE WHEN is_active THEN 1 END) as active_registrations
FROM users
WHERE created_at >= :startDate
GROUP BY DATE(created_at)
ORDER BY date;

-- 按小时统计
hourlyActivity:
SELECT
  strftime('%Y-%m-%d %H', created_at) as hour,
  COUNT(*) as activities
FROM user_activities
WHERE created_at >= datetime('now', '-24 hours')
GROUP BY strftime('%Y-%m-%d %H', created_at)
ORDER BY hour;
```

## 全文搜索

### FTS5 虚拟表

```sql
-- 创建 FTS 虚拟表
CREATE VIRTUAL TABLE posts_fts USING fts5(
  title, content, author,
  content=posts,
  content_rowid=id
);

-- 搜索查询
searchPosts:
SELECT
  p.*,
  highlight(posts_fts, 0, '<mark>', '</mark>') as highlighted_title,
  highlight(posts_fts, 1, '<mark>', '</mark>') as highlighted_content
FROM posts_fts
INNER JOIN posts p ON posts_fts.rowid = p.id
WHERE posts_fts MATCH :query
ORDER BY rank;

-- 相关性排序
searchWithRanking:
SELECT
  p.*,
  bm25(posts_fts) as relevance_score
FROM posts_fts
INNER JOIN posts p ON posts_fts.rowid = p.id
WHERE posts_fts MATCH :query
ORDER BY bm25(posts_fts);
```

## 窗口函数

### 排名查询

```sql
-- 用户排名
userRanking:
SELECT
  id, username, score,
  RANK() OVER (ORDER BY score DESC) as rank,
  DENSE_RANK() OVER (ORDER BY score DESC) as dense_rank,
  ROW_NUMBER() OVER (ORDER BY score DESC) as row_num
FROM users
ORDER BY score DESC;

-- 分类内排名
postsInCategoryRanking:
SELECT
  p.id, p.title, p.likes, c.name as category,
  ROW_NUMBER() OVER (PARTITION BY p.category_id ORDER BY p.likes DESC) as category_rank
FROM posts p
INNER JOIN categories c ON p.category_id = c.id
WHERE p.category_id = :categoryId;
```

### 移动聚合

```sql
-- 滑动平均
movingAverage:
SELECT
  date,
  value,
  AVG(value) OVER (
    ORDER BY date
    ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
  ) as moving_avg_3,
  AVG(value) OVER (
    ORDER BY date
    ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
  ) as moving_avg_7
FROM daily_metrics
ORDER BY date;
```

## 递归查询

### 树形结构查询

```sql
-- 递归查询分类树
categoryTree:
WITH RECURSIVE category_tree AS (
  -- 根节点
  SELECT id, name, parent_id, 0 as level, name as path
  FROM categories
  WHERE parent_id IS NULL

  UNION ALL

  -- 子节点
  SELECT c.id, c.name, c.parent_id, ct.level + 1, ct.path || '/' || c.name
  FROM categories c
  INNER JOIN category_tree ct ON c.parent_id = ct.id
)
SELECT * FROM category_tree ORDER BY path;
```

### 图遍历

```sql
-- 最短路径查询
shortestPath:
WITH RECURSIVE path_finder AS (
  SELECT
    start_node,
    end_node,
    [start_node] as path,
    0 as distance
  FROM edges
  WHERE start_node = :startId

  UNION

  SELECT
    pf.start_node,
    e.end_node,
    pf.path || ',' || e.end_node,
    pf.distance + 1
  FROM path_finder pf
  INNER JOIN edges e ON pf.end_node = e.start_node
  WHERE e.end_node NOT IN (
    SELECT value FROM json_each('[' || pf.path || ']')
  )
  AND pf.distance < :maxDistance
)
SELECT * FROM path_finder
WHERE end_node = :endId
ORDER BY distance
LIMIT 1;
```

## 自定义函数

### SQLite 函数扩展

```sql
-- 使用自定义 SQLite 函数
customDistance:
SELECT
  *,
  custom_distance(lat, lng, :centerLat, :centerLng) as distance
FROM locations
WHERE custom_distance(lat, lng, :centerLat, :centerLng) <= :maxDistance
ORDER BY distance;
```

### 应用层函数

```dart
// 在 Dart 层实现复杂逻辑
class AdvancedQueries {
  final AppDatabase _db;

  Future<List<PostWithStats>> getPostsWithStats() async {
    final posts = await _db.posts.get();
    final stats = await _calculateStats();

    return posts.map((post) {
      final stat = stats[post.id];
      return PostWithStats(
        post: post,
        views: stat?.views ?? 0,
        likes: stat?.likes ?? 0,
        comments: stat?.comments ?? 0,
      );
    }).toList();
  }

  Future<Map<int, PostStats>> _calculateStats() async {
    // 复杂的统计逻辑
    final viewCounts = await _db.customSelect('''
      SELECT post_id, COUNT(*) as views
      FROM post_views
      GROUP BY post_id
    ''').get();

    // 处理结果...
  }
}
```

## 性能优化

### 查询优化

```sql
-- 使用索引的查询
optimizedUserSearch:
SELECT * FROM users
WHERE is_active = 1
  AND created_at >= :since
ORDER BY last_login DESC
LIMIT :limit;

-- 对应的索引
CREATE INDEX idx_users_active_created ON users(is_active, created_at);
CREATE INDEX idx_users_last_login ON users(last_login DESC);
```

### 批量操作

```sql
-- 批量插入
bulkInsertUsers:
INSERT INTO users (username, email, created_at)
VALUES /*LIST:users*/ (?, ?, ?) /*END*/;

-- 批量更新
bulkUpdateStatuses:
UPDATE users
SET status = CASE id
  /*LIST:updates*/ WHEN ? THEN ? /*END*/
END
WHERE id IN (/*LIST:ids*/ ? /*END*/);
```

## 错误处理

### 查询验证

```sql
-- 验证输入参数
safeSearch:
SELECT * FROM users
WHERE 1=1
  /*IF :query != null AND length(:query) >= 3*/
  AND (username LIKE :query OR email LIKE :query)
  /*END*/
  /*IF :role != null*/
  AND role = :role
  /*END*/
ORDER BY username
LIMIT 50;
```

### 异常处理

```dart
class SafeQueryExecutor {
  final AppDatabase _db;

  Future<List<User>> searchUsersSafely(String? query, String? role) async {
    try {
      final results = await _db.safeSearch(
        query: query != null && query.length >= 3 ? '%$query%' : null,
        role: role,
      ).get();

      return results;
    } on SqliteException catch (e) {
      _log.error('Database query failed', error: e);
      return [];
    } catch (e) {
      _log.error('Unexpected error in user search', error: e);
      return [];
    }
  }
}
```

## 总结

自定义查询提供了强大的 SQL 编程能力：

- **参数化查询**：类型安全的参数传递
- **动态 SQL**：运行时构建复杂查询
- **聚合分析**：统计和分析功能
- **全文搜索**：高效的文本搜索
- **窗口函数**：高级数据分析
- **递归查询**：处理层次结构数据
- **性能优化**：索引和查询优化

掌握自定义查询可以充分发挥 SQL 的强大功能，同时保持类型安全。

## 扩展阅读

- [SQL API 基础](../docs/content/sql_api/index.md)
- [SQL 扩展](../docs/content/sql_api/extensions.md)
- [性能优化指南](../docs/content/guides/performance.md)

---

*本章介绍了自定义查询的各种高级用法，第 16 章将探讨 SQL 扩展功能。*
