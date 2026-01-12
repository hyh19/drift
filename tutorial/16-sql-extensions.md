# 第 16 章：SQL 扩展

## SQL 扩展概述

Drift 提供了丰富的 SQL 扩展功能，包括 JSON 操作、日期函数、数学函数等。这些扩展让 SQL 查询更加灵活和强大。

## JSON 支持

### JSON 字段操作

```sql
-- JSON 字段查询
CREATE TABLE user_profiles (
  id INTEGER PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),
  profile_data TEXT AS json  -- JSON 字段
);

-- 提取 JSON 字段
userNames:
SELECT
  id,
  json_extract(profile_data, '$.name') as name,
  json_extract(profile_data, '$.age') as age
FROM user_profiles;

-- JSON 数组操作
userSkills:
SELECT
  id,
  json_extract(profile_data, '$.skills') as skills,
  json_array_length(json_extract(profile_data, '$.skills')) as skill_count
FROM user_profiles;
```

### JSON 查询条件

```sql
-- JSON 字段条件查询
findAdults:
SELECT * FROM user_profiles
WHERE json_extract(profile_data, '$.age') >= 18;

-- JSON 数组包含查询
usersWithSkill:
SELECT * FROM user_profiles
WHERE EXISTS (
  SELECT 1 FROM json_each(json_extract(profile_data, '$.skills'))
  WHERE value = :skill
);

-- 嵌套 JSON 查询
complexQuery:
SELECT * FROM user_profiles
WHERE json_extract(profile_data, '$.address.city') = :city
  AND json_extract(profile_data, '$.preferences.theme') = 'dark';
```

## 日期时间函数

### 日期计算

```sql
-- 日期格式化
formattedDates:
SELECT
  id,
  created_at,
  strftime('%Y-%m-%d', created_at) as date_only,
  strftime('%H:%i:%s', created_at) as time_only,
  strftime('%Y-%W', created_at) as year_week
FROM posts;

-- 日期运算
dateCalculations:
SELECT
  id,
  created_at,
  datetime(created_at, '+1 day') as tomorrow,
  datetime(created_at, '-7 days') as last_week,
  date(created_at, 'start of month') as month_start,
  date(created_at, 'start of year') as year_start
FROM events;
```

### 时间间隔查询

```sql
-- 最近活动
recentActivity:
SELECT * FROM user_activity
WHERE created_at >= datetime('now', '-1 hour');

-- 本周数据
thisWeekPosts:
SELECT * FROM posts
WHERE created_at >= date('now', 'weekday 0', '-7 days')
  AND created_at < date('now', 'weekday 0');

-- 月份统计
monthlyStats:
SELECT
  strftime('%Y-%m', created_at) as month,
  COUNT(*) as post_count
FROM posts
WHERE created_at >= date('now', '-12 months')
GROUP BY strftime('%Y-%m', created_at)
ORDER BY month DESC;
```

## 数学函数

### 数值计算

```sql
-- 数学运算
productCalculations:
SELECT
  id,
  price,
  discount,
  ROUND(price * (1 - discount/100), 2) as final_price,
  ABS(price - competitor_price) as price_difference,
  POWER(popularity_score, 2) as popularity_squared
FROM products;

-- 统计函数
salesStats:
SELECT
  product_id,
  SUM(quantity) as total_sold,
  AVG(price) as avg_price,
  MIN(price) as min_price,
  MAX(price) as max_price,
  ROUND(STDDEV(price), 2) as price_stddev
FROM sales
GROUP BY product_id;
```

### 随机数和哈希

```sql
-- 随机选择
randomWinners:
SELECT * FROM contest_entries
ORDER BY RANDOM()
LIMIT 10;

-- 哈希值计算
userHashes:
SELECT
  id,
  username,
  LOWER(HEX(RANDOMBLOB(16))) as session_token
FROM users
WHERE last_login >= datetime('now', '-24 hours');
```

## 字符串函数

### 文本处理

```sql
-- 字符串操作
textProcessing:
SELECT
  id,
  title,
  UPPER(title) as uppercase_title,
  LOWER(title) as lowercase_title,
  LENGTH(title) as title_length,
  SUBSTR(title, 1, 50) as short_title,
  REPLACE(title, 'old', 'new') as modified_title
FROM posts;

-- 模式匹配
patternMatching:
SELECT * FROM users
WHERE username LIKE 'admin%'
   OR email LIKE '%@company.com'
   OR phone LIKE '+1%';
```

### 正则表达式

```sql
-- 正则匹配（需要 sqlite3 >= 3.9.0）
emailValidation:
SELECT * FROM users
WHERE email REGEXP '^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$';

-- 复杂模式
phoneValidation:
SELECT * FROM contacts
WHERE phone REGEXP '^(\+?1[-.\s]?)?\(?[0-9]{3}\)?[-.\s]?[0-9]{3}[-.\s]?[0-9]{4}$';
```

## 聚合扩展

### 自定义聚合

```sql
-- 字符串聚合
concatTitles:
SELECT
  author_id,
  GROUP_CONCAT(title, '; ') as all_titles,
  GROUP_CONCAT(DISTINCT category, ', ') as categories
FROM posts
GROUP BY author_id;

-- 条件聚合
conditionalCounts:
SELECT
  product_id,
  COUNT(*) as total_reviews,
  COUNT(CASE WHEN rating >= 4 THEN 1 END) as positive_reviews,
  COUNT(CASE WHEN rating <= 2 THEN 1 END) as negative_reviews,
  ROUND(
    COUNT(CASE WHEN rating >= 4 THEN 1 END) * 100.0 / COUNT(*),
    1
  ) as positive_percentage
FROM reviews
GROUP BY product_id;
```

### 窗口函数扩展

```sql
-- 移动平均
movingAverages:
SELECT
  date,
  value,
  ROUND(AVG(value) OVER (
    ORDER BY date ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
  ), 2) as week_avg,
  ROUND(AVG(value) OVER (
    ORDER BY date ROWS BETWEEN 29 PRECEDING AND CURRENT ROW
  ), 2) as month_avg
FROM daily_metrics
ORDER BY date;

-- 百分位排名
percentileRanks:
SELECT
  student_id,
  score,
  ROUND(
    (ROW_NUMBER() OVER (ORDER BY score DESC) - 1) * 100.0 /
    (COUNT(*) OVER () - 1),
    2
  ) as percentile_rank
FROM exam_results;
```

## 地理函数

### 距离计算

```sql
-- 经纬度距离（使用近似公式）
nearbyLocations:
SELECT
  *,
  (6371 * acos(
    cos(radians(:lat)) * cos(radians(lat)) *
    cos(radians(lng) - radians(:lng)) +
    sin(radians(:lat)) * sin(radians(lat))
  )) as distance_km
FROM locations
HAVING distance_km <= :max_distance
ORDER BY distance_km;
```

## 自定义扩展

### 用户定义函数

```dart
// 注册自定义函数
class CustomFunctions {
  static void register(AppDatabase db) {
    // 注册字符串处理函数
    db.customStatement('''
      CREATE TEMPORARY FUNCTION slugify(str TEXT)
      RETURNS TEXT
      BEGIN
        RETURN LOWER(REPLACE(REPLACE(REPLACE(str, ' ', '-'), '[^a-zA-Z0-9-]', ''), '--', '-'));
      END;
    ''');

    // 注册数学函数
    db.customStatement('''
      CREATE TEMPORARY FUNCTION fibonacci(n INTEGER)
      RETURNS INTEGER
      BEGIN
        IF n <= 1 THEN
          RETURN n;
        ELSE
          RETURN fibonacci(n-1) + fibonacci(n-2);
        END IF;
      END;
    ''');
  }
}

// 使用自定义函数
customFunctionQuery:
SELECT
  id,
  title,
  slugify(title) as slug,
  fibonacci(id) as fib_number
FROM posts;
```

## 性能扩展

### 查询规划

```sql
-- 分析查询执行计划
queryPlan:
EXPLAIN QUERY PLAN
SELECT * FROM users
WHERE age > 18 AND is_active = 1
ORDER BY last_login DESC;

-- 强制使用索引
forcedIndexQuery:
SELECT * FROM users INDEXED BY idx_users_age_active
WHERE age > 18 AND is_active = 1;
```

### 统计信息

```sql
-- 表统计
tableStats:
SELECT
  name,
  sql
FROM sqlite_master
WHERE type = 'table';

-- 索引使用情况
indexUsage:
SELECT
  name,
  tbl_name,
  sql
FROM sqlite_master
WHERE type = 'index';
```

## 安全扩展

### 输入验证

```sql
-- 安全的动态查询
safeDynamicQuery:
SELECT * FROM users
WHERE 1=1
  /*IF :id != null*/ AND id = :id /*END*/
  /*IF :name != null*/ AND username LIKE :name /*END*/
  /*IF :email != null*/ AND email LIKE :email /*END*/
  /*IF :active != null*/ AND is_active = :active /*END*/;
```

### SQL 注入防护

```sql
-- 参数化查询（自动防止 SQL 注入）
parameterizedQuery:
SELECT * FROM users
WHERE username = ?
  AND password_hash = ?
  AND last_login >= ?;

-- 动态表名（谨慎使用）
dynamicTableQuery:
SELECT * FROM ${tableName}
WHERE id = ?;
```

## 总结

SQL 扩展提供了强大的查询能力：

- **JSON 支持**：灵活的 JSON 数据操作
- **日期函数**：丰富的日期时间处理
- **数学函数**：数值计算和统计
- **字符串处理**：文本操作和模式匹配
- **聚合扩展**：自定义聚合和窗口函数
- **地理函数**：位置和距离计算
- **自定义扩展**：用户定义函数
- **性能优化**：查询规划和统计

这些扩展让 Drift 能够处理复杂的业务逻辑，同时保持类型安全。

## 扩展阅读

- [自定义查询](../docs/content/sql_api/custom_queries.md)
- [类型转换器](../docs/content/type_converters.md)
- [性能优化](../docs/content/guides/performance.md)

---

*本章介绍了 SQL 扩展功能，第 17 章将探讨 SQL 类型系统。*
