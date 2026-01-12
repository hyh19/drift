# supported.dart 代码解释

## 文件概述

这个文件实现了 Flutter 应用中数据库备份和恢复功能的 UI 和逻辑。它提供了完整的备份对话框界面和相关的数据处理方法。

## 主要组件

### BackupIcon 组件

```dart 13:25:examples/app/lib/screens/backup/supported.dart
class BackupIcon extends StatelessWidget {
  const BackupIcon({super.key});

  @override
  Widget build(BuildContext context) {
    return IconButton(
      onPressed: () =>
          showDialog(context: context, builder: (_) => const BackupDialog()),
      icon: const Icon(Icons.save),
      tooltip: 'Backup',
    );
  }
}
```

这是一个简单的图标按钮组件，用于触发备份对话框的显示。它使用了 Flutter 的 `IconButton` 组件，点击时会弹出备份对话框。

### BackupDialog 组件

```dart 27:75:examples/app/lib/screens/backup/supported.dart
class BackupDialog extends ConsumerWidget {
  const BackupDialog({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return AlertDialog(
      title: const Text('Database backup'),
      content: const Text(
        'Here, you can save the database to a file or restore a created '
        'backup.',
      ),
      actions: [
        TextButton(
          onPressed: () {
            createDatabaseBackup(ref.read(AppDatabase.provider));
          },
          child: const Text('Save'),
        ),
        TextButton(
          onPressed: () async {
            final db = ref.read(AppDatabase.provider);
            await db.close();

            // Open the selected database file
            final backupFile = await FilePicker.platform.pickFiles();
            if (backupFile == null) return;
            final backupDb = sqlite3.open(backupFile.files.single.path!);

            // Vacuum it into a temporary location first to make sure it's working.
            final tempPath = await getTemporaryDirectory();
            final tempDb = p.join(tempPath.path, 'import.db');
            backupDb
              ..execute('VACUUM INTO ?', [tempDb])
              ..dispose();

            // Then replace the existing database file with it.
            final tempDbFile = File(tempDb);
            await tempDbFile.copy((await databaseFile).path);
            await tempDbFile.delete();

            // And now, re-open the database!
            ref.read(AppDatabase.provider.notifier).state = AppDatabase();
          },
          child: const Text('Restore'),
        ),
      ],
    );
  }
}
```

这是核心的备份对话框组件，继承自 `ConsumerWidget`，使用了 Riverpod 状态管理。它提供了两个主要功能：

#### 保存备份功能

```dart 39:44:examples/app/lib/screens/backup/supported.dart
        TextButton(
          onPressed: () {
            createDatabaseBackup(ref.read(AppDatabase.provider));
          },
          child: const Text('Save'),
        ),
```

点击 "Save" 按钮会调用 `createDatabaseBackup` 函数，将当前数据库导出为备份文件。

#### 恢复备份功能

```dart 45:71:examples/app/lib/screens/backup/supported.dart
        TextButton(
          onPressed: () async {
            final db = ref.read(AppDatabase.provider);
            await db.close();

            // Open the selected database file
            final backupFile = await FilePicker.platform.pickFiles();
            if (backupFile == null) return;
            final backupDb = sqlite3.open(backupFile.files.single.path!);

            // Vacuum it into a temporary location first to make sure it's working.
            final tempPath = await getTemporaryDirectory();
            final tempDb = p.join(tempPath.path, 'import.db');
            backupDb
              ..execute('VACUUM INTO ?', [tempDb])
              ..dispose();

            // Then replace the existing database file with it.
            final tempDbFile = File(tempDb);
            await tempDbFile.copy((await databaseFile).path);
            await tempDbFile.delete();

            // And now, re-open the database!
            ref.read(AppDatabase.provider.notifier).state = AppDatabase();
          },
          child: const Text('Restore'),
        ),
```

恢复备份的流程较为复杂：

1. 首先关闭当前数据库连接
2. 使用文件选择器让用户选择备份文件
3. 打开选中的备份数据库文件
4. 将备份数据库 VACUUM 到临时位置进行验证
5. 将验证通过的数据库文件复制到原数据库位置
6. 重新创建数据库实例

### createDatabaseBackup 函数

```dart 77:94:examples/app/lib/screens/backup/supported.dart
Future<void> createDatabaseBackup(DatabaseConnectionUser database) async {
  final choosenDirectory = await FilePicker.platform.getDirectoryPath();
  if (choosenDirectory == null) return;

  final parent = Directory(choosenDirectory);
  final file = File(p.join(choosenDirectory, 'drift_example_backup.db'));

  // Make sure the directory of the file exists
  if (!await parent.exists()) {
    await parent.create(recursive: true);
  }
  // However, the file itself must not exist
  if (await file.exists()) {
    await file.delete();
  }

  await database.customStatement('VACUUM INTO ?', [file.absolute.path]);
}
```

这个函数负责创建数据库备份：

1. 让用户选择保存备份的目标目录
2. 确保目标目录存在，如果不存在则创建
3. 如果同名备份文件已存在则删除
4. 使用 SQLite 的 `VACUUM INTO` 命令创建数据库的压缩备份

## 依赖关系

文件导入了以下关键依赖：

- `drift/drift.dart` - Drift 数据库 ORM
- `sqlite3/sqlite3.dart` - 原生 SQLite3 库
- `file_picker/file_picker.dart` - 文件选择器
- `flutter_riverpod/flutter_riverpod.dart` - 状态管理

## 安全性考虑

代码在恢复备份时采用了谨慎的安全措施：

1. 先将备份数据库 VACUUM 到临时文件进行验证
2. 只有验证成功后才替换原数据库文件
3. 使用临时文件避免直接操作原数据库

## 错误处理

代码中包含了一些基本的错误处理：

- 检查文件选择器返回结果是否为空
- 确保目录存在后再进行文件操作
- 删除已存在的备份文件以避免冲突

## 平台兼容性

此代码适用于支持文件系统的平台（Android、iOS、桌面平台），不包括纯 Web 平台。
