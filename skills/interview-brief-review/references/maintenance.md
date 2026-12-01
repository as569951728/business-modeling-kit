# 方法来源与行为评测

仅在维护或评测本技能时读取。本技能日常使用无需联网、安装这些项目或加载评测答案。以下是2026-11-30直接查阅的上游实现；方法选择与中文应用为本包作者设计，不是课程新增要求或上游背书。未复制第三方代码、完整模板、播客逐字稿或素材。

## GitHub参考与取舍

| 项目及固定版本 | 查阅位置与许可 | 本包采用和限制 |
| --- | --- | --- |
| 18F/guides，debc24b34f23686194d9fe42e391859d569bd39a | [访谈方法](https://github.com/18F/guides/blob/debc24b34f23686194d9fe42e391859d569bd39a/content/methods/discover/stakeholder-and-user-interviews.md)、[现场提纲](https://github.com/18F/guides/blob/debc24b34f23686194d9fe42e391859d569bd39a/content/ux-guide/resources/interview-guide.md)、[会后复盘](https://github.com/18F/guides/blob/debc24b34f23686194d9fe42e391859d569bd39a/content/ux-guide/resources/interview-debrief-guide.md)；根LICENSE.md声明CC0 | 采用具体工作回顾、必要时演示、顺着答复追问并回查主题、会后修订提纲。旧18F/methods已迁移；不引入其政府合规条款、固定时长、协议模板或录制安排 |
| menkesu/awesome-pm-skills，c1b6e2da2f524237e1b24ae958b3b9da579e132d | [customer-interviews](https://github.com/menkesu/awesome-pm-skills/blob/c1b6e2da2f524237e1b24ae958b3b9da579e132d/skills/customer-interviews/SKILL.md)；根LICENSE含MIT及播客来源说明 | 参考按情境选访谈方法、沿事件经过提问、主动寻找反证。它是社区二次整理，本轮未回听所引播客，不能将其引用当专家原话已核实；不采用只问过去、固定样本数/停止比例、故意说错引导纠正、用表情证明购买意愿或自动招募规则 |
| anthropics/skills，e4bb5d960d87126ff3b3a8af1a104b7db67560ba | [skill-creator](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/skill-creator/SKILL.md)、[grader](https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/skill-creator/agents/grader.md)；该技能LICENSE.txt为Apache-2.0 | 参考输入、实际输出、逐项判据与证据分开，以及检查判据能否识别表面合规。保留旧版对照的设计；不移植其运行器、自动委派/描述扩张流程，是否运行由当前环境和任务权限决定 |

四类访谈目的、覆盖双向核对、同源去重和假设题/确认题正反对照是结合本包已有证据规则作的综合适配，不把这些条目全部归因于某一外部工具。

## 可复用评测材料

2026-12-01根据使用者审阅实际提纲后要求调整技能的反馈，补充历史时点与有效期、案例拆分的适用条件、已知分工后的补证回流、业务语言及条件性的效率方案检查。只提炼通用判断，未收入客户姓名、账户、原文或课程规则。I09–I13为另写的虚构输入；来源和本轮走查边界记入工具包v0.11.1维护记录，不新增外部依赖。

- [输入与原始材料](../evals/cases.json)：原创虚构场景，含准备及校验任务。
- [预期与判据](../evals/expectations.json)：供复核者使用，与执行输入分开；不要求输出逐字匹配。

实际评测时，只给执行者当前技能及选中case的prompt和materials。新旧版比较使用同一输入及可比环境；若不能隔离评测答案或上下文，应如实标为维护者走查。不要让执行者以expected复述冒充任务完成。

每题保留版本、case_id、原始实际输出和逐项判定。判定记录至少有expected、actual定位、judge、理由；未运行不填actual，通过必须能指向实际内容。另列结果是否有来源不支持的新断言，以及本轮未覆盖的风险。结构/链接检查与语义质量分别记录，不把作者示范或一次自查称为独立盲测，也不据无对照的结果宣称新版胜过旧版。

复核判据本身：一个正确答案应能通过，一个只写“已核对来源”却仍保留错误结论的答案应被拦下。至少保留合理确认题与明确假设题，检查误报；用无依据效果、转述计票和缺答复补结论检查漏报。未知可作为正确结果，不为提高通过率编造业务事实。
