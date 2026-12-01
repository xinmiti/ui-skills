# 网址反推入库流水线 (URL -> UI Skill SOP)

本手册规范了如何将任意令人惊艳的参考网站，稳定反推为可直接跨项目复用的 UI Skill，并收录进 `xinmiti/ui-skills` 仓库。

核心理念：**30% 皮相参数（Visual Tokens） + 70% 骨相结构（Spatial & Layout Grammar）**。只提取配色和字体会导致应用后变成“套壳换色”；必须把容器留白、栅格比例、导航姿态、层级降噪红线与 signature 微交互一并固化下来。

---

## 一、目录与命名规范

每反推一个新网站，只需在仓库的 `skills/` 目录下新建一个**纯小写短横线命名（kebab-case）**的子目录：

```text
skills/<kebab-case-name>/
├── SKILL.md                  # 必需：YAML 元数据 + 四段式核心规范
├── references/
│   └── components.md         # 必需：可直接复制落地的 CSS / HTML 组件配方
└── assets/
    ├── preview-light.png     # 必需：亮色模式渲染截图（挂载于根目录 README 画册）
    └── preview-dark.png      # 可选：若包含暗色双生模式则一并存档
```

### 强约束（防踩坑）
1. **目录名与 `name` 完全一致**：`skills/foo-bar/SKILL.md` 头部的 `name:` 必须同样是 `foo-bar`，否则 `npx skills add xinmiti/ui-skills --skill foo-bar` 将无法精确匹配。
2. **元数据完整性**：Frontmatter 的 `metadata` 推荐写入：
   ```yaml
   ---
   name: <kebab-case-name>
   description: 一段面向 AI Agent 的英文或中英双语触发描述，精准点名视觉基因、排版特征与适用场景。
   metadata:
     author: xinmiti
     source_url: <参考网站原始 URL>
     origin_theme: <原网页主题或品牌风格名称>
     repo_url: https://github.com/xinmiti/ui-skills/tree/main/skills/<kebab-case-name>
     install_cmd: npx skills add xinmiti/ui-skills --skill <kebab-case-name>
   ---
   ```

---

## 二、`SKILL.md` 必备四段式解剖结构

每份反推生成的 `SKILL.md` 必须包含以下 4 个章节，并给出真实观测到的数字（严禁只写“好看的渐变”“适当的圆角”等模糊形容词）：

1. **## 1. Visual Tokens (皮相参数)**
   - **Backdrop / Background**：页面背景色或精确角度/色标的渐变表达式。
   - **Surface Elevation**：卡片、浮层、输入框的背景透明度、毛玻璃模糊度 `backdrop-filter`、描边 `border`、投影 `box-shadow`（明确是否无投影）。
   - **Typography Pairing & Scale**：标题字体族、正文字体族、字重组合与精确字号阶梯（Brand / Section Title / Card Title / Body / Button / Meta）。
   - **Accent & Radius Palette**：主 CTA 颜色、辅助类别色板、容器与小部件圆角矩阵。

2. **## 2. Spatial & Layout Grammar (骨相结构)**
   - **Canvas & Breathing Room**：最大居中宽度（如 `max-width: 1164px`）还是全宽贴边；顶部、区块间距比例。
   - **Navigation Posture**：悬浮透明顶栏（高度/内边距/左中右分配）还是左侧固定极简栏。
   - **Hero & Grid Rhythm**：首屏是否不对称分栏（如 `8:4`、`7:5`）？列表几列排版？卡片内部元素从上到下的阅读顺序（例如：头像栏 -> 媒体框+角标 -> 标题 -> 页脚元信息）。

3. **## 3. Hierarchy & Anti-Slop Red Lines (层级与防走样红线)**
   - 明确禁止什么（如：`Never add box-shadow`、`No edge-to-edge admin sidebars`、`No opaque gray boxes over gradients`），帮未来在新项目中执行该 Skill 的 AI 守住风格边界。

4. **## 4. Signature Micro-Interactions (标志性微交互)**
   - 提炼 2–4 个最具辨识度的交互细节（如：斜光扫掠按钮、标题左起生长下划线、图片框内柔和 `scale(1.05)` 缩放），并把对应的完整 CSS 配方写入 `references/components.md`。

---

## 三、配套产物清单

- **`references/components.md`**：提供可直接复用的标准 CSS/HTML 代码块（如背景类、主卡片类、特色按钮伪元素动画、标题装饰线等），避免 AI 每次重新发明语法。
- **`assets/preview-light.png`（及可选 `preview-dark.png`）**：将实际渲染效果截图保存至此，供根目录 `README.md` 选款画册直接展示，彻底解决“装完才知道长啥样”的盲盒痛点。

---

## 四、一键复用 AI 反推提示词

以后看到喜欢的网页时，进入本仓库工作区，把下面这段提示词直接发给 Antigravity / Claude Code：

```text
请帮我用浏览器打开参考网址：<你的目标网址>

提取它的真实计算样式（皮相）与页面栅格结构（骨相），严格参考 `skills/namun-pastel-glass` 的结构与颗粒度，将它反推成一个全新、独立可复用的 UI Skill：

1. Skill 命名为 `<kebab-case-name>`，创建在 `skills/<kebab-case-name>/` 目录下；
2. 生成规范的 `SKILL.md`（必须含完整的 4 段式结构：皮相参数、骨相结构、防走样红线、微交互，并填全 author: xinmiti、source_url 与 `npx skills add xinmiti/ui-skills --skill <kebab-case-name>` 元数据）；
3. 生成可直接复制使用的 `references/components.md` CSS/组件配方；
4. 保存亮色（以及如有暗色）实拍预览截图到 `skills/<kebab-case-name>/assets/preview-light.png`；
5. 最后把这款新风格追加到根目录 `README.md` 的「已收录 UI 风格画册」表格与详介区中。
```
