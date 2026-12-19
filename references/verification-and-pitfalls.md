# product-prototype 质量自检 / 重冻 golden / 常见错误（SKILL.md 迁入）

- `verify-prototype.js`：中文占比、Lorem/占位图、viewport、语义化、**死链**、未解析站内导航、**内联 Tailwind 配置可执行性**、**设备几何一致性**（`layoutFail`/`creaseFail` 计入 `passed`）、**尺寸类/姿态枚举**（`device.sizeClass` 四档、`device.posture` 三档或 null）、**多帧断言**（`report.frames` 非空时逐帧比对 `device-<key>.html` 的 `data-device/data-aspect/data-panes`，并校验 `frames[].sizeClass/posture` 枚举与 `gallery.html` 逐帧 iframe 尺寸 = `frameWidth/Height + 48`）；`generation-report.json` 随产物输出（含 `device`（新增 `sizeClass` / `posture`）、`frames`（缺省 `[]`）、`capabilities`、`skippedPages`（无模板而跳过的页，恒存在）、`truncatedPages`（超 10 页上限被截断的页，恒存在）、`unknownPages`（页面清单里未登记、已忽略的页名，恒存在），以及文档导入三字段 `prdSource`（`prd`/`doc`）、`assumptions`、`prdWarnings`）。
- `selfcheck.js`：全链路回归（54 个场景块）+ 多 fixture golden 三维零回归。**改动生成链路、模板或词典后必须跑**。
- 覆盖面清单（每个场景锁什么、页集↔fixture↔golden 规则、四个浏览器 harness 各自证明什么）→ **`references/selfcheck-gates.md`**。
- 浏览器层（需本机 Chrome，`selfcheck --browser`）：交互/播报/版式/字号实测。**版式塌（横向溢出、底部导航遮内容、文本截断、侧栏压主区）用 `scripts/verify-layout.js` 的几何断言兜住**——不建像素基线（那会改 `head` 并重冻 golden）。
- **规范反馈**：原型过程中发现 design-spec 过期 / 缺失 / 矛盾时，**不得自行修改规范文件**。
  在交付回执中加一行 `规范反馈：<章节> <问题>`，由用户决定是否触发复核。

**重冻 golden 的三档语义（判据，必须记住）**：
- **结构差异**（内联设计系统 config/插件源码等非 class 区域）→ `--write` 需 `--allow-structural`，未授权**退出码 2**（advisory）。
- **语义类重构**（`text-sm` → `.item-title` 这类 `SIZE_MAP` 解释不了的）→ 需 `--allow-class-refactor`，未授权**硬拒退出码 1**（干跑也拒）。
- **页集增删 / 文本变更** → 只能走 `--reinit --only <fixture>` + `--allow-pageset-change`；**授权前逐条判读审计报告：`[text]`/`[attrs]` 里出现非页集副作用的条目即为真回归，此时不要授权。**
- 完整 SOP、`--init/--reinit` 边界、`stripNoise` 的门禁盲区 → **`references/golden-freeze.md`**。

- 生成PRD前提问；跳过PRD直做原型；用占位图；用编译框架；残留英文；用默认系统蓝；忘展示确认表单；PRD缺User Flows。
- **在模板里硬编码领域文案**（如把「包邮」「GMV」写进 `.eta`）——必须走 `it.copy.*`；确需放行时用 `override.allowTerms`，不要改模板。
- 把桌面/移动端差异塞进同名共享槽位——差异一律落 `<page>.desktop.*`。
- **用非 lucide 的图标名**（如 Material 的 `devices`）——浏览器端静默渲染成空方块，须过 `selfcheck` 场景 30（清单见 `utils/lucide-icons.js`）。
- **Tailwind `has-[#id…]` 变体漏写 `:checked`**（如 `group-has-[#login-mode-code]/login:block`）——退化成「元素存在即匹配」，变体无条件生效：页面**看起来仍正常**，但面板/状态恒死、切换全失效。全模板棘轮见 `selfcheck` 场景 31（凡 `has-[…]` 内容只由 id/class 选择器构成即判违规；`has-[:focus-visible]`、`has-[.x:checked]` 不误报）；纯 CSS 交互（radio/has-/group-has-）改动后**必须**跑 `node <S>/scripts/verify-login-state.js`（需本机 Chrome），不能只看静态 HTML——静态断言必然假绿。
- **把 `hidden` 挂在 live region 自身上**（如「发布成功」提示整块 `<p role="status" class="hidden">` 靠去掉 `hidden` 显形）——区域隐藏期间的内容变化**多数读屏器不播报**，看起来一切正常但等于没播报。正确形态：`role="status"` 区域**常驻可见**，状态用**内层**节点/文本变化驱动（棘轮为 `selfcheck` 场景 35）。
- **把 live region 挂在「文案每秒都在变」的元素上**（如倒计时按钮加 `aria-live`）——屏幕阅读器会**每秒播报**（比不播报更糟）。正确做法：只在开始/结束两次写入旁侧 `role="status"` 节点（见「交互与状态播报」，棘轮为 `selfcheck` 场景 34）。
- **类属性漏收尾引号**（如 `class="hidden group-has-[#x:checked]/login:inline>` 少了 `"`）——后续标记会被整段吞进 `class`：**Eta 照常渲染、静态子串断言照常通过**，但浏览器里元素全部失效（本轮真踩：播报 span 全 `display:none`，只有浏览器断言抓到）。断言这类字面量时用**带引号的完整形态**（场景 34 已改为匹配 `…/login:inline">`）。
- **脚本入口判定写成 `import.meta.url === pathToFileURL(process.argv[1]).href`**——在**符号链接路径**下恒为 `false`（macOS 的 `/tmp`→`/private/tmp`、`/var`→`/private/var`，`os.tmpdir()` 返回 `/var/…` 而 `import.meta.url` 已解析成 `/private/var/…`；项目目录本身是软链时同理），表现为**脚本静默 `exit 0`、什么都不做、零输出**，极难排查。新增脚本一律用 `import { isMain } from '../utils/is-main.js'` + `if (isMain(import.meta.url))`（两侧 `realpathSync` 归一，同时兼容相对路径 argv[1]）；本轮由 `selfcheck` 场景 33 的临时副本首次命中。
- **改 `SKILL.md` 里点名的接口名或场景号**而不改代码——`selfcheck` 场景 37 会扫出漂移（纯字符串扫描，零依赖）。
