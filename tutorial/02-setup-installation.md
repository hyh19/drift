# 第 02 章：环境搭建与安装

## 依赖配置详解

Drift 的安装过程比普通 Flutter 包复杂一些，因为它需要**编译时代码生成**。本章将详细介绍如何正确配置 Drift 项目。

### 核心依赖分析

Drift 的生态系统由多个包组成，每个包都有特定的职责：

```mermaid
flowchart TD
    A["drift"] --> B["核心库<br/>类型安全API"]
    C["drift_dev"] --> D["代码生成器<br/>编译时分析"]
    E["drift_flutter"] --> F["Flutter集成<br/>平台适配"]
    G["数据库驱动"] --> H["sqlite3<br/>sqflite<br/>postgres"]
```

### Flutter + SQLite3 配置

这是最常见的配置组合，适合大多数 Flutter 应用：

```yaml
# pubspec.yaml
dependencies:
  drift: ^{{ versions.drift }}           # 核心库
  drift_flutter: ^{{ versions.drift_flutter }}  # Flutter 平台支持
  path_provider: ^{{ versions.path_provider }} # 文件路径管理

dev_dependencies:
  drift_dev: ^{{ versions.drift_dev }}    # 代码生成器
  build_runner: ^{{ versions.build_runner }} # 构建工具
```

**依赖作用详解：**

- **`drift`**：提供核心的类型安全 API 和查询构建器
- **`drift_flutter`**：包含 Flutter 平台的数据库打开逻辑和平台适配
- **`path_provider`**：获取应用文档目录路径
- **`drift_dev`**：编译时分析 SQL 和生成代码
- **`build_runner`**：执行代码生成的构建工具

### 纯 Dart + SQLite3 配置

适合 Dart 服务端应用或不需要 Flutter 平台功能的场景：

```yaml
dependencies:
  drift: ^{{ versions.drift }}
  sqlite3: ^{{ versions.sqlite3 }}      # 直接使用 sqlite3

dev_dependencies:
  drift_dev: ^{{ versions.drift_dev }}
  build_runner: ^{{ versions.build_runner }}
```

### PostgreSQL 配置

适用于需要使用 PostgreSQL 数据库的场景：

```yaml
dependencies:
  drift: ^{{ versions.drift }}
  postgres: ^{{ versions.postgres }}     # PostgreSQL 驱动
  drift_postgres: ^{{ versions.drift_postgres }} # Drift PostgreSQL 适配

dev_dependencies:
  drift_dev: ^{{ versions.drift_dev }}
  build_runner: ^{{ versions.build_runner }}
```

PostgreSQL 配置还需要额外的构建配置：

```yaml
# build.yaml
targets:
  $default:
    builders:
      drift_dev:
        options:
          sql:
            dialects:
              - postgres
              # - sqlite  # 如需同时支持 SQLite
```

## 数据库类创建

### 基本结构

每个 Drift 项目都需要至少一个数据库类：

```dart
// database.dart
import 'package:drift/drift.dart';

// 定义表
class TodoItems extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get title => text()();
  TextColumn get content => text().nullable()();
  DateTimeColumn get createdAt => dateTime()();
}

// 数据库类
@DriftDatabase(tables: [TodoItems])  // 注册所有表
class AppDatabase extends _$AppDatabase {
  AppDatabase() : super(_openConnection());

  @override
  int get schemaVersion => 1;  // 数据库版本
}
```

### 代码生成过程

Drift 使用**增量代码生成**来创建类型安全的查询 API：

```bash
# 一次性生成
dart run build_runner build

# 监听模式（开发时推荐）
dart run build_runner watch
```

生成后的代码结构：

```mermaid
flowchart TD
    A["database.dart<br/>用户定义"] --> B["build_runner"]
    B --> C["drift_dev<br/>分析器"]
    C --> D["SQL 解析<br/>类型推断"]
    D --> E["database.g.dart<br/>生成文件"]

    E --> F["_$AppDatabase<br/>基类"]
    E --> G["表查询类<br/>TodoItemsDao"]
    E --> H["Companion 类<br/>TodoItemsCompanion"]
```

### 数据库连接配置

#### Flutter 平台的标准配置

```dart
import 'dart:io';
import 'package:drift/drift.dart';
import 'package:drift_flutter/drift_flutter.dart';
import 'package:path_provider/path_provider.dart';

part '../drift-documentation-explanation/database.g.dart';  // 生成的文件

@DriftDatabase(tables: [TodoItems])
class AppDatabase extends _$AppDatabase {
  AppDatabase() : super(_openConnection());

  @override
  int get schemaVersion => 1;

  // 数据库连接工厂
  static QueryExecutor _openConnection() {
    return driftDatabase(
      name: 'todo_app.db',
      native: const DriftNativeOptions(
        // Android 特殊处理
        databaseDirectory: _getDatabaseDirectory,
      ),
    );
  }

  // 获取数据库目录
  static Future<Directory> _getDatabaseDirectory() async {
    final appDir = await getApplicationDocumentsDirectory();
    return appDir;
  }
}
```

#### 手动配置（高级用法）

某些场景下需要手动控制数据库连接：

```dart
static QueryExecutor _openConnection() {
  return LazyDatabase(() async {
    final file = await _databaseFile();
    return NativeDatabase.createInBackground(file);
  });
}

static Future<File> _databaseFile() async {
  final appDir = await getApplicationDocumentsDirectory();
  final dbPath = p.join(appDir.path, 'todo_app.db');
  return File(dbPath);
}
```

#### Android 特殊处理

```dart
static QueryExecutor _openConnection() {
  return LazyDatabase(() async {
    final file = await _databaseFile();

    // Android 特殊配置
    if (Platform.isAndroid) {
      await applyWorkaroundToOpenSqlite3OnOldAndroidVersions();
      final cachebase = (await getTemporaryDirectory()).path;
      sqlite3.tempDirectory = cachebase;
    }

    return NativeDatabase(file);
  });
}
```

## 常见配置问题

### 1. 编译时错误："part 'database.g.dart' not found"

**原因**：代码还未生成

**解决方案**：

```bash
# 先运行代码生成
dart run build_runner build

# 然后再运行应用
flutter run
```

### 2. 运行时错误："Database file not found"

**原因**：数据库路径配置错误

**解决方案**：

- 检查 `path_provider` 是否正确导入
- 确认应用权限（Android/iOS）
- 检查数据库文件名是否正确

### 3. PostgreSQL 连接错误

**原因**：构建配置不完整

**解决方案**：

- 确认 `build.yaml` 中的 dialect 配置
- 检查 PostgreSQL 连接字符串
- 确认 `drift_postgres` 版本兼容性

## 项目结构最佳实践

### 推荐的文件组织结构

```text
lib/
├── database/
│   ├── database.dart          # 主数据库类
│   ├── database.g.dart        # 生成的文件
│   ├── tables.dart            # 表定义
│   └── daos.dart              # 数据访问对象
├── models/
│   └── todo.dart              # 业务模型
└── services/
    └── todo_service.dart      # 业务逻辑
```

### 表定义分离

```dart
// tables.dart - 集中管理所有表定义
import 'package:drift/drift.dart';

class Users extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get name => text()();
  TextColumn get email => text().unique()();
}

class Posts extends Table {
  IntColumn get id => integer().autoIncrement()();
  IntColumn get userId => integer().references(Users, #id)();
  TextColumn get title => text()();
  TextColumn get content => text()();
}
```

## 验证安装

### 基本功能测试

创建简单的测试来验证安装：

```dart
void main() async {
  final database = AppDatabase();

  // 测试连接
  await database.customSelect('SELECT 1').get();

  // 测试表操作
  final todo = TodoItemsCompanion(
    title: Value('测试待办事项'),
    content: Value('验证 Drift 安装'),
  );

  await database.into(database.todoItems).insert(todo);

  final todos = await database.select(database.todoItems).get();
  print('成功插入 ${todos.length} 条记录');

  await database.close();
}
```

## 总结

Drift 的安装过程虽然稍复杂，但提供了强大的编译时保证和开发体验。正确的配置是使用 Drift 的基础：

1. **选择合适的依赖组合**：根据平台和数据库选择对应的包
2. **配置代码生成**：设置正确的构建配置
3. **实现数据库类**：创建类型安全的数据库访问接口
4. **验证安装**：通过测试确保一切正常工作

## 扩展阅读

- [完整示例代码](https://github.com/simolus3/drift/tree/develop/examples/app)
- [故障排除指南](../docs/content/faq.md)
- [迁移到 Drift](../docs/content/guides/migrating_to_drift.md)

---

*正确配置 Drift 是顺利开发的基础，第 3 章将介绍数据库的基本操作。*
