# Quiet Leverage — 静态站

这个目录由工作台自动生成。`public/` 是可直接部署的站点（无构建步骤）。

## 部署到 Cloudflare Pages（免费）

1. 在 GitHub 新建一个空仓库（不要勾选 README）。
2. 本目录执行：

```bash
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git branch -M main
git push -u origin main
```

3. Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git
   - Framework preset: **None**
   - Build command: **留空**
   - Build output directory: **public**
4. Deploy。之后每次 `git push` 会自动重新部署。

## 或者用 wrangler 一次性上传

```bash
npx wrangler pages deploy public --project-name quiet-leverage
```

## 自定义域名

Pages 项目 → Custom domains → 添加你的域名。没有域名时用 `*.pages.dev` 免费子域。

## 注意

- 这里的内容是工作台生成的。发布前请人工过一遍，尤其是 mock 模式下的占位内容。
- 不要提交 `data/`、`products/` 到公开仓库。
