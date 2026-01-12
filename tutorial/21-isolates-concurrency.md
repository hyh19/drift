# 第 21 章：隔离与并发

## 隔离机制概述

Drift 支持在后台 isolate 中运行数据库操作，提高应用的响应性和性能。

## 基本隔离使用

### 后台数据库

```dart
class BackgroundDatabase {
  static Future<AppDatabase> create() async {
    final isolate = await Isolate.spawn(_isolateMain, null);
    final receivePort = ReceivePort();
    isolate.controlPort.send(receivePort.sendPort);

    final sendPort = await receivePort.first;
    return RemoteDatabase(sendPort as SendPort);
  }

  static void _isolateMain(SendPort sendPort) {
    final receivePort = ReceivePort();
    sendPort.send(receivePort.sendPort);

    final database = AppDatabase();
    receivePort.listen((message) {
      // 处理数据库操作
    });
  }
}
```

## 并发处理

### 事务并发

```dart
// 并发事务处理
Future<void> concurrentOperations() async {
  await Future.wait([
    _db.transaction((db) => _operation1(db)),
    _db.transaction((db) => _operation2(db)),
  ]);
}
```

### 连接池

Drift 自动管理连接池，确保高效的并发访问。

## 总结

隔离机制提供了后台数据库操作的能力，并发处理确保了多线程环境下的数据一致性。

---

*本章介绍了隔离与并发，第 22 章将探讨类型转换器。*
