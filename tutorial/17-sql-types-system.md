# 第 17 章：SQL 类型系统

## SQL 类型系统概述

Drift 的 SQL 类型系统提供了 Dart 类型与 SQLite 类型的无缝映射，支持复杂数据类型转换和自定义类型处理。

## 基础类型映射

### 标准类型对应关系

| SQL 类型 | Dart 类型 | 说明 |
|----------|-----------|------|
| `INTEGER` | `int` | 64位整数 |
| `REAL` | `double` | 双精度浮点数 |
| `TEXT` | `String` | UTF-8 字符串 |
| `BLOB` | `Uint8List` | 二进制数据 |
| `BOOLEAN` | `bool` | 布尔值（存储为 0/1） |
| `DATETIME` | `DateTime` | 日期时间（Unix 时间戳） |

### 自动类型转换

```sql
CREATE TABLE products (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  price REAL NOT NULL,
  in_stock BOOLEAN DEFAULT TRUE,
  image BLOB,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

```dart
// 生成的类型安全类
class Product {
  final int id;
  final String name;
  final double price;
  final bool inStock;
  final Uint8List? image;
  final DateTime createdAt;

  const Product({
    required this.id,
    required this.name,
    required this.price,
    required this.inStock,
    this.image,
    required this.createdAt,
  });
}
```

## 自定义类型转换

### 类型转换器实现

```dart
// 枚举类型转换器
class StatusConverter extends TypeConverter<Status, String> {
  const StatusConverter();

  @override
  Status fromSql(String fromDb) {
    return Status.values.firstWhere(
      (e) => e.name == fromDb,
      orElse: () => Status.unknown,
    );
  }

  @override
  String toSql(Status value) => value.name;
}

// 在表中使用
CREATE TABLE orders (
  id INTEGER PRIMARY KEY,
  status TEXT AS Status,  -- 使用类型转换器
  total REAL
);
```

### 复杂对象转换

```dart
// JSON 对象转换器
class AddressConverter extends TypeConverter<Address, String> {
  const AddressConverter();

  @override
  Address fromSql(String fromDb) {
    final json = jsonDecode(fromDb);
    return Address.fromJson(json);
  }

  @override
  String toSql(Address value) => jsonEncode(value.toJson);
}

// 使用复杂类型
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  name TEXT,
  address TEXT AS Address  -- 复杂对象
);
```

## 可空类型处理

### 可空字段定义

```sql
CREATE TABLE profiles (
  id INTEGER PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),

  -- 可空字段
  bio TEXT,                    -- 自动可空
  avatar_url TEXT NULL,        -- 明确可空
  phone TEXT NOT NULL,         -- 明确非空

  -- 可空数值
  age INTEGER,                 -- 可空整数
  height REAL,                 -- 可空浮点数
  is_verified BOOLEAN          -- 可空布尔值
);
```

### 空值处理策略

```sql
-- 使用 COALESCE 处理空值
safeQueries:
SELECT
  id,
  COALESCE(bio, 'No bio provided') as bio,
  COALESCE(age, 0) as age,
  COALESCE(is_verified, FALSE) as is_verified
FROM profiles;

-- 条件查询中的空值处理
activeProfiles:
SELECT * FROM profiles
WHERE bio IS NOT NULL
  AND age IS NOT NULL;
```

## 数组和集合类型

### 数组类型处理

```sql
-- JSON 数组存储
CREATE TABLE tags (
  id INTEGER PRIMARY KEY,
  name TEXT,
  colors TEXT AS List<String>  -- 字符串列表
);

-- 查询数组元素
postsWithTag:
SELECT * FROM posts
WHERE EXISTS (
  SELECT 1 FROM json_each(tags)
  WHERE value = :tagName
);
```

### 数组操作

```sql
-- 数组长度
tagCount:
SELECT
  id,
  name,
  json_array_length(colors) as color_count
FROM tags;

-- 数组包含检查
tagsWithColor:
SELECT * FROM tags
WHERE EXISTS (
  SELECT 1 FROM json_each(colors)
  WHERE value = :color
);
```

## 枚举类型

### 自动枚举转换

```sql
-- 字符串枚举
CREATE TABLE orders (
  id INTEGER PRIMARY KEY,
  status TEXT AS OrderStatus,  -- 自动转换
  priority TEXT AS Priority DEFAULT 'normal'
);

-- 整数枚举
CREATE TABLE notifications (
  id INTEGER PRIMARY KEY,
  type INTEGER AS NotificationType,
  level INTEGER AS AlertLevel DEFAULT 1
);
```

### 自定义枚举映射

```dart
enum OrderStatus {
  pending('PENDING'),
  processing('PROCESSING'),
  shipped('SHIPPED'),
  delivered('DELIVERED'),
  cancelled('CANCELLED');

  const OrderStatus(this.value);
  final String value;
}

class OrderStatusConverter extends TypeConverter<OrderStatus, String> {
  const OrderStatusConverter();

  @override
  OrderStatus fromSql(String fromDb) {
    return OrderStatus.values.firstWhere(
      (e) => e.value == fromDb,
      orElse: () => OrderStatus.pending,
    );
  }

  @override
  String toSql(OrderStatus value) => value.value;
}
```

## 日期时间类型

### 日期时间格式

```sql
CREATE TABLE events (
  id INTEGER PRIMARY KEY,
  title TEXT NOT NULL,
  start_time DATETIME NOT NULL,
  end_time DATETIME,
  timezone TEXT DEFAULT 'UTC',

  -- 日期字段（存储为 Unix 时间戳）
  event_date DATE AS DateTime,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### 日期时间操作

```sql
-- 日期计算
upcomingEvents:
SELECT * FROM events
WHERE start_time >= datetime('now')
  AND start_time < datetime('now', '+7 days');

-- 日期格式化
formattedEvents:
SELECT
  id,
  title,
  strftime('%Y-%m-%d %H:%M', start_time) as formatted_start,
  strftime('%A', start_time) as day_of_week,
  strftime('%Y-%W', start_time) as year_week
FROM events;
```

## 二进制数据

### BLOB 类型处理

```sql
CREATE TABLE attachments (
  id INTEGER PRIMARY KEY,
  filename TEXT NOT NULL,
  content_type TEXT NOT NULL,
  data BLOB NOT NULL,           -- 二进制数据
  size INTEGER NOT NULL,
  uploaded_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### 文件操作

```dart
// 读取文件到数据库
Future<int> saveFile(File file) async {
  final bytes = await file.readAsBytes();
  return await db.into(db.attachments).insert(AttachmentCompanion.insert(
    filename: file.path.split('/').last,
    contentType: _getMimeType(file.path),
    data: Value(bytes),
    size: bytes.length,
  ));
}

// 从数据库读取文件
Future<File> loadFile(int attachmentId) async {
  final attachment = await (db.select(db.attachments)
    ..where((a) => a.id.equals(attachmentId)))
    .getSingle();

  final file = File('/tmp/${attachment.filename}');
  await file.writeAsBytes(attachment.data!);
  return file;
}
```

## 自定义复合类型

### 结构体类型

```dart
class GeoPoint {
  final double latitude;
  final double longitude;

  const GeoPoint(this.latitude, this.longitude);

  Map<String, dynamic> toJson() => {
    'lat': latitude,
    'lng': longitude,
  };

  factory GeoPoint.fromJson(Map<String, dynamic> json) {
    return GeoPoint(json['lat'], json['lng']);
  }
}

class GeoPointConverter extends TypeConverter<GeoPoint, String> {
  const GeoPointConverter();

  @override
  GeoPoint fromSql(String fromDb) {
    final json = jsonDecode(fromDb);
    return GeoPoint.fromJson(json);
  }

  @override
  String toSql(GeoPoint value) => jsonEncode(value.toJson);
}
```

### 复杂业务对象

```sql
CREATE TABLE shipments (
  id INTEGER PRIMARY KEY,
  tracking_number TEXT NOT NULL,
  sender_address TEXT AS Address,        -- 复杂地址对象
  receiver_address TEXT AS Address,
  items TEXT AS List<ShipmentItem>,      -- 商品列表
  status TEXT AS ShipmentStatus,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

## 类型验证

### 运行时类型检查

```dart
class TypeValidator {
  static void validateProduct(Product product) {
    if (product.price < 0) {
      throw ValidationException('价格不能为负数');
    }

    if (product.name.trim().isEmpty) {
      throw ValidationException('产品名称不能为空');
    }

    if (product.image != null && product.image!.length > 10 * 1024 * 1024) {
      throw ValidationException('图片大小不能超过 10MB');
    }
  }
}

// 在插入前验证
Future<int> insertValidatedProduct(ProductCompanion product) async {
  final fullProduct = await db.into(db.products).insertReturning(product);
  TypeValidator.validateProduct(fullProduct);
  return fullProduct.id;
}
```

## 总结

SQL 类型系统提供了强大的类型映射能力：

- **基础类型映射**：标准 SQL 类型与 Dart 类型的自动转换
- **自定义转换器**：处理复杂类型和枚举
- **可空类型处理**：完善的空值处理策略
- **数组和集合**：JSON 数组的灵活处理
- **日期时间**：丰富的日期时间操作
- **二进制数据**：BLOB 数据的安全处理
- **复合类型**：自定义业务对象的序列化

掌握类型系统可以确保数据的一致性和类型安全。

## 扩展阅读

- [类型转换器详解](../docs/content/type_converters.md)
- [SQL 扩展](../docs/content/sql_api/extensions.md)
- [数据验证](../docs/content/guides/validation.md)

---

*本章介绍了 SQL 类型系统，第 18 章将探讨 SQL IDE 支持。*
