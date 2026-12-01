# `xinmiti/ui-skills` — 可视化 Web UI 设计系统技能库

> 拒绝安装盲盒：每一款收录的 UI Skill 都拆解自真实网页全站多页面与完整样式表，完整保留 **30% 皮相参数（色彩 / 字体 / 材质 / 圆角 / 断点）+ 70% 骨相结构（全站页面原型 / 留白 / 栅格比例 / 导航抽屉 / 交互韵律）**，并附带实拍预览截图与组件代码配方。
>
> 兼容 **Antigravity · Claude Code · Cursor · Codex · `npx skills` CLI**，支持按需单装任意一款风格。

---

## 一、快速使用 (Quick Start)

### 1. 查看库内已收录的所有 UI 风格
```bash
npx skills add xinmiti/ui-skills --list
```

### 2. 在任意新项目中单装某一款风格（不会拉取无关风格）
```bash
# 柔和幻彩无阴影毛玻璃编辑与社区风格 (Namun)
npx skills add xinmiti/ui-skills --skill namun-pastel-glass

# 纯暗黑宇宙极光 AI SaaS 营销着陆页与对话工作台 (AI company)
npx skills add xinmiti/ui-skills --skill cosmos-aurora-glass
```

### 3. 安装到本机全局目录（一次安装，所有项目共用）
```bash
npx skills add xinmiti/ui-skills --skill cosmos-aurora-glass -g
```

> **提示**：仓库根目录同时提供 [`plugin.json`](./plugin.json)（`v0.3.0`），可直接作为 **Antigravity Plugin** 挂载整套工具包；或者在 **SkillBox** 沙盒中粘贴具体子目录链接在线测跑：
> - `https://github.com/xinmiti/ui-skills/tree/main/skills/namun-pastel-glass`
> - `https://github.com/xinmiti/ui-skills/tree/main/skills/cosmos-aurora-glass`

---

## 二、已收录 UI 风格画册 (Visual Showcase)

| 编号 | Skill 名称 | 版本 & 覆盖范围 | 主视角首页预览 | 暗色首页 / 模式说明 | 核心子页实拍预览 | 单装命令 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| **#01** | [`namun-pastel-glass`](./skills/namun-pastel-glass/SKILL.md) | `v0.2.0` · **15 页全站 / 4 大页面原型**（45° 幻彩渐变 · 无阴影毛玻璃 · `8:4` + `3` 列 + 长文详情/归档/表单） | <img src="./skills/namun-pastel-glass/assets/preview-light.png" width="240" alt="namun-pastel-glass light mode" /> | <img src="./skills/namun-pastel-glass/assets/preview-dark.png" width="240" alt="namun-pastel-glass dark mode" /> | <img src="./skills/namun-pastel-glass/assets/preview-detail.png" width="240" alt="namun-pastel-glass post detail" /> | `npx skills add xinmiti/ui-skills --skill namun-pastel-glass` |
| **#02** | [`cosmos-aurora-glass`](./skills/cosmos-aurora-glass/SKILL.md) | `v0.2.0` · **2 页实测 · 55,538 字符 CSS · 暗黑宇宙极光**（`#05010d` 纯暗空 · `Unbounded` + `Manrope` · `131.19deg` 极光渐变 · 9 段着陆页 + `150px` 左栏 AI 工作台 + `.popup` 弹窗） | <img src="./skills/cosmos-aurora-glass/assets/preview-light.png" width="240" alt="cosmos-aurora-glass dark aurora hero" /> | **Dark-only（仅暗色模式）**<br/>锁死 `#05010d` 纯暗画布，无亮/暗切换开关，主图即暗黑首页（未伪造 `preview-dark.png`） | <img src="./skills/cosmos-aurora-glass/assets/preview-detail.png" width="240" alt="cosmos-aurora-glass AI workspace app" /> | `npx skills add xinmiti/ui-skills --skill cosmos-aurora-glass` |

### `#01 · namun-pastel-glass` 风格精要 (`v0.2.0`)
- **设计原型**：全站多页面完整反推自 [Namun Modern Blog & Magazine Theme](https://demo.mobanwang.com/mb/lo202601/202601086/html/index.html)（覆盖全部 15 个真实 HTML 模板与完整 `app.css` + `croothemes-toolkit.css`）。
- **核心视觉基因 (DNA)**：
  - **背景层**：`45deg` 固定全屏幻彩渐变（亮色 `#e6fbff -> #f3e6ff -> #e7ebff` / 暗色 `body.dark-mode` `#39999f -> #7947b1 -> #4878b1`），页面壳层透明透出底层光晕。
  - **材质层**：实测精确值 `rgba(255, 255, 255, 0.3)` + `backdrop-filter: blur(5px)` + `1px solid #ffffff` 无阴影毛玻璃（暗色切换 `0.05` 与 `rgba(255, 255, 255, 0.1)` 描边；粘性滚动顶栏 `0.5` + `blur(20px)`；Hero 浮层 `0.7` + 暗色模式锁死 `#333/#444` 深色文字例外）。
  - **字体与配色**：`Plus Jakarta Sans`（标题 600：`h1–h6` `36/28/24/20/18/16px`）搭配 `Jost`（UI 正文 `16px/1.5`、长文阅读 `.post-single .content` `17px/1.7`）；主色 `#c5a4f8` 薰衣草紫、`30×1px` 标题下划线、75×75px 榜单图与 5 色分类角标。
  - **4 大全站骨相原型 (15 页全覆盖)**：
    1. **首页变体 (`index` / `personal` / `freebies`)**：`8:4` 杂志分栏 + `Trending`、`personal` 全宽轮播 + 2 列栅格、`freebies` `48px` Jost `.cta` + 无侧栏 3 列栅格。
    2. **长文详情与媒体页 (`post-classic` / `post-wide` / `post-full` / `post-gallery` / `post-video` / `post-audio`)**：全站唯一 `715px` 居中阅读列、`overlay-post` 宽封面、16:9 视频/音频容器、引用块/图注/表格、标签与复制栏、上下篇、作者卡及 `80px` 缩进嵌套评论（无详情面包屑）。
    3. **归档、作者主页与 7 挂件侧栏 (`category` / `author`)**：透明 `.page-header` + `—` 面包屑、作者个人名片、2 列 `.post-grid` vs `255×210px` `.post-list` 横向流、`Most Popular` (`1, 2, 3`) 与 `35×35px` 分页器。
    4. **工具页与全局交互浮层 (`contact` / `404` / `style-guide` / `privacy-policy`)**：`8:4` 联系表单、`.fs-60` 404 页、双层 `0.8` 飞出下拉菜单、`blur(50px)` 搜索遮罩、`300px` 移动端侧滑抽屉与进度环返顶按钮。
- **深入查阅**：[完整规范 SKILL.md](./skills/namun-pastel-glass/SKILL.md) · [组件 CSS 配方 components.md](./skills/namun-pastel-glass/references/components.md) · [4 大页面骨架 page-templates.md](./skills/namun-pastel-glass/references/page-templates.md)

### `#02 · cosmos-aurora-glass` 风格精要 (`v0.2.0`)
- **设计原型**：全站实测反推自 [AI company — All-in-One AI Platform HTML Template (202602027)](https://demo.mobanwang.com/mb/lo202602/202602027/html/index.html)（覆盖全部 2 个真实 HTTP 200 页面 `index.html` / `app.html`、8 个常见幻觉路由 404 核验、完整 `style.min.css` `55,538` 字符及 `js/app.js` `14,477` 字符）。
- **核心视觉基因 (DNA)**：
  - **纯暗黑专属画布 (Dark-Only)**：无 `:root` 变量、无 `.light-mode` / `.dark-mode` 类与主题切换开关，锁死 `#05010d` 深空背景（聚焦态对话面板 `#281c32`），以 `blur(400px)` / `blur(208px)` / `blur(100px)` 极光椭圆球体（`.main-blur` / `.main-blur-2` / `.app__main-blur` / `.popup__blur`）营造深空景深；因此仅存档真实渲染首页 `preview-light.png` 与工作台子页 `preview-detail.png`，**不伪造 `preview-dark.png`**。
  - **渐变、毛玻璃与输入面分层**：`131.19deg` 五色标极光渐变（`#f85e76 -> #a324b0 -> #7807cd -> #514fd8 -> #2baedf`）；`blur(40px)` + `rgba(255,255,255,.1)` + `1px solid rgba(255,255,255,.3)` 悬浮胶囊顶栏（全站唯一投影 `0 30px 60px 0 rgba(0,0,0,.25)`）；`blur(4px)` 暗色透明渐变卡片（`.interface__card` / `.offer__card` / `.agitation`）；`mask-composite: exclude` 渐变描边 `Upgrade PRO` 按钮；`.request__form` 纯白 `#fff` 输入框与页脚/弹窗 `rgba(255,255,255,.1)` 半透输入框严格分层。
  - **自托管字体与断点矩阵**：`Unbounded`（400/500，镀铬银灰渐变标题 `38px` / Bento 卡标题 `17px`）搭配 `Manrope`（400/500/600，正文 `14px/135%`、工作台空态标题 `30px`、对话文本 `16px/140%`），内置 13 个宽度 `@media` 断点（`<=1800px` 至 `<=359px`）与 `(hover:hover)` 指针态。
- **2 大全站骨相原型 & 弹窗浮层**：
  1. **Archetype 1 (`index.html` AI SaaS 营销着陆页 · 9 大分段)**：非粘性顶栏（`<=980px` 折为 `order: -1` 汉堡钮 + `90%` 左侧滑玻璃抽屉与旋转 `#ffb712` 星标按钮）→ 50/50 首屏 + 右出血静态产品截图 → `Swiper` `4000ms` 线性走马灯 → 3 列 12 行 `grid-template-areas` Bento 宫格（仅 `card6` `Open Demo` 可跳）→ 4 列 12 格开放内细线价格矩阵（`#7001d3` ScrollTrigger 垂直指示条）→ 2×2 社区特性 + 右出血 `.globe` → 单开手风琴 FAQ → 底部对齐 3 连 Offer 卡（中间 `02.` 满铺极光渐变）→ 纯白输入框申请区 → 4 浮标玻璃横幅与 3 列页脚。
  2. **Archetype 2 (`app.html` AI 对话与工具工作台)**：`100vw × 100dvh` 视口锁死，左侧 `150px` 模型导轨（`direction: rtl` 左侧滚动条，激活态 `ChatGPT` + 6 个触发 `unlock-popup` 的 PRO 模型 + `Account`/`Settings`；`<=767px` 收折为 `60px` 顶栏 + `190px` 侧滑抽屉）；主工作区无完整顶栏与历史会话栏，仅左上/右上角标（`Upgrade PRO` / `ChatGPT 4.1`）、居中 `900px` 对话流（`#7001d3` 用户气泡 vs 无框左对齐 AI 正文）与 `588px` `#autoResize`（`44px..172px`）输入舱。
  3. **全套 `.popup` 弹窗**：`385px` 登录弹窗（`520px` 顶部光晕 + 密码显隐开关 + 自定义复选框）、`700px` 40/60 分栏注册弹窗、`765px` 满铺极光渐变 PRO 付费墙弹窗（`$ 2500 -> $ 89/year`）。
- **深入查阅**：[完整规范 SKILL.md](./skills/cosmos-aurora-glass/SKILL.md) · [组件 CSS 配方 components.md](./skills/cosmos-aurora-glass/references/components.md) · [2 大页面与弹窗骨架 page-templates.md](./skills/cosmos-aurora-glass/references/page-templates.md)

---

## 三、高还原度 AI 调用提示词模板

装好 Skill 后，如果希望在新项目里一次性打出 **90%+ 全站级还原度**，推荐直接使用下面的指令召唤 AI：

### 场景 A：从 0 新建多页面 / SaaS / AI 工作台应用
> **柔和编辑风 (`namun-pastel-glass`)**：
> “请加载并严格遵循 `namun-pastel-glass` skill（同时参考 `references/components.md` 与 `references/page-templates.md`），帮我构建一个【你的产品定位，例如：AI 提示词灵感库 / 开发者文档与社区】。请同时落地它的**皮相**（45° 幻彩固定渐变底、无阴影 `rgba(255,255,255,0.3)` + `blur(5px)` + `1px #ffffff` 描边毛玻璃、`Plus Jakarta Sans` + `Jost` 字体、明暗双模式及 Hero 深色文字例外）与**多页面骨相**（`1164px` 居中漂浮画布、`72px` 悬浮顶栏、首页 `8:4` + `3` 列画廊、以及对应的详情阅读页、归档筛选侧栏与联系表单页）。”
>
> **暗黑宇宙极光风 (`cosmos-aurora-glass`)**：
> “请加载并严格遵循 `cosmos-aurora-glass` skill（同时参考 `references/components.md` 与 `references/page-templates.md`），帮我构建一个【你的产品定位，例如：多模型 AI SaaS 平台官网 + AI 对话工作台】。请严格锁定其**纯暗黑皮相**（`#05010d` 纯暗画布 + 无主题切换、`Unbounded` 镀铬渐变标题 + `Manrope` 正文、`131.19deg` 五色标极光渐变与 `blur(400px)` 光晕球、胶囊顶栏唯一阴影、申请表单纯白输入框与页脚/弹窗半透输入框分层）与**双页面骨相**（非粘性 9 段式营销着陆页 + `150px` 左栏 / `900px` 居中对话流 / `588px` `#autoResize` 工作台 + `.popup` 弹窗）。”

### 场景 B：重构已有的老项目界面
> “请读取对应的 UI skill（如 `namun-pastel-glass` 或 `cosmos-aurora-glass`）及 `references/components.md`、`references/page-templates.md` 来重塑当前项目 UI。**注意：不要只修改配色 CSS 变量**——请同步对齐其核心空间骨架（例如 `namun-pastel-glass` 的居中悬浮 `1164px` 毛玻璃架构，或 `cosmos-aurora-glass` 的 `1360px` 营销着陆页 + `150px` 左栏无顶栏 AI 工作台），补齐自托管/对应字体族，并严格遵循红线规则。”

---

## 四、持续扩充指南 & 仓库结构

每当你发现新的优质参考网页，都可以按照 [`docs/REVERSE_WORKFLOW.md`](./docs/REVERSE_WORKFLOW.md) 中的**全站多页面强制爬取六步法**进行反推，并将新目录提交到 `skills/`：

```text
ui-skills/
├── README.md                               # 带实拍预览图的 UI 选款画册
├── plugin.json                             # Antigravity Plugin 描述清单 (v0.3.0)
├── assets/
│   └── logo.svg                            # 仓库/插件矢量图标
├── docs/
│   └── REVERSE_WORKFLOW.md                 # 全站六步法标准化网页反推入库手册 (SOP)
└── skills/
    ├── namun-pastel-glass/                 # #01 v0.2.0 全站柔和幻彩无阴影毛玻璃风格
    │   ├── SKILL.md
    │   ├── references/
    │   │   ├── components.md               # 完整 CSS 组件、暗色例外与断点配方
    │   │   └── page-templates.md           # 4 大页面原型 HTML 骨架
    │   └── assets/
    │       ├── preview-light.png           # 亮色首页预览
    │       ├── preview-dark.png            # 暗色首页预览
    │       └── preview-detail.png          # 长文详情子页预览
    └── cosmos-aurora-glass/                # #02 v0.2.0 纯暗黑宇宙极光 AI SaaS 与工作台
        ├── SKILL.md
        ├── references/
        │   ├── components.md               # 55,538 字符 style.min.css 配方 + JS 状态机 + 13 断点
        │   └── page-templates.md           # 9 段营销首页、AI 工作台与 3 类弹窗 HTML 骨架
        └── assets/
            ├── preview-light.png           # 暗黑首页首屏实拍预览（主视角）
            └── preview-detail.png          # AI 对话工作台实拍预览（Dark-only 无 preview-dark.png）
```
