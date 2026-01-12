# 抽屉组件实现分析

## 文件概述

`drawer.dart` 文件实现了 Todo 应用的主抽屉导航组件，主要用于显示和管理任务分类。该文件包含两个核心组件：`CategoriesDrawer`（分类抽屉）和 `_CategoryDrawerEntry`（分类条目），以及一个颜色选择辅助函数。

## 导入和依赖

```dart 1:8:examples/app/lib/screens/home/drawer.dart
import 'package:drift/drift.dart' hide Column;
import 'package:flutter/material.dart';
import 'package:flutter_colorpicker/flutter_colorpicker.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

import '../../database/database.dart';
import 'state.dart';
```

- **Drift**: 数据库 ORM 框架，用于数据操作
- **Flutter Material**: 基础 UI 组件库
- **flutter_colorpicker**: 颜色选择器组件
- **flutter_riverpod**: 状态管理框架
- **database.dart**: 应用数据库定义，包含 `CategoryWithCount` 等数据模型
- **state.dart**: 状态管理，包含 `activeCategory` 状态提供者

## CategoriesDrawer 组件

`CategoriesDrawer` 是一个 `ConsumerWidget`，负责渲染整个抽屉界面，显示所有分类及其统计信息。

```dart 9:47:examples/app/lib/screens/home/drawer.dart
class CategoriesDrawer extends ConsumerWidget {
  const CategoriesDrawer({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return Drawer(
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.stretch,
        children: [
          DrawerHeader(
            decoration: const BoxDecoration(color: Colors.orange),
            child: Text(
              'Todo-List Demo with drift',
              style: Theme.of(context)
                  .textTheme
                  .titleMedium
                  ?.copyWith(color: Colors.white),
            ),
          ),
          Flexible(
            child: StreamBuilder<List<CategoryWithCount>>(
              stream: ref.watch(AppDatabase.provider).categoriesWithCount(),
              builder: (context, snapshot) {
                final categories = snapshot.data ?? <CategoryWithCount>[];

                return ListView.builder(
                  itemBuilder: (context, index) {
                    return _CategoryDrawerEntry(entry: categories[index]);
                  },
                  itemCount: categories.length,
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}
```

### 组件结构

1. **DrawerHeader**: 橙色标题栏，显示应用名称
2. **StreamBuilder**: 监听数据库中的分类数据变化
3. **ListView**: 动态渲染分类条目列表

### 数据流

- 通过 `ref.watch(AppDatabase.provider).categoriesWithCount()` 获取包含分类及其任务数量的数据流
- `CategoryWithCount` 包含分类信息和该分类下的任务计数

## _CategoryDrawerEntry 组件

`_CategoryDrawerEntry` 是私有组件，负责渲染单个分类条目，包含颜色显示、名称、计数以及删除功能。

```dart 49:170:examples/app/lib/screens/home/drawer.dart
class _CategoryDrawerEntry extends ConsumerWidget {
  final CategoryWithCount entry;

  const _CategoryDrawerEntry({required this.entry});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final category = entry.category;
    final isActive = ref.watch(activeCategory)?.id == category?.id;

    String title;
    if (category == null) {
      title = 'No category';
    } else {
      title = category.name;
    }

    final rowContent = [
      if (category != null)
        Padding(
          padding: const EdgeInsets.only(right: 10),
          child: GestureDetector(
            onTap: () async {
              final newColor = await _selectColor(context, category.color);
              if (newColor != null) {
                final update = ref
                    .read(AppDatabase.provider)
                    .categories
                    .update()
                  ..whereSamePrimaryKey(category);
                await update.write(CategoriesCompanion(color: Value(newColor)));
              }
            },
            child: DecoratedBox(
              decoration: BoxDecoration(
                shape: BoxShape.circle,
                color: category.color,
              ),
              child: const SizedBox.square(dimension: 20),
            ),
          ),
        ),
      Text(
        title,
        style: TextStyle(
          fontWeight: FontWeight.bold,
          color:
              isActive ? Theme.of(context).colorScheme.secondary : Colors.black,
        ),
      ),
      Padding(
        padding: const EdgeInsets.all(8),
        child: Text('${entry.count} entries'),
      ),
    ];

    // also show a delete button if the category can be deleted
    if (category != null) {
      rowContent.addAll([
        const Spacer(),
        IconButton(
          icon: const Icon(Icons.delete_outline),
          color: Colors.red,
          onPressed: () async {
            final confirmed = await showDialog<bool>(
              context: context,
              builder: (context) {
                return AlertDialog(
                  title: const Text('Delete'),
                  content: Text('Really delete category $title?'),
                  actions: <Widget>[
                    TextButton(
                      child: const Text('Cancel'),
                      onPressed: () {
                        Navigator.pop(context, false);
                      },
                    ),
                    TextButton(
                      onPressed: () {
                        Navigator.pop(context, true);
                      },
                      child: const Text('Delete',
                          style: TextStyle(color: Colors.red)),
                    ),
                  ],
                );
              },
            );

            // can be null when the dialog is dismissed
            if (confirmed == true) {
              ref.read(AppDatabase.provider).deleteCategory(category);
            }
          },
        ),
      ]);
    }

    return Padding(
      padding: const EdgeInsets.symmetric(horizontal: 8),
      child: Material(
        color: isActive
            // ignore: deprecated_member_use
            ? Colors.orangeAccent.withOpacity(0.3)
            : Colors.transparent,
        borderRadius: BorderRadius.circular(8),
        child: InkWell(
          onTap: () {
            ref.read(activeCategory.notifier).state = category;
            Navigator.pop(context); // close the navigation drawer
          },
          child: Padding(
            padding: const EdgeInsets.all(8),
            child: Row(
              children: rowContent,
            ),
          ),
        ),
      ),
    );
  }
}
```

### 功能特性

1. **状态指示**: 当前选中的分类会高亮显示
2. **颜色编辑**: 点击颜色圆圈可以打开颜色选择器修改分类颜色
3. **分类切换**: 点击条目可以切换当前活跃分类并关闭抽屉
4. **删除功能**: 提供删除分类的确认对话框

### 特殊处理

- **无分类条目**: 当 `category` 为 null 时，显示 "No category" 文本且不显示颜色和删除按钮
- **删除确认**: 删除操作需要用户确认，避免误删

## 颜色选择功能

`_selectColor` 函数封装了颜色选择器的显示逻辑。

```dart 172:206:examples/app/lib/screens/home/drawer.dart
Future<Color?> _selectColor(BuildContext context, Color initial) {
  return showDialog(
    context: context,
    builder: (context) {
      return AlertDialog(
        title: const Text('Pick a color!'),
        content: SingleChildScrollView(
          child: BlockPicker(
            pickerColor: initial,
            onColorChanged: (color) => Navigator.pop(context, color),
          ),
          // Use Material color picker:
          //
          // child: MaterialPicker(
          //   pickerColor: pickerColor,
          //   onColorChanged: changeColor,
          //   showLabel: true, // only on portrait mode
          // ),
          //
          // Use Block color picker:
          //
          // child: BlockPicker(
          //   pickerColor: currentColor,
          //   onColorChanged: changeColor,
          // ),
          //
          // child: MultipleChoiceBlockPicker(
          //   pickerColors: currentColors,
          //   onColorsChanged: changeColors,
          // ),
        ),
      );
    },
  );
}
```

### 颜色选择器选项

代码注释中展示了三种不同的颜色选择器实现：

- **MaterialPicker**: Material Design 风格的选择器
- **BlockPicker**: 方块风格的选择器（当前使用）
- **MultipleChoiceBlockPicker**: 多选颜色选择器

## 核心实现模式

### 1. 响应式数据流

使用 Riverpod 的状态管理和 Drift 的数据流，实现实时数据更新：

```dart
// 监听分类数据变化
stream: ref.watch(AppDatabase.provider).categoriesWithCount()

// 监听当前活跃分类
final isActive = ref.watch(activeCategory)?.id == category?.id;
```

### 2. 数据库操作封装

通过 Drift 的查询构建器进行数据更新：

```dart
final update = ref
    .read(AppDatabase.provider)
    .categories
    .update()
  ..whereSamePrimaryKey(category);
await update.write(CategoriesCompanion(color: Value(newColor)));
```

### 3. 用户交互处理

统一的异步操作处理模式：

- 显示确认对话框
- 执行数据库操作
- 处理操作结果

### 4. UI 状态管理

结合 Riverpod 状态和 Material Design 实现状态驱动的 UI 更新。

## 数据模型关系

组件依赖以下数据结构：

- **Category**: 分类实体，包含 id、name、color
- **CategoryWithCount**: 扩展结构，包含分类信息和任务计数
- **activeCategory**: 当前选中的分类状态

这些模型定义在 `database.dart` 和相关数据层文件中，为抽屉组件提供了完整的数据支持。

## 设计特点

1. **模块化设计**: 将抽屉和条目分离，便于维护和扩展
2. **响应式更新**: 实时反映数据变化
3. **用户友好**: 提供视觉反馈和确认机制
4. **可扩展性**: 支持多种颜色选择器实现

该实现展示了 Flutter 应用中复杂 UI 组件的典型架构模式，结合现代状态管理和数据库框架。
