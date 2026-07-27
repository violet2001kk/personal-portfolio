# Violet Chen — Portfolio Website

个人作品集网站。单页面，纯 HTML/CSS/JavaScript，无需构建工具或依赖。
主题：自然深绿系。

## 文件结构

```
violet-chen-portfolio/
├── index.html      ← 整个网站（结构 + 样式 + 脚本）
├── README.md       ← 本说明
└── images/         ← 所有图片（已为上线优化）
```

## 本地预览

- 直接双击 index.html 用浏览器打开；或
- VS Code 装 Live Server 扩展 → 右键 index.html → Open with Live Server。

---

## 如何上线（三选一）

### 方式 A — Netlify（最简单，几分钟）

1. 打开 https://app.netlify.com/drop
2. 把整个 `violet-chen-portfolio` 文件夹拖进网页
3. 立即得到一个网址（如 name.netlify.app）
4. 注册账号即可保住站点；之后改了文件，再拖一次就更新

改默认网址：Site settings → Change site name。

### 方式 B — GitHub Pages（适合配合 VS Code 长期维护）

1. 注册 github.com，新建一个仓库（如 portfolio）
2. 把文件夹里所有文件上传到仓库（网页可直接拖拽上传）
3. 仓库 Settings → Pages → Source 选 main 分支 → Save
4. 稍等一两分钟，网址为 你的用户名.github.io/portfolio
5. 以后在 VS Code 改完，git push 一下就自动更新

### 方式 C — Cloudflare Pages

1. 注册 dash.cloudflare.com → Workers & Pages → Create → Pages
2. 上传文件夹（或连接 GitHub 仓库）
3. 部署后得到 name.pages.dev 网址

---

## 自定义域名（可选，让网址是你的名字）

1. 在 Namecheap / Cloudflare / Porkbun 买域名
   （.com 约 $10–15/年；.film / .studio 也适合）
2. 在上面任一平台的 "Custom domain / Domain" 设置里，
   按引导把域名指向站点（平台会给出 DNS 记录）
3. 等 DNS 生效（几分钟到几小时），HTTPS 会自动配置

---

## 编辑指引

index.html 顶部 `<style>` 里的 `:root` 定义全站配色变量：
- `--paper` 背景 · `--ink` 主色 · `--ink-2` 次级 · `--grey` 说明文字
- `--line` 分割线 · `--slate` 森林绿点缀色

改这几个值即可整站换色。各板块用 `<section id="...">` 包裹，
id 同时是导航锚点。换图：把新图放进 images/，改对应 `<img src>`。

---
© Violet Chen
