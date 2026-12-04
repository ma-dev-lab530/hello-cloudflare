# hello-cloudflare

Ma 的第一个项目：一个极简个人主页，部署在 Cloudflare Pages 上。

## 里面有什么

- `index.html` — 唯一的页面，无构建步骤，改文字就能上线
- 无框架、无依赖，打开即用

## 部署方式（Muse 代劳）

1. 在 GitHub `ma-dev-lab530` 下新建公开仓库 `hello-cloudflare`
2. 把这份代码 push 上去（Muse GitHub App 已选 All repositories，新仓库自动覆盖）
3. 在 Cloudflare 上新建 Pages 项目，指向该仓库，部署后给一个 `*.pages.dev` 临时地址

## 自己改

改 `index.html` 里的标题、介绍和链接，重新部署即可。想加功能时告诉 Muse，比如：
- 加一个 Workers 接口（`/api/hello`）
- 换成博客、作品集或工具页
