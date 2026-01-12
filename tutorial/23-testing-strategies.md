# 第 23 章：测试策略

## 测试概述

Drift 提供了完整的测试支持，确保数据库操作的可靠性和正确性。

## 单元测试

### 数据库测试

```dart
void main() {
  late AppDatabase database;

  setUp(() async {
    database = AppDatabase(NativeDatabase.memory());
  });

  tearDown(() async {
    await database.close();
  });

  test('should insert and retrieve user', () async {
    final user = User(id: 1, name: 'Test User');
    await database.into(database.users).insert(user);

    final retrieved = await (database.select(database.users)
      ..where((u) => u.id.equals(1)))
      .getSingle();

    expect(retrieved.name, equals('Test User'));
  });
}
```

### DAO 测试

```dart
class MockUserDao extends Mock implements UserDao {}

void main() {
  late MockUserDao mockDao;

  setUp(() {
    mockDao = MockUserDao();
  });

  test('should call insert on dao', () async {
    when(() => mockDao.insertUser(any()))
      .thenAnswer((_) async => 1);

    final result = await mockDao.insertUser(testUser);
    expect(result, equals(1));
  });
}
```

## 总结

测试策略确保了数据库代码的质量和可靠性，通过单元测试和集成测试覆盖所有关键功能。

---

*本章介绍了测试策略，第 24 章将探讨开发者工具。*
