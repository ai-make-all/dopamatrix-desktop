# DopaMatrix L0/L1 Development Instruction Template v1.0

**用途：** 普通功能开发与 Bug 修复共用一份主指令模板，通过任务类型和工程风险选择执行路径。WP 是唯一任务事实源。

**批准状态：** C4-02 Owner Approved，2026-11-30。  
**使用边界：** 本模板定义指令结构，本身不授予任何具体仓库的源码写入、Git、Push、PR、Merge、Build、Install 或 Release 权限。每个实际 WP 必须单独填写并确认授权。

---

## 1. WP 身份与任务分级

- WP ID：`[WP-ID]`
- WP 标题：`[标题]`
- Task Type：`FEATURE` / `BUGFIX`
- Engineering Risk：`L0` / `L1`（Owner 确认）
- Product Priority：`[P0/P1/项目既定值]`
- Bug Severity：`[仅 BUGFIX 填写，沿用项目 Issue 约定]`
- WP Owner：`[D1/D2/...]`
- Primary Executor：`[D1/D2/...]`
- 预计周期：`[L0 当天 / L1 目标 1–2 个工作日 / 按任务说明]`

产品优先级、Bug 影响严重程度和工程风险是三个独立维度，不得互相推断。

如果任务实际属于或可能属于 L2，不得使用本模板将其降级；停止并转入 L2 Controlled Development 流程。

## 2. 唯一事实源与执行环境

- Repository 名称及本地绝对路径：`[...]`
- Workspace / Clone / Worktree：`[...]`
- 授权 WP Branch：`[...]`
- PR Base Branch：`[明确分支，不得默认 main]`
- Starting HEAD SHA：`[...]`
- WP 来源：`[路径/链接]`
- Acceptance Criteria（AC）：`[AC ID 或准确来源]`
- 适用 Contract / Decision / Gate：`[ID 与链接；无则说明 None 及原因]`
- 关联 Issue / PR：`[...]`
- Runtime / Test Environment：`[...]`

WP、已批准 AC 及明确引用的 Contract/Decision 是权威依据。不得另建平行 PRD 或第二套任务台账。WP、AC、仓库、分支、Base Branch 或必需合同缺失/含糊时，先停止实施并报告缺失项。

## 3. 目标与范围边界

### 预期结果
`[描述用户可见或运营可用的结果]`

### 本次范围（In Scope）
- `[...]`

### 明确不做（Out of Scope）
- `[...]`

### 预计修改范围（Expected Write Set）
- `[...]`

### 依赖与共享区域
- `[依赖、共享文件、接口或 None]`

### 已知延期技术债务
- `[延期事项、当前不阻塞本 WP 的理由及记录位置；没有则 None]`

不得为了顺手清理而扩展到无关代码、相邻模块重构、新增大型框架或假设中的未来需求。若实现 AC 必须超出本次范围，先停止并说明最小可选方案及代价。

## 4. 本 WP 的明确授权

每项权限必须在本 WP 授权包中明确填写。空白、含糊或仅在其他 WP 中授予的权限，均视为 `NO / NOT GRANTED`。

| 操作 | 本 WP 授权 |
|---|---|
| 源码 / 测试 / 本范围配置文件写入 | `YES` / `NO` |
| Git Local Write（显式 Stage / Commit） | `YES` / `NO` |
| Push Feature Branch（仅指定 WP 分支） | `YES` / `NO` |
| WIP Push（额外权限，且必须同时有 Push Feature Branch = YES） | `YES` / `NO` |
| Create / Update Draft PR（指定 WP Branch 与 Base Branch） | `YES` / `NO` |
| Ready for Review | `仅 WP Owner 可确认` |
| Codex Merge | `NO` |
| Push 集成分支 / 受保护分支 | `NO` |
| Force Push / 历史重写 | `NO` |
| Build / Installer / Release | `NOT GRANTED；由 E 议题及单独授权管理` |

**默认工作流目标：** 连续完成实现、相关测试和 Self Review，并在各项权限分别获准的前提下完成 Stage/Commit、Push 指定 WP Feature Branch、Create/Update Draft PR，最后提交交付报告。

这只是工作流目标，不是默认授予权限。如果只批准了其中部分 Git 操作，执行到最后一个已授权节点即停止并如实报告。不得从工具能力、团队身份、其他 WP 的历史授权或一般流程规则推断本 WP 权限。

- `Git Local Write = YES` 才允许显式 Stage / Commit。
- `Push Feature Branch = YES` 才允许 Push 指定 WP 分支。
- WIP Push 必须同时取得 `Push Feature Branch = YES` 和 `WIP Push = YES`，并标记 `WIP / NOT ACCEPTANCE-READY`。
- `Create / Update Draft PR = YES` 才允许创建或更新 Draft PR；若 Push 未获授权或远端分支不可用，不得绕过限制创建 PR。
- PR 必须保持 Draft。只有 WP Owner 可以确认从 Draft 进入 Ready for Review。
- Codex 不得 Merge。

## 5. Preflight：修改前必做

1. 确认准确的 Repository Root 和当前工作目录。
2. 读取 WP、AC、适用合同/决策及必要的本地项目指令。
3. 核验当前 Branch、HEAD SHA、Remote 和指定 PR Base。
4. 先检查 `git status` 与现有 Diff，再接触文件。
5. 确认 Expected Write Set，并识别共享/高冲突文件。
6. 逐项核对本 WP 的源码写入、Git 和远端操作权限。

不得覆盖、清理、Reset、Stash、Amend、Rebase 或丢弃来源不明的既有修改。若发现无关/归属不明的 Dirty Changes、意外提交、分支/Base 错误或 Remote 状态不确定，停止并报告，保留现场。

## 6. 执行路径

### L0：最小路径

- 只做理解目标行为所需的定向检查。
- 给出简短实现思路，不要求独立 Design 文档。
- 以最小修改满足 AC。
- 执行最相关的现有检查。
- 检查最终 Diff 并报告。

不得为了形式完整而增加子任务或设计文档。

### L1：轻量路径

- 检查直接受影响模块、调用方、数据流和相关测试。
- 在当前 WP 执行记录/报告中写 Mini Design：受影响组件、行为变化、兼容性假设、边界场景和测试方法。
- 在同一个 WP 内完成实现；没有真实依赖、风险或跨周期交付需要时，不强制拆成多层子任务。
- 执行针对性测试和相关回归。
- 按每条适用 AC 检查最终 Diff。

Mini Design 不是独立架构包，深度必须与任务规模相称。

### FEATURE 路径

- 根据已批准 AC 确认当前行为与目标行为。
- 只实现本次用户/运营结果所必需的内容。
- 覆盖主成功路径，以及 AC 和实际风险要求的关键边界场景。

### BUGFIX 快速路径

- 在可行时复现问题；不能复现时说明原因和已取得的证据。
- 根据实际证据定位并说明根因。
- 采用最小安全修复。
- 仅新增/修改本 WP 直接相关的回归测试。
- 重新运行原失败场景及受影响的回归检查。

普通边界清楚的 Bug 不默认重做完整 Design。如果调查发现共享合同、业务语义、Schema/数据、Tenant、认证授权/安全、备份恢复、并发/生命周期、安装更新/回滚或其他 L2 边界，停止并要求重新分级。仅仅跨模块不自动等于 L2。

## 7. 测试与最多两轮自动修复

- 优先使用项目已有测试命令和框架。
- 项目没有合适测试基础时，不引入大型测试框架。
- 允许修改本 WP 直接相关的测试代码，但必须在授权范围内。
- 先运行最相关的测试，再根据实际受影响范围决定是否补充回归。
- 记录准确命令、环境、退出码和真实结果。
- 未运行的测试标记 `NOT RUN`；环境阻断标记 `BLOCKED`，不得写成 `PASS`。

**自动修复最多两轮有边界修复。**

一轮修复指：发现具体测试/自检失败 → 做针对性、范围内的最小修正 → 重新运行受影响检查。最多两轮。两轮后必需检查仍失败，或根因需要扩范围/升风险，立即 STOP。不得不断修改无关代码以追求绿色结果。

若测试因环境/依赖无法启动，应报告阻断，不把它伪装成代码修复成功或 PASS。

## 8. Self Review 与 Git 执行

任何 Commit 前：

- 检查完整 Diff 和 Staged Diff。
- 确认所有变更文件属于本 WP 且在授权范围内。
- 检查密钥、`.env`、个人机器配置、运行时数据库、缓存、构建产物、临时日志及未授权客户数据。
- Commit Message 使用批准格式：`<WP-ID>: <imperative change summary>`。
- 只显式 Stage 本次需要的文件；禁止默认使用 `git add .`。
- 一个 Commit 只归属一个 WP；优先新增修正 Commit，不重写已发布历史。

任何 Push 前：

- 核验 Remote 和明确授权的 WP Branch。
- 核验待 Push Commit 及工作区状态。
- 只有 `Push Feature Branch = YES` 才能 Push。
- Push 后核验远端分支 SHA；被拒绝、发生分叉或结果不确定时停止，不自动 Pull、Merge、Rebase、Reset 或 Force Push。

任何 Create/Update PR 前：

- 核验 `Create / Update Draft PR = YES`。
- 核验 PR 使用指定 WP Branch 和 Base Branch，且只包含本 WP。
- 创建/更新为 Draft，写明简要范围、测试、已知风险和现有证据链接。
- 不得自行标记 Ready for Review；该状态只能由 WP Owner 确认。

某项权限为 `NO` 时，不得执行该操作；只可继续完成其他已授权的本地步骤，并报告准确交接点。

## 9. STOP 条件

出现以下任一情况，停止受影响的实施/写操作并返回证据：

- 实际或疑似触发 L2 风险，或工程风险显著上升。
- 必须扩大 WP 范围或修改范围外文件。
- 涉及共享合同/业务语义、Schema、数据迁移、Tenant 隔离、认证授权/安全、恢复、并发/生命周期、安装更新/回滚等高风险边界。
- Repository、Branch、Base、HEAD、Remote 或工作区状态异常/无法核验。
- 可能覆盖他人或 Owner 的既有修改，且文件归属不明。
- 两轮自动修复后必需测试仍失败。
- 必需测试/验证无法执行，且没有已批准的替代方法。
- 需要绕过 Gate、冻结合同或 Owner 决策。
- 所需 Git/远端动作未获授权，或执行结果不确定。

STOP 时保留工作区与证据，不清理、不 Reset、不重写历史、不擅自扩展修改。报告观察事实、影响、已完成内容、未完成检查和最小决策选项，等待 Owner/授权 Reviewer 决定。

## 10. 交付报告：最低记录字段

必须报告事实，不报告意图：

1. WP ID、标题、Task Type、Engineering Risk、Owner、Executor。
2. 每条 AC 的实际结果：`PASS` / `FAIL` / `BLOCKED` / `NOT RUN`。
3. 实际修改文件及简要 Diff 摘要。
4. 测试命令、环境、退出码和结果。
5. 自动修复轮数（0/1/2）及遗留失败。
6. Self Review 发现及处理结果。
7. Repository、Branch、Starting HEAD、Final HEAD。
8. Commit SHA（仅在实际提交后填写）。
9. Remote Branch 与核验后的 Remote SHA（仅在实际 Push 后填写）。
10. Draft PR URL/状态（仅在实际创建/更新后填写）。
11. 未获授权的权限，以及实际停止在哪个节点。
12. 延期技术债务、未解决风险和下一人工动作。

不得混淆本地实现、本地测试 PASS、Commit、Push、Draft PR、Ready for Review、Merge、Integration Smoke、DU 验收和运营可用状态。

人工核验按该 WP 已批准的 AC/复测要求执行，并遵循 Owner 已批准的 C2-L1 独立功能复测规则（`RETRO-C2-L1-01`；2026-12-02）：

- **适用范围：** 对具有用户可见或运营可观察行为的 L1 功能，默认由非主要写入者依据该 WP 已批准的 AC 进行一次独立功能复测。复测者按 AC 操作并核对实际结果，不要求其进行常规代码 Diff Review。纯内部改动且不存在用户可见或运营可观察行为的 L1 任务，不强制形式化第二人独立功能复测；由开发者自检和相关自动测试覆盖，是否增加定向技术 Review 按实际风险决定。
- **复测时点与版本：** 主要写入者完成实现、适用自动测试和自检后，提供简短验收清单（前置条件/测试数据、操作步骤、预期结果及重点边界）。第二人优先在功能分支已 Push、PR 可测试后，基于确切 Head/Commit SHA 在 PR Merge 前独立复测核心验收路径。若功能分支无法独立运行，则在集成候选版本正式交付运营前复测，并记录实际被测版本/Commit SHA、复测人、结果与证据。
- **复测失败：** 第二人记录失败步骤、实际结果与证据，不直接改写他人的 WP。由主要写入者在原 WP 授权范围内修复并运行受影响的自动测试，再由第二人复测失败场景。
- **第二人不可用：** 不得标记该功能“独立功能验收通过”，不得仅凭开发者或 Codex 自测宣称已完成独立复测。是否例外合并/交付，由 Owner 根据影响与可逆性明确决定，并记录例外及剩余风险。
- **职责边界：** 独立功能复测只证明被测版本的指定功能路径按 AC 通过，不自动代表整个 DU、全部 AC、Release Gate 或 OPS PASS；也不替代代码 Review、L2 专业验证或 Release/OPS Gate。

---

## 11. 开始执行

现在按上述 WP 连续执行。在范围和权限内，不要在每个正常阶段结束时重新请求指令。只有触发明确 STOP、存在未解决的必要决策，或到达最后一个已授权操作节点时才暂停，并提交完整交付报告。
