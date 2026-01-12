# Drift 数据库文档详解

## 概述

Drift 是一个为 Dart 和 Flutter 应用设计的反应式持久化库。本文档集合提供了对 Drift 官方文档的全面解析和深入讲解，涵盖从基础设置到高级功能的所有内容。

Drift 基于 sqlite3、sqflite 等数据库库构建，提供了类型安全、流式查询、流畅的查询 API 等高级特性。

## 文档目录

### 基础入门

- **[01-简介与概述](01-introduction-overview.md)** - Drift 的核心特性、优势和生态系统定位
- **[02-环境搭建](02-setup-installation.md)** - 完整的依赖配置和项目初始化指南
- **[03-数据库基础](03-database-basics.md)** - 数据库类的创建、表定义和基本操作

### Dart API 详解

- **[04-表定义](04-tables-definition.md)** - Dart 中定义数据库表的所有方法和最佳实践
- **[05-行对象](05-rows-classes.md)** - Drift 生成的行类详解和使用模式
- **[06-查询操作](06-select-operations.md)** - 选择查询的各种形式和高级用法
- **[07-写入操作](07-write-operations.md)** - 插入、更新、删除操作的完整指南
- **[08-表达式系统](08-expressions-system.md)** - 查询表达式的构建和组合
- **[09-流式查询](09-streams-queries.md)** - 反应式数据流的使用和原理
- **[10-事务处理](10-transactions-handling.md)** - 数据库事务的实现和管理
- **[11-数据访问对象](11-daos-pattern.md)** - DAO 模式的实现和应用
- **[12-数据库管理器](12-manager-api.md)** - 高级查询 API 的使用
- **[13-架构检查](13-schema-inspection.md)** - 数据库架构的运行时检查

### SQL API 详解

- **[14-SQL API 基础](14-sql-api-basics.md)** - SQL 文件的使用和类型安全 SQL
- **[15-自定义查询](15-custom-queries.md)** - 复杂 SQL 查询的编写
- **[16-SQL 扩展](16-sql-extensions.md)** - SQL 功能的扩展和定制
- **[17-SQL 类型系统](17-sql-types-system.md)** - SQL 中的数据类型处理
- **[18-SQL IDE 支持](18-sql-ide-support.md)** - SQL 开发工具和集成

### 高级特性

- **[19-数据迁移](19-migrations-guide.md)** - 数据库版本迁移的完整解决方案
- **[20-多平台支持](20-platforms-support.md)** - 跨平台数据库实现的差异
- **[21-隔离与并发](21-isolates-concurrency.md)** - 后台数据库操作和隔离机制
- **[22-类型转换器](22-type-converters.md)** - 自定义数据类型转换
- **[23-测试策略](23-testing-strategies.md)** - 数据库代码的测试方法

### 工具与集成

- **[24-开发者工具](24-devtools-integration.md)** - Drift DevTools 扩展使用
- **[25-代码生成选项](25-generation-options.md)** - 代码生成的配置和定制

### 实践指南

- **[26-示例应用](26-examples-applications.md)** - 实际项目中的应用模式
- **[27-常见问题](27-faq-solutions.md)** - 常见问题解答和最佳实践
- **[28-社区工具](28-community-tools.md)** - 第三方工具和扩展

## 学习路径建议

### 初学者路径

- 从第 1-3 章开始，了解 Drift 的基本概念和设置
- 阅读第 4-5 章，掌握表定义和数据模型
- 学习第 6-7 章的基础 CRUD 操作
- 探索第 9 章的流式查询特性

### 中级开发者路径

- 深入第 8 章的表达式系统
- 学习第 14-18 章的 SQL API
- 掌握第 19 章的数据迁移
- 了解第 20-21 章的多平台和并发处理

### 高级开发者路径

- 第 22-23 章的高级定制和测试
- 第 24-25 章的工具集成
- 第 26-28 章的实际应用和社区资源

## 核心概念图

```mermaid
flowchart TD
    A["Drift 生态系统"] --> B["类型安全"]
    A --> C["反应式查询"]
    A --> D["流畅 API"]
    A --> E["SQL 解析器"]

    B --> F["编译时验证"]
    B --> G["自动代码生成"]

    C --> H["自动更新流"]
    C --> I["状态同步"]

    D --> J["Dart 方法查询"]
    D --> K["链式调用"]

    E --> L["SQL 分析"]
    E --> M["类型推断"]
```

## 技术栈对比

| 特性 | Drift | sqflite | floor | moor |
|------|-------|---------|-------|------|
| 类型安全 | ✅ | ❌ | ✅ | ✅ |
| 流式查询 | ✅ | ❌ | ❌ | ✅ |
| SQL 解析 | ✅ | ❌ | ❌ | ✅ |
| 迁移工具 | ✅ | ❌ | ✅ | ✅ |
| 多平台 | ✅ | ✅ | ✅ | ✅ |

## 贡献与反馈

如果您发现文档中的错误或有改进建议，请访问 [Drift GitHub 仓库](https://github.com/simolus3/drift) 提交 Issue 或 Pull Request。

---

*本文档基于 Drift 官方文档 v{{ versions.drift }} 版本制作*"
