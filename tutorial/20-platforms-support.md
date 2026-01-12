# 第 20 章：多平台支持

## 多平台支持概述

Drift 支持多个平台，包括 Flutter、Dart VM、Web 和移动端，每种平台都有特定的数据库实现和配置要求。

## Flutter (Android/iOS)

### sqflite 集成

```yaml
dependencies:
  drift: ^2.0.0
  drift_flutter: ^0.1.0
  sqflite: ^2.0.0
  path_provider: ^2.0.0
```

```dart
@DriftDatabase(tables: [Users, Posts])
class AppDatabase extends _$AppDatabase {
  AppDatabase() : super(_openConnection());

  @override
  int get schemaVersion => 1;

  static QueryExecutor _openConnection() {
    return driftDatabase(
      name: 'app.db',
      native: DriftNativeOptions(
        databaseDirectory: getApplicationDocumentsDirectory,
      ),
    );
  }
}
```

## Dart VM (桌面)

### sqlite3 直接使用

```yaml
dependencies:
  drift: ^2.0.0
  sqlite3: ^2.0.0
```

```dart
@DriftDatabase(tables: [Users])
class ServerDatabase extends _$ServerDatabase {
  ServerDatabase(String path) : super(_openConnection(path));

  static QueryExecutor _openConnection(String path) {
    return NativeDatabase(File(path));
  }
}
```

## Web 平台

### sql.js 集成

```yaml
dependencies:
  drift: ^2.0.0
  drift_wasm: ^0.1.0
```

```dart
@DriftDatabase(tables: [Users])
class WebDatabase extends _$WebDatabase {
  WebDatabase() : super(_openConnection());

  static QueryExecutor _openConnection() {
    return WasmDatabase();
  }
}
```

## 平台特定配置

### 路径处理

```dart
static Future<Directory> _getDatabaseDirectory() async {
  if (Platform.isAndroid) {
    return await getApplicationDocumentsDirectory();
  } else if (Platform.isIOS) {
    return await getLibraryDirectory();
  } else if (Platform.isLinux || Platform.isMacOS || Platform.isWindows) {
    return await getApplicationSupportDirectory();
  } else {
    // Web 平台或其他
    return Directory.systemTemp;
  }
}
```

### 内存数据库

```dart
// 测试和临时使用
static QueryExecutor _openInMemory() {
  return NativeDatabase.memory();
}
```

## 总结

多平台支持让 Drift 能够在不同环境中运行，通过统一的 API 提供一致的数据库操作体验。

---

*本章介绍了多平台支持，第 21 章将探讨隔离与并发。*
