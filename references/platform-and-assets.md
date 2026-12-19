# platform-prototype 平台构建 / 多设备 / 资源规范 / 目录与跨页一致性（SKILL.md 迁入）

## 平台构建策略
- 移动端：**外壳与内容分离**——`layout-shell.eta` 渲染 `index.html`（设备外框+挖孔+状态栏+页面导航+`<iframe name="phone">`），`layout-page.eta` 渲染 `pages/*.html`（完整文档，底部 TabBar 由 `it.tabbar` 注入，全屏页 chat/detail/list-detail/publish/login/register 自动隐藏）；按钮`active:scale-95`；卡片左右留边。外壳几何**全部由 `it.device` 驱动**（见「多设备适配」），不再硬编码机型尺寸。
- PC端：`desktop-template/layout.eta`为Sidebar+Header+Content，`max-w-7xl`居中；Hover上浮、Tooltip、表格行高亮。
- **两端可用页集**（自检钉死与模板目录同源，改模板必须同步本行）：移动端可用页（11）：`home/discover/list/list-detail/detail/publish/chat/orders/profile/login/register`；桌面端可用页（13）= 双端交集 10 页 + 桌面专属页（3）：`dashboard/form/settings`（`list-detail` 是 mobile-only 复合页，桌面不产）。PRD 页面清单写了桌面专属页却选移动端 ⇒ 生成器**跳过该页**并在 `report.skippedPages` 留痕（warn 同时给出 `--platform desktop` 出口与本平台可用页）；`saas`/`tool` 类型建议直接用桌面端。自由格式文档请走 `--from=`（其未登记词进假设清单，`list-detail` 亦不在文档导入白名单内）。

## 多设备适配
设备为**单一事实来源**：`constants.js` 的 `DEVICES`（21 款机型：直板 4 / 折叠 14 / 平板 3）+ `ASPECT_CLASSES`（布局档位）+ `SIZE_CLASSES`（尺寸类，报告面 + 平板断点派生源 `TABLET_SCREENS`）。外壳 `layout-shell.eta` 只消费 `it.device.*`，新增设备只需在 `DEVICES` 填一行。其中 `zfold7-*` 为停产代表档（官方 2026-07-22 停产，保留）；Z Fold 8 / Z Fold 8 Ultra 为 2026-08-07 上市的 4:3 宽折叠等新形态（密度未公布，逻辑尺寸【估计】）。

- 关键结论：三个覆盖参数（`--device-width/height`、`--aspect`、`--crease`）**彼此独立**，缺省 `iphone16`；档位以**逻辑宽度为主判据**（`<600px` → `phone`，`≥600px` 且宽高比 `>1.30` → `wide`，其余 `pane`）；栏数由**竖**折痕派生（横折不计）；给了自定义尺寸时外壳文案必须**诚实标注**不谎报机型。
- **折叠姿态**：`--posture flat|half|closed`（**仅折叠设备**；与 `--crease` 互斥）。这是**外壳预览参数**——折算成折痕覆盖，不改模板；不得表述为「运行时判定姿态」，页面层也不得自绘折痕避让（系统已内建半折推离行为）。
- **多帧预览**：`--frame-set k1,k2[,k3[,k4]]`，每帧产出根级 `device-<key>.html` + `gallery.html`（iframe 按 `frameWidth/Height + 48` 给足，少给会裁帧）；缺省**一个文件都不追加**（golden 文件集不变），且会清掉上一轮的陈旧帧。帧语法 `key[:posture]`，同设备多姿态按 key 去重（要对比请分两次生成）。
- **平板是形态容器**：演示外壳几何与可用空间，**不代表页面已按断点重排**（页面级响应式属二期）。
- **竖排系统栏（iPhone Duo 外屏）**：`device.systemBar` 是唯一派生点（`safeInsets` + `systemChrome`），外壳与页面共用。外壳只画栏顶系统 chrome（`#system-rail`：竖排状态簇 + 竖排灵动岛，时间为静态 9:41 且不挂时钟脚本——`aria-hidden` 装饰层，样机口径）；**TabBar 仍由页面渲染**（`data-rail-tabbar` + `aria-label="侧边导航"`，保 `TABBAR_HIDDEN` 与 `aria-current`；横排标签仍是「底部导航」，是槽位锚；外壳跨文档读不到 iframe 当前页）。页面靠 `body{padding-right:var(--rail-w)}` 右沿避让。本轮只支持 `edge='right'`（左栏降级横排 + warn，有函数级锁），主帧与帧集系统栏几何不一致直接 exit 1——**混帧必然画出假预览**。
- 派生属性、折痕/姿态语法、尺寸类映射、数据来源等级标注、外壳几何契约（`layoutFail`/`creaseFail` 计入 `passed`）与竖排系统栏的产物契约、21 款机型清单 → **`references/devices.md`**。
- 尺寸类 → 范式 → 原型呈现、多形态判据、经验档与多形态验收清单 → **`references/adaptive-layout.md`**。

## 资源与技术规范
- 图片：**氛围类**（hero / 空态插画 / 品牌故事页）用 **AI 生成**——调 `text-generate-image` MCP 的 `bailian_image_gen`（走 Harness 权益，独立计量、不占 Credits）；**功能类**（头像 / 列表缩略图 / 装饰）用 Unsplash 或矢量。本地图命名契约：`<role>.ext`（`avatar` / `hero`）或 `<page>-<n>.ext`（列表内容图 `discover-1`…、`list-1`…、`detail-1`…），脚本按页名优先命中，避免稳定池重复。
- **单次原型 AI 生图上限 ≤6 张**（Pro 权益 50 张/月，勿单次吃光）：该上限为**单次总量**，优先投给配额最高的 1–2 个列表页（`discover`/`list`/`home`），勿按页均摊。
- AI 图存 `<WORKSPACE>/assets/<role>.webp` 或 `<role>-<n>.webp`（role ∈ home/detail/hero/avatar…）；脚本生成时自动复制到 `prototype/assets/` 并优先引用。
- **每张 AI 图必须登记** `<WORKSPACE>/docs/assets/ai-generated-manifest.md`（模板见哲学层 §贴图规范），由 **agent 写**，脚本不落盘。
- 降级：MCP 不可用或未生图 → 自动退回 Unsplash 备用池；**禁** `via.placeholder/placehold.it`；模板 `img` 带 `onerror` 兜底。
- 图标：lucide（CDN，模板内以 `data-lucide="<name>"` 声明）。**写错图标名不报错**——浏览器端静默渲染成空方块，且 `data-lucide` 不进 golden 三维；故图标名由 `selfcheck` 场景 30 对离线清单 `utils/lucide-icons.js` 校验（清单是上游 `lucide-static` 的确定性快照，用 `node <S>/scripts/update-lucide-icons.js` 刷新）。**图标名必须落在场景 30 扫得到的四处之一**：词典 `icon` 键 / `data-lucide="字面量"` / `data-lucide="…|| 'circle'"` 回退 / **变量名含 `icon` 的赋值语句内**（如 `const _icons = {home:'layout-dashboard',…}`、`const icon=bat>50?'battery-full':…`）——写在别处（如别的变量命名的映射）会绕过校验。
- 技术栈：纯HTML5+Tailwind CDN+Vanilla JS，禁React/Vue等编译框架。**CDN 为 Tailwind v3 Play CDN（`cdn.tailwindcss.com`，≥3.4）**——纯 CSS 交互依赖 v3.4+ 能力（`has-*` 变体、命名组 `group/<name>` 与 `group-has-[…]/<name>`）；切到 v4 的 `@tailwindcss/browser` 前需先验证这些变体写法仍成立。
- 语言：全简体中文，禁Lorem Ipsum与英文标题残留。
- 可访问性：语义化标签、iframe有title、交互有aria-label、图片懒加载。

## 目录契约
- `templates/`：`prd-template.md`、`design-spec.md`（截图/设计稿 → md，见第一阶段）、`confirmation-form.md`；`themes/`：可选主题注册表（`index.js`，仅引用色板/字体栈名）；`references/`：本 skill 的细则（设计令牌/主题/播报/设备/自适应布局/文案域/需求文档导入/自检/golden 重冻），仅在需要动手改时读。
- `mobile-template/`：`layout-shell.eta`（外壳，仅渲染 `index.html`）+ `layout-page.eta`（页面文档，渲染 `pages/*.html`，含 `it.tabbar` 插槽）；`desktop-template/`：`layout.eta`（每页为独立文档，首页落根目录 `index.html`）。页面插槽统一 `it.head/it.nav/it.pageContent/it.tabbar`；页面内相对链接**一律用 `it.link(name, ...fallbacks)` 生成**（页面集感知：按 `name→fallbacks` 取首个存在于 PRD 页面清单者；`home` 在桌面端返回根目录 `index.html`、移动端返回 `home.html`；导航类链接应传回退链如 `it.link('list','home')`；均不存在才 `#`）。
- 接口见`interfaces.js`（TemplateProvider）。`LLMClient`/`ImageProvider` **尚未实现**（规划项），新增平台只需实现 `TemplateProvider`。

## 跨页一致性与衔接（消费哲学层）
- **哲学层指针**：唯一权威源 = `~/.config/opencode/design-spec/references/ui-design-philosophy.md`（反面案例库 `design-spec/references/ui-design-anti-patterns.md`）；本文件只消费、不复制其条款。
- 骨架继承：所有页面共用外壳（移动端 `mobile-template/layout-shell.eta` + `layout-page.eta`；桌面端 `desktop-template/layout.eta`）；页内 `header`/`main`/`footer` 槽位高度与 gutter 只在模板定一次，页面插槽不得改结构。
- 跨页不变量：品牌标识、导航、页脚、主 CTA 同位同尺寸同顺序；导航当前态同位置同视觉。
- 衔接：外壳内切页走直切或交叉淡化；不引入路由库；不减失返回路径。
- 兼容：产物按哲学层 §兼容基线 的宽度矩阵抽样，未测项在交付说明写 N/A 与理由。
- **边界（分期口径）**：**一期已落地**（2026-11-10）：平板设备预设 + `SIZE_CLASSES`（报告面）+ `--frame-set` 多帧预览 + `--posture` 姿态预览——均为纯加法：缺省 **HTML 逐字节不变**、文件集不变、golden 不重冻（`generation-report.json` 为纯加法新增 `sizeClass`/`posture`/`frames` 键，非 HTML；看报告字节的比对须按「加法」而非「不变」判）。**二期已落地**（2026-11-10）：移动端页面级重排（`tbl` / `tbl-lg` / `tbl-xl` 三档，由 `constants.js` 的 `SIZE_CLASSES.maxWidth+1` 派生，**只注入 mobile**）+ `html[data-size-class]` 镜像属性（只诊断/断言，不参与布局）+ `list-detail` 复合页（mobile-only 双 pane）。二期改了 `mobile-template/*.eta` 与移动端 head，故 **mobile golden 已重冻**（`--write --allow-structural --allow-class-refactor --only ecommerce,account`；新页集走 `--write --init --only listdetail`）；**desktop golden 零字节变更**（`screens` 不注入 + head 第 4 参空串，由 selfcheck 场景 43 原文锁守护）。多帧预览**不演示状态连续性**，也不模拟真实多窗口 / 姿态事件。
