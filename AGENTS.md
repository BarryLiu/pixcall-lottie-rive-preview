# Pixcall Lottie & Rive Preview Agent Guide

本仓库（`submodules/pixcall-lottie-rive-preview`）是 Pixcall 素材管理工具的开源插件，提供 **Lottie（`.json`/`.lottie`/`.lot`）** 与 **Rive（`.riv`）** 全离线预览、状态机交互、右侧检查器动效、自动/批量列表封面及动态 GIF 导出能力。

## 目录结构

- `src/main.ts`：详情页预览器（Lottie + JSON 原文抽屉 / Rive + 状态机交互抽屉）
- `src/inspector.ts`：右侧检查器实时动效预览
- `src/batch.ts`：批量补全封面与高阶 GIF 导出窗口
- `src/lottieParser.ts`：`.json`/`.lot`/`.lottie` (v1 & v2) 解析与普通 JSON 回退、`.riv` 识别
- `src/riveRuntime.ts`：按需加载的离线 Rive WASM 运行时、封面渲染与 GIF 导出
- `src/thumbnail.ts` & `src/gifExporter.ts`：离屏封面渲染与纯前端 GIF 编码
- `l10n/`：多语言文案（`zh-CN` / `zh-TW` / `en`）
- `manifest.json` / `manifest.dev.json`：生产与本地开发插件清单
- `tests/`：Node 内置单元测试

## 常用开发与验证命令

```bash
npm install
npm run dev             # 本地开发调试 (127.0.0.1:5173，宿主加载根目录 manifest.dev.json)
npm run typecheck       # TypeScript 类型检查
npm run test            # 运行全部单元测试 (tests/*.test.mjs)
npm run build           # 类型检查 + Vite 生产构建 (输出至 dist/)
npm run package:zip     # 打包发布用插件压缩包 (输出至 release/)
```

## 开发约束

- **100% 本地离线**：所有运行时依赖（`lottie-web`、`fflate`、`@rive-app/canvas`、`gifenc`）均随包内联/拷贝，禁止引入外部 CDN，且保持 Rive WASM 仅在打开 `.riv` 时按需加载。
- **普通 JSON 兼容**：非 Lottie 结构的 `.json` 必须安全回退为格式化 JSON 预览并在批量任务中跳过。
- **修改后必验**：提交前至少运行 `npm run typecheck`、`npm run test` 和 `npm run build`。
