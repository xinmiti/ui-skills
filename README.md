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
npx skills add xinmiti/ui-skills --skill namun-pastel-glass
```

### 3. 安装到本机全局目录（一次安装，所有项目共用）
```bash
npx skills add xinmiti/ui-skills --skill namun-pastel-glass -g
```

> **提示**：仓库根目录同时提供 [`plugin.json`](./plugin.json)（`v0.2.0`），可直接作为 **Antigravity Plugin** 挂载整套工具包；或者在 **SkillBox** 沙盒中粘贴具体子目录链接在线测跑：
> `https://github.com/xinmiti/ui-skills/tree/main/skills/namun-pastel-glass`

---

## 二、已收录 UI 风格画册 (Visual Showcase)

| 编号 | Skill 名称 | 版本 & 覆盖范围 | 亮色首页预览 | 暗色首页预览 | 详情页实拍预览 | 单装命令 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| **#01** | [`namun-pastel-glass`](./skills/namun-pastel-glass/SKILL.md) | `v0.2.0` · **15 页全站 / 4 大页面原型**（45° 幻彩渐变 · 无阴影毛玻璃 · `8:4` + `3` 列 + 长文详情/归档/表单） | <img src="./skills/namun-pastel-glass/assets/preview-light.png" width="240" alt="namun-pastel-glass light mode" /> | <img src="./skills/namun-pastel-glass/assets/preview-dark.png" width="240" alt="namun-pastel-glass dark mode" /> | <img src="./skills/namun-pastel-glass/assets/preview-detail.png" width="240" alt="namun-pastel-glass post detail" /> | `npx skills add xinmiti/ui-skills --skill namun-pastel-glass` |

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

---

## 三、高还原度 AI 调用提示词模板

装好 Skill 后，如果希望在新项目里一次性打出 **90%+ 全站级还原度**，推荐直接使用下面的指令召唤 AI：

### 场景 A：从 0 新建多页面 / SaaS 应用
> “请加载并严格遵循 `namun-pastel-glass` skill（同时参考 `references/components.md` 与 `references/page-templates.md`），帮我构建一个【你的产品定位，例如：AI 提示词灵感库 / 开发者文档与社区】。请同时落地它的**皮相**（45° 幻彩固定渐变底、无阴影 `rgba(255,255,255,0.3)` + `blur(5px)` + `1px #ffffff` 描边毛玻璃、`Plus Jakarta Sans` + `Jost` 字体、明暗双模式及 Hero 深色文字例外）与**多页面骨相**（`1164px` 居中漂浮画布、`72px` 悬浮顶栏、首页 `8:4` + `3` 列画廊、以及对应的详情阅读页、归档筛选侧栏与联系表单页）。”

### 场景 B：重构已有的老项目界面
> “请读取 `namun-pastel-glass` skill 及 `references/components.md`、`references/page-templates.md` 来重塑当前项目 UI。**注意：不要只修改配色 CSS 变量**——请将紧贴屏幕边缘的工具侧边栏改造为居中悬浮 `1164px` 毛玻璃架构，在 `index.html` 补齐 `Plus Jakarta Sans` 与 `Jost` 字体，移除卡片阴影并统一替换为 `1px solid #ffffff`（暗色 `rgba(255,255,255,0.1)`）描边、斜光扫掠按钮与子页面对应的排版骨架。”

---

## 四、持续扩充指南 & 仓库结构

每当你发现新的优质参考网页，都可以按照 [`docs/REVERSE_WORKFLOW.md`](./docs/REVERSE_WORKFLOW.md) 中的**全站多页面强制爬取六步法**进行反推，并将新目录提交到 `skills/`：

```text
ui-skills/
├── README.md                               # 带首页亮暗与详情页实拍图的 UI 选款画册
├── plugin.json                             # Antigravity Plugin 描述清单 (v0.2.0)
├── assets/
│   └── logo.svg                            # 仓库/插件矢量图标
├── docs/
│   └── REVERSE_WORKFLOW.md                 # 全站六步法标准化网页反推入库手册 (SOP)
└── skills/
    └── namun-pastel-glass/                 # #01 v0.2.0 全站柔和幻彩无阴影毛玻璃风格
        ├── SKILL.md
        ├── references/
        │   ├── components.md               # 完整 CSS 组件、暗色例外与断点配方
        │   └── page-templates.md           # 4 大页面原型 HTML 骨架
        └── assets/
            ├── preview-light.png           # 亮色首页预览
            ├── preview-dark.png            # 暗色首页预览
            └── preview-detail.png          # 长文详情子页预览
```
