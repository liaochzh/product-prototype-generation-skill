# product-prototype 工作流 / 文案域 / 设计系统细则（SKILL.md 迁入）

执行：`node <S>/scripts/generate-prd.js "<用户原话>"` ｜ `node <S>/scripts/generate-prd.js --from=<需求文档.md>`
- 意图识别走 `utils/prompt-engine.js`（电商/SaaS/工具/社区/内容/通用）。
- 优先LLM（`tryLLM`预留`@opencode-ai/plugin`调用点），不可用自动降级规则引擎。
- **已有需求文档**（Markdown）用 `--from=<path>`（**只支持等号式**，按进程 cwd 解析；不可与原话同时给）：页面只从「页面 / 页面清单 / 核心页面」小节取，业务词按 `PAGE_ALIASES` 收敛到双端交集 10 页，未登记/桌面专属页**只记假设、不进页集**；**解析出 0 页即 exit 1**（不回退默认页集）。规则见 `references/input-docs.md`。
- **只有截图/设计稿**时：先按 `templates/design-spec.md` 整理成一份 md（**只写看得见的五项**：平台、品牌色、页集（独立页面）、流程、功能；像素/字号/圆角不写，写了也不生效；注释块会被自动剥掉），再用 `--from=` 走同一条通道。不要为一张图另造输入路径。
- 输出写入 `<WORKSPACE>/docs/prd.md`，写入前过敏感词与XSS转义；文档导入时缺口假设另存 `<WORKSPACE>/docs/prd-assumptions.json`（本脚本独占写），并在 PRD 的页面清单末尾以 `> [假设]` 标出**被丢弃的页名**、终端逐条打印。
- 生成后立即展示 `templates/confirmation-form.md`（替换`{{prdPath}}`），格式严格一致。

GenUI确认模板（必须原样）：
见 `templates/confirmation-form.md`。用户回复映射：
- “确认移动端”/“确认PC端”→进入第二阶段；
- “修改: …”→按意见改PRD后重展表单；
- “重写”→重新生成PRD后重展表单。

### 🔵 第二阶段：原型设计与生成
执行：`node <S>/scripts/generate-prototype.js --platform mobile|desktop [--page home,list] [--clean] [--device <key>] [--aspect phone|pane|wide] [--device-width N --device-height N] [--crease v-1@50:24] [--theme <key>]`
（**护栏**：`WORKSPACE` 必须指向调用方自己的工作区（`WORKSPACE=$(mktemp -d)`）——若落在 skill 目录内，入口**直接报错退出 1**，避免把 `prototype/` 写在模板/基线旁边污染 skill 与快照。）
（设备参数仅对 mobile 生效，详见「多设备适配」；`--theme` 见「设计系统 → 可选主题」）
0. **AI 生图（≤6 张）**：读 PRD 确定氛围位（hero / 空态插画）与**图片列表页**（discover / list / detail）的内容图，调 `text-generate-image` MCP 的 `bailian_image_gen({ prompt, size, n })` 生成，存 `<WORKSPACE>/assets/<role>.webp`。**命名必须匹配 `<page>` 或 `<page>-<n>`**（如 `discover-1.webp`…`discover-6.webp`、`hero.webp`）——脚本按页名优先命中本地文件，未命中才降级 Unsplash 稳定池。并登记 manifest（见「资源与技术规范」）。
1. 读PRD→`utils/prd-parser.js`解析（产品名/类型/页面/流程/功能/非功能）。
2. `utils/color-scheme.js`+`utils/tailwind-config.js`生成配色与Tailwind主题。
3. `utils/unsplash.js`取图：**本地资产优先**（`<WORKSPACE>/assets/` 按 `<role>.ext` 或 `<role>-<n>.ext` 命名）→ 缺失降级 Unsplash 备用池 → 再降级 SVG 占位。
4. `utils/eta-renderer.js`渲染`mobile-template/`或`desktop-template/`到`<WORKSPACE>/prototype/`（`index.html`为入口，子页在`pages/`）。
5. 跑`node <S>/scripts/verify-prototype.js`做质量自检；双重交付：原型路径+PRD路径。

## 文案域（copy domain）

原型的**所有可见文案与 4 类交互属性（`placeholder`/`aria-label`/`title`/`alt`）必须来自文案包**，不得在 `.eta` 模板里硬编码领域词。

- 词典 `utils/copy-lexicon.js`（6 类型，`COPY_LEXICON.other` 是规范载体，新槽位先加 `other`）→ 逻辑 `utils/copy-domain.js`（`buildCopyPack` 组装 / `assertCopyDomain` 闸门）→ 模板取词 `<%= it.copy.<group>.<slot> %>`（`autoEscape:true`，**不要再包 `it.esc()`**；`<%~ %>` 仅限白名单 `head/signature/brandMark/pageContent/tabbar`）。
- 闸门由 `verify-prototype.js` 对全部产物执行，跨类型词泄漏即 **fail**（计入 `passed`）；合理例外走 `override.allowTerms`。
- **桌面专属差异一律放 `<page>.desktop.*` 子槽位**，与移动端共用同名槽位会打破 golden。
- 细节（词典形状、数组元素深校验、`desktop` 子槽位边界）见 `references/copy-domain.md`。

## 设计系统
- **单一事实来源**：所有设计令牌（色彩 / 字体 / 间距 / 圆角 / 阴影 / 模糊 / 断点 / 字阶比）定义在 `constants.js` 的 `DESIGN_TOKENS`，由 `utils/tailwind-config.js` 消费注入 Tailwind 主题。**改值只改 `constants.js`**，本文件不重抄数值。
- 消费规则（结论）：色彩/间距/圆角/阴影 **一律走令牌派生类**，禁止硬编码色号与任意值（`bg-blue-500`、`#3b82f6`、`text-[Npx]`、`rounded-[Npx]`）；排版走**语义角色类**而非裸 `text-*`；质感为多层柔和阴影 + 大圆角 + 毛玻璃；审美对标 Awwwards/Dribbble/Apple，拒绝系统蓝与 Bootstrap 风。
- **`micro`（11px）只服务微标签与图标尺寸**（眉标、徽标/计数、状态微标签、外壳状态栏图标）；**承载信息的交互标签一律 ≥ `xs`（12px）**。
- 角色表（`.page-title`/`.item-title`/`.meta`/`.eyebrow`… 双端档位）、圆角角色、组件类（`.card`/`.badge`/`.delta`…）、组件尺寸与边框统一值 → **`references/design-tokens.md`**。
- **可选主题（`--theme <key>`）**：`themes/index.js` 注册「色彩 + 字体配对」，**只引用** `constants.js` 的色板/字体栈名，不写值；**不给 `--theme` 时产物逐字节不变**（纯加法）。优先级：`brandColor` > 主题 > productType 预设（只覆盖 primary；accents/渐变随主题）。挑选前可跑 `node <S>/scripts/theme-showcase.js` 生成对照页；新增主题与边界（状态色恒定、字体回退）→ **`references/themes.md`**。
- **交互与状态播报（WCAG 4.1.3）**：切换类交互**纯 CSS 优先**（`radio` + `has-[:checked]`/`group-has-[#id:checked]/<group>`），脚本只做时间类。两条硬禁令：**live region 不得把 `hidden` 挂自身**（要常驻、用内层节点变化驱动）；**按钮上不得挂 `aria-live`**（倒计时会逐秒播报）。三形态接线与棘轮 → **`references/a11y-announce.md`**。
