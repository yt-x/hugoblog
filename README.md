# hugoblog

个人博客源码（Hugo + PaperMod），线上地址：<https://sgldbhxs.top/hugoblog/>

这份 README 给写文章的人看：新建草稿、本地预览、正式发布、撤回，都在前四节。
配置、CI、主题这些维护者内容放在最后的「维护者」一节；改站点结构前先读 `AGENTS.md`。

## 一、新建文章

```bash
hugo new content posts/我的文章/index.md     # 带图用这个：页面包
hugo new content posts/我的文章.md           # 纯文字用这个：单文件
```

两条命令都只是在本机生成文件，**不会发布**。生成的内容长这样：

```yaml
---
title: '我的 文章'
date: '2026-12-20T22:51:12+08:00'
draft: true
tags: []
description: ""
---
```

新文章默认就是草稿（`draft: true`）。字段含义：

| 字段 | 说明 |
| --- | --- |
| `title` | 标题，默认由文件名生成（`my-post` → `My Post`） |
| `date` | 发布时间，默认当前时间；**不要写到未来**，见第三节 |
| `draft` | `true` 是草稿不上线，`false` 才发布 |
| `tags` | 标签；不填就不会进标签页 |
| `description` | 摘要，用于分享卡片与搜索引擎；留空回落正文开头 |
| `searchHidden` | 设为 `true` 站内搜索搜不到这篇，默认不写即可 |

模板只有 `archetypes/default.md` 一个，上面两个命令都复用它。
其余 PaperMod 开关（目录、阅读时长、分享按钮、字数、面包屑等）已在 `hugo.yml` 里统一设好，
单篇要覆盖时再往 front matter 里加（写法可参考 `content/posts/first-try.md`）。

## 二、草稿阶段：只有本地能看到

`draft: true` 的文章不会被 CI 构建，线上看不到，但在本地可以正常预览：

```bash
hugo server -D      # -D = 连草稿一起渲染 → http://localhost:1313/
```

不加 `-D` 时本地效果和线上一致，可以用来确认某篇草稿是否真的没被带上去。

**注意**：仓库是公开的，`draft` 只是一个构建开关，不是隐藏。带草稿的提交一旦 push，
虽然站点上看不到文章，但源文件在 GitHub 上谁都能翻到。不想公开的草稿就留在本地别 push
（或放到别的分支），不要指望改个目录名就藏起来。

## 三、正式发布

三步，缺一不可：

1. 把 front matter 的 `draft` 改成 `false`；
2. 确认 `date` 不晚于此刻——`date` 写在未来的文章 Hugo 会直接跳过，**不报错、不提示**；
   而且 CI 只在 push 时触发，过了那天也不会自己冒出来，得等下一次 push 才出现；
3. 提交并推送：

```bash
git add content/posts/我的文章/
git commit -m "post: 我的文章"
git push
```

推送 `main` 后 GitHub Actions 自动构建部署，通常 1～2 分钟。
确认方式：仓库的 Actions 变绿，然后打开 <https://sgldbhxs.top/hugoblog/> 看文章在不在。
页面有缓存，看不到更新先按 `Ctrl+F5`。

## 四、撤回与修改

- **改回草稿**：把 `draft` 改回 `true` 再 push，1～2 分钟后线上就看不到了，源文件还在。
- **删除文章**：删掉文件再 push，线上全量重建，页面随之消失。
- **改已发布的文章**：直接改内容再 push 即可，链接不变；改标题不会改链接（链接按目录/文件名生成）。
- **改链接（文件名）**：等于换新地址，旧链接失效，外部引用会断，非必要别改。

## 五、写正文与插图

正文是 Markdown。站点挂在 `https://sgldbhxs.top/hugoblog/` 这个**子路径**下，
开发环境则在根路径，所以图片路径写错时常常是「本地正常、线上 404」。可用写法就两种：

| 写法 | 开发 | 线上 |
| --- | --- | --- |
| 页面包：图与 `index.md` 同目录，正文写 `![](photo.png)` | 可用 | 可用 |
| 图放 `static/images/`，正文写 `![](/images/x.png)` 且配置开了 `canonifyURLs` | 可用 | 可用 |
| 正文写 `![](/images/x.png)`（当前没开 `canonifyURLs`） | 可用 | 线上 404 |
| 正文写 `![](images/x.png)`（不带点、也不是页面包） | 404 | 404 |

**推荐页面包**，零配置、开发与线上一致：

```text
content/posts/我的文章/
├── index.md
└── photo.png
```

封面同理：`cover.image` 写文件名并加 `cover.relative: true`。
注意 `{{< figure >}}` 短代码**不会**解析页面包内的资源，用它时只能配 `static/images/` 的根绝对路径写法。

## 六、常见问题

| 现象 | 先查这里 |
| --- | --- |
| 推送后文章没出现，Actions 却是绿的 | `draft: true`，或 `date` 写在未来 |
| 线上图片 404、本地正常 | 正文写了 `/images/...` 根绝对路径，且当前没开 `canonifyURLs` |
| 搜索搜不到文章 | 文章的 `searchHidden` 不能是 `true`，主题的搜索索引会跳过它 |
| 本地预览样式全无 | 主题子模块没检出，见「维护者 · 本地环境」 |
| 本地 `hugo` 报 `languageCode` 弃用告警 | 本机 Hugo 比 CI 新，不影响构建，见「维护者 · 本地环境」 |

---

## 维护者

### 技术栈

- Hugo（CI 固定 **0.147.3**；本机版本更高，多出的告警不影响构建）
- 主题 PaperMod，以 git submodule 钉在固定 commit
- 无额外前端构建链；样式走主题自带的 assets 管线

### 目录

```text
hugo.yml                                  # 主配置：主题、菜单、outputs、PaperMod params
config/development|production/hugo.yaml   # 按环境覆盖 baseURL 与图片路径
archetypes/default.md                     # 新建文章的模板（唯一一个）
content/                                  # 文章与页面
layouts/                                  # 项目层模板（覆盖主题同名部分）
themes/PaperMod/                          # 主题（submodule，勿手改）
static/images/                            # 站点图片
assets/css/extended/, assets/js/          # 自定义样式与脚本
.github/workflows/hugo.yaml               # 构建并部署到 GitHub Pages
```

### 配置与机制（改前对照 `AGENTS.md`）

- **配置是两层合并的**：根 `hugo.yml` 提供主题、菜单、outputs、PaperMod params；
  `config/<environment>/hugo.yaml` 只覆盖差异（baseURL 与图片路径），两者同时生效，
  不是「config 目录覆盖根文件」。检查合并结果：`hugo config --environment production`。
- **站点在子路径下**：项目站没有自己的 `CNAME`，靠用户站（`yt-x.github.io`）绑定的自定义域名
  向 `/hugoblog/` 下沉路由。生产环境的 `params.images`、favicon、label icon、头像路径
  因此都要带 `/hugoblog/` 前缀，否则线上 404。
- **`canonifyURLs` 默认没开**，开它有两条实测代价：① 46 个产物里 15 个会变
  （所有页面 HTML、RSS、JSON feed、`sitemap.xml`、搜索索引），是一次全站 URL 重写；
  ② 输出变成含域名的绝对地址 `https://sgldbhxs.top/hugoblog/images/x.png`，将来换域名
  （比如迁到 VPS）这些地址都要重新生成。所以默认走页面包；只有图片要多篇文章共用时才考虑开。
- **主题只有 home 的 JSON 模板**（`themes/PaperMod/layouts/_default/index.json`，供站内搜索）。
  section 的 JSON 由项目层 `layouts/posts/list.json.json` 提供，删掉它线上 `/posts/index.json`
  立刻 404，个人主页的博客卡会先吃一次 404 再回退 RSS。因果见 `decisions/`。
- **样式与脚本落地方式不同**：`assets/css/extended/*.css` 由主题 `head.html` 自动打进主样式包，
  **不要另写 `<link>`**；`assets/js/*.js` 不在打包范围，必须在 `layouts/partials/extend_head.html`
  里用 `resources.Get | minify | fingerprint` 取地址，手写固定路径会 404。图标类文件放 `static/`
  根目录，主题在 params 留空时会回退到 `apple-touch-icon.png`、`favicon.ico` 等默认路径。
- **不要改 `themes/` 里的文件**：升级子模块会丢，要覆盖就放项目层 `layouts/`。

### 部署

推送 `main` 触发 `.github/workflows/hugo.yaml`：CI 安装 Hugo 0.147.3，执行
`hugo --gc --minify --environment production --baseURL "<pages base_url>/"` 构建 `public/`，
再部署到 GitHub Pages。`--baseURL` 取自 Pages 输出，含 `/hugoblog` 子路径，
`config/production/hugo.yaml` 里的图片前缀必须与它一致。

`public/` 是构建产物，已被 `.gitignore` 忽略，不参与版本控制；本地构建也别往 `public/` 写。

### 本地环境

```bash
# 首次：检出主题子模块（沙箱环境 git submodule 不可用，替代方式见上层 ../AGENTS.md）
git submodule update --init --recursive

hugo server -D          # http://localhost:1313/
```

复刻线上构建（产物写到仓库外，避免污染工作区）：

```bash
hugo --environment production --minify \
     --baseURL "https://sgldbhxs.top/hugoblog/" \
     --destination ../.build-check
```

本机 Hugo（当前 0.169）高于 CI 的 0.147.3，会用新版弃用告警（如 `languageCode`、`locale`），
不影响构建，不必跟着改配置，以免 CI 的旧版本不认。

### 文档

| 文件 | 内容 |
| --- | --- |
| `AGENTS.md` | 机制、禁区与文档门禁（改动前先读） |
| `TODO.md` | 当前状态、下一步与阻塞 |
| `decisions/` | 取舍因果记录 |

```bash
python ~/.agents/tools/verify_docs.py .
```
