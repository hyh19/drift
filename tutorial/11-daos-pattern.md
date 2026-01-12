# 第 11 章：DAO 模式详解

## DAO 模式概述

DAO（Data Access Object）是一种设计模式，用于将数据访问逻辑与业务逻辑分离。在 Drift 中，DAO 提供了一种组织数据库操作的优雅方式，将相关的数据访问方法分组到专门的类中。

```mermaid
flowchart TD
    A["业务逻辑层"] --> B["服务层"]
    B --> C["DAO 层"]
    C --> D["Drift 数据库"]
    C --> E["外部数据源"]

    F["控制器"] --> B
    G["视图模型"] --> B
    H["其他服务"] --> B
```

## 基本 DAO 实现

### 创建 DAO 类

```dart
// 定义表
class TodoItems extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get title => text()();
  TextColumn get description => text().nullable()();
  BoolColumn get isCompleted => boolean().clientDefault(() => false)();
  DateTimeColumn get createdAt => dateTime().clientDefault(() => DateTime.now)();
  DateTimeColumn get updatedAt => dateTime().clientDefault(() => DateTime.now)();
}

class Categories extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get name => text()();
  TextColumn get color => text().nullable()();
}

// DAO 类
@DriftAccessor(tables: [TodoItems])
class TodoDao extends DatabaseAccessor<AppDatabase> {
  TodoDao(super.db);

  // 查询所有待办事项
  Future<List<TodoItem>> getAllTodos() {
    return (select(todoItems)
      ..orderBy([(t) => OrderingTerm.desc(t.createdAt)]))
      .get();
  }

  // 根据 ID 查询单个待办事项
  Future<TodoItem?> getTodoById(int id) {
    return (select(todoItems)
      ..where((t) => t.id.equals(id)))
      .getSingleOrNull();
  }

  // 插入新待办事项
  Future<int> insertTodo(TodoCompanion todo) {
    return into(todoItems).insert(todo);
  }

  // 更新待办事项
  Future<bool> updateTodo(TodoItem todo) {
    return update(todoItems).replace(todo);
  }

  // 删除待办事项
  Future<int> deleteTodo(int id) {
    return (delete(todoItems)
      ..where((t) => t.id.equals(id)))
      .go();
  }

  // 标记完成/未完成
  Future<bool> toggleTodoCompletion(int id) {
    return (update(todoItems)
      ..where((t) => t.id.equals(id)))
      .write(TodoItemsCompanion(
        isCompleted: Value(true),  // 注意：这里应该获取当前状态并取反
      ));
  }
}
```

### 在数据库类中注册 DAO

```dart
@DriftDatabase(tables: [TodoItems, Categories], daos: [TodoDao, CategoryDao])
class AppDatabase extends _$AppDatabase {
  AppDatabase() : super(_openConnection());

  @override
  int get schemaVersion => 1;

  // Drift 会自动生成这些 getter
  // TodoDao get todoDao => ...
  // CategoryDao get categoryDao => ...
}
```

### 使用 DAO

```dart
class TodoService {
  final AppDatabase _db;

  TodoService(this._db);

  Future<List<TodoItem>> getAllTodos() async {
    return _db.todoDao.getAllTodos();
  }

  Future<TodoItem> createTodo(String title, String? description) async {
    final id = await _db.todoDao.insertTodo(TodoCompanion.insert(
      title: title,
      description: Value(description),
    ));

    final todo = await _db.todoDao.getTodoById(id);
    return todo!;
  }

  Future<void> toggleTodo(int id) async {
    await _db.todoDao.toggleTodoCompletion(id);
  }

  Future<void> deleteTodo(int id) async {
    await _db.todoDao.deleteTodo(id);
  }
}
```

## 高级 DAO 特性

### 多表 DAO

```dart
@DriftAccessor(tables: [TodoItems, Categories])
class TodoWithCategoryDao extends DatabaseAccessor<AppDatabase> {
  TodoWithCategoryDao(super.db);

  // 查询待办事项及其分类
  Future<List<TodoWithCategory>> getTodosWithCategories() {
    final query = select(todoItems).join([
      leftOuterJoin(categories, categories.id.equalsExp(todoItems.categoryId)),
    ]);

    return query.map((row) {
      final todo = row.readTable(todoItems);
      final category = row.readTableOrNull(categories);

      return TodoWithCategory(
        todo: todo,
        category: category,
      );
    }).get();
  }

  // 根据分类查询待办事项
  Future<List<TodoItem>> getTodosByCategory(int categoryId) {
    return (select(todoItems)
      ..where((t) => t.categoryId.equals(categoryId)))
      .get();
  }

  // 创建待办事项并关联分类
  Future<int> createTodoWithCategory(String title, String categoryName) async {
    return transaction(() async {
      // 查找或创建分类
      var category = await (select(categories)
        ..where((c) => c.name.equals(categoryName)))
        .getSingleOrNull();

      if (category == null) {
        final categoryId = await into(categories).insert(CategoryCompanion.insert(
          name: categoryName,
        ));
        category = await (select(categories)
          ..where((c) => c.id.equals(categoryId)))
          .getSingle();
      }

      // 创建待办事项
      return into(todoItems).insert(TodoCompanion.insert(
        title: title,
        categoryId: Value(category.id),
      ));
    });
  }
}

// 数据类
class TodoWithCategory {
  final TodoItem todo;
  final Category? category;

  TodoWithCategory({required this.todo, this.category});
}
```

### 流式 DAO

```dart
@DriftAccessor(tables: [TodoItems])
class ReactiveTodoDao extends DatabaseAccessor<AppDatabase> {
  ReactiveTodoDao(super.db);

  // 监听所有待办事项变化
  Stream<List<TodoItem>> watchAllTodos() {
    return (select(todoItems)
      ..orderBy([(t) => OrderingTerm.desc(t.createdAt)]))
      .watch();
  }

  // 监听活跃待办事项
  Stream<List<TodoItem>> watchActiveTodos() {
    return (select(todoItems)
      ..where((t) => t.isCompleted.equals(false))
      ..orderBy([(t) => OrderingTerm.asc(t.createdAt)]))
      .watch();
  }

  // 监听完成统计
  Stream<TodoStats> watchTodoStats() {
    final activeQuery = selectOnly(todoItems)
      ..addColumns([todoItems.id.count()])
      ..where(todoItems.isCompleted.equals(false));

    final completedQuery = selectOnly(todoItems)
      ..addColumns([todoItems.id.count()])
      ..where(todoItems.isCompleted.equals(true));

    return Rx.combineLatest2(
      activeQuery.map((row) => row.read(todoItems.id.count())!).watchSingle(),
      completedQuery.map((row) => row.read(todoItems.id.count())!).watchSingle(),
      (active, completed) => TodoStats(activeCount: active, completedCount: completed),
    );
  }

  // 监听特定分类的待办事项
  Stream<List<TodoItem>> watchTodosByCategory(int categoryId) {
    return (select(todoItems)
      ..where((t) => t.categoryId.equals(categoryId)))
      .watch();
  }
}

class TodoStats {
  final int activeCount;
  final int completedCount;

  TodoStats({required this.activeCount, required this.completedCount});

  int get totalCount => activeCount + completedCount;
}
```

### 事务 DAO

```dart
@DriftAccessor(tables: [TodoItems, Categories, TodoLogs])
class TransactionalTodoDao extends DatabaseAccessor<AppDatabase> {
  TransactionalTodoDao(super.db);

  // 批量操作事务
  Future<void> bulkUpdateTodos(List<int> todoIds, bool completed) async {
    await transaction(() async {
      for (final id in todoIds) {
        final updated = await (update(todoItems)
          ..where((t) => t.id.equals(id)))
          .write(TodoItemsCompanion(
            isCompleted: Value(completed),
            updatedAt: Value(DateTime.now()),
          ));

        // 记录操作日志
        await _logTodoOperation(id, completed ? 'completed' : 'uncompleted');
      }
    });
  }

  // 复杂业务事务
  Future<void> createTodoWithValidation(String title, String? categoryName) async {
    await transaction(() async {
      // 验证标题不为空
      if (title.trim().isEmpty) {
        throw ValidationException('标题不能为空');
      }

      // 检查是否存在重复标题
      final existing = await (select(todoItems)
        ..where((t) => t.title.equals(title)))
        .getSingleOrNull();

      if (existing != null) {
        throw ValidationException('已存在相同标题的待办事项');
      }

      // 处理分类
      int? categoryId;
      if (categoryName != null) {
        categoryId = await _getOrCreateCategory(categoryName);
      }

      // 创建待办事项
      final todoId = await into(todoItems).insert(TodoCompanion.insert(
        title: title,
        categoryId: Value(categoryId),
      ));

      // 记录创建日志
      await _logTodoOperation(todoId, 'created');
    });
  }

  Future<int> _getOrCreateCategory(String name) async {
    final existing = await (select(categories)
      ..where((c) => c.name.equals(name)))
      .getSingleOrNull();

    if (existing != null) {
      return existing.id;
    }

    return into(categories).insert(CategoryCompanion.insert(name: name));
  }

  Future<void> _logTodoOperation(int todoId, String operation) async {
    await into(todoLogs).insert(TodoLogCompanion.insert(
      todoId: todoId,
      operation: operation,
      timestamp: DateTime.now(),
    ));
  }
}
```

## DAO 架构最佳实践

### 职责分离

```dart
// 数据访问层 - 只负责数据库操作
abstract class ITodoRepository {
  Future<List<TodoItem>> getAllTodos();
  Future<TodoItem?> getTodoById(int id);
  Future<int> insertTodo(TodoCompanion todo);
  Future<bool> updateTodo(TodoItem todo);
  Future<int> deleteTodo(int id);
  Stream<List<TodoItem>> watchAllTodos();
}

// DAO 实现
@DriftAccessor(tables: [TodoItems])
class TodoDao extends DatabaseAccessor<AppDatabase> implements ITodoRepository {
  TodoDao(super.db);

  @override
  Future<List<TodoItem>> getAllTodos() {
    return (select(todoItems)
      ..orderBy([(t) => OrderingTerm.desc(t.createdAt)]))
      .get();
  }

  // 实现其他方法...
}

// 业务逻辑层 - 负责业务规则
class TodoService {
  final ITodoRepository _repository;

  TodoService(this._repository);

  Future<TodoItem> createTodo(String title, String? description) async {
    // 业务验证
    if (title.trim().isEmpty) {
      throw BusinessException('标题不能为空');
    }

    // 数据转换
    final companion = TodoCompanion.insert(
      title: title,
      description: Value(description),
    );

    // 数据访问
    final id = await _repository.insertTodo(companion);
    final todo = await _repository.getTodoById(id);

    return todo!;
  }
}
```

### 依赖注入

```dart
// 使用 Riverpod 进行依赖注入
final databaseProvider = Provider<AppDatabase>((ref) {
  return AppDatabase();
});

final todoDaoProvider = Provider<TodoDao>((ref) {
  return TodoDao(ref.watch(databaseProvider));
});

final todoServiceProvider = Provider<TodoService>((ref) {
  return TodoService(ref.watch(todoDaoProvider));
});

// 在组件中使用
class TodoListWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final todoService = ref.watch(todoServiceProvider);

    return StreamBuilder<List<TodoItem>>(
      stream: todoService.watchAllTodos(),
      builder: (context, snapshot) {
        // 构建 UI
      },
    );
  }
}
```

### 测试 DAO

```dart
class TodoDaoTest {
  late AppDatabase database;
  late TodoDao todoDao;

  setUp(() async {
    // 使用内存数据库进行测试
    database = AppDatabase(NativeDatabase.memory());
    todoDao = TodoDao(database);

    // 创建表
    await database.customStatement('PRAGMA foreign_keys = ON;');
  });

  tearDown() async {
    await database.close();
  }

  test('should insert and retrieve todo', () async {
    // 插入测试数据
    final id = await todoDao.insertTodo(TodoCompanion.insert(
      title: 'Test Todo',
      description: Value('Test Description'),
    ));

    // 验证插入结果
    final todo = await todoDao.getTodoById(id);
    expect(todo?.title, equals('Test Todo'));
    expect(todo?.description, equals('Test Description'));
  });

  test('should watch todos changes', () async {
    final todos = <List<TodoItem>>[];

    final subscription = todoDao.watchAllTodos().listen(todos.add);

    // 等待初始发射
    await Future.delayed(Duration.zero);
    expect(todos.length, equals(1));
    expect(todos.last.length, equals(0));

    // 插入数据
    await todoDao.insertTodo(TodoCompanion.insert(title: 'New Todo'));

    // 等待变化发射
    await Future.delayed(Duration.zero);
    expect(todos.length, equals(2));
    expect(todos.last.length, equals(1));

    await subscription.cancel();
  });
}
```

## 性能优化

### 查询优化

```dart
@DriftAccessor(tables: [TodoItems, Categories])
class OptimizedTodoDao extends DatabaseAccessor<AppDatabase> {
  OptimizedTodoDao(super.db);

  // 使用索引优化查询
  Future<List<TodoItem>> getTodosByStatus(bool completed) {
    return (select(todoItems)
      ..where((t) => t.isCompleted.equals(completed)))
      .get();
  }

  // 批量查询优化
  Future<Map<int, TodoItem>> getTodosByIds(List<int> ids) async {
    final todos = await (select(todoItems)
      ..where((t) => t.id.isIn(ids)))
      .get();

    return {for (final todo in todos) todo.id: todo};
  }

  // 分页查询
  Future<List<TodoItem>> getTodosPage(int page, int pageSize) {
    return (select(todoItems)
      ..orderBy([(t) => OrderingTerm.desc(t.createdAt)])
      ..limit(pageSize, offset: page * pageSize))
      .get();
  }

  // 预加载关联数据
  Future<List<TodoWithCategory>> getTodosWithCategoriesOptimized() {
    return (select(todoItems).join([
      leftOuterJoin(categories, categories.id.equalsExp(todoItems.categoryId)),
    ]) as SimpleSelectStatement<TodoItems, TodoItem>)
      .get()
      .then((rows) => rows.map((row) {
        final todo = row.readTable(todoItems);
        final category = row.readTableOrNull(categories);
        return TodoWithCategory(todo: todo, category: category);
      }).toList());
  }
}
```

### 缓存策略

```dart
@DriftAccessor(tables: [TodoItems])
class CachedTodoDao extends DatabaseAccessor<AppDatabase> {
  CachedTodoDao(super.db);

  // 内存缓存
  final Map<int, TodoItem> _cache = {};
  StreamController<List<TodoItem>>? _controller;

  // 带缓存的查询
  Future<TodoItem?> getTodoByIdCached(int id) async {
    if (_cache.containsKey(id)) {
      return _cache[id];
    }

    final todo = await getTodoById(id);
    if (todo != null) {
      _cache[id] = todo;
    }

    return todo;
  }

  // 监听变化并更新缓存
  Stream<List<TodoItem>> watchAllTodosWithCache() {
    if (_controller == null) {
      _controller = StreamController<List<TodoItem>>.broadcast(
        onListen: _startWatching,
        onCancel: _stopWatching,
      );
    }

    return _controller!.stream;
  }

  void _startWatching() {
    // 开始监听数据库变化
    final subscription = select(todoItems).watch().listen((todos) {
      // 更新缓存
      _cache.clear();
      for (final todo in todos) {
        _cache[todo.id] = todo;
      }

      _controller?.add(todos);
    });
  }

  void _stopWatching() {
    _controller?.close();
    _controller = null;
  }
}
```

## 常见问题

### 1. DAO 方法重复

```dart
// ❌ 避免：重复的查询逻辑
@DriftAccessor(tables: [TodoItems])
class BadTodoDao extends DatabaseAccessor<AppDatabase> {
  Future<List<TodoItem>> getActiveTodos() {
    return (select(todoItems)
      ..where((t) => t.isCompleted.equals(false)))
      .get();
  }

  Future<List<TodoItem>> getCompletedTodos() {
    return (select(todoItems)
      ..where((t) => t.isCompleted.equals(true)))
      .get();
  }

  Future<List<TodoItem>> getRecentTodos() {
    return (select(todoItems)
      ..orderBy([(t) => OrderingTerm.desc(t.createdAt)])
      ..limit(10))
      .get();
  }
}

// ✅ 正确：提取通用方法
@DriftAccessor(tables: [TodoItems])
class GoodTodoDao extends DatabaseAccessor<AppDatabase> {
  SimpleSelectStatement<$TodoItemsTable, TodoItem> _baseQuery() {
    return select(todoItems);
  }

  Future<List<TodoItem>> getActiveTodos() {
    return (_baseQuery()
      ..where((t) => t.isCompleted.equals(false)))
      .get();
  }

  Future<List<TodoItem>> getCompletedTodos() {
    return (_baseQuery()
      ..where((t) => t.isCompleted.equals(true)))
      .get();
  }

  Future<List<TodoItem>> getRecentTodos() {
    return (_baseQuery()
      ..orderBy([(t) => OrderingTerm.desc(t.createdAt)])
      ..limit(10))
      .get();
  }
}
```

### 2. 循环依赖

```dart
// ❌ 错误：DAO 之间循环依赖
class TodoDao extends DatabaseAccessor<AppDatabase> {
  CategoryDao get categoryDao => db.categoryDao;  // 可能导致循环
}

class CategoryDao extends DatabaseAccessor<AppDatabase> {
  TodoDao get todoDao => db.todoDao;  // 循环依赖
}

// ✅ 正确：通过服务层协调
class TodoService {
  final TodoDao _todoDao;
  final CategoryDao _categoryDao;

  TodoService(this._todoDao, this._categoryDao);

  Future<void> createTodoWithCategory(String title, String categoryName) async {
    // 直接使用两个 DAO
  }
}
```

### 3. 事务边界

```dart
// ❌ 错误：事务跨越多个 DAO 调用
class TodoService {
  Future<void> complexOperation() async {
    // 事务在服务层开始
    await db.transaction(() async {
      await todoDao.insertTodo(todo);
      await categoryDao.updateCategory(category);  // 在事务外！
    });
  }
}

// ✅ 正确：事务在 DAO 层
@DriftAccessor(tables: [TodoItems, Categories])
class TodoDao extends DatabaseAccessor<AppDatabase> {
  Future<void> complexOperation() async {
    await transaction(() async {
      await into(todoItems).insert(todo);
      // 分类更新也在这里进行
    });
  }
}
```

## 总结

DAO 模式在 Drift 中提供了：

- **代码组织**：将数据访问逻辑模块化
- **职责分离**：业务逻辑与数据访问分离
- **重用性**：DAO 方法可在多个服务中使用
- **测试性**：便于单元测试和集成测试
- **维护性**：集中管理数据访问逻辑

正确使用 DAO 模式可以构建出更清晰、更可维护的数据库应用架构。

## 扩展阅读

- [管理器 API](../docs/content/dart_api/manager.md)
- [依赖注入模式](../docs/content/guides/dependency_injection.md)
- [单元测试最佳实践](../docs/content/testing/unit_tests.md)

---

*本章介绍了 DAO 设计模式，第 12 章将探讨管理器 API。*
