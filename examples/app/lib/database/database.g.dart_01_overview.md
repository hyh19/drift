# database.g.dart 详解 - 第 01 部分：概览与生成约定

## 文件概述

`database.g.dart` 是 Drift 数据库框架自动生成的代码文件，用于扩展和实现用户定义的数据库接口。该文件不应该被手动编辑，而是通过 `drift_dev` 工具基于源文件 `database.dart` 自动生成的。

## 文件结构

该生成文件主要包含以下几个部分：

1. **表实现类** (`$CategoriesTable`, `$TodoEntriesTable`, `TextEntries`) - 实现数据库表的具体操作
2. **数据类** (`Category`, `TodoEntry`, `TextEntry`) - 表示数据库行数据的 Dart 类
3. **伴随类** (`CategoriesCompanion`, `TodoEntriesCompanion`, `TextEntriesCompanion`) - 用于插入和更新操作的辅助类
4. **表管理器** (`$$CategoriesTableTableManager`, `$$TodoEntriesTableTableManager`) - 提供类型安全的查询 API
5. **过滤器与排序器** (`*FilterComposer`, `*OrderingComposer`, `*AnnotationComposer`) - 用于构建查询条件
6. **触发器与自定义查询** - 实现业务逻辑的数据库触发器和复杂查询
7. **类型转换器** - 处理特殊数据类型的转换
8. **流更新规则** - 定义数据变更时的流更新行为

## 生成约定

### 文件头部

```dart 1:5:examples/app/lib/database/database.g.dart
// GENERATED CODE - DO NOT MODIFY BY HAND

part of 'database.dart';

// ignore_for_file: type=lint
```

- **GENERATED CODE 注释**: 明确标识这是一个自动生成的文件
- **part of 'database.dart'**: 表明这是 `database.dart` 文件的一部分
- **ignore_for_file**: 忽略特定 lint 规则，因为生成代码可能不完全符合手动代码的标准

### 类命名约定

Drift 生成器遵循特定的命名模式：

- **表实现类**: 以 `$` 开头的类，如 `$CategoriesTable` 对应 `Categories` 表
- **伴随类**: 在表名后添加 `Companion`，如 `CategoriesCompanion`
- **管理器类**: 以 `$$...TableTableManager` 命名的类，提供高级查询 API
- **过滤器类**: 以 `...FilterComposer` 结尾，用于构建 WHERE 子句
- **排序器类**: 以 `...OrderingComposer` 结尾，用于构建 ORDER BY 子句
- **注解器类**: 以 `...AnnotationComposer` 结尾，用于计算字段和注解

### 数据库抽象类

```dart 658:663:examples/app/lib/database/database.g.dart
abstract class _$AppDatabase extends GeneratedDatabase {
  _$AppDatabase(QueryExecutor e) : super(e);
  $AppDatabaseManager get managers => $AppDatabaseManager(this);
  late final $CategoriesTable categories = $CategoriesTable(this);
  late final $TodoEntriesTable todoEntries = $TodoEntriesTable(this);
  late final TextEntries textEntries = TextEntries(this);
```

- **抽象类声明**: `_$AppDatabase` 是生成的抽象基类
- **表实例**: 每个表都有一个对应的 late final 字段
- **管理器访问器**: 提供对表管理器的访问

### 架构模式

生成代码采用了多种设计模式：

1. **访问者模式**: 通过 `Composer` 类构建查询
2. **建造者模式**: `Companion` 类用于构造插入/更新操作
3. **工厂模式**: `fromJson` 和 `toJson` 方法用于序列化
4. **适配器模式**: `TypeConverter` 处理数据类型转换
5. **观察者模式**: 流查询更新规则处理数据变更通知

## 生成触发机制

该文件通过以下方式生成：

1. **源文件分析**: 分析 `database.dart` 中的表定义和自定义查询
2. **代码生成**: 使用 `drift_dev` 工具生成对应的实现
3. **类型推导**: 基于 Dart 类型系统推导列类型和转换器
4. **SQL 解析**: 解析内联 SQL 字符串生成对应的 Dart 代码

## 使用注意事项

- **不要手动编辑**: 生成文件会在下次构建时被覆盖
- **依赖关系**: 生成代码依赖于 `drift` 运行时库
- **性能考虑**: 生成的代码经过优化，但复杂查询仍需注意性能
- **类型安全**: 生成代码提供编译时类型检查，确保数据库操作的安全性

下一部分将详细介绍表结构和数据类的实现机制。
