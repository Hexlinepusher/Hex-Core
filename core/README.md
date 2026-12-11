# core/

Rust 桌面工作区，负责启动 Tauri 运行时，配置窗口、权限及打包资源，并连接前端开发页面和构建产物。

项目的设计边界是 Tauri 只承担窗口、IPC 通道和打包，业务逻辑由自有后端内核负责。当前源码实现了默认运行时入口，尚未加入业务内核或自定义 IPC 命令。

## 文档索引

- [项目说明](../README.md)：整体结构与最小启动方式。
- [前端工作区](../web/README.md)：页面入口、开发服务器与构建产物。
- [命令说明](../DOCUMENTS/Commands.md)：桌面开发、构建与 Rust 检查命令。
- [技术栈](../DOCUMENTS/TechStack.md)：项目使用的语言、框架和工具。

## 对外接口

### 运行入口

[src/main.rs](src/main.rs) 是桌面二进制入口，调用 [src/lib.rs](src/lib.rs) 暴露的 `hex_core_app_lib::run()`。

`run()` 不接收业务参数，返回类型为 `()`；它创建 Tauri 应用并运行。Tauri 运行失败时，当前入口通过 `expect` 触发 panic，错误说明为 `error while running tauri application`。

Rust 包名为 `hex-core-app`，库名为 `hex_core_app_lib`，最低 Rust 版本由 [Cargo.toml](Cargo.toml) 声明为 `1.88.0`。桌面开发和打包从仓库根目录使用 `npm run app:dev`、`npm run app:build`，根脚本通过 `TAURI_DIR=core` 指向本目录。

### 配置与前端输入

[tauri.conf.json](tauri.conf.json) 声明应用标识、窗口、前端接入和打包资源：

| 配置             | 当前约定                          |
| ---------------- | --------------------------------- |
| 产品名与窗口标题 | `Hex-Core`                        |
| 应用标识         | `com.hex-core.default`            |
| 初始窗口         | `800 × 600`，允许调整尺寸，非全屏 |
| 开发页面         | `http://localhost:5173`           |
| 开发前置命令     | `npm run -w web dev`              |
| 构建前置命令     | `npm run -w web build`            |
| 前端构建产物     | 相对本目录的 `../web/dist`        |

开发环境需要前端开发服务器，打包使用前端构建目录。前置命令由 Tauri 执行，完整应用构建仍需要目标平台的系统构建环境。

## 内部设计

### 启动与构建关系

桌面二进制将启动工作交给库入口，库入口通过 `tauri::Builder::default()` 创建运行时，并将 `tauri::generate_context!()` 生成的上下文传给 `run`。当前入口没有注册业务命令或托管业务状态，也未额外接入插件。

[build.rs](build.rs) 调用 `tauri_build::build()` 接入 Tauri 的构建步骤。应用配置、权限声明和图标分别保存在 `tauri.conf.json`、`capabilities/` 和 `icons/`，Rust 入口集中负责运行时启动。

### 权限与模块边界

[capabilities/default.json](capabilities/default.json) 为 `main` 窗口声明 `core:default` 权限。权限声明与应用运行入口分别维护，当前权限文件没有声明额外插件权限。

### 与前端构建的协作

桌面工程通过 `devUrl` 加载开发页面，通过 `frontendDist` 接收前端构建产物。跨工作区的配置匹配与依赖管理约定见[根 README 的工作区结构](../README.md#工作区结构)。

## 目录结构

```text
@/core/
├── src/
│   ├── main.rs             # 桌面二进制入口
│   └── lib.rs              # Tauri 运行时启动
├── capabilities/
│   └── default.json        # 默认窗口的权限声明
├── icons/                  # 打包图标资源
├── Cargo.toml              # Rust 包、依赖与最低版本
├── Cargo.lock              # Rust 依赖锁定
├── build.rs                # Tauri 构建接线
├── tauri.conf.json         # 窗口、前端接入与打包配置
├── rustfmt.toml            # Rust 格式配置
├── clippy.toml             # Rust 静态分析配置
└── README.md               # 运行接口与内部设计
```
