# state.dart - Riverpod 状态管理

## 概述

这个文件定义了应用中与分类和条目相关的状态管理逻辑，使用 Riverpod 作为状态管理解决方案。它包含两个主要的 Provider：一个用于管理当前选中的分类，另一个用于提供该分类下的条目流。

## 导入说明

```dart 1:4:examples/app/lib/screens/home/state.dart
import 'package:riverpod/riverpod.dart';
import 'package:riverpod/legacy.dart';

import '../../database/database.dart';
```

- `riverpod.dart`：导入核心的 Riverpod 功能，包括 `StateProvider` 和 `StreamProvider`
- `legacy.dart`：导入遗留的 Riverpod API，可能用于向后兼容
- `database.dart`：导入应用的核心数据库类，用于数据访问

## 状态定义

### activeCategory - 当前选中分类

```dart 6:6:examples/app/lib/screens/home/state.dart
final activeCategory = StateProvider<Category?>((_) => null);
```

这是一个 `StateProvider`，用于管理应用中当前选中的分类：

- **类型**：`StateProvider<Category?>` - 可空的 `Category` 类型
- **初始值**：`null` - 默认情况下没有选中任何分类
- **用途**：在 UI 中控制当前显示哪个分类的条目

`Category` 类型来自数据库层，包含分类的基本信息。通过使用 `StateProvider`，组件可以：

- 读取当前选中的分类
- 更新选中的分类（通过 `.state = newValue`）
- 监听分类变化来重新渲染 UI

### entriesInCategory - 分类条目流

```dart 8:13:examples/app/lib/screens/home/state.dart
final entriesInCategory = StreamProvider((ref) {
  final database = ref.watch(AppDatabase.provider);
  final current = ref.watch(activeCategory)?.id;

  return database.entriesInCategory(current);
});
```

这是一个 `StreamProvider`，用于提供当前选中分类下的所有条目：

- **类型**：`StreamProvider` - 返回异步数据流
- **依赖关系**：
  - `AppDatabase.provider`：监听数据库实例的变化
  - `activeCategory`：监听当前选中分类的变化
- **数据源**：调用 `database.entriesInCategory(current)` 方法

## 工作原理

### 状态流转过程

1. **初始状态**：
   - `activeCategory` 为 `null`
   - `entriesInCategory` 监听 `null` 分类 ID，显示所有条目或空列表

2. **用户选择分类**：
   - 用户在 UI 中选择一个分类
   - `activeCategory.state` 被设置为选中的 `Category` 对象
   - `entriesInCategory` 检测到 `activeCategory` 变化
   - 重新调用 `database.entriesInCategory(selectedCategory.id)`
   - UI 自动更新显示新分类的条目

3. **数据更新**：
   - 当数据库中的条目发生变化时，`entriesInCategory` 会发出新的数据流
   - UI 组件自动重新渲染以反映最新数据

### Provider 依赖关系

```mermaid
flowchart TD
    A["activeCategory (StateProvider)"] --> B["entriesInCategory (StreamProvider)"]
    B --> C["UI 组件 (Consumer/ConsumerWidget)"]
```

这种设计实现了：

- **响应式更新**：当分类改变时，条目列表自动更新
- **数据一致性**：确保 UI 始终显示正确分类的条目
- **内存效率**：只在需要时重新计算和获取数据

## 使用场景

这个状态管理设计适用于以下场景：

- **分类筛选**：用户可以在不同分类之间切换
- **动态内容显示**：根据选中分类实时更新条目列表
- **数据同步**：确保 UI 与数据库状态保持同步

## 与 UI 层的集成

在 Flutter 组件中，可以这样使用这些 Provider：

```dart
// 读取当前分类
final category = ref.watch(activeCategory);

// 监听条目变化
final entriesAsync = ref.watch(entriesInCategory);

// 在 Consumer 中使用
return Consumer(
  builder: (context, ref, child) {
    final category = ref.watch(activeCategory);
    final entriesAsync = ref.watch(entriesInCategory);
    
    return entriesAsync.when(
      data: (entries) => EntryList(entries: entries),
      loading: () => CircularProgressIndicator(),
      error: (error, stack) => ErrorWidget(error),
    );
  },
);
```

这种架构分离了状态管理逻辑和 UI 展示逻辑，使得代码更加模块化和可测试。
