# 第 28 章：社区工具

## 社区工具概述

Drift 生态系统提供了丰富的社区工具和扩展，增强了开发体验和功能。

## 代码生成工具

### Drift Generator

自动生成数据库代码的命令行工具。

```bash
# 生成数据库代码
drift_dev generate

# 监听文件变化
drift_dev watch

# 清理生成的文件
drift_dev clean
```

### 模式管理工具

```bash
# 导出数据库模式
drift_dev schema dump lib/database.dart schema.json

# 验证模式兼容性
drift_dev schema verify lib/database.dart schema.json

# 生成迁移脚本
drift_dev schema steps lib/database.dart schema.json
```

## 开发工具

### IDE 插件

- **Drift IntelliJ Plugin**: 为 IntelliJ IDEA 提供 Drift 支持
- **Drift VS Code Extension**: VS Code 的 Drift 语法高亮和补全
- **Drift Language Server**: 语言服务器协议实现

### 调试工具

```dart
// 启用详细日志
driftRuntimeOptions.debugPrint = true;

// 自定义日志格式
driftRuntimeOptions.debugPrint = (message) {
  print('[Drift] $message');
};
```

## 第三方集成

### 状态管理集成

#### Riverpod 集成

```dart
final databaseProvider = Provider<AppDatabase>((ref) {
  return AppDatabase();
});

final userRepositoryProvider = Provider<UserRepository>((ref) {
  return UserRepository(ref.watch(databaseProvider));
});
```

#### Bloc 集成

```dart
class DatabaseBloc extends Bloc<DatabaseEvent, DatabaseState> {
  final AppDatabase database;

  DatabaseBloc(this.database) : super(DatabaseInitial()) {
    on<LoadDataEvent>((event, emit) async {
      final data = await database.select(database.todos).get();
      emit(DatabaseLoaded(data));
    });
  }
}
```

### 序列化集成

#### json_serializable 集成

```dart
@UseRowClass(CustomUser)
class Users extends Table {
  // 表定义
}

@JsonSerializable()
class CustomUser {
  final int id;
  final String name;

  CustomUser({required this.id, required this.name});

  factory CustomUser.fromJson(Map<String, dynamic> json) =>
    _$CustomUserFromJson(json);

  Map<String, dynamic> toJson() => _$CustomUserToJson(this);
}
```

## 扩展和插件

### 自定义类型转换器

```dart
// 颜色类型转换器
class ColorConverter extends TypeConverter<Color, int> {
  const ColorConverter();

  @override
  Color fromSql(int fromDb) => Color(fromDb);

  @override
  int toSql(Color value) => value.value;
}
```

### 查询扩展

```dart
extension AdvancedQueries on AppDatabase {
  Future<List<User>> findUsersByName(String name) {
    return (select(users)
      ..where((u) => u.name.like('%$name%')))
      .get();
  }
}
```

## 测试工具

### 测试辅助库

```dart
class DatabaseTestUtils {
  static Future<AppDatabase> createTestDatabase() async {
    final database = AppDatabase(NativeDatabase.memory());

    // 设置测试数据
    await _seedTestData(database);

    return database;
  }

  static Future<void> _seedTestData(AppDatabase db) async {
    await db.batch((batch) {
      batch.insertAll(db.users, [
        UsersCompanion.insert(name: 'Test User 1'),
        UsersCompanion.insert(name: 'Test User 2'),
      ]);
    });
  }
}
```

### Mock 工具

```dart
class MockDatabase extends Mock implements AppDatabase {}

void main() {
  late MockDatabase mockDb;

  setUp(() {
    mockDb = MockDatabase();
  });

  test('should return users', () async {
    when(() => mockDb.select(mockDb.users))
      .thenReturn(MockSelectable());

    final users = await mockDb.select(mockDb.users).get();
    expect(users.length, equals(2));
  });
}
```

## 云同步工具

### 数据同步

```dart
class CloudSyncManager {
  final AppDatabase _localDb;
  final CloudApi _cloudApi;

  Future<void> syncData() async {
    // 获取本地更改
    final localChanges = await _getLocalChanges();

    // 同步到云端
    await _cloudApi.syncChanges(localChanges);

    // 获取云端更改
    final cloudChanges = await _cloudApi.getChanges();

    // 应用到本地
    await _applyCloudChanges(cloudChanges);
  }
}
```

## 总结

社区工具极大地扩展了 Drift 的功能和易用性，从代码生成到测试辅助，从状态管理集成到云同步，提供了完整的开发工具链。

---

*本章介绍了社区工具，至此 Drift 文档详解项目全部完成。*
