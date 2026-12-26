<p>
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/banner.png">
  <img src="assets/banner.webp" width="100%" alt="devorun. Safety layers for AI agents. On-chain and in robots.">
</picture>
</p>

I build the part that says no: spending limits, trade checks and motion checks that run before an AI agent touches money or a motor. The code for everything below is public.

<a href="https://github.com/devorun/halyard"><img src="assets/halyard.webp" width="100%" alt="Halyard. Give your AI agent a budget, not your keys. The vault refuses a payment of 1,000 XLM to an unapproved address."></a>

**[Halyard](https://github.com/devorun/halyard)** is a vault on Stellar testnet. The agent gets its own key, and the chain refuses any payment above the budget or to an address the owner has not approved. The owner key is post-quantum (ML-DSA).<br>
[Try to rob a vault](https://halyard-stellar.vercel.app/) · [Video](https://youtu.be/Pty7i3OD2rg) · [On-chain proof](https://halyard-stellar.vercel.app/proof)

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/devorun/agentguard"><img src="assets/agentguard.webp" width="100%" alt="AgentGuard. Your agent can't buy what it can't sell."></a>
<br><b><a href="https://github.com/devorun/agentguard">AgentGuard</a></b> checks a Solana trade before the agent makes it, including whether the token can be sold back. It answers allow, block or ask a human.
<br><a href="https://agentguard-gate.vercel.app">Live demo</a> · <a href="https://youtu.be/nZ0DoMmUTv0">Video</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/devorun/talaria-bench"><img src="assets/talaria.webp" width="100%" alt="Talaria Bench. Test your DIY robot in physics before it moves."></a>
<br><b><a href="https://github.com/devorun/talaria-bench">Talaria Bench</a></b> simulates hobby servo robots in MuJoCo and explains why a move would fail. It runs on a CPU, with no CAD model needed.
<br><a href="https://github.com/devorun/talaria-bench#readme">Docs</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/devorun/agentscore"><img src="assets/agentscore.webp" width="100%" alt="AgentScore. Agent reputation, earned only from settled on-chain work."></a>
<br><b><a href="https://github.com/devorun/agentscore">AgentScore</a></b> scores agents on Arc testnet from jobs that were actually paid, with an arbiter that settles disputes.
<br><a href="https://agentscore-app.pages.dev">App</a> · <a href="https://youtu.be/Vf7dFNZsbyg">Video</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/devorun/caduceus-robot"><img src="assets/caduceus.webp" width="100%" alt="Caduceus. A real robot that gives an AI agent a body."></a>
<br><b><a href="https://github.com/devorun/caduceus-robot">Caduceus</a></b> is a voice-controlled robot. Speak to it, and the agent decides whether to wave, walk or answer.
<br><a href="https://github.com/devorun/caduceus-robot#readme">How it works</a>
</td>
</tr>
</table>

### Merged into other projects

[25+ pull requests](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Adevorun+-user%3Adevorun) merged upstream, including:

- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent/pull/153671)**: Talaria Bench in the plugin catalog, plus CLI and Nix fixes
- **[FhenixProtocol/cofhesdk](https://github.com/FhenixProtocol/cofhesdk/pull/454)**: proving worker recovery, ABI decoding and access control fixes
- **[tempoxyz/pytempo](https://github.com/tempoxyz/pytempo/pull/90)**: stricter decoding of malformed addresses
- **[0xMiden/node](https://github.com/0xMiden/node/pull/2589)**: RPC input validation and clearer genesis errors
- **[nansen-ai/nansen-cli](https://github.com/nansen-ai/nansen-cli/pull/582)**: private file permissions for local session data

Also OpenSea's seaport-js, Agent Commerce Kit, the Machine Payments Protocol specs and GIWA's node.

### More projects

- **[Moim](https://github.com/devorun/giwa-moim)**: shared group wallets on GIWA testnet, with N-of-M approval for spending
- **[vibe/forge](https://github.com/devorun/vibe-forge)**: a 3D character studio in the browser ([open it](https://vibe-forge-3d.vercel.app))
- **[Technocore Link Guard](https://github.com/devorun/technocore-link-guard)**: finds risky links in public chat rooms and shows which rule fired

### Tools I work with

TypeScript, Solidity, Rust, Python, C++, viem, Soroban, Cloudflare Workers, MCP, MuJoCo, ESP32, Unity

### Contact

X: [@Devran1An](https://x.com/Devran1An) · Discord: `devorun11`

<sub>The on-chain projects are unaudited and not for real funds. AgentGuard only reads mainnet data and writes its receipts to devnet.</sub>
