# 工作留痕 · 静态站点

单文件自包含 HTML 项目，无构建步骤、无前端框架；页面内引用的 AI 接口为可选配置，不配置也可完整使用。

## 文件结构

| 文件 | 说明 |
|---|---|
| `index.html` | 落地页：产品介绍、价格（9.9 元 / 原价 19.9 划线）、场景痛点、功能说明、FAQ、购买入口 |
| `app.html` | 工作留痕与计划应用：计划清单、卡片拖动进度、一键留痕、照片佐证、日/周/月/年一键成文总结 |
| `template.html` | 工作总结模板包：日报、周报、月报、年度 4 套口径 + 常用表述 |

## 本地预览

在本目录启动任意静态服务器即可，例如：

```bash
python3 -m http.server 8080
# 浏览器打开 http://localhost:8080
```

直接双击 `index.html` 也能打开；涉及本地存储、导出备份的功能以 HTTP/HTTPS 环境为准。

## 当前发布：GitHub Pages（中立域名，无第三方标识注入）

- 仓库：`horseyear/gongzuo-liuhen-site`，分支 `main`，站点根目录 `/`。
- 访问地址：https://horseyear.github.io/gongzuo-liuhen-site/
- 推送 `main` 分支后 GitHub Pages 自动重新构建发布。
- 入口：`/index.html` 落地页，`/app.html` 应用，`/template.html` 模板包。
- 页面为纯静态 HTML，不含第三方运行时、评论挂件或平台水印；不要使用旧的 `doubao.link` 链接（外层会注入平台标识）。

## 迁移到 Cloudflare Pages（后续可选）

### 方式 A：Git 仓库连接

1. Cloudflare 控制台 → Workers & Pages → Create → Pages → Connect to Git，选择本仓库。
2. 构建配置：**Framework preset** 留空；**Build command** 留空；**Build output directory** 填仓库根目录（`/` 或 `.`，依界面提示）。
3. 保存后自动部署，获得 `*.pages.dev` 域名；之后可把自定义域名切过来。

### 方式 B：直传资产

```bash
npx wrangler pages deploy .
```

或在 Pages 控制台选择「Upload assets」，上传本目录全部文件。

## 购买按钮配置

落地页脚本中的两个变量：

- `BUY_URL`：商品付款链接；留空时点击购买会弹出购买说明弹层。
- `DEMO_URL`：体验版链接，当前指向站内 `./app.html`。

改完保存并重新部署即可生效。

## 数据与隐私说明

应用数据只保存在使用设备的浏览器本地存储中，不上传任何服务器；可在应用内导出 JSON 备份与 CSV 记录，换设备时通过导入备份迁移。清理浏览器缓存前请先导出备份。

## 价格与售后口径

- 买断制，不按月订阅；标价 9.9 元，划线原价 19.9 元。
- 虚拟商品，付款后自动发货；非质量问题不支持无理由退款（以商品页公示为准）。
