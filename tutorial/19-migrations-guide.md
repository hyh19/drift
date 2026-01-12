# 第 19 章：数据迁移详解

## 数据迁移概述

数据迁移是数据库演进的重要机制，Drift 提供了完整的迁移支持，包括模式升级、数据转换和版本管理。

## 基础迁移概念

### 迁移的必要性

```dart
// 版本 1：初始表结构
class TablesV1 extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get name => text()();
}

// 版本 2：添加新字段
class TablesV2 extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get name => text()();
  TextColumn get email => text().nullable()();  // 新增字段
  DateTimeColumn get createdAt => dateTime().clientDefault(() => DateTime.now)();
}
```

### 迁移策略

1. **增量迁移**：逐步添加新功能
2. **破坏性迁移**：重构现有结构
3. **数据迁移**：转换现有数据
4. **回滚迁移**：撤销变更

## 迁移实现

### 自动迁移

```dart
@DriftDatabase(tables: [Users, Posts])
class AppDatabase extends _$AppDatabase {
  @override
  int get schemaVersion => 2;  // 当前版本

  @override
  MigrationStrategy get migration => MigrationStrategy(
    onCreate: (m) async {
      // 创建所有表
      await m.createAll();
    },
    onUpgrade: (m, from, to) async {
      if (from == 1) {
        // 从版本1升级到版本2
        await _migrateV1ToV2(m);
      }
    },
  );

  Future<void> _migrateV1ToV2(Migrator m) async {
    // 添加新列
    await m.addColumn(users, users.email);
    await m.addColumn(users, users.createdAt);

    // 创建索引
    await m.createIndex(
      Index('idx_users_email', 'CREATE INDEX idx_users_email ON users(email)'),
    );
  }
}
```

### 手动迁移

```dart
class ManualMigrationDatabase extends _$ManualMigrationDatabase {
  @override
  MigrationStrategy get migration => MigrationStrategy(
    onUpgrade: (m, from, to) async {
      // 手动执行每个迁移步骤
      for (var i = from + 1; i <= to; i++) {
        await _runMigration(m, i);
      }
    },
  );

  Future<void> _runMigration(Migrator m, int version) async {
    switch (version) {
      case 2:
        await _migrateToV2(m);
        break;
      case 3:
        await _migrateToV3(m);
        break;
    }
  }
}
```

## 数据转换迁移

### 列重命名

```dart
Future<void> _renameColumn(Migrator m) async {
  // 添加新列
  await m.addColumn(users, users.newColumnName);

  // 复制数据
  await customStatement(
    'UPDATE users SET new_column_name = old_column_name',
  );

  // 删除旧列（如果需要）
  await customStatement(
    'ALTER TABLE users DROP COLUMN old_column_name',
  );
}
```

### 数据类型转换

```dart
Future<void> _convertDataType(Migrator m) async {
  // 为新类型添加临时列
  await m.addColumn(products, products.priceDouble);

  // 转换数据
  await customStatement('''
    UPDATE products
    SET price_double = CAST(price_integer / 100.0 AS REAL)
  ''');

  // 重命名列
  await customStatement('ALTER TABLE products RENAME COLUMN price_integer TO price_old');
  await customStatement('ALTER TABLE products RENAME COLUMN price_double TO price');
}
```

### 表重构

```dart
Future<void> _refactorTable(Migrator m) async {
  // 创建新表结构
  await customStatement('''
    CREATE TABLE users_new (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      username TEXT NOT NULL UNIQUE,
      email TEXT NOT NULL UNIQUE,
      full_name TEXT,
      created_at DATETIME DEFAULT CURRENT_TIMESTAMP
    )
  ''');

  // 迁移数据
  await customStatement('''
    INSERT INTO users_new (id, username, email, full_name, created_at)
    SELECT id, username, email, first_name || ' ' || last_name, created_at
    FROM users
  ''');

  // 替换表
  await customStatement('DROP TABLE users');
  await customStatement('ALTER TABLE users_new RENAME TO users');

  // 重新创建索引
  await customStatement('CREATE INDEX idx_users_email ON users(email)');
}
```

## 高级迁移技术

### 条件迁移

```dart
Future<void> _conditionalMigration(Migrator m) async {
  // 检查列是否存在
  final hasOldColumn = await customSelect(
    'PRAGMA table_info(users)',
  ).map((row) => row.read<String>('name')).get();

  if (hasOldColumn.contains('old_column')) {
    // 执行迁移
    await customStatement('ALTER TABLE users DROP COLUMN old_column');
  }
}
```

### 批量数据迁移

```dart
Future<void> _migrateLargeDataset(Migrator m) async {
  const batchSize = 1000;

  // 获取总记录数
  final totalCount = await customSelect('SELECT COUNT(*) FROM old_table')
    .map((row) => row.read<int>('COUNT(*)'))
    .getSingle();

  // 分批迁移
  for (var offset = 0; offset < totalCount; offset += batchSize) {
    await customStatement('''
      INSERT INTO new_table (column1, column2)
      SELECT column1, column2 FROM old_table
      LIMIT $batchSize OFFSET $offset
    ''');
  }
}
```

### 外键约束处理

```dart
Future<void> _handleForeignKeys(Migrator m) async {
  // 临时禁用外键约束
  await customStatement('PRAGMA foreign_keys = OFF');

  try {
    // 执行迁移
    await customStatement('ALTER TABLE child_table ADD COLUMN new_parent_id INTEGER');

    // 更新外键引用
    await customStatement('''
      UPDATE child_table
      SET new_parent_id = (
        SELECT id FROM parent_table
        WHERE parent_table.old_id = child_table.parent_id
      )
    ''');

    // 删除旧外键列
    await customStatement('ALTER TABLE child_table DROP COLUMN parent_id');

    // 重命名新列
    await customStatement('ALTER TABLE child_table RENAME COLUMN new_parent_id TO parent_id');
  } finally {
    // 重新启用外键约束
    await customStatement('PRAGMA foreign_keys = ON');
  }
}
```

## 迁移测试

### 迁移测试框架

```dart
class MigrationTest {
  late AppDatabase database;

  setUp(() async {
    // 使用内存数据库进行测试
    database = AppDatabase(NativeDatabase.memory());
  });

  test('migration from v1 to v2', () async {
    // 设置初始模式（v1）
    await database.customStatement('''
      CREATE TABLE users (
        id INTEGER PRIMARY KEY,
        name TEXT NOT NULL
      )
    ''');

    // 运行迁移
    await database.customStatement('PRAGMA user_version = 1');
    await (database as dynamic).migration.onUpgrade(database, 1, 2);

    // 验证新结构
    final tables = await database.customSelect(
      'SELECT name FROM sqlite_master WHERE type="table"',
    ).get();

    expect(tables.map((t) => t.read<String>('name')), contains('users'));

    // 验证新列
    final columns = await database.customSelect(
      'PRAGMA table_info(users)',
    ).get();

    final columnNames = columns.map((c) => c.read<String>('name')).toList();
    expect(columnNames, contains('email'));
    expect(columnNames, contains('created_at'));
  });
}
```

## 迁移版本管理

### 版本控制

```dart
class VersionControlledDatabase extends _$VersionControlledDatabase {
  @override
  int get schemaVersion => 5;

  @override
  MigrationStrategy get migration => MigrationStrategy(
    onUpgrade: (m, from, to) async {
      // 应用增量迁移
      for (var version = from + 1; version <= to; version++) {
        await _applyMigration(m, version);
      }
    },
    beforeOpen: (details) async {
      // 验证数据库完整性
      await _validateDatabaseIntegrity();
    },
  );

  Future<void> _applyMigration(Migrator m, int version) async {
    switch (version) {
      case 2:
        await _addEmailColumn(m);
        break;
      case 3:
        await _createPostsTable(m);
        break;
      case 4:
        await _addIndexes(m);
        break;
      case 5:
        await _refactorUserProfiles(m);
        break;
    }
  }
}
```

### 迁移历史记录

```sql
-- 迁移历史表
CREATE TABLE schema_migrations (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  version INTEGER NOT NULL,
  description TEXT NOT NULL,
  applied_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  success BOOLEAN DEFAULT TRUE,
  error_message TEXT
);

-- 记录迁移执行
migration_log:
INSERT INTO schema_migrations (version, description)
VALUES (:version, :description);
```

## 回滚策略

### 可逆迁移

```dart
class ReversibleMigration {
  Future<void> up(Migrator m) async {
    // 正向迁移
    await m.addColumn(users, users.deletedAt);
  }

  Future<void> down(Migrator m) async {
    // 逆向迁移
    await customStatement('ALTER TABLE users DROP COLUMN deleted_at');
  }
}
```

### 数据备份

```dart
Future<void> _backupBeforeMigration() async {
  final timestamp = DateTime.now().millisecondsSinceEpoch;

  // 创建表备份
  await customStatement('''
    CREATE TABLE users_backup_$timestamp AS
    SELECT * FROM users
  ''');

  // 记录备份信息
  await customStatement('''
    INSERT INTO migration_backups (table_name, backup_table, created_at)
    VALUES ('users', 'users_backup_$timestamp', CURRENT_TIMESTAMP)
  ''');
}
```

## 总结

数据迁移是数据库演进的核心：

- **版本管理**：明确的版本控制
- **增量迁移**：逐步演进策略
- **数据转换**：安全的数据迁移
- **测试保障**：完整的测试覆盖
- **回滚支持**：可逆操作能力

正确实施迁移策略确保应用的稳定演进。

## 扩展阅读

- [架构检查](../docs/content/dart_api/schema_inspection.md)
- [数据库工具](../docs/content/tools/index.md)
- [版本管理最佳实践](../docs/content/guides/versioning.md)

---

*本章介绍了数据迁移，第 20 章将探讨多平台支持。*
