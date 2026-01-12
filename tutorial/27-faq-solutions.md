# 第 27 章：常见问题解答

## 常见问题与解决方案

### 编译问题

#### Q: 编译时出现 "part 'database.g.dart' not found"

A: 运行代码生成命令：

```bash
dart run build_runner build
```

#### Q: 生成的文件不更新

A: 清理缓存并重新生成：

```bash
dart run build_runner clean
dart run build_runner build
```

### 运行时问题

#### Q: 数据库文件找不到

A: 检查数据库路径配置，确保应用有文件系统权限。

#### Q: 外键约束错误

A: 启用外键支持：

```sql
PRAGMA foreign_keys = ON;
```

### 查询问题

#### Q: 查询返回空结果

A: 检查 WHERE 条件和数据类型匹配。

#### Q: N+1 查询问题

A: 使用 JOIN 或预加载关联数据。

### 性能问题

#### Q: 查询速度慢

A:

- 检查是否缺少索引
- 使用 EXPLAIN QUERY PLAN 分析查询
- 考虑分页查询

#### Q: 内存使用过多

A:

- 限制查询结果数量
- 使用流式查询
- 及时关闭数据库连接

## 总结

常见问题解答提供了快速解决 Drift 使用中遇到问题的指南，大多数问题都有明确的解决方案。

---

*本章介绍了常见问题解答，第 28 章将探讨社区工具。*
