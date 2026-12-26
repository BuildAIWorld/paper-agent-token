Agent Token working draft v0.10, December 25, 2026.
Compile agent-token.tex with standard TeX Live and pdfLaTeX twice.
Figures use embedded TikZ source and figures/agent-token-dual-rate.pdf; bibliography is included.
Edit figures/agent-token-dual-rate.svg and regenerate its PDF before compiling the paper.
With CairoSVG and its native Cairo library installed: cairosvg figures/agent-token-dual-rate.svg -o figures/agent-token-dual-rate.pdf
Account model: Consumer Account, Provider Account, Contract Account. Core contracts: AgentToken, ComputeEscrow.
