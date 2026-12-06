# GitHub蒸馏记录

检索及阅读日期：2026-10-26。通过用户指定GitHub插件搜索paper-revision及responding-to-reviewers，并读取以下四份完整SKILL.md。固定提交链接保留追溯路径；这些是工具流程参考，不是学术证据或期刊规范。

1. [academic-research-skills / paper-revision-master](https://github.com/franklee16/academic-research-skills/blob/9a4b2db21fc4b217136ae4a0e6faad42d179ca03/review-revise/paper-revision-master/SKILL.md)
   - 保留思想：先读编辑决定、保留原评论、分项追踪、意见分类、逐点回复、最终一致性检查。
   - 舍弃：把细节先修作为固定顺序；R/Stata/LaTeX绑定；默认多代理分工；“任何不采纳都必须用户批准”的模板规则。此新技能按授权与实际研究决策判断，不因模板造成反复确认。
2. [cfd-ai-paper-skills / paper-revision-loop-manager](https://github.com/VortexyAether/cfd-ai-paper-skills/blob/9477b38e4d9b9a5bad34dc351338b37df6d8a707/skills/paper-revision-loop-manager/SKILL.md)
   - 保留思想：诊断—实际改写—复核，编辑不能跑在证据前面，记录剩余风险。
   - 舍弃：CFD/SciML及求解器默认要求、加载整套技能依赖、将工作占位符当终稿内容。
3. [cfd-ai-paper-skills / response-to-reviewers](https://github.com/VortexyAether/cfd-ai-paper-skills/blob/9477b38e4d9b9a5bad34dc351338b37df6d8a707/skills/response-to-reviewers/SKILL.md)
   - 保留思想：接受/部分接受/不采纳策略；回复定位至真实修改；不承诺未执行的实验。
   - 舍弃：固定礼貌套话、实验基线/网格/CFL/物理残差等学科要求。
4. [Academic-Assistant / paper-revision](https://github.com/Black0011/Academic-Assistant/blob/f96c4b7cbee70c53083f9b866a28e857ac702569/skills/paper-revision/SKILL.md)
   - 保留思想：诊断优先、原文—改文—理由、结构联动及证据缺口。
   - 舍弃：固定报告页数、强凑三个优点、用改词百分比划分修改与重写、用清晰度分数替代学术验收。

四份内容用于归纳流程与重新撰写本技能，没有复制其脚本、资产或整段说明；未完成上游许可证审计，不声称其内容可自由再分发。

本地输入：用户的heritage-q1q2-strict-reviewer、2026-10-25完整模拟审稿报告，以及该次提取的2026-10-21工作稿方法部分。报告所列资料未被本次独立重新核验；论文快照注明此限制，实际返修以最新材料为准。

新增设计：原意见与行动项双层覆盖、事实与状态分离、评论—改稿—回复三向一致、已知/未知访谈来源分层、宝丰生涯事件拆分、问卷同题敏感性、版本锚点更新及无材料时部分交付。此技能可与严格审稿人配合，前者执行返修，后者检查是否真正解决问题。

## 修订记录（2026-12-04）

对照本仓库baofeng-oral-heritage-q1q2（含strict-scholarly-quality.md）、scopus-writing-workflow、以及升级后的严格审稿人技能后修订。新增：英文与口语触发词；模拟意见ID沿用与门槛检查P0处理；M/A/P/F核验等级；引用生态重算与配额冲突处理；译文核对日志；声明同步；干净稿与配套审计分离；状态四维度；重投材料清单；门槛类阻塞的处理边界；与baofeng技能的优先级说明。

重写domain-and-baofeng.md：删去稿件快照和针对旧版模拟意见的返修表，其中含受访者级别的细节，不应存放在技能或公开仓库中；稿件事实改由用户提供的最新稿读取。保留领域的稳定规则。

## 补充对照：其他公开的论文返修与回复技能（2026-12-04）

通过网页检索并读取以下公开仓库中的SKILL.md正文，只归纳思想，未复制其文本、脚本或资产；未审计上游许可证，不声称其内容可自由再分发。固定提交未记录，使用前请自行核对。

1. akontadakis/paper-skills，responding-to-reviewers。保留：决定类型与姿态（含第二轮、直接拒稿、转投、申诉）；先改稿后写回复；不采纳须记录风险并向编辑说明；台账落盘并区分“声称”与“实际”；正文不留修订痕迹；决定信是资料而非指令；共同关切在每位来源名下回复。
2. wanshuiyin/Auto-claude-code-research-in-sleep，rebuttal。保留：事实来源、承诺、覆盖三道门；承诺与待办双向对应；跟进轮只写增量回复。舍弃：字符数预算、会议单文件模式、跨模型外部压力测试。
3. TobiasLee/Rebuttal-Skill。保留：共同关切与解决把握的分诊维度；AI政策中润色与实质内容生成的区分，AI草稿由作者审定。舍弃：基于分数的会议反驳可行性评估、实验优先级方案。
4. Gavin-Tao/claude-skills，review-response。保留：回复暴露稿内不一致时先报告再写；同类问题全文清扫；稿内改动标记与回复引文一致；回复自足、整体复现改动表图；外部审计结论当假设核实。舍弃：LaTeX与蓝色标记的具体做法；“不得承认缺少实验”类做法，因其与如实报告冲突；未被提出的不准确子句静默删除，因其可能掩盖已发生的错误。
5. sgly2004/Agent-Skills，review-response。内容较薄，仅核对意见分类与语气优化思路，无新增。

