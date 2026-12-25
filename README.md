<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <img src="assets/header-light.svg" width="490" alt="BOBER3r">
  </picture>
</p>

I build developer tools for payments, smart contracts in Solidity and Rust, and AI agents and MCP servers. I'm the founding engineer at [Solex Markets](https://solexmarkets.com), which makes white-label prediction-market software.

## Stillpays

**Does your Stellar app still work after the network upgrades?** With an old SDK, an app can say "payment failed" when the money has arrived, so the customer pays twice. Stillpays makes a real testnet payment with the app's exact SDK version, shows the lines of code that fail, and can fix the version.

<a href="https://stillpays.dev"><img src="https://raw.githubusercontent.com/BOBER3r/stillpays/main/media/demo.webp" width="100%" alt="A customer pays 25 XLM in a shop that uses SDK 13.3.0. The terminal says the payment failed, but the receipt shows that 25 XLM arrived. The customer tries again and has now paid 50 XLM. With SDK 16.4.1 the same shop says Paid."></a>

- **49** SDK releases tested with real testnet payments
- **10 of 57** active public projects on SDK 15 or older have a line that always fails
- **32 of 32** planted faults noticed by its own tests

**[Try it in your browser](https://stillpays.dev)** or read [the code](https://github.com/BOBER3r/stillpays). AI coding agents wrote the code, and I directed them.

## The rest, in short

- **[rattle-market](https://github.com/BOBER3r/rattle-market)** is a casino core with a proof that it can't lose more than its limit. Not audited.
- **[agent-bober](https://github.com/BOBER3r/agent-bober)** takes coding agents through plan, build and verify, with a separate evaluator.
- **[flo-export-mcp](https://github.com/BOBER3r/flo-export-mcp)** is an MCP server for your own Flo period-tracker export. It runs on your computer.
- **[swarm-odds](https://github.com/BOBER3r/swarm-odds)** prices Polymarket markets with a swarm of cheap LLM agents.
- **[nokto-protocol](https://github.com/BOBER3r/nokto-protocol)** sends each payment on Solana to a new one-time address.

## 5-day builds

One problem and one price, agreed before I start, delivered in 5 working days, paid in USDC or Wise. For example: an MCP server for your product, an agent pipeline for one workflow, USDC payments for an API, or a smart contract with tests.

Send me a paragraph about the problem: **[@BOBER3r on X](https://x.com/BOBER3r)** or **[@BOBER3r on Telegram](https://t.me/BOBER3r)**.
