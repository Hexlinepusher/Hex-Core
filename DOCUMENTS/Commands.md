# 命令说明

以下命令均在项目根目录执行。入口由[根 package.json](../package.json)定义，前端任务转交给 [web/package.json](../web/package.json)。

## 环境要求

- Node.js 版本满足根配置的 `^20.19.0 || >=22.12.0`，使用 npm 管理工作区依赖。
- 构建桌面应用或运行 Rust 检查时，需要 Rust 与 Cargo；[core/Cargo.toml](../core/Cargo.toml)声明 Rust 最低版本为 `1.88.0`。Rust 检查还使用 `rustfmt` 和 `clippy`。
- 桌面应用需要对应平台的编译工具链和系统依赖，按 [Tauri 环境准备](https://v2.tauri.app/start/prerequisites/)配置。

## 安装依赖

```powershell
npm ci
```

按照根目录的 `package-lock.json` 安装根项目与 `web` 工作区的 Node 依赖。Rust 依赖由后续 Cargo 构建或检查命令处理。

## 开发

| 命令              | 入口与作用                                                |
| ----------------- | --------------------------------------------------------- |
| `npm run web:dev` | 单独启动 `web/` 的 Vite 开发服务器，在浏览器中预览前端    |
| `npm run app:dev` | 启动 Tauri 开发流程，先启动前端开发服务器，再运行桌面应用 |

当前前端开发地址配置为 `http://localhost:5173`，由 [Vite 配置](../web/vite.config.ts)和 [Tauri 配置](../core/tauri.conf.json)共同约定。Vite 启用了固定端口检查，端口被占用时不会自动换端口。

应用命令通过 `cross-env TAURI_DIR=core` 指向 `core/`；前端启动步骤由 Tauri 的 `beforeDevCommand` 调用。当前页面展示模板标题和说明，没有调用自定义 Tauri 命令，可以独立使用浏览器预览。

## 构建

| 命令                | 处理过程                                                       | 默认产物                                                        |
| ------------------- | -------------------------------------------------------------- | --------------------------------------------------------------- |
| `npm run web:build` | 在 `web/` 执行 TypeScript 类型检查，通过后由 Vite 构建         | `web/dist/`                                                     |
| `npm run app:build` | Tauri 通过 `beforeBuildCommand` 构建前端，再编译并打包桌面应用 | `core/target/release/`，安装包等打包产物位于其 `bundle/` 子目录 |

应用构建使用 `core/tauri.conf.json` 中的 `frontendDist` 读取 `web/dist/`。具体打包格式由该配置和当前目标平台决定。

## 检查与修复

| 检查命令             | 修复命令           | 作用范围                                                                                           |
| -------------------- | ------------------ | -------------------------------------------------------------------------------------------------- |
| `npm run type:check` | —                  | 在 `web/` 执行 `tsc --noEmit`，检查类型而不生成编译文件                                            |
| `npm run lint:check` | `npm run lint:fix` | 在 `web/` 执行 ESLint；修复命令使用 `--fix`                                                        |
| `npm run form:check` | `npm run form:fix` | 在 `web/` 使用 Prettier 检查或格式化脚本列出的 TypeScript、JavaScript、JSON、Markdown 和 YAML 文件 |
| `npm run rust:check` | `npm run rust:fix` | 在 `core/` 执行 rustfmt 与 Clippy                                                                  |

`form:check` 和 `form:fix` 的路径范围是 `web/`，不包含根目录、`DOCUMENTS/` 或 `core/`。

`rust:check` 先执行 `cargo fmt --check`，再执行 `cargo clippy -- -D warnings`。`rust:fix` 先运行 `cargo fmt`，再使用 Clippy 自动修复可处理的问题；其参数允许工作区已有未提交或已暂存的修改。

[合并前检查](../.github/workflows/pre-merge-check.yml)按上述范围执行前端和 Rust 检查。[骨架检查](../.github/workflows/workspace-skeleton-check.yml)检查必需的仓库文件是否存在。

## 清理

```powershell
npm run clean
```

删除 `web/dist/` 和 `core/target/`。后者包含 Rust 编译缓存、应用可执行文件和打包产物。
