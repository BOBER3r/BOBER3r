<img src="assets/header.svg" width="100%" alt="BOBER3r. Founding Engineer at Solex Markets. Production MCP servers, AI agents and high-speed Rust.">

<img src="assets/proof.svg" width="100%" alt="Receipt: 6,147 contributions in the last 12 months, 2,634 npm downloads in 30 days, 9 npm packages, 24 MCP tools, 7 on-chain instructions. Open for 5-day fixed-scope builds, paid in USDC or Wise.">

## Shipped

<a href="https://github.com/BOBER3r/agent-bober"><img src="assets/card-agent-bober.svg" width="49%" alt="agent-bober: multi-agent coding pipeline with a separate evaluator. 949 npm downloads in 30 days."></a>
<a href="https://github.com/BOBER3r/flo-export-mcp"><img src="assets/card-flo-export-mcp.svg" width="49%" alt="flo-export-mcp: local MCP server for your own Flo export. 635 npm downloads in 30 days."></a>
<a href="https://github.com/BOBER3r/solex-betting-mcp"><img src="assets/card-solex-mcp.svg" width="49%" alt="solex-betting-mcp: MCP server where the agent pays per API call in USDC over x402. 11 tools."></a>
<a href="https://github.com/BOBER3r/solana-payment-channel-kit"><img src="assets/card-payment-channels.svg" width="49%" alt="solana-payment-channel-kit: USDC payment channels on Solana, Anchor program with 7 instructions, live on devnet."></a>

Founding engineer at [Solex Markets](https://solexmarkets.com): white-label prediction-market software for brokers, exchanges and wallets.

<img src="assets/stack.svg" width="100%" alt="Stack. Systems: Rust, Solana, Anchor, Solidity, Go. Product: TypeScript, React, Next.js, Tailwind, Node.js, Astro. Agents: Claude Code, MCP, Anthropic, Gemini, Python. Infra: AWS, Cloudflare, Vercel, Redis.">

## How the pieces fit

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#15110E','primaryColor':'#1E1814','primaryTextColor':'#EFE6D8','primaryBorderColor':'#3A2E26','lineColor':'#9A8B7E','clusterBkg':'#15110E','clusterBorder':'#3A2E26','titleColor':'#E0622C','edgeLabelBackground':'#15110E'}}}%%
flowchart TB
  subgraph build["agent-bober: how I build"]
    direction LR
    R[Researcher] --> P[Planner] --> C[Curator] --> G[Generator] --> E{Evaluator}
    E -- "fails contract" --> G
  end

  subgraph run["What ships: MCP servers an agent calls"]
    direction LR
    H["Claude / Cursor / VS Code"] -- MCP --> F["flo-export-mcp<br/>local files only"]
    H -- MCP --> S["solex-betting-mcp<br/>11 tools"]
    S -- "HTTP 402, pays in USDC" --> API["Paid API"]
    S -- "places bets" --> SOL[("Solana")]
    S -. "high frequency: signed vouchers" .-> PC["payment_channel<br/>Anchor program"]
    PC --> SOL
  end

  build -- "every sprint passes the evaluator" --> run
```

## Hire me for 5-day fixed-scope builds (USDC / Wise)

One problem and one price, agreed before I start, delivered in 5 working days.

- **An MCP server for your product.** Your API or database exposed as typed tools, with auth and tests, installable in Claude Desktop, Claude Code and Cursor.
- **An agent pipeline for one workflow.** Research, triage, code generation or reporting, with an evaluation step that checks the output before anyone sees it.
- **USDC payments for an API or agent.** x402 pay-per-request on Solana, or payment channels if you expect thousands of calls.
- **Solana program work.** A new Anchor program, or tests and fixes for one you already have.

Send me a DM with a paragraph about the problem:

<a href="https://x.com/BOBER3r"><img src="assets/contact-x.svg" height="52" alt="@BOBER3r on X"></a>&nbsp;
<a href="https://t.me/BOBER3r"><img src="assets/contact-telegram.svg" height="52" alt="@BOBER3r on Telegram"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BOBER3r/BOBER3r/output/snake-dark.svg">
  <img src="https://raw.githubusercontent.com/BOBER3r/BOBER3r/output/snake-light.svg" width="100%" alt="Contribution graph being eaten by a snake">
</picture>
