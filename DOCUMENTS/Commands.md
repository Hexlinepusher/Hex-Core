# 命令速查

Hex-Core 的常用命令以 [../package.json](../package.json) 为准。

## 检查

```powershell
npm run type:check # 运行 TypeScript 类型检查
npm run form:check # 使用 Prettier 检查 web/ 下的文件格式
npm run lint:check # 运行 ESLint 检查
npm run rust:check # 运行 Rust 格式检查与静态分析
```

## 修复

```powershell
npm run form:fix # 使用 Prettier 格式化 web/ 下的文件
npm run lint:fix # 修复 ESLint 可修复问题
npm run rust:fix # 格式化 Rust 代码并应用 Clippy 自动修复
```

## 开发

```powershell
npm run web:dev # 启动 Vite 开发服务器
npm run app:dev # 启动 Tauri 开发环境
```

## 构建

```powershell
npm run web:build # 检查 TypeScript 类型并构建前端产物
npm run app:build # 构建完整应用
```

## 清理

```powershell
npm run clean # 删除 web/dist 和 core/target
```
