# Hex-Core

Hex-Core 是用于派生本地 AI Agent 应用的跨平台桌面模板。当前工程提供 Tauri 运行时、Rust 入口、React 欢迎页，以及开发、构建和质量检查脚本。

项目将 Tauri 的职责限定为窗口、IPC 通道和打包，业务逻辑由自有后端内核承接。当前实现处于桌面骨架阶段，尚未注册自定义 IPC 命令或实现 Agent 业务。

## 文档索引

- [技术栈](DOCUMENTS/TechStack.md)：桌面框架、前后端与开发工具。
- [命令说明](DOCUMENTS/Commands.md)：开发、构建、检查和清理入口。
- [后端工作区](core/README.md)：桌面运行入口、配置与前端接线。
- [前端工作区](web/README.md)：页面入口、构建接口和渲染关系。
- [工作区规范](CLAUDE.md)：文档分工与维护约定。

## 快速开始

在仓库根目录操作，并准备以下环境：

- Node.js 满足 [package.json](package.json) 声明的 `^20.19.0 || >=22.12.0`。
- Rust 满足 [Cargo.toml](core/Cargo.toml) 声明的最低版本 `1.88.0`。
- 目标平台具备 [Tauri 所需的系统构建环境](https://v2.tauri.app/start/prerequisites/)。

安装依赖并启动桌面开发环境：

```powershell
npm ci
npm run app:dev
```

`npm ci` 在根目录统一安装 npm 工作区依赖。`app:dev` 通过 `TAURI_DIR=core` 指定桌面工程，Tauri 的开发前置命令启动 Vite，桌面窗口加载该开发页面。当前页面显示 Hex-Core 名称与模板介绍。

当前开发页面地址为 `http://localhost:5173`，前后端接入约定见[工作区结构](#工作区结构)。构建与检查命令见[命令说明](DOCUMENTS/Commands.md)。

## 工作区结构

```text
@/
├── .docs/                     # 本地工作过程资料
│   ├── wanto/                 # 需求与完成标准
│   ├── design/                # 方案与设计取舍
│   ├── plan/                  # 分组任务清单
│   ├── history/               # 已完成工作的历史
│   ├── references/            # 按需查阅的参考资料
│   └── trashcan/              # 待清理内容暂存区
├── DOCUMENTS/                 # 项目正式说明
│   ├── TechStack.md           # 技术栈
│   ├── Commands.md            # 命令与作用范围
│   └── 子目录README模板.md    # 模块说明的通用格式
├── core/                      # Rust 桌面工程与 Tauri 配置
├── web/                       # React 页面与前端构建配置
├── .github/workflows/         # 仓库骨架与技术栈检查
├── package.json               # npm 工作区与统一命令入口
├── package-lock.json          # 根目录及 web 的依赖锁定
├── .editorconfig              # 编辑器格式约定
├── .gitattributes             # Git 文本与二进制处理
├── .gitignore                 # 本地资料与生成文件的忽略规则
├── CLAUDE.md                  # 通用工作区规范
├── CHANGELOG.md               # 项目变更日志
├── README.md                  # 项目整体说明
└── LICENSE                    # 许可证
```

根 npm 工作区管理 `web/` 及桌面 CLI 依赖，由根 `package-lock.json` 锁定；`core/` 使用独立的 Cargo 工程，由 `core/Cargo.lock` 锁定 Rust 依赖。

[core/tauri.conf.json](core/tauri.conf.json) 与 [web/vite.config.ts](web/vite.config.ts) 共同定义前后端接入关系：开发时，`devUrl` 与 Vite 开发服务器的地址、端口对应；打包时，`frontendDist` 与 Vite 的 `outDir` 指向同一份前端产物，当前为 `web/dist/`。调整地址、端口或构建目录时，两侧配置须保持一致。

## 许可证

本项目根据 GPL-2.0-only 许可证授权，详细内容请参阅 [LICENSE](LICENSE) 文件。
