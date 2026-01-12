# 第 26 章：示例应用

## 示例应用概述

Drift 提供了丰富的示例应用，展示各种使用模式和最佳实践。

## 基础 TODO 应用

### 应用结构

```text
lib/
├── database/
│   ├── database.dart
│   └── tables.dart
├── models/
│   └── todo.dart
├── services/
│   └── todo_service.dart
├── widgets/
│   └── todo_list.dart
└── main.dart
```

### 数据库定义

```dart
@DriftDatabase(tables: [Todos, Categories])
class AppDatabase extends _$AppDatabase {
  AppDatabase() : super(_openConnection());

  @override
  int get schemaVersion => 1;

  static QueryExecutor _openConnection() {
    return driftDatabase(name: 'todo.db');
  }
}
```

### 表定义

```dart
class Todos extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get title => text()();
  TextColumn get description => text().nullable()();
  BoolColumn get completed => boolean().clientDefault(() => false)();
  DateTimeColumn get createdAt => dateTime().clientDefault(() => DateTime.now)();
  IntColumn get categoryId => integer().nullable().references(Categories, #id)();
}

class Categories extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get name => text()();
  TextColumn get color => text().nullable()();
}
```

## 高级功能示例

### 流式查询应用

```dart
class TodoListWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return StreamBuilder<List<Todo>>(
      stream: context.watch<TodoService>().watchActiveTodos(),
      builder: (context, snapshot) {
        if (!snapshot.hasData) return CircularProgressIndicator();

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

### 事务处理

```dart
class TodoService {
  final AppDatabase _db;

  Future<void> toggleTodo(int todoId) async {
    await _db.transaction(() async {
      final todo = await (_db.select(_db.todos)
        ..where((t) => t.id.equals(todoId)))
        .getSingle();

      await (_db.update(_db.todos)
        ..where((t) => t.id.equals(todoId)))
        .write(TodosCompanion(
          completed: Value(!todo.completed),
        ));
    });
  }
}
```

## 总结

示例应用展示了 Drift 在实际项目中的应用模式，从基础 CRUD 到高级特性的完整实现。

---

*本章介绍了示例应用，第 27 章将探讨常见问题。*
