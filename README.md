# `xinmiti/ui-skills` — 可视化 Web UI 设计系统技能库

> 拒绝安装盲盒：每一款收录的 UI Skill 都拆解自真实网页案例，完整保留 **30% 皮相参数（色彩 / 字体 / 材质 / 圆角）+ 70% 骨相结构（留白 / 栅格比例 / 导航姿态 / 交互韵律）**，并附带实拍预览截图与组件代码配方。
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

> **提示**：仓库根目录同时提供 [`plugin.json`](./plugin.json)，可直接作为 **Antigravity Plugin** 挂载整套工具包；或者在 **SkillBox** 沙盒中粘贴具体子目录链接在线测跑：
> `https://github.com/xinmiti/ui-skills/tree/main/skills/namun-pastel-glass`

---

## 二、已收录 UI 风格画册 (Visual Showcase)

| 编号 | Skill 名称 | 风格关键词 | 亮色实拍预览 | 暗色实拍预览 | 单装命令 |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **#01** | [`namun-pastel-glass`](./skills/namun-pastel-glass/SKILL.md) | 45° 幻彩渐变 · 纯白描边无阴影毛玻璃 · `8:4` + `3` 列杂志风 | <img src="./skills/namun-pastel-glass/assets/preview-light.png" width="320" alt="namun-pastel-glass light mode" /> | <img src="./skills/namun-pastel-glass/assets/preview-dark.png" width="320" alt="namun-pastel-glass dark mode" /> | `npx skills add xinmiti/ui-skills --skill namun-pastel-glass` |

### `#01 · namun-pastel-glass` 风格精要
- **设计原型**：反推自 [Namun Modern Blog & Magazine Theme](https://demo.mobanwang.com/mb/lo202601/202601086/html/index.html)
- **核心视觉基因 (DNA)**：
  - **背景层**：`45deg` 固定全屏幻彩渐变（亮色 `#e6fbff -> #f3e6ff -> #e7ebff` / 暗色 `#39999f -> #7947b1 -> #4878b1`），页面壳层透明透出底层光晕。
  - **材质层**：`rgba(255, 255, 255, 0.34)` 无阴影半透毛玻璃 + `backdrop-filter: blur(8px)` + 极细纯白 `1px solid #ffffff` 描边（彻底禁用脏灰边框与厚重投影）。
  - **字体与配色**：`Plus Jakarta Sans`（标题 600）搭配 `Jost`（正文与交互 400）；主色 `#c5a4f8` 薰衣草紫配薄荷绿/淡天蓝/珊瑚粉分类角标。
  - **空间骨相**：`1164px` 居中漂浮画布、`72px` 悬浮透明顶栏、首屏 `8:4` 非对称主舞台+序号榜单、下方 `3` 列杂志画廊，附带斜光扫掠按钮与标题左起下划线动效。
- **最适合业务**：AI 工具展示台、独立开发者作品集、知识库/内容社区、现代轻盈感 SaaS 产品首页与控制台。
- **深入查阅**：[完整规范 SKILL.md](./skills/namun-pastel-glass/SKILL.md) · [组件代码配方 components.md](./skills/namun-pastel-glass/references/components.md)

---

## 三、高还原度 AI 调用提示词模板

装好 Skill 后，如果希望在新项目里一次性打出 **90%+ 还原度**（而不是只换个背景色），推荐直接使用下面的指令召唤 AI：

### 场景 A：从 0 新建项目页面
> “请加载并严格遵循 `namun-pastel-glass` skill（同时参考它的 `references/components.md`），帮我构建一个【你的产品定位，例如：AI 提示词灵感库 / 个人开发者作品集】。请同时落地它的**皮相**（45° 幻彩固定渐变底、无阴影 `1px #ffffff` 描边毛玻璃、`Plus Jakarta Sans` + `Jost` 字体、明暗双模式）与**骨相**（`1164px` 居中漂浮留白、`72px` 悬浮顶栏、首屏 `8:4` 主舞台与榜单分栏、下方 `3` 列卡片画廊）。”

### 场景 B：重构已有的老项目界面
> “请读取 `namun-pastel-glass` skill 及 `references/components.md` 来重塑当前项目 UI。**注意：不要只修改配色 CSS 变量**——请将紧贴屏幕边缘的工具侧边栏改造为居中悬浮 `1164px` 毛玻璃杂志流架构，在 `index.html` 补齐 `Plus Jakarta Sans` 与 `Jost` 字体，移除卡片阴影并统一替换为 `1px solid #ffffff` 描边与斜光扫掠按钮。”

---

## 四、持续扩充指南 & 仓库结构

每当你发现新的优质参考网页，都可以按照 [`docs/REVERSE_WORKFLOW.md`](./docs/REVERSE_WORKFLOW.md) 中的一键提示词模板进行反推，并将新目录提交到 `skills/`：

```text
ui-skills/
├── README.md                               # 带实时截图的 UI 选款画册
├── plugin.json                             # Antigravity Plugin 描述清单
├── assets/
│   └── logo.svg                            # 仓库/插件矢量图标
├── docs/
│   └── REVERSE_WORKFLOW.md                 # 标准化网页反推入库手册 (SOP)
└── skills/
    └── namun-pastel-glass/                 # #01 柔和幻彩无阴影毛玻璃风格
        ├── SKILL.md
        ├── references/
        │   └── components.md
        └── assets/
            ├── preview-light.png
            └── preview-dark.png
```
