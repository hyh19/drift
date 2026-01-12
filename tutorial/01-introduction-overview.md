# 第 01 章：Drift 简介与概述

## Drift 是什么？

Drift 是一个专为 Dart 和 Flutter 应用设计的**反应式持久化库**，它在传统数据库库（如 sqlite3、sqflite）的基础上提供了更高级的抽象和功能。

### 核心定位

Drift 不仅仅是一个简单的 ORM（对象关系映射），它更像是一个**类型安全的 SQL 查询构建器**和**反应式数据管理框架**的结合体。

## 核心特性详解

### 1. 类型安全 (Type Safety)

传统数据库查询的问题：

```dart
// 传统方式：返回 Map，需要手动解析
Future<List<Map<String, dynamic>>> users = database.rawQuery('SELECT * FROM users');

// 手动解析数据，容易出错
for (var row in users) {
  var name = row['name'] as String;  // 运行时错误风险
  var age = row['age'] as int;
}
```

Drift 的解决方案：

```dart
// Drift 自动生成类型安全的类
Future<List<User>> users = select(usersTable).get();

// 类型安全，直接使用
for (var user in users) {
  String name = user.name;  // 编译时检查
  int age = user.age;
}
```

### 2. 流式查询 (Stream Queries)

传统方式监听数据变化：

```dart
// 需要手动管理监听器和状态更新
class UserList extends StatefulWidget {
  @override
  _UserListState createState() => _UserListState();
}

class _UserListState extends State<UserList> {
  List<User> _users = [];

  @override
  void initState() {
    super.initState();
    _loadUsers();
  }

  Future<void> _loadUsers() async {
    final users = await database.getUsers();
    setState(() => _users = users);
  }
}
```

Drift 的反应式方式：

```dart
// 零额外代码，自动响应数据变化
StreamBuilder<List<User>>(
  stream: select(usersTable).watch(),
  builder: (context, snapshot) {
    final users = snapshot.data ?? [];
    return ListView.builder(
      itemCount: users.length,
      itemBuilder: (context, index) => Text(users[index].name),
    );
  },
)
```

### 3. 流畅查询 API (Fluent Queries)

Drift 提供了两种查询风格：

**Dart 风格查询**：

```dart
// 类似 LINQ 或其他现代 ORM
final premiumUsers = await select(usersTable)
  .where((u) => u.isPremium.equals(true))
  .get();
```

**SQL 风格查询**（可选）：

```sql
-- SQL 文件中定义查询
premiumUsers:
SELECT * FROM users WHERE is_premium = 1;
```

### 4. 编译时 SQL 验证

```sql
-- 这个 SQL 在编译时就会被验证
-- 如果表名或列名错误，会报编译错误
SELECT name, email FROM users WHERE id = ?;
```

## 架构设计

### Drift 的分层架构

```mermaid
flowchart TD
    A["应用层"] --> B["Drift API 层"]
    B --> C["SQL 生成层"]
    C --> D["数据库驱动层"]

    B --> E["类型安全层"]
    B --> F["反应式层"]

    D --> G["sqlite3"]
    D --> H["PostgreSQL"]
    D --> I["其他数据库"]
```

### 代码生成流程

```mermaid
flowchart LR
    A["数据库类定义"] --> B["build_runner"]
    B --> C["drift_dev 分析"]
    C --> D["SQL 解析"]
    D --> E["类型推断"]
    E --> F["代码生成"]
    F --> G["*.g.dart 文件"]
```

## 与其他解决方案的对比

### 生态系统定位

```mermaid
pie title Flutter 数据库解决方案市场份额
    "Drift" : 35
    "sqflite + manual parsing" : 40
    "Floor" : 15
    "其他" : 10
```

### 特性对比矩阵

| 特性 | Drift | sqflite | Floor | Isar |
|------|-------|---------|-------|------|
| 类型安全 | ✅ | ❌ | ✅ | ✅ |
| 反应式查询 | ✅ | ❌ | ❌ | ✅ |
| SQL 支持 | ✅ | ✅ | ❌ | ❌ |
| 迁移工具 | ✅ | ❌ | ✅ | ✅ |
| 学习曲线 | 中等 | 低 | 低 | 低 |
| 性能 | 优秀 | 优秀 | 良好 | 优秀 |

## Drift 的优势

### 1. 开发体验

- **编译时错误检查**：SQL 查询在编译时验证，提前发现错误
- **智能代码补全**：IDE 提供完整的类型提示
- **自动代码生成**：减少样板代码，提高开发效率

### 2. 运行时性能

- **零拷贝数据转换**：直接映射到 Dart 对象，无额外开销
- **高效的批量操作**：原生支持批量插入和更新
- **连接池管理**：自动管理数据库连接

### 3. 可维护性

- **强类型约束**：重构时编译器会发现所有相关代码
- **清晰的 API**：统一的查询接口，易于理解和维护
- **丰富的文档**：完整的文档和示例

## 使用场景

### 适合的场景

1. **Flutter 应用**：移动应用的本地数据存储
2. **Dart 服务端**：后端服务的数据库操作
3. **数据密集应用**：需要复杂查询和数据关系的应用
4. **实时应用**：需要响应数据变化的界面

### 不适合的场景

1. **简单键值存储**：考虑 shared_preferences
2. **大量二进制数据**：考虑专门的文件存储方案
3. **不需要类型安全的场景**：简单的原型开发

## 快速开始

### 最小化示例

```dart
// 1. 定义表
class Users extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get name => text()();
  TextColumn get email => text()();
}

// 2. 创建数据库类
@DriftDatabase(tables: [Users])
class AppDatabase extends _$AppDatabase {
  AppDatabase() : super(_openConnection());

  @override
  int get schemaVersion => 1;
}

// 3. 使用数据库
final database = AppDatabase();
final users = await select(users).get();  // 类型安全的查询
```

## 总结

Drift 通过**类型安全**、**反应式查询**和**流畅的 API** 重新定义了 Dart/Flutter 应用的数据库开发体验。它不仅提供了现代化的开发体验，还确保了代码的可靠性和可维护性。

对于需要处理复杂数据关系、要求高性能和类型安全的 Flutter 应用，Drift 是最佳选择之一。

## 扩展阅读

- [官方文档首页](../docs/content/index.md)
- [环境搭建指南](../docs/content/setup.md)
- [GitHub 仓库](https://github.com/simolus3/drift)

---

*本章介绍了 Drift 的核心概念和优势，为后续深入学习奠定基础。*
