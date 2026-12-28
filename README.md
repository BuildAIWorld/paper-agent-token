# Agent Token

**A Blockchain-Based Protocol for Auditable Compute Metering and Settlement**

Youwei Huang · [My AI World](https://buildaiworld.github.io/) · v0.12

[Read the paper (PDF)](agent-token.pdf) · [LaTeX source](agent-token.tex) · [References](references.bib) · [Research notes](docs/README.md)

How can a consumer pay for a stream of AI services without sending a blockchain transaction for every model call? Agent Token proposes a protocol for reserving a budget on chain, settling provider-signed bills in batches and auditing them privately.

## How settlement works

1. **Reserve a budget.** A consumer deposits a reserve asset to obtain Agent Tokens (AT) through `AgentToken`. The consumer locks a separate budget in `ComputeEscrow` for each provider or service allocation.
2. **Meter the service.** A short-lived session key signs requests. The provider executes them off chain and returns signed usage receipts and encrypted records.
3. **Settle the difference.** The provider signs a cumulative bill with a receipt root. The escrow checks the signature, allocation, sequence, deadline and budget, then pays only the incremental amount. The consumer can be offline.
4. **Audit the payment.** The consumer can check a receipt against the recorded root or reconstruct the entire bill from retained records. Closing an allocation stops new requests. The unused balance returns to the consumer after the claim period.

For example, a consumer locks **100 AT** and incurs charges of 14, 21 and 3 AT. If the provider has already collected 14 AT, the next voucher totals **38 AT** and pays another **24 AT**. After the claim window closes, finalization returns **62 AT** to the consumer.

The protocol binds a settled bill to a set of receipts. A provider can misreport charges within its authorized budget. The protocol cannot independently prove that the provider ran the claimed model or produced a correct result.

## Research status

The paper presents a protocol design. Implementation and measurements are future work. The proposed evaluation uses [My AI World](https://github.com/BuildAIWorld/my-ai-world) on Vara Network to compare settlement for chat and asset design. Game-specific manufacturing rules are outside the core protocol.

## Build the paper

Use TeX Live with pdfLaTeX, BibTeX, `unsrturl` (from `urlbst`), TikZ, `booktabs`, `tabularx`, `listings`, `needspace`, `titlesec`, `xspace` and `xurl`. Run the following commands from the repository root.

```sh
pdflatex -halt-on-error agent-token.tex
bibtex agent-token
pdflatex -halt-on-error agent-token.tex
pdflatex -halt-on-error agent-token.tex
```

Maintain bibliographic records in [references.bib](references.bib) and cite them by key in the [manuscript](agent-token.tex). BibTeX lists only cited records, in order of first citation. Run the full sequence after adding or changing citations.

The manuscript includes metadata, terminology macros and shared TikZ styles. The diagrams and the [project logo](figures/my-ai-world-logo.pdf) are included as vector PDFs. The logo comes from the [official My AI World artwork](https://github.com/BuildAIWorld/assets/blob/57fc490c51bf7526059b306c519c98f08a60f4ef/system/static/logo.svg). Building the paper requires no game repositories or SVG conversion.

| Figure | Editable source | Paper artwork |
| --- | --- | --- |
| 1. Agent Token economic model | [SVG](figures/agent-token-architecture.svg) | [PDF](figures/agent-token-architecture.pdf) |
| 7. Dual-rate metering and settlement | [SVG](figures/agent-token-dual-rate.svg) | [PDF](figures/agent-token-dual-rate.pdf) |

After editing an SVG, regenerate its PDF with CairoSVG and Cairo before rebuilding the paper. Use Helvetica Neue or DejaVu Sans and check the receipt and root subscripts in Figure 7 after conversion.

```sh
cairosvg figures/agent-token-architecture.svg -o figures/agent-token-architecture.pdf
cairosvg figures/agent-token-dual-rate.svg -o figures/agent-token-dual-rate.pdf
```
