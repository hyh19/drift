# database.g.dart 详解 - 第 02 部分：表结构与数据类

## 表实现机制

Drift 为每个数据库表生成两个核心类：**表实现类**（以 `$` 开头的类）和**数据类**（纯数据表示）。这种设计分离了数据库操作逻辑和数据表示逻辑。

## Categories 表详解

### 表实现类：$CategoriesTable

```dart 6:76:examples/app/lib/database/database.g.dart
class $CategoriesTable extends Categories
    with TableInfo<$CategoriesTable, Category> {
  @override
  final GeneratedDatabase attachedDatabase;
  final String? _alias;
  $CategoriesTable(this.attachedDatabase, [this._alias]);
  static const VerificationMeta _idMeta = const VerificationMeta('id');
  @override
  late final GeneratedColumn<int> id = GeneratedColumn<int>(
      'id', aliasedName, false,
      hasAutoIncrement: true,
      type: DriftSqlType.int,
      requiredDuringInsert: false,
      defaultConstraints:
          GeneratedColumn.constraintIsAlways('PRIMARY KEY AUTOINCREMENT'));
  static const VerificationMeta _nameMeta = const VerificationMeta('name');
  @override
  late final GeneratedColumn<String> name = GeneratedColumn<String>(
      'name', aliasedName, false,
      type: DriftSqlType.string, requiredDuringInsert: true);
  @override
  late final GeneratedColumnWithTypeConverter<Color, int> color =
      GeneratedColumn<int>('color', aliasedName, false,
              type: DriftSqlType.int, requiredDuringInsert: true)
          .withConverter<Color>($CategoriesTable.$convertercolor);
  @override
  List<GeneratedColumn> get $columns => [id, name, color];
  @override
  String get aliasedName => _alias ?? actualTableName;
  @override
  String get actualTableName => $name;
  static const String $name = 'categories';
```

**关键特性**：

- **列定义**: 每个列都是 `GeneratedColumn` 或 `GeneratedColumnWithTypeConverter`
- **类型转换器**: `color` 列使用 `ColorConverter` 在 `Color` 对象和 `int` 之间转换
- **约束条件**: `id` 列有自增主键约束
- **别名支持**: 通过 `_alias` 支持表别名查询

### 数据验证逻辑

```dart 39:53:examples/app/lib/database/database.g.dart
  @override
  VerificationContext validateIntegrity(Insertable<Category> instance,
      {bool isInserting = false}) {
    final context = VerificationContext();
    final data = instance.toColumns(true);
    if (data.containsKey('id')) {
      context.handle(_idMeta, id.isAcceptableOrUnknown(data['id']!, _idMeta));
    }
    if (data.containsKey('name')) {
      context.handle(
          _nameMeta, name.isAcceptableOrUnknown(data['name']!, _nameMeta));
    } else if (isInserting) {
      context.missing(_nameMeta);
    }
    return context;
  }
```

- **插入验证**: 检查必填字段（`name`）是否存在
- **类型验证**: 验证数据类型是否符合列定义
- **错误收集**: 使用 `VerificationContext` 收集所有验证错误

### 数据映射方法

```dart 58:69:examples/app/lib/database/database.g.dart
  @override
  Category map(Map<String, dynamic> data, {String? tablePrefix}) {
    final effectivePrefix = tablePrefix != null ? '$tablePrefix.' : '';
    return Category(
      id: attachedDatabase.typeMapping
          .read(DriftSqlType.int, data['${effectivePrefix}id'])!,
      name: attachedDatabase.typeMapping
          .read(DriftSqlType.string, data['${effectivePrefix}name'])!,
      color: $CategoriesTable.$convertercolor.fromSql(attachedDatabase
          .typeMapping
          .read(DriftSqlType.int, data['${effectivePrefix}color'])!),
    );
  }
```

- **类型映射**: 使用数据库的 `typeMapping` 读取原始数据
- **转换器应用**: `color` 字段通过转换器从 `int` 转换为 `Color`
- **前缀支持**: 支持多表 JOIN 查询时的列前缀

### 数据类：Category

```dart 79:155:examples/app/lib/database/database.g.dart
class Category extends DataClass implements Insertable<Category> {
  final int id;
  final String name;
  final Color color;
  const Category({required this.id, required this.name, required this.color});
  @override
  Map<String, Expression> toColumns(bool nullToAbsent) {
    final map = <String, Expression>{};
    map['id'] = Variable<int>(id);
    map['name'] = Variable<String>(name);
    {
      map['color'] =
          Variable<int>($CategoriesTable.$convertercolor.toSql(color));
    }
    return map;
  }

  CategoriesCompanion toCompanion(bool nullToAbsent) {
    return CategoriesCompanion(
      id: Value(id),
      name: Value(name),
      color: Value(color),
    );
  }
```

**核心方法**：

- **toColumns()**: 将对象转换为数据库操作的列映射
- **toCompanion()**: 创建伴随对象用于更新操作
- **fromJson() / toJson()**: JSON 序列化支持
- **copyWith()**: 创建修改后的副本
- **equals / hashCode**: 值相等性比较

## TodoEntries 表详解

### 表实现类：$TodoEntriesTable

```dart 220:311:examples/app/lib/database/database.g.dart
class $TodoEntriesTable extends TodoEntries
    with TableInfo<$TodoEntriesTable, TodoEntry> {
  @override
  final GeneratedDatabase attachedDatabase;
  final String? _alias;
  $TodoEntriesTable(this.attachedDatabase, [this._alias]);
  static const VerificationMeta _idMeta = const VerificationMeta('id');
  @override
  late final GeneratedColumn<int> id = GeneratedColumn<int>(
      'id', aliasedName, false,
      hasAutoIncrement: true,
      type: DriftSqlType.int,
      requiredDuringInsert: false,
      defaultConstraints:
          GeneratedColumn.constraintIsAlways('PRIMARY KEY AUTOINCREMENT'));
  static const VerificationMeta _descriptionMeta =
      const VerificationMeta('description');
  @override
  late final GeneratedColumn<String> description = GeneratedColumn<String>(
      'description', aliasedName, false,
      type: DriftSqlType.string, requiredDuringInsert: true);
  static const VerificationMeta _categoryMeta =
      const VerificationMeta('category');
  @override
  late final GeneratedColumn<int> category = GeneratedColumn<int>(
      'category', aliasedName, true,
      type: DriftSqlType.int,
      requiredDuringInsert: false,
      defaultConstraints:
          GeneratedColumn.constraintIsAlways('REFERENCES categories (id)'));
  static const VerificationMeta _dueDateMeta =
      const VerificationMeta('dueDate');
  @override
  late final GeneratedColumn<DateTime> dueDate = GeneratedColumn<DateTime>(
      'due_date', aliasedName, true,
      type: DriftSqlType.dateTime, requiredDuringInsert: false);
  @override
  List<GeneratedColumn> get $columns => [id, description, category, dueDate];
```

**特殊特性**：

- **外键约束**: `category` 列引用 `categories(id)`
- **可空字段**: `category` 和 `dueDate` 可以为 null
- **列名映射**: `dueDate` 字段映射到数据库的 `due_date` 列

### 数据类：TodoEntry

```dart 313:413:examples/app/lib/database/database.g.dart
class TodoEntry extends DataClass implements Insertable<TodoEntry> {
  final int id;
  final String description;
  final int? category;
  final DateTime? dueDate;
  const TodoEntry(
      {required this.id,
      required this.description,
      this.category,
      this.dueDate});
  @override
  Map<String, Expression> toColumns(bool nullToAbsent) {
    final map = <String, Expression>{};
    map['id'] = Variable<int>(id);
    map['description'] = Variable<String>(description);
    if (!nullToAbsent || category != null) {
      map['category'] = Variable<int>(category);
    }
    if (!nullToAbsent || dueDate != null) {
      map['due_date'] = Variable<DateTime>(dueDate);
    }
    return map;
  }
```

**空值处理**：

- **nullToAbsent 参数**: 控制是否将 null 值包含在映射中
- **条件插入**: 只在值不为 null 时才包含在列映射中

## TextEntries 表详解

### 特殊表类型：虚拟表

```dart 489:548:examples/app/lib/database/database.g.dart
class TextEntries extends Table
    with
        TableInfo<TextEntries, TextEntry>,
        VirtualTableInfo<TextEntries, TextEntry> {
  @override
  final GeneratedDatabase attachedDatabase;
  final String? _alias;
  TextEntries(this.attachedDatabase, [this._alias]);
  static const VerificationMeta _descriptionMeta =
      const VerificationMeta('description');
  late final GeneratedColumn<String> description = GeneratedColumn<String>(
      'description', aliasedName, false,
      type: DriftSqlType.string,
      requiredDuringInsert: true,
      $customConstraints: '');
  @override
  List<GeneratedColumn> get $columns => [description];
  @override
  String get aliasedName => _alias ?? actualTableName;
  @override
  String get actualTableName => $name;
  static const String $name = 'text_entries';
```

**全文搜索表特性**：

- **VirtualTableInfo**: 继承自虚拟表接口
- **FTS5 模块**: 通过 `moduleAndArgs` 定义全文搜索行为
- **无主键**: `$primaryKey` 返回空集合

### FTS5 配置

```dart 544:547:examples/app/lib/database/database.g.dart
  @override
  bool get dontWriteConstraints => true;
  @override
  String get moduleAndArgs =>
      'fts5(description, content=todo_entries, content_rowid=id)';
```

- **dontWriteConstraints**: 虚拟表不写入传统约束
- **fts5 模块**: 配置全文搜索，内容来自 `todo_entries` 表的 `description` 列

## 数据类的共同特性

所有数据类都实现以下标准方法：

### JSON 序列化

```dart 104:121:examples/app/lib/database/database.g.dart
  factory Category.fromJson(Map<String, dynamic> json,
      {ValueSerializer? serializer}) {
    serializer ??= driftRuntimeOptions.defaultSerializer;
    return Category(
      id: serializer.fromJson<int>(json['id']),
      name: serializer.fromJson<String>(json['name']),
      color: serializer.fromJson<Color>(json['color']),
    );
  }
  @override
  Map<String, dynamic> toJson({ValueSerializer? serializer}) {
    serializer ??= driftRuntimeOptions.defaultSerializer;
    return <String, dynamic>{
      'id': serializer.toJson<int>(id),
      'name': serializer.toJson<String>(name),
      'color': serializer.toJson<Color>(color),
    };
  }
```

### 复制方法

```dart 123:134:examples/app/lib/database/database.g.dart
  Category copyWith({int? id, String? name, Color? color}) => Category(
        id: id ?? this.id,
        name: name ?? this.name,
        color: color ?? this.color,
      );
  Category copyWithCompanion(CategoriesCompanion data) {
    return Category(
      id: data.id.present ? data.id.value : this.id,
      name: data.name.present ? data.name.value : this.name,
      color: data.color.present ? data.color.value : this.color,
    );
  }
```

### 相等性比较

```dart 136:154:examples/app/lib/database/database.g.dart
  @override
  String toString() {
    return (StringBuffer('Category(')
          ..write('id: $id, ')
          ..write('name: $name, ')
          ..write('color: $color')
          ..write(')'))
        .toString();
  }

  @override
  int get hashCode => Object.hash(id, name, color);
  @override
  bool operator ==(Object other) =>
      identical(this, other) ||
      (other is Category &&
          other.id == this.id &&
          other.name == this.name &&
          other.color == this.color);
```

## 设计模式总结

- **数据传输对象 (DTO)**: 数据类作为纯数据容器
- **构建器模式**: `copyWith` 方法支持不可变更新
- **访问者模式**: `toColumns` 方法将对象转换为数据库表达式
- **适配器模式**: 类型转换器处理复杂数据类型
- **工厂模式**: `fromJson` 方法创建对象实例

下一部分将介绍伴随类（Companion）和表管理器的设计与使用。
