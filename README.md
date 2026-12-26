# 王智申 | 视觉设计师作品集

仓库名 `20030613` 取自设计师生日数字，实际站点是**王智申的个人视觉设计作品集**（Cloudflare Pages 项目名 `wangzhishen-portfolio`）。首页 `<title>` 为「王智申 | 视觉设计师作品集」。

## 这个站点是做什么的

以活泼的视觉语言展示视觉设计方向与商业实践，覆盖品牌全案、书籍与文化创意、中文字体、AIGC 商业视觉、电商内容与潮流 IP 六大方向；同时呈现个人经历、核心能力与联系方式，可作为对外投递与接单的作品集名片。

首页项目卡片对应 6 个主要方向：毕棚沟品牌全案设计（42P VI 手册）、《非遗木版年画》书籍设计、中文字体设计精选、AIGC 商业视觉探索、详情页推文与海报、潮流熊猫 IP 设计。

## 页面与路由

这是一个纯前端单页应用，在 `src/main.jsx` 中按 `window.location.pathname` 自行切换页面：

| 路径 | 内容 |
| --- | --- |
| `/` | 首页：动态 Hero（视频 + 气泡背景）、经历 `#about`、项目 `#projects`、优势 `#strengths`、联系 `#contact` |
| `/bipenggou` | 毕棚沟品牌全案 / VI 手册展示 |
| `/woodblock` | 《非遗木版年画》书籍设计 |
| `/typedesign` | 中文字体与标题字设计 |
| `/aigcvisual` | AIGC 商业视觉与角色场景探索 |
| `/aigc` | AIGC 作品中心（AI 视频、AIGC IP 形象、AI 插画等分类入口） |
| `/aigcip` | AIGC 潮玩 IP 形象与衍生策略 |
| `/contentdesign` | 详情页设计、推文长图与商业海报 |
| `/ipdesign` | 潮流熊猫 IP 角色设定与周边应用 |

## 技术栈

Vite + React 19 + GSAP 3.15 + lucide-react，配合自研 `ScrollFloat` 滚动动效组件；无后端、无数据库，图片与视频素材分别放在 `src/assets/` 与 `public/`。

## 本地运行

```bash
pnpm install
pnpm dev       # http://127.0.0.1:5173
pnpm build     # 输出到 dist/
pnpm preview   # 本地预览构建结果
```

## 部署

`wrangler.toml` 已配置 Cloudflare Pages 参数：

```toml
name = "wangzhishen-portfolio"
compatibility_date = "2026-07-08"
pages_build_output_dir = "dist"
```

构建后可直接在 Cloudflare Pages 连接本仓库自动部署，或手动执行：

```bash
pnpm build
npx wrangler pages deploy dist --project-name=wangzhishen-portfolio
```
