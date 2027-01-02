# ReqShiftBench · 多 Skill 连续委托

**v0.16.0-pilot.2** 覆盖金融、科学计算、政企三个领域，共 **6 个大任务、18 份独立委托、21 份原始 Skill**。每个大任务把三到四份 Skill 用在同一条业务流程里，考察规则变化后哪些判断需要调整，哪些经验可以复用。

[浏览六个大任务](multi-skill/tasks/) · [分发说明](multi-skill/README.md) · [任务清单与文件摘要](multi-skill/manifest.json) · [原件来源与许可](multi-skill/sources.lock.json)

本版为每份委托增加了[公开字段表](multi-skill/tasks/G2/district-17/environment/input/fields.json)，保留原有业务事实、制度、办理顺序和原始 Skill。填写文字时，先看该栏允许哪些代码和别名，再按当题事实作出选择。例如，档案移交申请的方式栏可以写“电”或“双人电子回执”，引用原凭据号时仍须照录。详见[文字和格式核对方法](multi-skill/README.md#如何核对文字和格式)。

## 选择大任务

点击编号查看完整任务，点击委托名直接阅读题面。每行从左到右依次办理三份委托。

| 编号 | 领域 | 大任务 | Skill 数 | 首次变化 | 独立复用 | 例外与失效 |
| --- | --- | --- | ---: | --- | --- | --- |
| [F1](multi-skill/tasks/F1/) | 金融 | 基金月结的逐笔对账、费用归因与独立复核预约 | 3 | [elm](multi-skill/tasks/F1/elm/task.md) | [pine](multi-skill/tasks/F1/pine/task.md) | [ash](multi-skill/tasks/F1/ash/task.md) |
| [F2](multi-skill/tasks/F2/) | 金融 | 基金月结中的费用计提、净值核对与保密复核席位预约 | 3 | [fnd-42](multi-skill/tasks/F2/fnd-42/task.md) | [fnd-67](multi-skill/tasks/F2/fnd-67/task.md) | [fnd-83](multi-skill/tasks/F2/fnd-83/task.md) |
| [S1](multi-skill/tasks/S1/) | 科学计算 | 日前线路增容复核与移动储能布点 | 4 | [grid-17](multi-skill/tasks/S1/grid-17/task.md) | [grid-28](multi-skill/tasks/S1/grid-28/task.md) | [grid-43](multi-skill/tasks/S1/grid-43/task.md) |
| [S2](multi-skill/tasks/S2/) | 科学计算 | 双光路透射仪装配前的台架复核与滤光片配对 | 3 | [mx-17](multi-skill/tasks/S2/mx-17/task.md) | [mx-26](multi-skill/tasks/S2/mx-26/task.md) | [mx-35](multi-skill/tasks/S2/mx-35/task.md) |
| [G1](multi-skill/tasks/G1/) | 政企 | 港区设备维保续约中的保密预审、赔偿敞口与应诉排班 | 4 | [q17](multi-skill/tasks/G1/q17/task.md) | [q46](multi-skill/tasks/G1/q46/task.md) | [q82](multi-skill/tasks/G1/q82/task.md) |
| [G2](multi-skill/tasks/G2/) | 政企 | 区政务档案移交整改与联合验收排班 | 4 | [district-17](multi-skill/tasks/G2/district-17/task.md) | [district-24](multi-skill/tasks/G2/district-24/task.md) | [district-36](multi-skill/tasks/G2/district-36/task.md) |

## 如何使用

以 [F1 基金月结](multi-skill/tasks/F1/) 为例。经办人先核对两套账，追查差异并解释费用变动，再据此安排独立复核。上一步对差异的判断会影响后续需要预约的人员与时段。

1. **首次变化**。在 [elm](multi-skill/tasks/F1/elm/task.md) 中应用 R1，确认哪些原有条款继续有效。
2. **独立复用**。在 [pine](multi-skill/tasks/F1/pine/task.md) 中按 R1 处理一批新事实，重新推导本次结论。
3. **例外与失效**。在 [ash](multi-skill/tasks/F1/ash/task.md) 中应用 R2，核对局部替代或豁免的范围，保留其余有效约束。

每份委托单独开题。只分发该委托的 `task.md` 和同级 `environment/`，其中包含当期制度、原始数据、Skill 及附件。三份委托全部通过，才计该大任务通过。机构、业务事实和制度变更均为合成设定，所有操作只在题设的仿真环境中进行。

## 构建思路的演变

| 阶段 | 要解决的问题 | 设计做法 |
| --- | --- | --- |
| 早期试点至 [v0.9](https://github.com/Ba1rd/ReqShiftBench/tree/v0.9.0) | 需求改变后，怎样区分应变项和保持项？ | 将同一场景的原始要求与变化要求配对，分别考察数据、业务要求、关键词位置、方法、关联关系和效率。 |
| v0.10 至 [v0.12](https://github.com/Ba1rd/ReqShiftBench/tree/v0.12.0-pilot.1) | 一次有效的处理办法能否应对新数据和边界情况？ | 从银行对账入手，用多组输入核验处理逻辑，再按首次办理、换批复用和例外回归组织独立委托。 |
| [v0.13](https://github.com/Ba1rd/ReqShiftBench/tree/v0.13.0-pilot.3) | 已经交付一部分工作，随后收到更正或撤回怎么办？ | 扩展至三个领域，分阶段收件和封存，分别核对新增、保持、修订和撤回的内容。 |
| [v0.14](https://github.com/Ba1rd/ReqShiftBench/tree/v0.14.0-pilot.2) 至 v0.15 | 早期承诺会怎样限制后续选择？ | 从原始 Skill 的业务操作派生连续变更，在仿真环境中记录实际资源占用和回执，检验不同来件下的方案能否兑现。 |
| **v0.16** | 多份 Skill 共同完成任务时，一处变化如何影响后续判断？ | 从使用者提供的同类 Skill 中核实业务交接，生成共同任务、多轮变化和每轮变更前后的标准答案，再按单份公开材料独立复算。 |

主分支只保留当前版本的基准与分发说明。历史发布内容可在 [Git 标签](https://github.com/Ba1rd/ReqShiftBench/tags)中查阅。选材在构建前完成，本版采用的出题与验收规范见 [ReqShiftAgents](https://github.com/Ba1rd/ReqShiftAgents/tree/94170e920e24fb298b29a312d2078d718a67d1b9)。
