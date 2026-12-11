# web/

React 与 TypeScript 前端工作区，负责页面结构、样式和前端构建。当前页面呈现 Hex-Core 名称与模板介绍，构建产物交给相邻的 Tauri 桌面工程使用。

项目将系统对接和业务处理放在后端，前端通过约定的 IPC 接口接入。当前欢迎页没有调用后端接口，也没有维护业务状态。

## 文档索引

- [项目说明](../README.md)：整体结构与开发环境准备。
- [桌面工作区](../core/README.md)：窗口、权限与前端接入配置。
- [命令说明](../DOCUMENTS/Commands.md)：开发、构建及前端检查入口。
- [技术栈](../DOCUMENTS/TechStack.md)：界面、构建和开发工具。

## 对外接口

### 页面入口

开发时由 Vite 提供页面，打包时页面入口为构建产物中的 `index.html`。当前页面展示 Hex-Core 名称与模板介绍，可在浏览器或 Tauri 窗口中加载。

### 开发与构建

从仓库根目录使用以下命令：

| 命令                 | 作用与输出                                 |
| -------------------- | ------------------------------------------ |
| `npm run web:dev`    | 启动本工作区的 Vite 开发服务器             |
| `npm run web:build`  | 先运行 TypeScript 检查，再生成 `web/dist/` |
| `npm run type:check` | 检查前端类型，不输出构建文件               |
| `npm run lint:check` | 运行本工作区 ESLint 检查                   |

开发端口在 [vite.config.ts](vite.config.ts) 中设为 `5173`，并启用 `strictPort`。

前端依赖属于根 npm 工作区，应在仓库根目录安装。格式化及修复命令的范围见[命令说明](../DOCUMENTS/Commands.md)。

## 内部设计

### 挂载与渲染

[index.html](index.html) 提供 `#root` 容器，并通过模块脚本加载 [src/main.tsx](src/main.tsx)。`main.tsx` 检查容器，导入全局样式并创建 React 根节点；容器不存在时抛出错误。根组件由 `React.StrictMode` 包裹。

[src/App.tsx](src/App.tsx) 默认导出 `App()`，无参数，返回 `React.ReactElement`，负责欢迎页内容。`index.html → main.tsx → App.tsx` 构成当前页面链路。

### 样式与构建

[src/index.css](src/index.css) 导入 Tailwind CSS，`App.tsx` 使用类名表达布局、背景和文字样式。[vite.config.ts](vite.config.ts) 连接 Tailwind 与 React 插件，并将产物输出到本工作区的 `dist/`。

[tsconfig.json](tsconfig.json) 对 `src/` 启用严格类型检查且不输出文件。`build` 脚本先执行 `tsc --noEmit`，通过后再由 Vite 生成构建产物。

### 与桌面工程的协作

本工作区向桌面工程提供 Vite 开发页面和 `dist/` 构建产物。跨工作区的配置匹配与依赖管理约定见[根 README 的工作区结构](../README.md#工作区结构)。

## 目录结构

```text
@/web/
├── src/
│   ├── main.tsx            # React 挂载与样式入口
│   ├── App.tsx             # 欢迎页组件
│   ├── index.css           # Tailwind CSS 入口
│   └── vite-env.d.ts       # Vite 客户端类型声明
├── index.html              # 页面宿主与模块入口
├── package.json            # 前端依赖与工作区命令
├── tsconfig.json           # TypeScript 检查配置
├── vite.config.ts          # 开发服务器与构建配置
├── eslint.config.js        # ESLint 配置
├── .prettierrc.cjs          # Prettier 配置
├── .prettierignore         # 格式化忽略规则
└── README.md               # 页面接口与内部设计
```
