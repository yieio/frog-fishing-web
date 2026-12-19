# 青蛙钓鱼 · 网页版

俯视 2D 手绘休闲游戏网页版，PC 浏览器与手机浏览器自适应。`index.html` 为单文件产物，素材已内嵌，可直接打开或部署到 Vercel。

## Vercel 自动部署

1. 在 GitHub 新建仓库后，把本目录推送到 `main` 分支。
2. 在 Vercel 导入该 GitHub 仓库：Framework Preset 选择 **Other**，Root Directory 保持 `.`，无需 Build Command，Output Directory 保持 `.`。
3. 之后每次向 `main` 分支推送提交，Vercel 会自动重新部署。

也可以直接使用 Vercel CLI 部署：`npx vercel --prod`。

## 文件

- `index.html`：游戏页面（单文件，含脚本与内嵌素材）
- `vercel.json`：响应头配置