# database.g.dart 详解 - 第 04 部分：触发器与自定义查询

## 触发器 (Trigger) 系统

Drift 支持数据库触发器，用于在数据变更时自动执行相关操作。生成代码包含了为全文搜索维护索引的触发器。

### 触发器定义

```dart 664:672:examples/app/lib/database/database.g.dart
  late final Trigger todosInsert = Trigger(
      'CREATE TRIGGER todos_insert AFTER INSERT ON todo_entries BEGIN INSERT INTO text_entries ("rowid", description) VALUES (new.id, new.description);END',
      'todos_insert');
  late final Trigger todosDelete = Trigger(
      'CREATE TRIGGER todos_delete AFTER DELETE ON todo_entries BEGIN INSERT INTO text_entries (text_entries, "rowid", description) VALUES (\'delete\', old.id, old.description);END',
      'todos_delete');
  late final Trigger todosUpdate = Trigger(
      'CREATE TRIGGER todos_update AFTER UPDATE ON todo_entries BEGIN INSERT INTO text_entries (text_entries, "rowid", description) VALUES (\'delete\', new.id, new.description);INSERT INTO text_entries ("rowid", description) VALUES (new.id, new.description);END',
      'todos_update');
```

### 触发器功能详解

#### INSERT 触发器 (todos_insert)

```sql
CREATE TRIGGER todos_insert AFTER INSERT ON todo_entries
BEGIN
  INSERT INTO text_entries ("rowid", description)
  VALUES (new.id, new.description);
END
```

**功能**：

- **触发时机**: 在 `todo_entries` 表插入新记录后执行
- **操作**: 将新记录的 `id` 和 `description` 插入到 `text_entries` 全文搜索表
- **用途**: 保持全文搜索索引与主表同步

#### DELETE 触发器 (todos_delete)

```sql
CREATE TRIGGER todos_delete AFTER DELETE ON todo_entries
BEGIN
  INSERT INTO text_entries (text_entries, "rowid", description)
  VALUES ('delete', old.id, old.description);
END
```

**功能**：

- **触发时机**: 在 `todo_entries` 表删除记录后执行
- **操作**: 在全文搜索表中标记删除操作（SQLite FTS5 的删除语法）
- **用途**: 从全文搜索索引中移除已删除的记录

#### UPDATE 触发器 (todos_update)

```sql
CREATE TRIGGER todos_update AFTER UPDATE ON todo_entries
BEGIN
  INSERT INTO text_entries (text_entries, "rowid", description)
  VALUES ('delete', new.id, new.description);
  INSERT INTO text_entries ("rowid", description)
  VALUES (new.id, new.description);
END
```

**功能**：

- **触发时机**: 在 `todo_entries` 表更新记录后执行
- **操作**: 先标记旧记录为删除，然后插入新记录
- **用途**: 更新全文搜索索引以反映最新的描述内容

## 自定义查询 (Custom Queries)

Drift 支持通过 `customSelect` 方法定义复杂的 SQL 查询，这些查询会被编译时验证并生成类型安全的接口。

### 分类统计查询 (_categoriesWithCount)

```dart 673:687:examples/app/lib/database/database.g.dart
  Selectable<CategoriesWithCountResult> _categoriesWithCount() {
    return customSelect(
        'SELECT c.*, (SELECT COUNT(*) FROM todo_entries WHERE category = c.id) AS amount FROM categories AS c UNION ALL SELECT NULL, NULL, NULL, (SELECT COUNT(*) FROM todo_entries WHERE category IS NULL)',
        variables: [],
        readsFrom: {
          todoEntries,
          categories,
        }).map((QueryRow row) => CategoriesWithCountResult(
          id: row.readNullable<int>('id'),
          name: row.readNullable<String>('name'),
          color: NullAwareTypeConverter.wrapFromSql(
              $CategoriesTable.$convertercolor, row.readNullable<int>('color')),
          amount: row.read<int>('amount'),
        ));
  }
```

**查询分析**：

```sql
SELECT c.*, (SELECT COUNT(*) FROM todo_entries WHERE category = c.id) AS amount
FROM categories AS c
UNION ALL
SELECT NULL, NULL, NULL, (SELECT COUNT(*) FROM todo_entries WHERE category IS NULL)
```

**功能**：

- **主查询**: 为每个分类统计关联的待办事项数量
- **UNION ALL**: 添加一个额外的行统计未分类的待办事项
- **子查询**: 使用相关子查询计算每个分类的计数
- **NULL 处理**: 使用 `readNullable` 处理可能为 NULL 的字段

### 结果映射

```dart 680:686:examples/app/lib/database/database.g.dart
        }).map((QueryRow row) => CategoriesWithCountResult(
          id: row.readNullable<int>('id'),
          name: row.readNullable<String>('name'),
          color: NullAwareTypeConverter.wrapFromSql(
              $CategoriesTable.$convertercolor, row.readNullable<int>('color')),
          amount: row.read<int>('amount'),
        ));
```

**映射特性**：

- **NullAwareTypeConverter**: 安全处理可空字段的类型转换
- **QueryRow**: 提供类型安全的数据读取方法
- **自定义结果类型**: `CategoriesWithCountResult` 封装查询结果

### 全文搜索查询 (_search)

```dart 689:703:examples/app/lib/database/database.g.dart
  Selectable<SearchResult> _search(String query) {
    return customSelect(
        'SELECT"todos"."id" AS "nested_0.id", "todos"."description" AS "nested_0.description", "todos"."category" AS "nested_0.category", "todos"."due_date" AS "nested_0.due_date","cat"."id" AS "nested_1.id", "cat"."name" AS "nested_1.name", "cat"."color" AS "nested_1.color" FROM text_entries INNER JOIN todo_entries AS todos ON todos.id = text_entries."rowid" LEFT OUTER JOIN categories AS cat ON cat.id = todos.category WHERE text_entries MATCH ?1 ORDER BY rank',
        variables: [
          Variable<String>(query)
        ],
        readsFrom: {
          textEntries,
          todoEntries,
          categories,
        }).asyncMap((QueryRow row) async => SearchResult(
          todos: await todoEntries.mapFromRow(row, tablePrefix: 'nested_0'),
          cat: await categories.mapFromRowOrNull(row, tablePrefix: 'nested_1'),
        ));
  }
```

**查询分析**：

```sql
SELECT
  "todos"."id" AS "nested_0.id",
  "todos"."description" AS "nested_0.description",
  "todos"."category" AS "nested_0.category",
  "todos"."due_date" AS "nested_0.due_date",
  "cat"."id" AS "nested_1.id",
  "cat"."name" AS "nested_1.name",
  "cat"."color" AS "nested_1.color"
FROM text_entries
INNER JOIN todo_entries AS todos ON todos.id = text_entries."rowid"
LEFT OUTER JOIN categories AS cat ON cat.id = todos.category
WHERE text_entries MATCH ?1
ORDER BY rank
```

**搜索机制**：

- **FTS5 MATCH**: 使用全文搜索语法匹配查询
- **表别名**: 使用 `nested_0` 和 `nested_1` 区分不同表的字段
- **LEFT JOIN**: 可选地包含分类信息
- **ORDER BY rank**: 按相关性排序结果

### 异步映射 (asyncMap)

```dart 698:702:examples/app/lib/database/database.g.dart
        }).asyncMap((QueryRow row) async => SearchResult(
          todos: await todoEntries.mapFromRow(row, tablePrefix: 'nested_0'),
          cat: await categories.mapFromRowOrNull(row, tablePrefix: 'nested_1'),
        ));
```

**异步映射特性**：

- **mapFromRow**: 使用表的 `map` 方法从行数据创建对象
- **mapFromRowOrNull**: 处理可能为 NULL 的关联数据
- **表前缀**: 使用别名区分多表查询中的字段
- **类型安全**: 编译时确保映射正确性

## 流更新规则 (StreamQueryUpdateRules)

流查询更新规则定义了数据变更时哪些查询的流需要被更新。

```dart 718:742:examples/app/lib/database/database.g.dart
  @override
  StreamQueryUpdateRules get streamUpdateRules => const StreamQueryUpdateRules(
        [
          WritePropagation(
            on: TableUpdateQuery.onTableName('todo_entries',
                limitUpdateKind: UpdateKind.insert),
            result: [
              TableUpdate('text_entries', kind: UpdateKind.insert),
            ],
          ),
          WritePropagation(
            on: TableUpdateQuery.onTableName('todo_entries',
                limitUpdateKind: UpdateKind.delete),
            result: [
              TableUpdate('text_entries', kind: UpdateKind.insert),
            ],
          ),
          WritePropagation(
            on: TableUpdateQuery.onTableName('todo_entries',
                limitUpdateKind: UpdateKind.update),
            result: [
              TableUpdate('text_entries', kind: UpdateKind.insert),
            ],
          ),
        ],
      );
```

### 更新传播规则

**规则说明**：

- **触发条件**: 当 `todo_entries` 表发生插入、删除或更新时
- **传播结果**: 通知 `text_entries` 表的监听器有数据变更
- **UpdateKind**: 区分不同类型的更新操作

**设计目的**：

- **流一致性**: 确保全文搜索结果的流在数据变更时正确更新
- **性能优化**: 只在必要时触发流重新计算
- **依赖关系**: 明确表达表间的依赖关系

## 全文搜索 (FTS5) 集成

### FTS5 虚拟表配置

```dart 544:547:examples/app/lib/database/database.g.dart
  @override
  bool get dontWriteConstraints => true;
  @override
  String get moduleAndArgs =>
      'fts5(description, content=todo_entries, content_rowid=id)';
```

**配置参数**：

- **description**: 要索引的字段
- **content**: 内容来源表
- **content_rowid**: 关联的行 ID 字段

### 搜索结果类型

```dart 1347:1354:examples/app/lib/database/database.g.dart
class SearchResult {
  final TodoEntry todos;
  final Category? cat;
  SearchResult({
    required this.todos,
    this.cat,
  });
}
```

**结果结构**：

- **todos**: 匹配的待办事项（必填）
- **cat**: 关联的分类信息（可选）

## 使用示例

### 分类统计查询

```dart
// 获取所有分类及其待办事项数量
final results = await db._categoriesWithCount().get();
for (final result in results) {
  if (result.id != null) {
    print('Category ${result.name}: ${result.amount} todos');
  } else {
    print('Uncategorized: ${result.amount} todos');
  }
}
```

### 全文搜索

```dart
// 搜索包含"meeting"的待办事项
final searchResults = await db._search('meeting').get();
for (final result in searchResults) {
  print('Found: ${result.todos.description}');
  if (result.cat != null) {
    print('  Category: ${result.cat!.name}');
  }
}
```

## 架构优势

1. **自动化索引维护**: 触发器自动保持搜索索引同步
2. **类型安全查询**: 自定义查询提供编译时类型检查
3. **高效搜索**: FTS5 提供高性能全文搜索能力
4. **实时更新**: 流规则确保 UI 在数据变更时自动更新
5. **复杂查询支持**: `customSelect` 支持任意复杂度的 SQL 查询

下一部分将介绍类型转换器和其他生成工具的实现细节。
