# core/

Rust 后端工作区。Tauri 只负责窗口、IPC 和打包，业务逻辑应由独立的后端内核实现。

## 文档索引

## 对外接口

`hex_core_app_lib::run()` 打开主窗口并进入事件循环。Tauri 返回错误时触发 `panic`。

[默认权限](capabilities/default.json)允许 `main` 窗口读取应用版本和监听事件。当前未注册自定义 IPC 命令。

## 内部设计

[main.rs](src/main.rs) 调用 [lib.rs](src/lib.rs) 中的 `run()`。Tauri 按 [tauri.conf.json](tauri.conf.json) 的配置，在开发时加载 Vite 页面，打包时嵌入前端产物。

## 目录结构

```text
@/core/
├── src/                # 桌面应用入口
│
├── Cargo.toml          # Rust 包与依赖
├── Cargo.lock          # Rust 依赖锁定
├── rustfmt.toml        # Rust 格式化
├── clippy.toml         # Rust 静态检查
│
├── tauri.conf.json     # Tauri 配置
├── build.rs            # Tauri 构建脚本
├── icons/              # 应用图标
├── capabilities/       # 窗口权限
│
└── README.md           # 本目录说明
```
