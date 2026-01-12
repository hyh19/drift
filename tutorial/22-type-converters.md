# 第 22 章：类型转换器

## 类型转换器概述

类型转换器允许自定义 Dart 类型与数据库类型的映射，实现复杂数据类型的存储和检索。

## 基本转换器

### 枚举转换器

```dart
enum Priority { low, medium, high }

class PriorityConverter extends TypeConverter<Priority, int> {
  const PriorityConverter();

  @override
  Priority fromSql(int fromDb) {
    return Priority.values[fromDb];
  }

  @override
  int toSql(Priority value) {
    return value.index;
  }
}
```

### JSON 转换器

```dart
class MapConverter extends TypeConverter<Map<String, dynamic>, String> {
  const MapConverter();

  @override
  Map<String, dynamic> fromSql(String fromDb) {
    return json.decode(fromDb);
  }

  @override
  String toSql(Map<String, dynamic> value) {
    return json.encode(value);
  }
}
```

## 高级用法

### 自定义序列化

```dart
class Address {
  final String street;
  final String city;
  final String zipCode;

  const Address(this.street, this.city, this.zipCode);

  factory Address.fromJson(String json) {
    final map = jsonDecode(json);
    return Address(map['street'], map['city'], map['zipCode']);
  }

  String toJson() => jsonEncode({
    'street': street,
    'city': city,
    'zipCode': zipCode,
  });
}

class AddressConverter extends TypeConverter<Address, String> {
  const AddressConverter();

  @override
  Address fromSql(String fromDb) => Address.fromJson(fromDb);

  @override
  String toSql(Address value) => value.toJson();
}
```

## 总结

类型转换器提供了灵活的数据类型映射能力，支持复杂对象的序列化和反序列化。

---

*本章介绍了类型转换器，第 23 章将探讨测试策略。*
