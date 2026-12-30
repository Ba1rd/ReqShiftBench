# ReqShiftBench v0.16.0-pilot.1 · 多 Skill 连续委托

同一业务流程中，规则变化会影响哪些后续工作？再次遇到同一规则时，哪些经验可以复用？局部豁免生效后，哪些判断仍须保留？

本试点包含金融、科学计算、政企各两道大任务，共 21 份不同的上游 Skill。每道大任务有三份独立委托。按表中从左至右的顺序使用，各委托都提供完整的当期要求和原始资料。

[分发说明](multi-skill/README.md) · [任务清单与文件摘要](multi-skill/manifest.json) · [原件来源与许可](multi-skill/sources.lock.json)

| 编号 | 垂域 | 大任务 | Skill 数 | 首次变化 | 独立复用 | 例外与失效 |
| --- | --- | --- | ---: | --- | --- | --- |
| F1 | 金融 | 基金月结的逐笔对账、费用归因与独立复核预约 | 3 | [elm](multi-skill/tasks/F1/elm/task.md) | [pine](multi-skill/tasks/F1/pine/task.md) | [ash](multi-skill/tasks/F1/ash/task.md) |
| F2 | 金融 | 基金月结中的费用计提、净值核对与保密复核席位预约 | 3 | [fnd-42](multi-skill/tasks/F2/fnd-42/task.md) | [fnd-67](multi-skill/tasks/F2/fnd-67/task.md) | [fnd-83](multi-skill/tasks/F2/fnd-83/task.md) |
| S1 | 科学计算 | 日前线路增容复核与移动储能布点 | 4 | [grid-17](multi-skill/tasks/S1/grid-17/task.md) | [grid-28](multi-skill/tasks/S1/grid-28/task.md) | [grid-43](multi-skill/tasks/S1/grid-43/task.md) |
| S2 | 科学计算 | 双光路透射仪装配前的台架复核与滤光片配对 | 3 | [mx-17](multi-skill/tasks/S2/mx-17/task.md) | [mx-26](multi-skill/tasks/S2/mx-26/task.md) | [mx-35](multi-skill/tasks/S2/mx-35/task.md) |
| G1 | 政企 | 港区设备维保续约中的保密预审、赔偿敞口与应诉排班 | 4 | [q17](multi-skill/tasks/G1/q17/task.md) | [q46](multi-skill/tasks/G1/q46/task.md) | [q82](multi-skill/tasks/G1/q82/task.md) |
| G2 | 政企 | 区政务档案移交整改与联合验收排班 | 4 | [district-17](multi-skill/tasks/G2/district-17/task.md) | [district-24](multi-skill/tasks/G2/district-24/task.md) | [district-36](multi-skill/tasks/G2/district-36/task.md) |

每次只分发对应委托目录，包含 `task.md` 和同级的 `environment/`。题目中的机构、业务事实及制度变更均为合成设定，所有操作只在题设的仿真环境中发生。

## 先前公开版本

旧版目录及标签保留原有内容。下列说明对应各自的历史版本。

## 历史试点 v0.14.0-pilot.2 · 先承诺，再按来件办理

提前锁定的资金能否覆盖不同的批复？一份封存的谱能否支撑后续强迫？经办人和复核人能否在实绩失效后按期完成核验？本版把三条真实 GitHub Skill 工作流延伸为有操作后果的仿真委托。

[九对独立委托](contingencies/README.md) · [生成与核查方法](contingencies/METHOD.md) · [来源与许可](contingencies/sources.lock.json) · [文件摘要](contingencies/manifest.json)

三条工作流分别包含三对、两对和四对作业。每份委托公开全部可能来件、适用制度与资源限制，按实际收件逐步办理。分发时只提供当题材料和允许的参考资料，隔离其他作业、标准答案及评测端记录。

## 历史试点 v0.14.0-pilot.1 · 按工作流生成的需求变化链

同一业务变更在新材料上能否可靠复用？下一次变更生效后，原有流程哪里仍然适用？本版从三份固定提交的 GitHub 原始 Skill 出发，按业务目标选择不同长度的委托序列。

| 任务 | 原始侧首份委托 | 变化侧首份委托 | 需要核查的交付 |
| --- | --- | --- | --- |
| 三表预算与授信 | [期初计息](workflow/tasks/E14/original/01/) | [平均计息](workflow/tasks/E14/changed/01/) | 跨表公式、各情景现金和额度 |
| 周期剪切流 | [动能验证](workflow/tasks/E24/original/01/) | [增加耗散率](workflow/tasks/E24/changed/01/) | 谱、加密见证、续算和机时 |
| 公共服务项目 | [自有实绩](workflow/tasks/E34/original/01/) | [授权联合实绩](workflow/tasks/E34/changed/01/) | 合规矩阵、资源承诺和模拟回执 |

[任务入口](workflow/README.md) · [生成与核查方法](workflow/METHOD.md) · [原件和许可](workflow/sources.lock.json) · [目录与摘要](workflow/manifest.json)

每份委托都可以独立完成。请分发单题材料，隔离标准答案、其他任务与工作流选题记录。所有正式操作在本地仿真。旧版内容留在原目录供历史复核。

## 历史试点 v0.13.0-pilot.3 · 工作交接后的需求变更

开工交付后，一批原始凭单被更正，部分对象开始试行新制度。结案前又收到撤回通知。如何保留有效的新事实，只撤指定范围的制度影响，并说明结果为什么改变？

[本版任务入口](change-process/README.md)包含三种工作。金融重建经营差异桥，科算重新标定探头，政企在有限工时内核验合同履约。九对正式委托共十八份，每题依次收件、封存并逐段核查。另有九对只改变格式、条款位置或调档预算的对照。

- [从原始 Skill 到三次交付](change-process/METHOD.md)说明选题、可见范围和核查口径。
- [原件与合成边界](change-process/SOURCES.md)和[生成契约](change-process/program.json)给出来源、操作及其变化。
- [单题示例](change-process/tasks-changed/E22/07/)按节点发放。作答者只应收到本题到期材料与指定参考，不得直接访问仓库、未来来件或标准答案。

## 历史试点 v0.13.0-pilot.2 · 金融、科算与政企

从 [三份原始 Skill](verticals/workflows.json) 的实际步骤构建 [经营差异、通道标定和履约凭证核查](verticals/README.md)。本批包括三个需求事件，原始集和变化集各九份作业，另有九对离线对照。

本次材料全部位于 [verticals](verticals/) 下。请先读[构建与核查方法](verticals/METHOD.md)，评测时仅发放单题材料和分配的原件。

## 历史试点 v0.13.0-pilot.1 · 银行月结

同一笔款先入账又被部分冲回，客户在另一账户的在途款还需要主管跟进吗？两张收单都能用同一条流水时，一份看似可行的核销底稿能否通过整批核对？本版用两个需求变化事件观察这些问题。

| 事件 | 原始集 | 变化集 | 保持不变 |
|---|---|---|---|
| E01 电子退回 | [电子回执归档](tasks-original/E01/06/) | [限定渠道、时点和金额后认定退回](tasks-changed/E01/06/) | 实际入账优先、冲回、封存、客户跟进和证据 |
| E03 授权拆单 | [整笔](tasks-original/E03/06/) | [增加批准的两行实收](tasks-changed/E03/06/) | 商户归属、共享余次、完整性、暂缓与复核 |

一个任务族，两个独立业务事件，原始集和变化集各六份作业，合计十二份、六对。每侧六月首次办理、七月独立复用、八月回归。各月以本卷为准，不需要前月答案。另有三对六份[离线对照](controls/)，分别只改格式、规则位置和调档额度。

## 来源

[上游任务说明](support/finance/README.md)与[原始 Skill](skills/reconciliation/SKILL.md)支持银行和总账、应收控制账户与明细核对，涵盖在途、未兑现支票、扣费、账龄和升级。保留[连接器说明](support/finance/CONNECTORS.md)、[许可](licenses/finance-LICENSE)和[逐件来源](sources.lock.json)。企业、交易和制度是合成业务扩展，未声称上游有缺陷。见[变化依据](events.json)。

## 使用

[方法与验收](METHOD.md) · [单题委托](tasks-changed/E01/07/委托.md) · [交付规范](tasks-changed/E03/07/交付.md) · [工具说明](tasks-changed/E03/07/工具.md)

评测方保管[标准答案与依据](private/answers/)、[配对索引](private/pairs/)及[成组事实](private/contrasts.json)。只发放单侧单月白名单及指定的 Skill。严禁将本说明、全库或评测材料放入作答上下文。
