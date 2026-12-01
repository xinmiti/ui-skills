# 网址反推入库流水线 (Full-Site URL -> UI Skill SOP)

本手册规范了如何将任意令人惊艳的参考网站，**从全站多页面与完整样式表层面**稳定反推为可直接跨项目复用的 UI Skill，并收录进 `xinmiti/ui-skills` 仓库。

核心理念：**30% 皮相参数（Visual Tokens） + 70% 骨相结构（Multi-Page Spatial & Layout Grammar）**。
- **严禁只抓单一首页（`index.html`-only 盲区）**：仅凭首页截图会漏掉长文详情页排版、媒体容器、多级下拉、搜索遮罩、移动端侧滑抽屉、表单控件、分页与暗色模式特殊例外，还会导致凭感觉估算毛玻璃透明度或脑补不存在的挂件（例如未核实的订阅盒、Instagram 宫格或详情页面包屑）。

---

## 一、目录与命名规范

每反推一个新网站，只需在仓库的 `skills/` 目录下新建一个**纯小写短横线命名（kebab-case）**的子目录：

```text
skills/<kebab-case-name>/
├── SKILL.md                       # 必需：YAML 元数据 + 四段式核心规范（含多页面骨相）
├── references/
│   ├── components.md              # 必需：完整 CSS 与交互组件配方（含暗色模式与全量断点）
│   └── page-templates.md          # 必需：全站各页面原型的结构化 HTML 骨架
└── assets/
    ├── preview-light.png          # 必需：亮色首页渲染截图（挂载于根目录 README 画册）
    ├── preview-dark.png           # 可选：若包含暗色双生模式则一并存档
    └── preview-detail.png         # 推荐：长文详情/核心子页面实拍预览图
```

### 强约束（防踩坑）
1. **目录名与 `name` 完全一致**：`skills/foo-bar/SKILL.md` 头部的 `name:` 必须同样是 `foo-bar`，否则 `npx skills add xinmiti/ui-skills --skill foo-bar` 将无法精确匹配。
2. **YAML 字符串安全加引号**：若 `description`（或其他标量字段）中包含 `#hex` 色值（空格后接 `#`）或 `: ` 冒号，**必须使用双引号 `description: "..."` 包裹**，否则 YAML 1.2 解析器与 `npx skills --list` 会将 ` #...` 误判为行内注释而从半截截断！
3. **元数据完整性**：Frontmatter 的 `metadata` 推荐写入：
   ```yaml
   ---
   name: <kebab-case-name>
   description: "一段面向 AI Agent 的英文或中英双语触发描述，精准点名视觉基因、排版特征与全站页面原型适用场景（含 #hex 或冒号时必须加双引号）。"
   metadata:
     author: xinmiti
     version: "0.2.0"
     source_url: <参考网站原始 URL>
     origin_theme: <原网页主题或品牌风格名称>
     repo_url: https://github.com/xinmiti/ui-skills/tree/main/skills/<kebab-case-name>
     install_cmd: npx skills add xinmiti/ui-skills --skill <kebab-case-name>
   ---
   ```

---

## 二、全站多页面强制爬取六步法 (Full-Site Multi-Page Crawling SOP)

每次收到参考网址后，必须按顺序完成以下 **6 个维度的全站采集与核验**，严禁跳过任何一步：

1. **步骤 1 · 首页与首页变体测绘 (Home & Variants)**
   - 打开主首页以及导航栏 `Home` 下拉中的全部同级变体（例如 Magazine / Personal / Freebies 落地页）。
   - 记录最大容器宽度、顶栏高度与粘性克隆态（Sticky Clone）、首屏分栏比例、全宽轮播与 Hero CTA 字号差异。
2. **步骤 2 · 全站导航与页脚站点地图枚举 (Nav & Footer Sitemap Discovery)**
   - 逐一展开顶部导航全部一级菜单、多级嵌套飞出菜单（Flyout / Megamenu）与页脚全部栏目链接。
   - 列出全站真实可达的页面清单，并**实测排查常见幻觉路由**（如不存在的 `about.html`、`login.html`、`search.html` 应明确标注 404，避免后续编造）。
3. **步骤 3 · 内容详情页、长文排版与评论区 (Content Detail, Prose & Comments)**
   - 逐一打开所有文章版式与媒体格式变体（如经典双栏 `post-classic`、宽图渐变头图 `post-wide`、无侧栏居中窄列 `post-full`、相册 `post-gallery`、视频 `post-video`、音频 `post-audio`）。
   - 实测长文 `.content` 正文字号与行高、`h1–h6` 阶梯与外边距、正文列表 vs 侧栏列表差异、`blockquote` / `figure` / `.table` / `hr`、标签与分享复制栏、上下篇卡片、作者简介框、嵌套评论缩进以及回复表单。
4. **步骤 4 · 归档页、个人主页、侧栏全栈小部件与分页 (Archive, Profile, Widgets & Pagination)**
   - 打开分类归档页（核实 `.page-header` 是否透明无边框、面包屑分隔符、是否缺失文章数角标）与作者档案页（作者卡片布局与头像尺寸）。
   - 对比多列网格卡片（`.post-grid`）与横向图文流（`.post-list` + 内联作者栏）尺寸差异。
   - 逐一清点侧栏真实存在的小部件（并**证伪幻觉部件**，例如确认是否真的存在 Newsletter 订阅框或 Instagram 宫格），记录有序榜单计数规则与分页器方格尺寸。
5. **步骤 5 · 功能页、表单、404、全局浮层与暗色例外 (Utility, Forms, 404, Overlays & Dark Mode)**
   - 打开联系页（表单栅格与全宽按钮）、404 页、Style Guide、隐私政策页。
   - 触发并提取所有动态浮层样式：多级双层毛玻璃下拉菜单、全屏搜索遮罩（`.search-popup`）、移动端 `300px` 侧滑抽屉（`.mobile-navbar`）、返回顶部进度圆环（`.go-top-wrap`）。
   - 在真实切换暗色模式后检查全站页面：**重点记录是否存在暗色模式反色例外**（例如浅色渐隐封面浮层上刻意锁死深色文字）。
6. **步骤 6 · 100% 样式表与响应式断点通读 (100% Stylesheets & Breakpoints)**
   - 完整读取核心 CSS（如 `app.css` 全文）及辅助工具样式表（如 `croothemes-toolkit.css` 间距/圆角/字号矩阵），**严禁仅靠肉眼猜测 `rgba` 透明度与 `blur` 像素值**。
   - 完整导出全部 `@media` 响应式断点与移动端退化规则。

---

## 三、`SKILL.md` 必备四段式解剖结构

每份反推生成的 `SKILL.md` 必须包含以下 4 个章节，并给出从真实 CSS 与多页面 DOM 实测的数字：

1. **## 1. Visual Tokens (皮相参数)**
   - **Backdrop / Background**：亮暗双模式背景色、渐变角度与色标。
   - **Surface Elevation & Controls**：卡片、粘性顶栏、Hero 浮层、下拉菜单、搜索遮罩、移动端抽屉、表单输入框的真实 `rgba` 透明度、`backdrop-filter`、`border`、`box-shadow` 与暗色例外。
   - **Typography Pairing & Full Scale**：标题/正文字体族与字重，UI 正文 vs 长文阅读正文、`h1–h6`、Section/Widget 下划线、卡片/榜单/按钮/标签/角标完整字号与缩略图阶梯。
   - **Accent, Radius & Breakpoints**：主色与辅助色板、容器/控件/头像圆角矩阵、全量 `@media` 断点阈值。

2. **## 2. Spatial & Layout Grammar (骨相结构 — 全站多页面原型)**
   - 必须覆盖全局壳层（顶栏/页脚/浮层）以及全部子页面原型：**Home 首页变体**、**Detail 内容详情与长文媒体页**、**Archive 归档/作者/侧栏挂件/分页**、**Utility 表单/404/规范页与交互抽屉**，明确标注边界差异（如哪类页面有/无面包屑、哪类页面无侧栏）。

3. **## 3. Hierarchy & Anti-Slop Red Lines (层级与防走样红线)**
   - 明确禁止什么（如：`Never add box-shadow`、暗色模式封面文字禁止误反白、禁止给文章详情页乱加面包屑、禁止脑补未在原站出现过的侧栏挂件等）。

4. **## 4. Signature Micro-Interactions (标志性微交互)**
   - 提炼 3–4 个最具辨识度的交互细节（如：斜光扫掠按钮、标题左起生长下划线、框内柔和 `scale(1.05)` 缩放、下拉项 hover 右移高光），并把完整 CSS 配方写入 `references/components.md`。

---

## 四、配套产物清单

- **`references/components.md`**：提供可直接复用的标准 CSS 代码块（背景、明暗毛玻璃、粘性顶栏、双层下拉、搜索遮罩、移动抽屉、表单/表格/手风琴、长文排版、榜单计数器、评论嵌套、全量响应式断点），并说明配套工具类比例尺度。
- **`references/page-templates.md`**：沉淀全站 4 大页面原型的 HTML 结构骨架，确保 AI 在构建首页、详情页、归档页、联系/404 页时结构 100% 对位。
- **`assets/preview-light.png` / `preview-dark.png` / `preview-detail.png`**：保存真实渲染截图，挂载于根目录 `README.md` 选款画册。

---

## 五、一键复用 AI 反推提示词

以后看到喜欢的网页时，进入本仓库工作区，把下面这段提示词直接发给 Antigravity / Claude Code：

```text
请帮我用浏览器打开参考网址：<你的目标网址>

严格执行 `docs/REVERSE_WORKFLOW.md` 的「全站多页面强制爬取六步法」，不要只看单一首页：
1. 遍历首页及全部变体、展开所有导航下拉/页脚链接并实测全站可达页面（剔除幻觉路由）；
2. 分别打开文章详情/媒体/长文页、分类归档/作者/分页页、联系表单/404/规范页，触发搜索遮罩/下拉/移动抽屉与暗色模式（重点检查反色例外）；
3. 完整读取站点核心 CSS 与工具样式表及全部 `@media` 断点，拿到 100% 真实的 rgba/blur/字号/间距数值；
4. 按 `skills/namun-pastel-glass` 的 v0.2.0 标准，在 `skills/<kebab-case-name>/` 下生成：
   - `SKILL.md`（含精确元数据 `version`、4 段式皮相/多页面骨相/红线/微交互）
   - `references/components.md` 与 `references/page-templates.md`
   - `assets/preview-light.png`（及如有暗色 `preview-dark.png`、核心子页 `preview-detail.png`）；
5. 最后将新风格更新到根目录 `README.md` 的「已收录 UI 风格画册」与详介区中。
```
