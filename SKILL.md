---
name: product-prototype-generation
description: 产品想法→PRD→可交互原型全流程（'我想做一个...'类想法时触发）：零提问直出 PRD、平台选择确认、生成高保真 HTML/Tailwind 原型（移动端/PC端）。仅做全流程；不用于纯视觉重塑/美化现有 UI（Web 用 frontend-design、App 用 app-design）、不用于深度产品咨询/竞品/数据分析（用 product-manager）、不用于无障碍专项审计（用 accessibility）。
compatibility: 需 Node.js 18+；浏览器层 harness 需本机 Chrome（缺失则明确跳过并返回 0）；图片依赖 Unsplash 稳定池或 text-generate-image MCP（全局未启用，需项目级启用；product-prototype 档已预置 allow）。
metadata:
  version: "2026.12.17"
  updated: "2026-12-17"
---

# PRD to Prototype — 从想法到可交互原型

> 下文 `<S>` 指本 skill 的 base directory（加载时由系统给出绝对路径）；`<WORKSPACE>` 指目标项目根目录（由 `WORKSPACE` 环境变量指定，默认当前工作目录）。
> **渐进披露**：本文件只放「结论 + 何时读哪份」。要动手改模板/词典/生成链路/基线时，按各节指针读 `references/` 对应文件（一层深，不再二次跳转）。

## 触发条件
- 用户表达产品想法、需求、痛点或创意，例如：“我想做一个商城”“帮我设计一个二手书APP”。
- 关键词：原型、PRD、产品设计、高保真、可交互、移动端原型、PC端原型。
- **边界**：仅做「产品想法→PRD→原型」全流程。纯视觉层重塑/美化现有页面用 `frontend-design`（Web）/ `app-design`（App）；深度产品咨询/竞品/数据分析/路线图用 `product-manager`。同一需求不要混用。

## ⚠️ 核心铁律
1. 禁止提问：无论需求多模糊，绝不在生成PRD前询问。
2. 直接脑补：基于行业标准自动补全细节，直出完整PRD。
3. 强制两步：先PRD，再原型。绝不跳过PRD。

## Workflow

### 🟢 第一阶段：直出PRD与交互流程
- 执行：`node <S>/scripts/generate-prd.js "<用户原话>"` ｜ `node <S>/scripts/generate-prd.js --from=<需求文档.md>`
- 只有截图/设计稿时：先按 `templates/design-spec.md` 整理成一份 md（只写看得见的五项：平台、品牌色、页集、流程、功能），再走 `--from=` 同一条通道。
- 输出 `<WORKSPACE>/docs/prd.md`（写入前过敏感词与 XSS 转义）；文档导入缺口假设另存 `<WORKSPACE>/docs/prd-assumptions.json`，并在页面清单末尾以 `> [假设]` 标出被丢弃页名、终端逐条打印。
- 生成后立即展示 `templates/confirmation-form.md`（替换 `{{prdPath}}`，格式严格一致）。用户回复「确认移动端 / 确认PC端」→ 第二阶段；「修改: …」→ 按意见改 PRD 后重展；「重写」→ 重新生成后重展。
- 意图识别 / LLM 降级规则 / 已有文档解析（`--from=` 只支持等号式，解析出 0 页即 exit 1）/ 截图口径 → `references/workflow-details.md` 与 `references/input-docs.md`。

### 🔵 第二阶段：原型设计与生成
执行：`node <S>/scripts/generate-prototype.js --platform mobile|desktop [--page home,list] [--clean] [--device <key>] [--aspect phone|pane|wide] [--device-width N --device-height N] [--crease v-1@50:24] [--theme <key>]`
（**护栏**：`WORKSPACE` 必须指向调用方自己的工作区 —— 若落在 skill 目录内，入口直接报错退出 1。）
- **AI 生图（≤6 张）**：读 PRD 确定氛围位与列表页内容图，调 `text-generate-image` MCP 的 `bailian_image_gen({ prompt, size, n })` 生成，存 `<WORKSPACE>/assets/<role>.webp`；**命名匹配 `<page>` 或 `<page>-<n>`**（如 `discover-1.webp`…、`hero.webp`），并登记 manifest（见「资源与技术规范」）。
- **生成链路**：`utils/prd-parser.js` 解析 PRD → `utils/color-scheme.js` + `utils/tailwind-config.js` 生成主题 → `utils/unsplash.js`（本地资产优先 → Unsplash → SVG 占位）→ `utils/eta-renderer.js` 渲染到 `<WORKSPACE>/prototype/` → `node <S>/scripts/verify-prototype.js` 质量自检；双重交付原型路径 + PRD 路径。
- 设备参数仅 mobile 生效，详见「多设备适配」；`--theme` 见「设计系统 → 可选主题」。

## 文案域（copy domain）
母版原型的**所有可见文案与 4 类交互属性（`placeholder`/`aria-label`/`title`/`alt`）必须来自文案包**，不得在 `.eta` 模板里硬编码领域词。词典 `utils/copy-lexicon.js` → 逻辑 `utils/copy-domain.js` → 模板取词 `<%= it.copy.<group>.<slot> %>`（`autoEscape:true`，不要再包 `it.esc()`；`<%~ %>` 仅限白名单）。闸门由 `verify-prototype.js` 执行，跨类型词泄漏即 fail（合理例外走 `override.allowTerms`）。**桌面专属差异一律放 `<page>.desktop.*` 子槽位**。细节见 `references/copy-domain.md` 与 `references/workflow-details.md`。

## 设计系统
- **单一事实来源**：设计令牌（色彩/字体/间距/圆角/阴影/模糊/断点/字阶比）定义在 `constants.js` 的 `DESIGN_TOKENS`，**改值只改 `constants.js`**；颜色/间距/圆角/阴影一律走令牌派生类（禁硬编码色号与任意值）；排版走语义角色类；`micro`（11px）仅服务微标签与图标，承载信息的交互标签 ≥ `xs`（12px）。
- 角色表 / 圆角角色 / 组件类 → `references/design-tokens.md`；**可选主题** `--theme <key>`（`themes/index.js`；不给时产物逐字节不变；挑选前可跑 `node <S>/scripts/theme-showcase.js`）→ `references/themes.md`。
- **交互与状态播报（WCAG 4.1.3）**：纯 CSS 优先（`radio` + `has-[:checked]`），脚本只做时间类；**live region 不得把 `hidden` 挂自身**；**按钮上不得挂 `aria-live`**。三形态接线与棘轮 → `references/a11y-announce.md`。

## 平台构建与多设备（摘要）
- 移动端：外壳与内容分离（`layout-shell.eta` 渲染 `index.html`；`layout-page.eta` 渲染 `pages/*.html`，底部 TabBar 由 `it.tabbar` 注入）；PC 端：`desktop-template/layout.eta` 为 Sidebar+Header+Content。两端可用页集 / `--platform` 跳过桌面专属页规则见 `references/platform-and-assets.md`。
- 设备单一事实来源：`constants.js` 的 `DEVICES`（21 款机型）+ `ASPECT_CLASSES` + `SIZE_CLASSES`；`--device-width/height`、`--aspect`、`--crease` 彼此独立；`--posture flat|half|closed`（仅折叠设备、与 `--crease` 互斥）；`--frame-set k1,k2...` 产出根级 `device-<key>.html` + `gallery.html`（缺省不追加文件）。派生属性 / 竖排系统栏契约 / 机型清单 → `references/devices.md` 与 `references/platform-and-assets.md`；响应式尺寸类与多形态验收 → `references/adaptive-layout.md`。

## 资源与技术规范（摘要）
- 氛围类图片用 AI 生成（`text-generate-image` MCP），功能类用 Unsplash 或矢量；本地图 `<role>.ext` 或 `<page>-<n>.ext`，脚本按页名优先命中；**单次原型 AI 生图上限 ≤6 张**，优先投配额最高的 1–2 个列表页；AI 图存 `<WORKSPACE>/assets/` 并登记 `<WORKSPACE>/docs/assets/ai-generated-manifest.md`；禁 `via.placeholder/placehold.it`，模板 `img` 带 `onerror` 兜底。
- 图标 lucide（`data-lucide="<name>"`，写错图标名不报错但渲染空方块，由 `selfcheck` 场景 30 对离线清单 `utils/lucide-icons.js` 校验）；技术栈纯 HTML5 + Tailwind v3 Play CDN（≥3.4）+ Vanilla JS，禁编译框架；全简体中文；可访问性语义化标签 / iframe title / aria-label / 懒加载。详细规范与目录契约 → `references/platform-and-assets.md`。

## 目录契约与跨页一致性（摘要）
- `templates/`（`prd-template.md` / `design-spec.md` / `confirmation-form.md`）、`themes/index.js`、`references/`、`mobile-template/`、`desktop-template/`、`interfaces.js` 契约见 `references/platform-and-assets.md`。
- **哲学层指针**：唯一权威源 = `~/.config/opencode/design-spec/references/ui-design-philosophy.md`（反面案例库 `design-spec/references/ui-design-anti-patterns.md`）；骨架继承 / 跨页不变量 / 衔接 / 兼容基线 / 分期边界 → `references/platform-and-assets.md`。

## 原型生成规范条款（消费哲学层「交付闸门」）
App 记录项 5 条（记录项，交付时自检回填）与 Web 淘汰闸门 11 项见哲学层 §交付闸门；本文件不重复。`PRD 即 Brief`。

## 质量自检
- `verify-prototype.js`：中文占比、Lorem/占位图、viewport、语义化、死链、未解析站内导航、内联 Tailwind 配置可执行性、设备几何一致性（`layoutFail`/`creaseFail` 计入 `passed`）、尺寸类/姿态枚举、多帧断言；随产物输出 `generation-report.json`（`device`/`frames`/`capabilities`/`skippedPages`/`truncatedPages`/`unknownPages`/`prdSource`/`assumptions`/`prdWarnings`）。
- `selfcheck.js`：全链路回归（54 个场景块）+ 多 fixture golden 三维零回归（改动生成链路、模板或词典后必须跑）；覆盖面 → `references/selfcheck-gates.md`。
- 浏览器层（需本机 Chrome，`selfcheck --browser`）：版式塌用 `scripts/verify-layout.js` 几何断言兜住（不建像素基线）。
- **规范反馈**：原型过程中发现 design-spec 过期 / 缺失 / 矛盾时**不得自行修改规范文件**，在交付回执加一行 `规范反馈：<章节> <问题>`。
- 重冻 golden 三档语义（结构差异 `--allow-structural` / 语义类重构 `--allow-class-refactor` / 页集增删 `--reinit --only` + `--allow-pageset-change`）与完整 SOP → `references/golden-freeze.md` 与 `references/verification-and-pitfalls.md`。

## 常见错误
生成 PRD 前提问；跳过 PRD 直做原型；占位图；编译框架；英文残留；默认系统蓝；忘展示确认表单；PRD 缺 User Flows；模板硬编码领域词；桌面差异塞共享槽位；非 lucide 图标名；Tailwind `has-[#id…]` 变体漏写 `:checked`（改纯 CSS 交互后必须跑 `verify-login-state.js`）；`hidden` 挂 live region 自身；live region 挂每秒变化元素；类属性漏收尾引号；脚本入口判定写 `import.meta.url === pathToFileURL(process.argv[1]).href`（软链下恒 false，统一用 `isMain`）；改 `SKILL.md` 点名接口名或场景号而不改代码。完整条目 / 根因 / 场景号见 `references/verification-and-pitfalls.md`。
