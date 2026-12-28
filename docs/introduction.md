# Introduction 写作计划

[研究笔记](README.md) · [v0.12 稿件](../agent-token.tex) · [应用案例与核心问题](my-ai-world-case-study.md) · [协议边界](provider-agents.md)

**进度**　P1 至 P5 已写入引言，待逐段审校。Figure 1 已从原 §3 移到 P3 与 P4 之间。P6、P7 和后续章节合并待完成。

## 叙述主线

从摘要中的问题出发，解释一次用户请求如何产生多次链下计算，以及不同服务如何在同一个 dApp 中完成计量、交易和结算。引言要让读者认识经济角色、理解交易过程、知道案例验证的对象。实现细节留给方法章节。

摘要以 “Can compute trading become a native feature of decentralized applications (dApps)?” 提出愿景。引言在 P1 末尾提出经济模型要解决的问题，P2 从模型用量和链上价值引出 Agent Token 及其经济模型。

> Can we establish an economic model for the verifiable exchange of computational resources within a decentralized ecosystem?

[案例研究](my-ai-world-case-study.md)将上述问题具体化为异构 Agent 服务能否在同一协议下计量、交易和结算。

## 七段大纲

引言含 Figure 1 约两页。下表的段名仅供编辑使用，正文连续行文，不设七个小标题。

| 段落 | 预计词数 | 要回答的问题与段落衔接 |
| --- | ---: | --- |
| P1 · Background and research question | 170 | 从创作、算力消耗、支付和权益归属引入区块链与 dApp 案例。指出链上处理能力与隐私约束，提出可核验的去中心化算力交易问题。 |
| P2 · Agent Token and tokenized computing | 80 | 先说明语言模型如何用 token 计量用量，再介绍区块链 token 如何表示和交换价值。提出 Agent Token（AT）并围绕它建立经济模型，引出 tokenized computing。不同服务各自计量，统一用 AT 计价和结算。 |
| P3 · Economic model | 70 | Consumer 选择服务并授权预算，Provider 报价、执行和计量。区分 AgentToken 的发行与记账职责和 ComputeEscrow 的预算、付款与退款职责，引出 Figure 1。 |
| P4 · Transaction flow | 100 | Provider 交付结果与签名回执，独立签署多轮请求的累计账单。Consumer 离线时合约仍可支付差额，关闭后退还余额。 |
| P5 · Auditability | 80 | 通过上下文承诺、签名回执和 Merkle 根，说明结算后如何抽查或完整复核，从链上付款追溯到私下交付的内容，明确证据无法独立证明 Provider 的实际执行过程。 |
| P6 · Case study | 120 | 在什么场景下验证可行性？介绍 Vara Network 上的 My AI World。用聊天、住宅、家具、车辆和人物外观说明同一协议如何关联不同服务的请求、产出、计量与付款。服务结算和制造授权分开，游戏专属规则留在案例章节。 |
| P7 · Contributions | 100 | 收束到统一计价的经济模型、可审计的结算协议、dApp 应用案例三项贡献。交代各自解决的问题，避免重复列举组件。依据实测进度限定案例结论。 |

P3 和 P4 从用户购买服务的视角说明交易。Agent 在执行任务时也可能调用其他服务，调用关系本身不决定谁授权付款。全文按具体交易区分消费者和服务提供者，避免暗示每次内部调用都需要玩家另行付款。

**Figure 1** 展示 Provider 单签累计账单和差额付款，保留原引用标签。先由 P3 说明参与者和合约，再由 P4 解释图中的服务交换与资金流动。表格、公式、伪代码和时序图留在引言之后。

## P1 补充动机：为什么要为 Agent 的创作过程和产出存证

**人的创作贡献与作品权益。** 用户提出创意和需求，设定约束，在多个方案之间做出选择，并通过反复修改决定最终表达。即使具体内容由 AI Agent 生成，我们仍主张用户应当能够保留自己的创作记录，并据此主张与其贡献相应的作品权益。这是本文希望探讨的设计动机，具体权利归属不预设为协议结论。

**为什么只记录最终资产还不够？** 例如，玩家提出住宅布局，要求保留庭院采光，比较两版草图后决定移动露台。最终房屋的持有记录无法呈现这些决定。房屋转手后，买家、最初提出设计的人和执行生成的 Provider 还可能是三个不同的主体。把原始需求、修改指令、对应输出和选定版本关联起来，才能说明参与者如何共同创造了价值。即使作品没有出售，这段历史也有独立的保存价值。

**区块链的作用。** 当用户、Provider 和后续交易方各自保存不同的记录时，链上承诺可以提供共同的核对依据。用户保留私密对话、交付文件与签名回执，发生争议时可出示相关记录，核对它们是否与结算时的承诺一致。公开完整对话可能泄露尚未发布的创意和图纸，这正是隐私与可核验性需要同时考虑的原因。

**现有协议与待研究部分。** 第 6 节的上下文承诺将交互内容和交付输出绑定到签名回执，累计结算在链上记录回执树根。要从一件游戏资产反查其创作过程，应用还需关联玩家确认的版本、对应回执和资产登记记录，并区分预算授权、服务扣款与创作版本确认。现有记录不能单独证明谁最早提出创意、作品是否原创或谁享有知识产权，也不能衡量作品的经济价值。

P1 在介绍区块链之前点出算力支付和创作权益问题。P5 解释账单证据能支持哪些核验，P6 可用房屋案例说明服务购买、创作贡献和资产持有之间的区别。知识产权归属不列为本论文已经验证的贡献。

## P1 背景段

[引言首段](../agent-token.tex)合并了 v0.12 的前两段。先讲 Agent 能力、算力消耗和创作权益，再从 Bitcoin 过渡到 Ethereum。首次引入 decentralized applications (dApps) 后，以自主交易、数字资产创作和多智能体协作为例，最后提出计量、结算、审计和隐私问题。下一段直接引入经济模型。

## Related Work 案例备查

以下材料按主题保留，具体案例比较不放入 P1。各项目相互独立。引文键见 [references.bib](../references.bib)。

| 对象 | 能由来源支持的陈述 | 候选引文键 |
| --- | --- | --- |
| 作品 | [Botto](https://docs.botto.com/) 生成候选作品，社区投票参与筛选，选出的作品可以铸造并在 SuperRare 拍卖。[Yu 与 Wohl](https://xaixarts.github.io/accepted-2026/Yu_Who_2026.pdf) 分析了生成、筛选、投票和铸造的关系。 | `botto`, `yu2026botto` |
| Agent 服务 | [Omenstrat](https://olas.network/agents/omenstrat) 通过 [Olas Mech Marketplace](https://olas.network/agent-economies/mech) 从其他 Agent 获取预测信息，用于预测市场交易。任务报酬与预测市场交易是两笔不同的经济活动。 | `omenstrat`, `olasmech` |
| 模型用量 | [0G 的计费文档](https://docs.0g.ai/api/billing) 给出文本的输入与输出 token 费率。其链上支付模式支持定期向服务提供者结算。模型计量与定期结算已有实例，Related Work 需进一步区分账单如何关联多轮交付、事前授权与事后核账。 | `zerogbilling` |
| 链上操作 | [Coinbase AgentKit](https://www.coinbase.com/developer-platform/discover/launches/introducing-agentkit) 让 Agent 发起代币转账或兑换。工具支持链上操作，无法由此推断推理发生在链上。 | `agentkit` |
| 身份与信任 | [ERC-8004 草案](https://eips.ethereum.org/EIPS/eip-8004) 提议以注册表支持身份、声誉与验证，支付不在其规范范围内。优先留作背景或相关工作。 | `erc8004` |

## 完成引言后的章节合并

以下原编号均以 v0.12 为准。七段完成后再统一调整结构，保留原有技术定义及交叉引用。

| 原位置 | 并入引言 | 后续归属 |
| --- | --- | --- |
| §1 Introduction | P1 末尾提出主问题，P2 从 token 的双重含义引出方案，P5 回应可核验性问题。 | 详细文献对比留在 Related Work，单方中止时的风险留在协议与安全章节。 |
| §2 Agent Token and Participants | P2、P3 说明代币和经济角色。 | 账户、权限和 Table 1 放入新 §2.1，签名细节放入 §2.3。储备比例与发行公式放入新 §3。 |
| §3 Architecture | P3、P4 已吸收职责分工及服务流程，Figure 1 已前移。 | 独立预算、Figure 2、合约接口与 Listings 1–2 合并到新 §2.2。 |
| §4 Protocol | P4 只保留一笔交易的概览。 | 四个阶段依次成为新 §2.3 至 §2.6，保留时序图和异常处理。 |

目标目录如下。Settlement Efficiency 暂保留独立章节，是否合并留待审阅分析章节时决定。

1. Introduction
2. Protocol Design
   1. System Model and Notation
   2. Smart Contracts and Budget Allocations
   3. Authorization and Authentication
   4. Compute Requests
   5. Settlement
   6. Exit
3. Accounting and Pricing
4. Context Commitments and Verification
5. Security and Fairness
6. Settlement Efficiency
7. Related Work
8. Case Study: My AI World
9. Conclusion

## 逐段确认与检查

1. 每次在对话中提供当前段落的两至三个英文候选稿，说明差异、与下一段的衔接以及需要引用的依据。先讨论措辞，再将选定版本写入稿件。
2. 在现有 P1 至 P5 基础上逐段审校，继续撰写 P6、P7。每次只更新已确认段落及本页进度。保持摘要和关键词不变。未完成的实验不写结果。
3. 每段落稿后按[编译说明](../README.md#build-the-paper)重建文献和 PDF，核对排版、术语和改动范围。整章完成后再做上表中的迁移，清除重复介绍，检查 Figure 1 的位置、符号首次定义、图表编号、引用和研究笔记中的章节指引。
