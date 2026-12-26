# Agent Token 的通用协议与应用实验边界

2026-12-26 · 已确定写作范围，供修订 [v0.11 稿件](../agent-token.tex) 使用。以下是研究笔记和候选段落，尚未改写论文正文或完成实验。

## 通用协议回答什么问题

一个 Consumer 如何向不同 Provider 购买计算服务，私下核对用量，并在链上只支付双方已接受账单的差额？

- **Consumer** 选择服务及报价，授权预算，核对回执，用钱包签署累计凭证。客户端请求签名组件只能在授权范围内发起请求。
- **Provider** 发布报价，执行或组织链下计算，计量、出具签名回执并共同签署累计凭证。内部用了哪些模型、工具或节点，由服务约定说明。
- **AgentToken** 按论文基线管理储备、发行、余额与赎回。**ComputeEscrow** 管理服务登记、独立预算、双签结算和未用余额退回。合约账户仍是技术账户，不增加经济参与方。

AT 是计价与结算单位。基线中的固定兑换比例规定可赎回的储备量，每个 AT 能购买多少服务取决于报价。交易对象可以是单次推理，也可以是一个包含多次推理与工具调用的 Agent 服务。报价应明确计量粒度、费率、舍入、失败和重试规则。

例如，一项服务合计使用 2,000 个输入单位和 500 个输出单位，每千单位分别收 2 AT 和 8 AT，另收一次工具费 3 AT。按整项请求汇总，应付 11 AT。若上限为 12 AT，释放 1 AT 的请求预留。重试应能关联原逻辑请求，避免重复入账。这是算例，未测量实际价格。

## 对照 v0.11 的编辑决定

| 位置 | 下一版处理 |
| --- | --- |
| Abstract、Introduction | 聚焦通用问题。当前用游戏和造房说明动机的文字移至实验章节。 |
| Participants、Architecture、Protocol | 保留两类经济角色与两个核心合约。可将 “client agent” 改为 “consumer client” 以明确签名职责。通用协议不限定服务部署拓扑。 |
| Accounting、Context receipts、Security、Efficiency | 讨论异构计价、证据完整性、预算与风险敞口。保留无法证明任意链下计算正确性的限制。 |
| Experimental evaluation | 集中说明下述应用扩展，分别报告通用协议成本和场景特有成本。 |
| Conclusion | 只概括得到证据支持的通用结论，避免将单一应用的安全假设外推。 |

这一决定取代早先将游戏权限和反作弊机制分散到架构、协议及安全章节的建议。通用性是设计目标，尚未得到跨应用验证。

## Experimental evaluation · My AI World

在 Vara 上对照两类服务。通用聊天只走结算路径。房屋设计也能单独结算，玩家确认建造后才触发额外交付。游戏选择由 Provider 节点运行服务 Agent。具备生产资格的 Provider 还须核对设计来源、规格和玩家确认，签发订单并提交给相应的应用合约。Factory 依据游戏规则核验权限与资源消耗并交付产权。应用可以按自身风险增加其他合约和职责，无需改变基础协议。

### 建议英文段落

> We plan to evaluate Agent Token in My AI World on Vara Network using two services hosted by provider nodes. A chat service returns an answer and settles the accepted charge. A house design service can also settle its bill if the player decides against construction. If the player approves construction, the provider takes on an additional responsibility. It checks the approved design and submits a signed order to a game-specific Factory contract. The contract checks the provider’s manufacturing authority, the player’s approval and the material requirements before recording ownership. A payment voucher alone cannot authorize construction.
>
> We will test whether the game rejects unauthorized submissions, altered specifications, understated material requirements and duplicate orders. We will report the costs of these checks separately from compute settlement. Other applications may require different contracts and provider responsibilities. Neither the Factory contract nor its admission rules are prerequisites for using Agent Token.

### 对照与可证伪条件

- **结算对照**。固定请求、费率与用量轨迹，独立改变签单频率和上链频率。记录钱包提示、交易数、确认时间、费用、未签账款峰值和退款。另比较逐调用与按服务汇总的舍入、重试和证据开销。
- **交付对照**。同一设计分别取消和确认制造。两组已接受的设计费用应一致，只有后者应产生一次制造扣料和产权登记。单列 Factory 开销。
- **反作弊测试**。分别用无权角色、旧报价改尺寸、少报用料和重复订单测试。记录误放行、误拒、库存差额与重复交付。若合约只能看到摘要与节点自报清单，不能据此声称已证明清单符合私有图纸。拒绝未经授权的铸造也不能证明外观原创。
