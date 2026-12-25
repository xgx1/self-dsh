---
name: storage-config-defaults
description: "新项目默认选型与交付规范：数据用 Turso，配置用 TOML（禁 YAML/JSON 配置），功能同步提供 CLI 结构化输出。"
---

# 数据与配置存储默认选型

## 适用场景
- 新项目初始化数据层或配置层
- 为已有项目新增存储、配置文件或持久化逻辑
- 桌面/工具类新功能需要对外暴露调用入口

## 要点/步骤
1. **数据存储：默认 Turso（本地嵌入式优先）**
   - Rust：使用 `turso` crate
   - Node/TS：使用 `@tursodatabase/database`
   - 启用 WAL 模式
   - 用 `PRAGMA user_version` 做 schema 版本门
   - 损坏或版本不兼容时**硬报错**，绝不静默清空数据
2. **配置存储：默认 TOML**
   - 路径示例：`~/.config/<tool>/config.toml`
   - 不再新增 JSON 配置文件
   - 不用 YAML；新建配置一律 TOML
3. **交付同步 CLI 版本**
   - 桌面/工具新功能同时提供 CLI 入口
   - 支持结构化输出（如 `--json`）
   - 退出码确定且稳定，便于 AI/脚本直接调用

## 检查清单
- [ ] 持久化层是否为 Turso 本地嵌入式库，并开启 WAL？
- [ ] 是否用 `PRAGMA user_version` 做版本门，且异常时硬报错而非清库？
- [ ] 配置文件是否为 TOML，且未新增 JSON 配置？
- [ ] 是否完全避免 YAML？
- [ ] 新功能是否同时提供 CLI 与 `--json` 结构化输出？
- [ ] CLI 退出码是否确定为可判定的语义？
