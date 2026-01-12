# database.g.dart 详解 - 第 03 部分：Companion、管理器与预取

## Companion 类详解

Companion 类是 Drift 生成的辅助类，用于处理数据库的插入和更新操作。它们提供了更灵活的数据操作方式，支持部分字段更新和空值处理。

### CategoriesCompanion 示例

```dart 157:218:examples/app/lib/database/database.g.dart
class CategoriesCompanion extends UpdateCompanion<Category> {
  final Value<int> id;
  final Value<String> name;
  final Value<Color> color;
  const CategoriesCompanion({
    this.id = const Value.absent(),
    this.name = const Value.absent(),
    this.color = const Value.absent(),
  });
  CategoriesCompanion.insert({
    this.id = const Value.absent(),
    required String name,
    required Color color,
  })  : name = Value(name),
        color = Value(color);
  static Insertable<Category> custom({
    Expression<int>? id,
    Expression<String>? name,
    Expression<int>? color,
  }) {
    return RawValuesInsertable({
      if (id != null) 'id': id,
      if (name != null) 'name': name,
      if (color != null) 'color': color,
    });
  }
```

**核心特性**：

- **Value<T\> 类型**: 使用 `Value` 包装器表示字段状态（存在、缺失、null）
- **insert 构造器**: 提供便捷的插入构造器，只需要必填字段
- **custom 方法**: 支持使用 SQL 表达式进行高级插入
- **copyWith 方法**: 支持创建修改后的伴随对象副本

### Value<T\> 状态系统

```dart
// 三种状态
const Value.absent()     // 字段未提供（更新时不修改）
Value(null)             // 字段显式设置为 null
Value(someValue)        // 字段设置为具体值
```

这种设计允许：

- **部分更新**: 只更新提供的字段
- **空值区分**: 区分"未设置"和"设置为 null"
- **类型安全**: 编译时确保字段类型正确

## 表管理器 (TableManager) 架构

表管理器提供了类型安全的查询构建 API，避免手动编写 SQL 字符串。

### 基本结构

```dart 877:950:examples/app/lib/database/database.g.dart
class $$CategoriesTableTableManager extends RootTableManager<
    _$AppDatabase,
    $CategoriesTable,
    Category,
    $$CategoriesTableFilterComposer,
    $$CategoriesTableOrderingComposer,
    $$CategoriesTableAnnotationComposer,
    $$CategoriesTableCreateCompanionBuilder,
    $$CategoriesTableUpdateCompanionBuilder,
    (Category, $$CategoriesTableReferences),
    Category,
    PrefetchHooks Function({bool todoEntriesRefs})> {
```

**泛型参数含义**：

- `_$_AppDatabase`: 数据库类型
- `$CategoriesTable`: 表实现类
- `Category`: 数据类
- `*Composer`: 各种查询构建器
- `*Builder`: 伴随对象构建器
- `(Category, $$CategoriesTableReferences)`: 查询结果类型（包含引用）
- `PrefetchHooks Function({bool todoEntriesRefs})`: 预取钩子

### 过滤器构建器 (FilterComposer)

```dart 776:816:examples/app/lib/database/database.g.dart
class $$CategoriesTableFilterComposer
    extends Composer<_$AppDatabase, $CategoriesTable> {
  $$CategoriesTableFilterComposer({
    required super.$db,
    required super.$table,
    super.joinBuilder,
    super.$addJoinBuilderToRootComposer,
    super.$removeJoinBuilderFromRootComposer,
  });
  ColumnFilters<int> get id => $composableBuilder(
      column: $table.id, builder: (column) => ColumnFilters(column));

  ColumnFilters<String> get name => $composableBuilder(
      column: $table.name, builder: (column) => ColumnFilters(column));

  ColumnWithTypeConverterFilters<Color, Color, int> get color =>
      $composableBuilder(
          column: $table.color,
          builder: (column) => ColumnWithTypeConverterFilters(column));
```

**过滤器类型**：

- **ColumnFilters**: 基础列过滤器（等于、大于、小于等）
- **ColumnWithTypeConverterFilters**: 支持类型转换器的过滤器

### 关联查询支持

```dart 796:815:examples/app/lib/database/database.g.dart
  Expression<bool> todoEntriesRefs(
      Expression<bool> Function($$TodoEntriesTableFilterComposer f) f) {
    final $$TodoEntriesTableFilterComposer composer = $composerBuilder(
        composer: this,
        getCurrentColumn: (t) => t.id,
        referencedTable: $db.todoEntries,
        getReferencedColumn: (t) => t.category,
        builder: (joinBuilder,
                {$addJoinBuilderToRootComposer,
                $removeJoinBuilderFromRootComposer}) =>
            $$TodoEntriesTableFilterComposer(
              $db: $db,
              $table: $db.todoEntries,
              $addJoinBuilderToRootComposer: $addJoinBuilderToRootComposer,
              joinBuilder: joinBuilder,
              $removeJoinBuilderFromRootComposer:
                  $removeJoinBuilderFromRootComposer,
            ));
    return f(composer);
  }
```

**关联查询特性**：

- **自动 JOIN**: 基于外键关系自动生成 JOIN 条件
- **嵌套过滤**: 支持在关联表上应用过滤条件
- **类型安全**: 编译时确保关联关系正确

## 预取 (Prefetch) 机制

预取允许在单个查询中加载关联数据，避免 N+1 查询问题。

### 预取钩子配置

```dart 925:948:examples/app/lib/database/database.g.dart
          prefetchHooksCallback: ({todoEntriesRefs = false}) {
            return PrefetchHooks(
              db: db,
              explicitlyWatchedTables: [if (todoEntriesRefs) db.todoEntries],
              addJoins: null,
              getPrefetchedDataCallback: (items) async {
                return [
                  if (todoEntriesRefs)
                    await $_getPrefetchedData<Category, $CategoriesTable,
                            TodoEntry>(
                        currentTable: table,
                        referencedTable: $$CategoriesTableReferences
                            ._todoEntriesRefsTable(db),
                        managerFromTypedResult: (p0) =>
                            $$CategoriesTableReferences(db, table, p0)
                                .todoEntriesRefs,
                        referencedItemsForCurrentItem: (item,
                                referencedItems) =>
                            referencedItems.where((e) => e.category == item.id),
                        typedResults: items)
                ];
              },
            );
          },
```

**预取参数**：

- **explicitlyWatchedTables**: 需要监听变更的关联表
- **addJoins**: 添加必要的 JOIN 子句
- **getPrefetchedDataCallback**: 计算预取数据的回调函数

### 引用系统 (BaseReferences)

```dart 756:774:examples/app/lib/database/database.g.dart
final class $$CategoriesTableReferences
    extends BaseReferences<_$AppDatabase, $CategoriesTable, Category> {
  $$CategoriesTableReferences(super.$_db, super.$_table, super.$_typedResult);

  static MultiTypedResultKey<$TodoEntriesTable, List<TodoEntry>>
      _todoEntriesRefsTable(_$AppDatabase db) => MultiTypedResultKey.fromTable(
          db.todoEntries,
          aliasName:
              $_aliasNameGenerator(db.categories.id, db.todoEntries.category));

  $$TodoEntriesTableProcessedTableManager get todoEntriesRefs {
    final manager = $$TodoEntriesTableTableManager($_db, $_db.todoEntries)
        .filter((f) => f.category.id.sqlEquals($_itemColumn<int>('id')!));

    final cache = $_typedResult.readTableOrNull(_todoEntriesRefsTable($_db));
    return ProcessedTableManager(
        manager.$state.copyWith(prefetchedData: cache));
  }
}
```

**引用访问器**：

- **自动过滤**: 只返回与当前项目关联的记录
- **缓存支持**: 使用预取缓存避免重复查询
- **类型安全**: 确保关联数据类型正确

## 数据库管理器

```dart 1323:1332:examples/app/lib/database/database.g.dart
class $AppDatabaseManager {
  final _$AppDatabase _db;
  $AppDatabaseManager(this._db);
  $$CategoriesTableTableManager get categories =>
      $$CategoriesTableTableManager(_db, _db.categories);
  $$TodoEntriesTableTableManager get todoEntries =>
      $$TodoEntriesTableTableManager(_db, _db.todoEntries);
  $TextEntriesTableManager get textEntries =>
      $TextEntriesTableManager(_db, _db.textEntries);
}
```

**统一访问点**：

- **类型安全**: 提供对所有表管理器的类型安全访问
- **一致性**: 统一的 API 设计模式
- **扩展性**: 易于添加新的表管理器

## 使用模式示例

### 基本查询

```dart
// 过滤查询
final categories = await db.managers.categories
  .filter((f) => f.name.contains('work'))
  .get();

// 排序查询
final sortedTodos = await db.managers.todoEntries
  .filter((f) => f.category.isNotNull())
  .orderBy((o) => o.dueDate.asc())
  .get();
```

### 关联查询与预取

```dart
// 预取关联数据
final categoriesWithTodos = await db.managers.categories
  .filter((f) => f.name.isNotNull())
  .get(prefetchHooks: (p) => p(todoEntriesRefs: true));

// 访问预取的数据
for (final (category, refs) in categoriesWithTodos) {
  print('Category: ${category.name}');
  for (final todo in refs.todoEntriesRefs) {
    print('  Todo: ${todo.description}');
  }
}
```

### 插入与更新

```dart
// 使用 Companion 插入
await db.managers.categories.create((o) => o(
  name: 'Work',
  color: Colors.blue,
));

// 部分更新
await db.managers.categories.replaceOne(
  CategoriesCompanion(name: Value('Personal')),
  where: (f) => f.id.equals(1),
);
```

## 设计优势

1. **类型安全**: 编译时检查查询正确性
2. **流式 API**: 直观的查询构建语法
3. **性能优化**: 智能预取减少数据库查询
4. **代码生成**: 自动生成重复的样板代码
5. **关联处理**: 自动处理表间关系和 JOIN

下一部分将介绍触发器和自定义查询的实现机制。
