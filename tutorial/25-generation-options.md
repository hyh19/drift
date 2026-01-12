# 第 25 章：代码生成选项

## 代码生成配置

Drift 的代码生成可以通过 `build.yaml` 文件进行详细配置。

## 基本配置

### build.yaml 配置

```yaml
targets:
  $default:
    builders:
      drift_dev:
        options:
          # 启用数据类
          data_class: true

          # 启用伴生类
          companion: true

          # 启用管理器
          manager: true

          # 启用 DAO
          dao: true

          # SQL 方言
          sql:
            dialects:
              - sqlite
```

### 高级选项

```yaml
targets:
  $default:
    builders:
      drift_dev:
        options:
          # 模块化构建
          modular:
            enabled: true
            library_name: my_app_database

          # 自定义序列化
          json_serialization:
            enabled: true
            library: json_annotation

          # 类型转换器
          type_converters:
            - my_app.TypeConverter1
            - my_app.TypeConverter2

          # 查询优化
          query_optimization:
            enabled: true
            inline_constants: true
```

## 总结

代码生成选项提供了灵活的配置能力，可以根据项目需求定制生成代码的行为。

---

*本章介绍了代码生成选项，第 26 章将探讨示例应用。*
