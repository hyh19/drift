# tables.dart - Drift 数据库表定义文件

## 文件概述

这个文件定义了示例应用中的数据库表结构，使用 Drift ORM 框架来管理数据库模式。它包含了两个主要的数据表：`TodoEntries`（待办事项）和 `Categories`（分类），以及相关的辅助类和转换器。

## 导入和导出

```dart 1:5:examples/app/lib/database/tables.dart
import 'dart:ui';

export 'dart:ui' show Color;

import 'package:drift/drift.dart';
```

文件导入了必要的依赖：

- `dart:ui` 用于颜色处理
- 导出 `Color` 类供其他文件使用
- `drift` 包提供数据库功能

## TodoEntries 表定义

```dart 7:22:examples/app/lib/database/tables.dart
@DataClassName('TodoEntry')
class TodoEntries extends Table with AutoIncrementingPrimaryKey {
  TextColumn get description => text()();

  // Todo entries can optionally be in a category.
  IntColumn get category => integer().nullable().references(Categories, #id)();

  // Assume that this column didn't exist in the first version of the app, it
  // was added later.
  // After adding it, the `schemaVersion` in the database class was incremented
  // to 2 and a migration was written.
  //
  // With drift, database migrations can be unit-tested. See the readme of this
  // example for details.
  DateTimeColumn get dueDate => dateTime().nullable()();
}
```

### 表结构说明

- **表名**: `TodoEntries`，对应的数据类名为 `TodoEntry`
- **继承关系**: 继承自 `Table` 类，并混入 `AutoIncrementingPrimaryKey` mixin
- **字段**:
  - `description`: 文本字段，用于存储待办事项的描述
  - `category`: 可空整数字段，引用 `Categories` 表的 `id` 字段
  - `dueDate`: 可空的日期时间字段，用于存储截止日期

### 数据库迁移说明

代码注释说明了 `dueDate` 字段是在应用后续版本中添加的，这是一个典型的数据库迁移场景。Drift 支持对迁移进行单元测试。

## Categories 表定义

```dart 24:31:examples/app/lib/database/tables.dart
@DataClassName('Category')
class Categories extends Table with AutoIncrementingPrimaryKey {
  TextColumn get name => text()();

  // We can use type converters to store custom classes in tables.
  // Here, we're storing colors as integers.
  IntColumn get color => integer().map(const ColorConverter())();
}
```

### 表结构说明

- **表名**: `Categories`，对应的数据类名为 `Category`
- **字段**:
  - `name`: 文本字段，存储分类名称
  - `color`: 整数字段，使用 `ColorConverter` 将 `Color` 对象转换为整数存储

## AutoIncrementingPrimaryKey Mixin

```dart 34:36:examples/app/lib/database/tables.dart
// Tables can mix-in common definitions if needed
mixin AutoIncrementingPrimaryKey on Table {
  IntColumn get id => integer().autoIncrement()();
}
```

这是一个可重用的 mixin，为表提供自动递增的主键字段。两个表都使用了这个 mixin，避免了重复定义 `id` 字段。

## ColorConverter 类型转换器

```dart 38:47:examples/app/lib/database/tables.dart
class ColorConverter extends TypeConverter<Color, int> {
  const ColorConverter();

  @override
  Color fromSql(int fromDb) => Color(fromDb);

  @override
  // ignore: deprecated_member_use
  int toSql(Color value) => value.value;
}
```

### 转换器作用

`ColorConverter` 用于在数据库和 Dart 代码之间转换颜色数据：

- **存储时**: 将 `Color` 对象转换为整数（通过 `value` 属性）
- **读取时**: 将整数转换为 `Color` 对象（通过 `Color(fromDb)` 构造函数）

### 技术细节

- 使用了 `@deprecated_member_use` 忽略警告，因为 `Color.value` 属性被标记为已弃用但仍可用
- 这种转换方式利用了 Flutter 中颜色的整数表示方式

## 数据关系

```dart 12:12:examples/app/lib/database/tables.dart
  IntColumn get category => integer().nullable().references(Categories, #id)();
```

两个表之间存在外键关系：

- `TodoEntries.category` 引用 `Categories.id`
- 这是一个可选的关联（nullable），表示一个待办事项可以不属于任何分类

## 总结

这个文件展示了 Drift 的几个核心概念：

1. **表定义**: 使用类和 getter 方法定义数据库表结构
2. **数据类命名**: 通过 `@DataClassName` 注解自定义生成的数据类名
3. **字段类型**: 支持文本、整数、日期时间等基本类型
4. **外键关联**: 通过 `references()` 方法建立表间关系
5. **类型转换**: 使用 `TypeConverter` 处理复杂数据类型
6. **代码复用**: 通过 mixin 共享通用字段定义
7. **数据库迁移**: 支持字段的动态添加和管理

这样的设计使得数据库模式既易于理解又易于维护，为 Flutter 应用提供了强大的数据持久化能力。
