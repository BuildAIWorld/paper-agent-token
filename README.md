# Agent Token

**A Blockchain-Based Protocol for Auditable Compute Metering and Settlement**

Youwei Huang · Independent Researcher · Working draft v0.10 · December 25, 2026

[Read the paper (PDF)](agent-token.pdf) · [LaTeX source](agent-token.tex) · [Editable diagram](figures/agent-token-dual-rate.svg)

How can a player ask an AI agent to revise a house a dozen times without sending a blockchain transaction for every model call? Agent Token proposes a way to authorize a budget on chain, check the bill privately and pay for many requests together.

## How a bill settles

1. A consumer deposits a reserve asset at a fixed conversion rate to obtain Agent Tokens (AT). The consumer locks a separate budget for each provider or service allocation. Providers quote their own rates for inputs, outputs, images or other units of work.
2. A short-lived session key signs requests within agreed limits. The provider runs the work off chain and returns signed usage receipts and encrypted records. The consumer can compare these with the original requests and recalculate the bill.
3. The consumer wallet and provider agent sign a cumulative voucher that commits to the accepted receipts. ComputeEscrow checks both signatures and instructs AgentToken to pay the outstanding difference. The session key cannot approve payment.

For example, a player locks **100 AT** and accepts charges of **14, 21 and 3 AT**. If the provider has already collected 14 AT, the next voucher totals 38 AT and pays another **24 AT**. After the claim window closes, finalization returns **62 AT** to the player. Either party can redeem free AT for the reserve asset.

The receipt commitment lets a participant check which records a bill covers. It cannot independently establish that a provider ran the claimed model or delivered a good design.

## Proposed evaluation in My AI World

[My AI World](https://github.com/BuildAIWorld/my-ai-world) is the planned testbed on Vara Network. The protocol is independent of the game and chain. This repository contains the research draft and figures. Implementation and measurements are future work.

A useful first experiment would replay the same house design, timeout, automatic retry and revision across several consumers and providers. The retry should produce no duplicate charge. A player who cancels construction should still be able to settle accepted design work without spending building materials or receiving a house.

Compare per-request payment with batching. Vary how often the player approves a bill independently of how often the provider submits it on chain. Count wallet approvals, transactions and confirmed transfers separately. Track the value of work awaiting approval, check that concurrent requests stay within the exposure limit, and reconcile payouts and refunds against each original budget.

## Build the paper

Run twice from the repository root with TeX Live installed.

```sh
pdflatex -halt-on-error agent-token.tex
pdflatex -halt-on-error agent-token.tex
```

The source includes the bibliography and TikZ figures. The [figures](figures/) directory contains the editable SVG and the PDF used by LaTeX for the dual-rate diagram. After editing the SVG, regenerate that PDF with CairoSVG and Cairo before compiling.

```sh
cairosvg figures/agent-token-dual-rate.svg -o figures/agent-token-dual-rate.pdf
```
