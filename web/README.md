# web/

TypeScript/React 前端工作区。业务请求应通过 IPC 交给后端处理，前端不直接访问系统资源。

## 文档索引

## 对外接口

Tauri 根据[应用配置](../core/tauri.conf.json)在仓库根目录运行[前端脚本](package.json)。

- `npm run -w web dev` — 默认在 `http://localhost:15174` 提供页面。端口被占用时启动失败。
- `npm run -w web build` — 类型检查通过后生成 `web/dist/`，入口为 `index.html`。

## 内部设计

[main.tsx](src/main.tsx) 将[欢迎页](src/App.tsx)挂载到 `#root`。页面不依赖 Tauri，可在浏览器中独立预览。

[Vite](vite.config.ts) 固定端口以匹配 Tauri 的 `devUrl`。`outDir` 和 `frontendDist` 分别以 `web/` 和 `core/` 为基准，指向同一目录。

## 目录结构

```text
@/web/
├── src/                # 前端源码
│   └── tsconfig.json   # 浏览器端类型检查
├── index.html          # 页面入口
│
├── package.json        # 前端依赖与脚本
├── tsconfig.json       # 共用编译选项与 Vite 配置的类型检查
├── vite.config.ts      # 开发服务器与构建配置
│
├── eslint.config.js    # ESLint 配置
├── .prettierrc.cjs     # Prettier 配置
├── .prettierignore     # 格式化忽略规则
│
└── README.md           # 本目录说明
```
