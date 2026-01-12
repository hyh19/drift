# 第 09 章：流式查询详解

## 流式查询概述

Drift 的核心特性之一是**反应式查询** - 每个查询都可以转换为自动更新的流。这意味着当底层数据发生变化时，查询结果会自动更新，无需手动刷新。

```mermaid
flowchart TD
    A["用户界面"] --> B["StreamBuilder"]
    B --> C["流式查询"]
    C --> D["数据库监听器"]
    D --> E["数据变化检测"]
    E --> F["自动重新查询"]
    F --> G["UI 自动更新"]
```

## 基础概念

### Selectable 接口

所有可运行的查询都实现了 `Selectable<T>` 接口：

```dart
abstract class Selectable<T> {
  // 一次性执行
  Future<List<T>> get();
  Future<T> getSingle();
  Future<T?> getSingleOrNull();

  // 流式执行
  Stream<List<T>> watch();
  Stream<T> watchSingle();
  Stream<T?> watchSingleOrNull();
}
```

### 核心特性

- **自动更新**：数据变化时自动重新执行查询
- **类型安全**：保持完整的类型安全保证
- **统一接口**：所有查询类型都支持流式操作
- **跨表支持**：支持多表连接查询的流式更新

## 基本用法

### 创建流式查询

#### 核心查询构建器

```dart
class TodoRepository {
  final AppDatabase _db;

  // 监听所有活跃的待办事项
  Stream<List<TodoItem>> watchActiveTodos() {
    return (_db.select(_db.todoItems)
      ..where((todo) => todo.isCompleted.equals(false))
      ..orderBy([(todo) => OrderingTerm.desc(todo.createdAt)]))
    .watch();
  }

  // 监听单个待办事项
  Stream<TodoItem?> watchTodoById(int id) {
    return (_db.select(_db.todoItems)
      ..where((todo) => todo.id.equals(id)))
    .watchSingleOrNull();
  }

  // 监听统计信息
  Stream<int> watchCompletedCount() {
    return (_db.selectOnly(_db.todoItems)
      ..addColumns([_db.todoItems.id.count()])
      ..where(_db.todoItems.isCompleted.equals(true)))
    .map((row) => row.read(_db.todoItems.id.count())!)
    .watchSingle();
  }
}
```

#### 管理器 API

```dart
// 使用管理器创建流式查询
Stream<List<TodoItem>> watchTodosByCategory(Category category) {
  return _db.todoItemsManager
    .filter((todo) => todo.category.equals(category))
    .watch();
}
```

#### 自定义查询

```dart
// 对于自定义查询，需要指定监听的表
Stream<List<ComplexResult>> watchComplexQuery() {
  return _db.customSelect(
    'SELECT * FROM todos t '
    'JOIN categories c ON t.category_id = c.id '
    'WHERE t.completed = 0',
    readsFrom: {todos, categories},  // 指定监听的表
  ).watch();
}
```

#### 编译的 SQL 查询

```sql
-- 在 .drift 文件中定义
completedTodosByCategory:
SELECT COUNT(*) as count, category_id
FROM todos
WHERE completed = 1
GROUP BY category_id;
```

```dart
// 生成的方法支持流式查询
Stream<List<TypedResult>> watchCompletedStats() {
  return _db.completedTodosByCategory().watch();
}
```

## Flutter 集成

### 使用 StreamBuilder

```dart
class TodoList extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return StreamBuilder<List<TodoItem>>(
      stream: context.read<TodoRepository>().watchActiveTodos(),
      builder: (context, snapshot) {
        if (snapshot.hasError) {
          return ErrorWidget(snapshot.error!);
        }

        if (!snapshot.hasData) {
          return CircularProgressIndicator();
        }

        final todos = snapshot.data!;
        return ListView.builder(
          itemCount: todos.length,
          itemBuilder: (context, index) {
            final todo = todos[index];
            return TodoItemWidget(todo: todo);
          },
        );
      },
    );
  }
}
```

### 使用 Riverpod

```dart
// 定义 Provider
final activeTodosProvider = StreamProvider<List<TodoItem>>((ref) {
  final repository = ref.watch(todoRepositoryProvider);
  return repository.watchActiveTodos();
});

// 在组件中使用
class TodoList extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final todosAsync = ref.watch(activeTodosProvider);

    return todosAsync.when(
      data: (todos) => ListView.builder(
        itemCount: todos.length,
        itemBuilder: (context, index) => TodoItemWidget(todo: todos[index]),
      ),
      loading: () => CircularProgressIndicator(),
      error: (error, stack) => ErrorWidget(error),
    );
  }
}
```

### 使用 Bloc/Cubit

```dart
class TodoCubit extends Cubit<TodoState> {
  final TodoRepository _repository;
  StreamSubscription<List<TodoItem>>? _subscription;

  TodoCubit(this._repository) : super(TodoInitial()) {
    // 监听数据变化
    _subscription = _repository.watchActiveTodos().listen(
      (todos) => emit(TodoLoaded(todos)),
      onError: (error) => emit(TodoError(error.toString())),
    );
  }

  @override
  Future<void> close() {
    _subscription?.cancel();
    return super.close();
  }
}
```

## 高级用法

### 表更新监听

除了查询结果，你还可以直接监听表的更新事件：

```dart
class DatabaseMonitor {
  final AppDatabase _db;
  StreamSubscription<void>? _subscription;

  void startMonitoring() {
    // 监听特定表的更新
    _subscription = _db.todosTable.updates.listen((_) {
      print('Todos table was updated');
    });
  }

  void stopMonitoring() {
    _subscription?.cancel();
  }
}
```

### 手动触发更新

在某些情况下，你可能需要手动标记表为已更新：

```dart
class ExternalDataSyncer {
  final AppDatabase _db;

  Future<void> syncFromExternalSource() async {
    // 从外部 API 获取数据
    final externalTodos = await fetchTodosFromAPI();

    // 直接在数据库中插入（绕过 Drift API）
    await _db.customStatement(
      'INSERT OR REPLACE INTO todos (id, title, completed) VALUES (?, ?, ?)',
      externalTodos.map((todo) => [todo.id, todo.title, todo.completed]),
    );

    // 手动通知表已更新，触发流重新查询
    _db.todosTable.notifyUpdates();
  }
}
```

## 流的行为特性

### 立即发射

Drift 流会在开始监听时立即发射当前结果：

```dart
void demonstrateImmediateEmission() async {
  final stream = db.select(db.todos).watch();

  // 即使没有数据变化，也会立即得到当前结果
  stream.listen((todos) {
    print('Received ${todos.length} todos');  // 会立即打印
  });
}
```

### 事务中的流

事务中的流行为有特殊规则：

```dart
Future<void> demonstrateTransactionStreams() async {
  // 事务外的流 - 只有事务提交后才会更新
  final externalStream = db.select(db.todos).watch();

  await db.transaction(() async {
    // 在事务中插入数据
    await db.into(db.todos).insert(TodoCompanion(title: Value('New Todo')));

    // 事务内的流 - 会立即反映事务中的变化
    final internalStream = (db.select(db.todos)..where((t) => t.title.equals('New Todo'))).watch();
    internalStream.listen((todos) {
      print('Found ${todos.length} new todos in transaction');  // 会立即触发
    });

    // 但 externalStream 不会更新，直到事务提交
  });

  // 事务提交后，externalStream 才会更新
}
```

### 流生命周期

```dart
class StreamLifecycleExample {
  StreamSubscription<List<TodoItem>>? _subscription;

  void startWatching() {
    final stream = db.select(db.todos).watch();

    _subscription = stream.listen(
      (todos) => print('Todos updated: ${todos.length}'),
      onError: (error) => print('Stream error: $error'),
      onDone: () => print('Stream closed'),
    );
  }

  void stopWatching() {
    _subscription?.cancel();
    _subscription = null;
  }
}
```

## 性能优化

### 1. 选择性监听

```dart
// ✅ 好的做法：只监听需要的列
Stream<List<String>> watchTodoTitles() {
  return (db.selectOnly(db.todos)
    ..addColumns([db.todos.title])
    ..where(db.todos.isCompleted.equals(false)))
    .map((row) => row.read(db.todos.title)!)
    .watch();
}

// ❌ 避免：监听整个大对象
Stream<List<TodoItem>> badWatchTodos() {
  return db.select(db.todos).watch();  // 即使只需要标题
}
```

### 2. 限制监听范围

```dart
// ✅ 添加合理的限制
Stream<List<TodoItem>> watchRecentTodos() {
  return (db.select(db.todos)
    ..orderBy([(t) => OrderingTerm.desc(t.createdAt)])
    ..limit(50))  // 限制数量
    .watch();
}
```

### 3. 合并流

```dart
// 使用 combineLatest 合并多个流
Stream<TodoStats> watchTodoStats() {
  final activeStream = (db.selectOnly(db.todos)
    ..addColumns([db.todos.id.count()])
    ..where(db.todos.isCompleted.equals(false)))
    .map((row) => row.read(db.todos.id.count())!)
    .watchSingle();

  final completedStream = (db.selectOnly(db.todos)
    ..addColumns([db.todos.id.count()])
    ..where(db.todos.isCompleted.equals(true)))
    .map((row) => row.read(db.todos.id.count())!)
    .watchSingle();

  return Rx.combineLatest2(
    activeStream,
    completedStream,
    (int active, int completed) => TodoStats(active, completed),
  );
}
```

## 错误处理

### 流错误处理

```dart
class ErrorHandlingExample {
  StreamSubscription<List<TodoItem>>? _subscription;

  void watchTodosWithErrorHandling() {
    final stream = db.select(db.todos).watch();

    _subscription = stream.listen(
      (todos) => updateUI(todos),
      onError: (error) {
        if (error is SqliteException) {
          // 处理数据库错误
          showDatabaseError(error);
        } else {
          // 处理其他错误
          showGenericError(error);
        }
      },
      cancelOnError: false,  // 出错时不取消订阅
    );
  }

  void updateUI(List<TodoItem> todos) {
    // 更新 UI
  }

  void showDatabaseError(SqliteException error) {
    // 显示数据库错误提示
  }

  void showGenericError(Object error) {
    // 显示通用错误提示
  }
}
```

## 注意事项

### 1. 外部数据库修改

流查询不会检测通过 Drift 外部的数据库修改：

```dart
class ExternalModificationHandler {
  final AppDatabase _db;

  Future<void> handleExternalModification() async {
    // 通过原生 SQL 修改数据
    await _db.customStatement('UPDATE todos SET completed = 1 WHERE id = 1');

    // 手动触发更新通知
    _db.todosTable.notifyUpdates();
  }
}
```

### 2. 过度更新

流查询可能会比必要时更新更频繁：

```dart
// 这种情况可能会过于频繁更新
Stream<List<TodoItem>> watchAllTodos() {
  return db.select(db.todos).watch();  // 任何修改都会触发
}

// 更好的做法：使用更具体的查询
Stream<List<TodoItem>> watchActiveTodos() {
  return (db.select(db.todos)
    ..where((t) => t.isCompleted.equals(false)))
    .watch();  // 只在活跃任务变化时更新
}
```

### 3. 内存泄漏

确保正确取消流订阅：

```dart
class ProperCleanupExample extends StatefulWidget {
  @override
  _ProperCleanupExampleState createState() => _ProperCleanupExampleState();
}

class _ProperCleanupExampleState extends State<ProperCleanupExample> {
  StreamSubscription<List<TodoItem>>? _subscription;

  @override
  void initState() {
    super.initState();
    _subscription = db.select(db.todos).watch().listen((todos) {
      // 处理数据
    });
  }

  @override
  void dispose() {
    _subscription?.cancel();  // 重要：取消订阅
    super.dispose();
  }
}
```

## 总结

Drift 的流式查询提供了强大的反应式数据管理能力：

- **自动更新**：数据变化时自动重新执行查询
- **类型安全**：保持完整的类型安全保证
- **框架集成**：与 Flutter、Riverpod、Bloc 等完美集成
- **性能优化**：支持选择性监听和查询限制
- **错误处理**：完善的错误处理和生命周期管理

正确使用流式查询将大大简化 Flutter 应用的响应式数据管理。

## 扩展阅读

- [查询操作详解](../docs/content/dart_api/select.md)
- [事务处理详解](../docs/content/dart_api/transactions.md)
- [状态管理最佳实践](../docs/content/guides/state_management.md)

---

*本章介绍了流式查询的核心概念和使用模式，第 10 章将探讨事务处理机制。*
