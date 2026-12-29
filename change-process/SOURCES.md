# 来源与边界

## 原件

三份 Skill 复用先前逐字节保留的原件与配套文件。固定提交、文件摘要、任务文档和许可在[清单](sources.lock.json)中。逐项操作和源行见[生成契约](program.json)。所有路径相对 [verticals](../verticals/)。

| 原件 | 支持的工作 | 仿真扩展 |
|---|---|---|
| [variance-analysis](../verticals/skills/variance-analysis/SKILL.md) | 价量、结构、重要性及差异桥 | 账户分组、返利上限、分摊、追溯归因 |
| [statsmodels](../verticals/skills/statsmodels/SKILL.md) | 观测准备、线性回归、评估与报告 | 夹具认证、固定效应共斜率、留出误差与放行 |
| [compliance-tracking](../verticals/skills/compliance-tracking/SKILL.md) | 控制清单、证据、审查日历及缺口 | 合同批联审、前置、容量、工时和整改优先级 |

金融与政企来自 [Anthropic 的知识工作插件](https://github.com/anthropics/knowledge-work-plugins/tree/cda82fc853026cda5cfac488ea6d931cf5c89859)，保留 Apache-2.0 许可。科算来自 [K-Dense 的科学计算 Skill](https://github.com/K-Dense-AI/scientific-agent-skills/tree/cf1d86a151032053f89089b79f24642240b754cb)，保留仓库 MIT 许可与原 Skill 声明的 BSD-3-Clause。未改写原件，未执行上游脚本。

## 设计参考

- [GitHarness，附录 B](https://arxiv.org/abs/2609.36789) 的 MT-AgentBench 以可验证目标组织约束保持、扩展与修订。本基准采用事先锁定的补件顺序，避免临场追问引入新的评测差异。
- [BIRD Mini-Dev](https://github.com/bird-bench/mini_dev/tree/1c49a375e76c471e218564da3f4617513d33e371) 中 financial 的客户、授权关系、账户与交易分表启发了金融的关联粒度。核对官方归档中的 dev_tables.json，SHA-256 为 `48aa9febe7282d1690f3ed1f222dc040c182df83812ba4e9bee956084d99c8ff`。自行设计分部、组合和账户，未引入其客户数据、题目、查询或标准答案。
- [LongDS-Bench](https://arxiv.org/abs/2605.30434) 的回滚与多状态合并启发了撤回单一范围并保留后续事实的设计。
- [SkillsBench](https://arxiv.org/abs/2602.12670) 对 Skill 条件进行控制的做法启发了原件和修订的分离。当前协议以原件作基线，未用真实模型测量无 Skill 的绝对增益。

各项业务变动是独立合成的制度演练。所引论文、数据库、上游提交均未被用作企业真实遭遇相同变更或原始 Skill 有缺陷的证据。
