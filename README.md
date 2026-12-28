# www.fsyume.com

> FS 的个人技术博客，基于 VitePress 构建。
> 感谢 deepseek-v4.1-flash 与 OpenCode 协助迁移旧文章。

## 本地开发

需要 Node.js `^20.19.0` 或 `>=22.12.0`，推荐使用 Node.js 22。

```sh
npm ci
npm run docs:dev
```

构建并预览生产版本：

```sh
npm run docs:build
npm run docs:preview
```

文章格式和发布流程见 [博客文章书写规范](docs/others/博客文章书写规范.md)。

## 部署

- 国外线路：推送到 `main` 后由 GitHub Actions 发布到 GitHub Pages。
- 国内线路：由腾讯云 EdgeOne Pages 拉取仓库并执行 `npm run docs:build`。
