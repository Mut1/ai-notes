# Bringing order to agents: 6,806 PRs in a month for Android

- 原文标题：Bringing order to agents: 6,806 PRs in a month for Android
- 原文链接：https://grok.com/news/how-we-built-grok-android
- 来源 / 作者：Grok Build News（xAI / Grok Build 团队）
- 发布日期：2026-12-22
- 抓取日期：2026-12-23

> 说明：公开仓仅保存原文元信息、结构化核心摘录与关键原句引用，完整正文请查阅原文链接。

## 原文导语（TL;DR）

- Use multiple Projects, not one giant swarm. Give each Project one folder or system, and pass work across boundaries as messages rather than cross-editing code.
- Let Projects own coordination. Multiple engineers can steer the same Project (including through Slack), while Projects handle routing, standing rulings, progress tracking, and delegation.
- Encode rules in the build, not in prose. An agent reads a few files at a time and copies the nearest pattern. Put boundaries in build systems (in our case Bazel), compiler visibility, API contracts, and lint checks.

## 核心内容摘录

### 1. 协作规模与分层结构

- 2 名工程师 + 7 个按目录/子系统拆分的 Grok Build Projects，1 个月合并 6,806 个 PR（日均约 220 个），目标是在行为与体验上追平 iOS、Web 和桌面端。
- 两位工程师分工：一位管产品方向和“软件工厂”本身，另一位负责架构和护栏。
- 7 个 Project 包括：Requirements & Parity、两个 Android Dev、iOS Dev、Android VMs、In-App Purchase Health、Mobile Releases。各 Project 平均同时活跃 5–20 个 worker，其中一个 Android Dev Project 峰值达 500 个。
- 约 17% 的提交落在太平洋时间午夜至早上 6 点，均为低风险且通过检查的改动。
- 单个开发 Project 内部按角色分层：顶层协调者（不写生产代码）→ 泳道协调者（可自主合入文档、测试及 ≤150 行生产代码的 PR，上限从 30 行上调）→ 切片开发者（Slice builders）→ 冷审者（Cold reviewers，不写被审代码）→ 测试与复现 worker（在私有池 Linux 虚拟机连真实后端并附 UI 证据）→ 合并守门员与看板 worker。
- 所有 PR 过同一套合并门禁：CI、Bugbot、最终 commit 上的 review bot 检查、冷审以及设备运行验证。

### 2. Dunedroid：让代码库替 Agent 执行规则

- **起步循环（先写、抽规则、删掉重写）**：先让 Agent 写 1 个模块 → 人工仔细审 → 让 Agent 把反馈转成 Lint/类型/API 规则 → 删掉模块从零重生成 → 单模块一次写干净后再扩到 3 个，最后放开大规模并行。
- **最严格的合适检查（从强到弱）**：
  1. 编译器类型与可见性（Kotlin Explicit API 模式，默认 `internal`）
  2. Bazel 模块规则（强制依赖边界）
  3. 自动 Lint 检查（零基线 detekt 与 Android Lint）
  4. 测试与 CI 门禁（设备运行与需求校验）
  5. 代码审查与文档（最后手段；同一问题被抓到两次就往上升级）
- **Bazel 模块边界**：拆成 302 个模块（`core/`、`feature/`），每模块分公开 API 与 `impl`。禁止 `feature` 引用其他 `feature` 的 `impl`，禁止 `core/` 依赖 `feature/`；传递性拦截 `Gson`、`Guava`、`kotlin-reflect`；在加载 BUILD 文件和 build aspect 两处做检查防绕过；扩大白名单需带 `approved-by` 和 `until` 过期日期。
- **Kotlin Explicit API 模式**：要求显式写可见性修饰符并引导默认 `internal`，审查只需盯公开 API 面，编译期阻止收窄 `api` 模块可见性。
- **需求树与 gap row（差异行）**：审计 iOS/后端/CI 建出 7,354 个稳定需求 ID（如 `R3.8-4`、`M22-7`）。每条差异独立存为一个文件防并行冲突，包含状态（`built`、`plug`、`missing`、`out`、`deviation`）和严重度（`High`、`Medium`、`Low`，仅前两者阻塞发布）。CI 校验 `Plug(gap = "<id>")` 与 `plug` 行 1:1 对应（发版时归零），并做文档/符号/开关默认值漂移检查。

### 3. 踩坑与修正

- **盲目对齐会照搬错误优化**：iOS 的对话预取搬到 Android 后拖慢启动；修正为对齐仅限用户可见行为，优化前在目标平台跑基准测试，有意差异记为 `deviation` 行。
- **Agent 不会抱怨构建变慢**：微小的构建退化在并行 Agent 间叠加；修正为把 Agent 等待构建和测试的时间作为一等指标追踪。
- **平台不适合照搬时**：Agent 带三个选项找工程师（照搬 iOS、记录 deviation、保留 Android 并同步改 iOS）。
