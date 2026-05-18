# 壶中记静态站点

这是一个纯静态 HTML 项目，入口文件是 `index.html`。

## 本地结构

- `index.html`：页面入口，包含现有视觉、文案、样式和交互脚本
- `assets/`：预留资源目录
- `vercel.json`：Vercel 静态部署配置

## Vercel 部署建议

- Framework Preset: `Other`
- Build Command: 留空
- Output Directory: 留空
- Install Command: 留空

Vercel 会将仓库根目录视为静态站点直接发布。
