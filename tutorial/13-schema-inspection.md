# 第 13 章：架构检查详解

## 架构检查概述

架构检查（Schema Inspection）允许你在运行时以反射方式检查和操作数据库架构。Drift 生成的代码实现了特定的接口，使你能够动态地访问表结构、列信息和构建通用查询。

```mermaid
flowchart TD
    A["架构检查"] --> B["表自省"]
    A --> C["列反射"]
    A --> D["动态查询"]
    A --> E["通用CRUD"]

    B --> F["ResultSetImplementation"]
    B --> G["TableInfo"]
    C --> H["GeneratedColumn"]
    D --> I["动态过滤"]
    E --> J["RawValuesInsertable"]
```

## 核心接口

### ResultSetImplementation

所有生成的表和视图都实现了 `ResultSetImplementation` 接口：

```dart
abstract class ResultSetImplementation<TableDsl, Row> {
  // 表中所有列的映射
  Map<String, GeneratedColumn> get columnsByName;

  // 将数据库行转换为 Dart 对象
  Row map(Map<String, dynamic> data, {String? tablePrefix});

  // 验证数据完整性
  void validateIntegrity(Row data);
}
```

### TableInfo 和 ViewInfo

```dart
// 表信息（可写）
mixin TableInfo<TableDsl, Row> on ResultSetImplementation<TableDsl, Row> {
  // 表名
  String get tableName;

  // 别名（用于JOIN）
  String? get alias;

  // 主键列
  Set<GeneratedColumn>? get primaryKey;

  // 唯一键约束
  List<Set<GeneratedColumn>>? get uniqueKeys;
}

// 视图信息（只读）
abstract class ViewInfo<TableDsl, Row> extends ResultSetImplementation<TableDsl, Row> {
  // 视图名
  String get viewName;

  // 别名
  String? get alias;
}
```

## 基本自省操作

### 检查表结构

```dart
class SchemaInspector {
  final AppDatabase _db;

  void inspectTableStructure() {
    // 检查用户表
    final userTable = _db.users;

    print('表名: ${userTable.tableName}');

    // 遍历所有列
    for (final entry in userTable.columnsByName.entries) {
      final columnName = entry.key;
      final column = entry.value;

      print('列: $columnName');
      print('  类型: ${column.type}');
      print('  可空: ${column.isNullable}');
      print('  默认值: ${column.defaultValue}');
      print('  约束: ${column.constraints}');
    }

    // 检查主键
    if (userTable.primaryKey != null) {
      print('主键列: ${userTable.primaryKey!.map((col) => col.name).join(', ')}');
    }

    // 检查唯一键
    if (userTable.uniqueKeys != null) {
      for (var i = 0; i < userTable.uniqueKeys!.length; i++) {
        final uniqueKey = userTable.uniqueKeys![i];
        print('唯一键 ${i + 1}: ${uniqueKey.map((col) => col.name).join(', ')}');
      }
    }
  }
}
```

### 动态列查找

```dart
extension ColumnFinder on ResultSetImplementation {
  /// 根据名称查找列
  GeneratedColumn? findColumn(String name) {
    return columnsByName[name];
  }

  /// 查找整数类型的ID列
  GeneratedColumn<int>? findIdColumn() {
    final idColumn = columnsByName['id'];
    if (idColumn is GeneratedColumn<int>) {
      return idColumn;
    }
    return null;
  }

  /// 获取所有可空列
  List<GeneratedColumn> get nullableColumns {
    return columnsByName.values.where((col) => col.isNullable).toList();
  }

  /// 获取所有非空列
  List<GeneratedColumn> get nonNullableColumns {
    return columnsByName.values.where((col) => !col.isNullable).toList();
  }
}
```

## 通用查询构建

### 按ID查找记录

```dart
extension FindByIdExtension on ResultSetImplementation {
  /// 通用的按ID查找方法
  Selectable<Row> findById<Row>(int id) {
    // 查找ID列
    final idColumn = findIdColumn();
    if (idColumn == null) {
      throw StateError('表 ${tableName ?? 'unknown'} 没有名为 "id" 的整数列');
    }

    // 构建查询
    return select(this)..where(idColumn.equals(id));
  }
}

// 使用示例
class GenericRepository {
  final AppDatabase _db;

  Future<User?> findUserById(int id) async {
    return await _db.users.findById(id).getSingleOrNull();
  }

  Future<Post?> findPostById(int id) async {
    return await _db.posts.findById(id).getSingleOrNull();
  }

  Future<Comment?> findCommentById(int id) async {
    return await _db.comments.findById(id).getSingleOrNull();
  }
}
```

### 动态过滤器

```dart
class DynamicFilter {
  final ResultSetImplementation _table;

  DynamicFilter(this._table);

  /// 根据列名和值构建过滤条件
  Expression<bool> buildFilter(String columnName, dynamic value) {
    final column = _table.columnsByName[columnName];
    if (column == null) {
      throw ArgumentError('列 "$columnName" 不存在');
    }

    // 根据列类型和值类型构建合适的比较表达式
    if (value == null) {
      return column.isNull();
    }

    switch (column.type) {
      case ColumnType.integer:
        return (column as GeneratedColumn<int>).equals(value as int);
      case ColumnType.text:
        return (column as GeneratedColumn<String>).equals(value as String);
      case ColumnType.boolean:
        return (column as GeneratedColumn<bool>).equals(value as bool);
      case ColumnType.datetime:
        return (column as GeneratedColumn<DateTime>).equals(value as DateTime);
      case ColumnType.real:
        return (column as GeneratedColumn<double>).equals(value as double);
      default:
        throw UnsupportedError('不支持的列类型: ${column.type}');
    }
  }

  /// 构建多条件过滤
  Expression<bool> buildMultiFilter(Map<String, dynamic> filters) {
    Expression<bool>? result;

    for (final entry in filters.entries) {
      final condition = buildFilter(entry.key, entry.value);

      if (result == null) {
        result = condition;
      } else {
        result = result & condition;
      }
    }

    return result ?? const Constant(true);
  }
}

// 使用动态过滤器
class FlexibleQueryBuilder {
  final AppDatabase _db;

  Future<List<User>> findUsersWithFilters(Map<String, dynamic> filters) async {
    final filterBuilder = DynamicFilter(_db.users);
    final whereClause = filterBuilder.buildMultiFilter(filters);

    return await (_db.select(_db.users)..where(whereClause)).get();
  }
}

// 示例用法
final users = await queryBuilder.findUsersWithFilters({
  'isActive': true,
  'age': 25,
  'role': 'admin',
});
```

## 通用CRUD操作

### RawValuesInsertable

用于动态构建插入数据的对象：

```dart
class RawValuesInsertable extends Insertable<Map<String, dynamic>> {
  final Map<String, dynamic> _values;

  RawValuesInsertable(this._values);

  @override
  Map<String, Expression> toColumns(bool nullToAbsent) {
    final result = <String, Expression>{};

    for (final entry in _values.entries) {
      final value = entry.value;
      if (value == null && nullToAbsent) {
        // 跳过 null 值
        continue;
      }

      // 将值转换为表达式
      final expression = valueToExpression(value);
      result[entry.key] = expression;
    }

    return result;
  }

  Expression valueToExpression(dynamic value) {
    if (value == null) {
      return const Constant(null);
    }
    return Variable(value);
  }
}
```

### 通用更新操作

```dart
extension GenericUpdate on TableInfo {
  /// 通用更新方法
  UpdateStatement updateWhere(Expression<bool> whereClause) {
    return db.update(this)..where(whereClause);
  }

  /// 根据ID更新
  Future<bool> updateById(int id, Map<String, dynamic> values) async {
    final idColumn = findIdColumn();
    if (idColumn == null) {
      throw StateError('表没有ID列');
    }

    final insertable = RawValuesInsertable(values);
    return await (db.update(this)
      ..where(idColumn.equals(id)))
      .write(insertable);
  }
}

// 使用通用更新
class GenericUpdater {
  final AppDatabase _db;

  Future<void> updateUser(int id, Map<String, dynamic> updates) async {
    await _db.users.updateById(id, updates);
  }

  Future<void> updatePost(int id, Map<String, dynamic> updates) async {
    await _db.posts.updateById(id, updates);
  }
}
```

### 通用插入操作

```dart
extension GenericInsert on TableInfo {
  /// 通用插入方法
  Future<int> insertValues(Map<String, dynamic> values) async {
    final insertable = RawValuesInsertable(values);
    return await db.into(this).insert(insertable);
  }

  /// 插入或更新
  Future<int> upsertValues(Map<String, dynamic> values) async {
    final insertable = RawValuesInsertable(values);
    return await db.into(this).insertOnConflictUpdate(insertable);
  }
}

// 使用通用插入
class GenericInserter {
  final AppDatabase _db;

  Future<int> createUser(Map<String, dynamic> userData) async {
    // 验证必需字段
    _validateUserData(userData);
    return await _db.users.insertValues(userData);
  }

  Future<int> createOrUpdatePost(Map<String, dynamic> postData) async {
    return await _db.posts.upsertValues(postData);
  }

  void _validateUserData(Map<String, dynamic> data) {
    if (!data.containsKey('name') || data['name'] == null) {
      throw ValidationException('用户名是必需的');
    }
    if (!data.containsKey('email') || data['email'] == null) {
      throw ValidationException('邮箱是必需的');
    }
  }
}
```

## 高级自省功能

### 表关系分析

```dart
class SchemaAnalyzer {
  final AppDatabase _db;

  /// 分析表之间的外键关系
  Map<String, List<String>> analyzeRelationships() {
    final relationships = <String, List<String>>{};

    // 检查所有表的外键引用
    final tables = [_db.users, _db.posts, _db.comments];

    for (final table in tables) {
      final tableName = table.tableName ?? 'unknown';
      relationships[tableName] = [];

      // 分析每列的外键约束
      for (final column in table.columnsByName.values) {
        if (column.hasReferences) {
          final referencedTable = column.referencedTable;
          if (referencedTable != null) {
            relationships[tableName]!.add(referencedTable);
          }
        }
      }
    }

    return relationships;
  }

  /// 获取表的依赖关系图
  List<String> getDependencyOrder() {
    final relationships = analyzeRelationships();
    final visited = <String>{};
    final result = <String>[];

    void visit(String table) {
      if (visited.contains(table)) return;
      visited.add(table);

      // 先访问依赖的表
      for (final dependency in relationships[table] ?? []) {
        visit(dependency);
      }

      result.add(table);
    }

    // 访问所有表
    for (final table in relationships.keys) {
      visit(table);
    }

    return result.reversed.toList(); // 插入顺序
  }
}
```

### 动态查询构建器

```dart
class DynamicQueryBuilder {
  final AppDatabase _db;

  /// 构建动态选择查询
  Selectable buildSelectQuery(
    ResultSetImplementation table,
    Map<String, dynamic> filters, {
    List<String>? orderBy,
    bool? orderDesc,
    int? limit,
    int? offset,
  }) {
    var query = select(table);

    // 添加过滤条件
    if (filters.isNotEmpty) {
      final filterBuilder = DynamicFilter(table);
      final whereClause = filterBuilder.buildMultiFilter(filters);
      query = query..where(whereClause);
    }

    // 添加排序
    if (orderBy != null && orderBy.isNotEmpty) {
      final orderings = orderBy.map((columnName) {
        final column = table.columnsByName[columnName];
        if (column == null) {
          throw ArgumentError('列 "$columnName" 不存在');
        }

        return orderDesc == true
          ? OrderingTerm.desc(column)
          : OrderingTerm.asc(column);
      }).toList();

      query = query..orderBy(orderings);
    }

    // 添加分页
    if (limit != null) {
      query = query..limit(limit, offset: offset ?? 0);
    }

    return query;
  }

  /// 执行动态查询
  Future<List<Map<String, dynamic>>> executeDynamicQuery(
    ResultSetImplementation table,
    Map<String, dynamic> filters, {
    List<String>? orderBy,
    bool? orderDesc,
    int? limit,
    int? offset,
  }) async {
    final query = buildSelectQuery(
      table,
      filters,
      orderBy: orderBy,
      orderDesc: orderDesc,
      limit: limit,
      offset: offset,
    );

    // 获取原始行数据
    final rows = await query.get();
    return rows.map((row) => table.columnsByName.map(
      (name, column) => MapEntry(name, column.readFromRow(row)),
    )).toList();
  }
}

// 使用动态查询构建器
class ApiController {
  final DynamicQueryBuilder _queryBuilder;

  Future<List<Map<String, dynamic>>> searchUsers(Map<String, dynamic> request) async {
    return await _queryBuilder.executeDynamicQuery(
      _db.users,
      request['filters'] ?? {},
      orderBy: request['orderBy']?.cast<String>(),
      orderDesc: request['orderDesc'],
      limit: request['limit'],
      offset: request['offset'],
    );
  }
}
```

## 模式验证

### 运行时架构验证

```dart
class SchemaValidator {
  final AppDatabase _db;

  /// 验证表结构是否符合预期
  Future<List<String>> validateSchema() async {
    final errors = <String>[];

    // 验证用户表
    final userErrors = await _validateUserTable();
    errors.addAll(userErrors);

    // 验证文章表
    final postErrors = await _validatePostTable();
    errors.addAll(postErrors);

    // 验证外键约束
    final fkErrors = await _validateForeignKeys();
    errors.addAll(fkErrors);

    return errors;
  }

  Future<List<String>> _validateUserTable() async {
    final errors = <String>[];
    final table = _db.users;

    // 检查必需列
    final requiredColumns = ['id', 'name', 'email'];
    for (final colName in requiredColumns) {
      if (!table.columnsByName.containsKey(colName)) {
        errors.add('用户表缺少必需列: $colName');
      }
    }

    // 检查ID列类型
    final idColumn = table.findIdColumn();
    if (idColumn == null) {
      errors.add('用户表没有整数类型的id列');
    }

    // 检查唯一约束
    final emailColumn = table.columnsByName['email'];
    if (emailColumn == null || !emailColumn.isUnique) {
      errors.add('用户表的email列应该有唯一约束');
    }

    return errors;
  }

  Future<List<String>> _validatePostTable() async {
    final errors = <String>[];
    final table = _db.posts;

    // 检查外键
    final userIdColumn = table.columnsByName['user_id'];
    if (userIdColumn == null || !userIdColumn.hasReferences) {
      errors.add('文章表的user_id列应该引用用户表');
    }

    return errors;
  }

  Future<List<String>> _validateForeignKeys() async {
    final errors = <String>[];

    // 执行一个测试查询来检查外键约束
    try {
      await _db.customStatement('PRAGMA foreign_keys = ON;');
      await _db.customStatement('PRAGMA foreign_key_check;');
    } catch (e) {
      errors.add('外键约束检查失败: $e');
    }

    return errors;
  }
}
```

## 数据库迁移验证

### 迁移前后架构比较

```dart
class MigrationValidator {
  final AppDatabase _db;

  /// 验证迁移后的架构
  Future<List<String>> validateMigration() async {
    final errors = <String>[];

    // 检查新表是否存在
    final tables = await _getTableNames();
    final expectedTables = ['users', 'posts', 'comments'];

    for (final expectedTable in expectedTables) {
      if (!tables.contains(expectedTable)) {
        errors.add('缺少表: $expectedTable');
      }
    }

    // 检查表结构
    for (final tableName in tables) {
      final tableErrors = await _validateTableStructure(tableName);
      errors.addAll(tableErrors);
    }

    return errors;
  }

  Future<List<String>> _getTableNames() async {
    final result = await _db.customSelect('SELECT name FROM sqlite_master WHERE type="table"').get();
    return result.map((row) => row.data['name'] as String).toList();
  }

  Future<List<String>> _validateTableStructure(String tableName) async {
    final errors = <String>[];

    try {
      // 获取表信息
      final pragmaResult = await _db.customSelect('PRAGMA table_info($tableName)').get();

      if (pragmaResult.isEmpty) {
        errors.add('无法获取表 $tableName 的结构信息');
        return errors;
      }

      // 验证必需列
      final columns = pragmaResult.map((row) => row.data['name'] as String).toList();

      if (!columns.contains('id')) {
        errors.add('表 $tableName 缺少id列');
      }

      if (!columns.contains('created_at')) {
        errors.add('表 $tableName 缺少created_at列');
      }

    } catch (e) {
      errors.add('验证表 $tableName 时出错: $e');
    }

    return errors;
  }
}
```

## 总结

架构检查提供了强大的运行时自省能力：

- **表结构反射**：动态访问列信息、约束和关系
- **通用查询构建**：基于表元数据构建动态查询
- **类型安全操作**：在运行时保持类型安全保证
- **模式验证**：验证数据库架构的完整性和正确性
- **迁移支持**：验证数据库迁移的正确性

这些功能特别适用于：

- 构建通用的数据库工具
- 实现动态查询接口
- 数据库架构验证
- 开发数据库管理工具

## 扩展阅读

- [表定义详解](../docs/content/dart_api/tables.md)
- [类型转换器](../docs/content/type_converters.md)
- [数据库迁移](../docs/content/migrations/index.md)

---

*本章介绍了架构检查功能，接下来的章节将进入 SQL API 系列和高级特性。*
