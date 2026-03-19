# Hello World on Cloudflare Pages

一个最小可用的静态 `Hello World` 项目，可直接托管到 Cloudflare Pages。

## 本地运行

```bash
npm install
npm run dev
```

启动后可在本地预览站点（由 `wrangler pages dev` 提供）。

## 推送到 GitHub

1. 在 GitHub 创建一个空仓库（例如：`hello-world-cloudflare`）。
2. 在项目根目录执行：

```bash
git init
git add .
git commit -m "feat: init hello world project"
git branch -M main
git remote add origin https://github.com/<your-username>/hello-world-cloudflare.git
git push -u origin main
```

## 部署到 Cloudflare（推荐：连接 GitHub 自动部署）

1. 登录 Cloudflare Dashboard。
2. 进入 **Workers & Pages** → **Create application** → **Pages** → **Connect to Git**。
3. 选择刚刚推送的 GitHub 仓库。
4. 构建设置：
   - Framework preset: `None`
   - Build command: （留空）
   - Build output directory: `.`
5. 点击 **Save and Deploy**。

## 可选：CLI 直接部署

```bash
npm install
npx wrangler login
npx wrangler pages project create hello-world-cloudflare
npx wrangler pages deploy . --project-name hello-world-cloudflare
```

