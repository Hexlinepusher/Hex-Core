# Hex-Core

Hex-Core 是一个跨平台本地 AI Agent 应用模板，用于派生可定制提示词、工作流、变量、工具和聊天界面的桌面应用。

## 快速开始

- Node.js 版本满足 [package.json](package.json) 声明的 `^20.19.0 || ^22.13.0 || >=24`，使用 npm 管理依赖。
- Rust 版本不低于 [core/Cargo.toml](core/Cargo.toml) 声明的 `1.88.0`，并安装 Cargo。
- 按 [Tauri 环境准备](https://v2.tauri.app/start/prerequisites/) 配置目标平台的编译工具链和系统依赖。

使用 Hex-Core 模板创建新仓库并克隆到本地，在仓库根目录安装依赖并启动桌面应用。

```powershell
npm ci
npm run app:dev
```

启动成功后，桌面窗口会显示 Hex-Core 欢迎页。前端开发地址为 `http://localhost:15174`。

## 文档索引

- [技术栈](DOCUMENTS/TechStack.md) — 应用框架、前后端技术和开发工具。
- [命令速查](DOCUMENTS/Commands.md) — 开发、构建、检查和清理命令。

## 工作区结构

```text
@/
├── core/README.md      # 后端工作区
├── web/README.md       # 前端工作区
│
├── DOCUMENTS/          # 公开文档
│   ├── TechStack.md    # 技术选型
│   └── Commands.md     # 命令说明
│
├── package.json        # Node 根配置
├── package-lock.json   # Node 依赖锁定
│
├── .github/workflows/  # GitHub Actions
├── .gitignore          # Git 忽略规则
├── .gitattributes      # Git 文件属性
│
├── .editorconfig       # 编辑器配置
│
├── CLAUDE.md           # 协作指南
├── CHANGELOG.md        # 变更日志
├── README.md           # 项目自述
└── LICENSE             # 开源许可证
```

## 许可证

本项目根据 GPL-2.0-only 许可证授权，详细内容请参阅 [LICENSE](LICENSE) 文件。
