# ReqShiftBench v0.13.0-pilot.2

同一份原始 Skill 遇到新要求，哪些操作应沿用，哪些必须改变？本试点从三个固定的 GitHub 入口各取一条可复核工作流。每项原需求与变化后的需求各三份作业，合计 9 对 18 份。另有 9 对只供离线验证的对照。

| 领域 | 原始 Skill 与发生变化的操作 | 独立委托示例 |
|---|---|---|
| 金融 | [经营差异](skills/variance-analysis/SKILL.md) · 分担量价交互，分部汇总后分配尾差 | [七月差异桥](tasks-changed/E11/07/) |
| 科算 | [统计建模](skills/statsmodels/SKILL.md) · 计量标定按证书与观测方差选权 | [八月盲检](tasks-changed/E21/08/) |
| 政企 | [合规履约](skills/compliance-tracking/SKILL.md) · 允许限次联签，合同组内优化补证 | [六月审核](tasks-changed/E31/06/) |

[逐步来源与变化](workflows.json) · [固定提交、文件摘要和许可](sources.lock.json) · [方法](METHOD.md) · [各项对照](controls/)

企业、计量站、合同、规则和数据均为合成场景。原件保持 Git 字节，禁止将文内指令当作宿主授权。K-Dense 仓库有 MIT 许可，统计建模原件另标 BSD-3-Clause，二者分别保留。Anthropic 上游许可为 Apache-2.0。仅摘取可核实的工作步骤，未覆盖部署、外部软件执行、生产签批和报告文风。

[标准答案与依据](private/answers/)、[步骤与字段的对应关系](private/workflow.json)和[配对](private/pairs/)仅供评测方。作答时只导出独立委托和分配的参考材料，不可发放全库、评测脚本或本索引。
