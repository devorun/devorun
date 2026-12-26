<p><img src="assets/banner.webp" width="100%" alt="Safety layers for AI agents. A robot dog, a foil-covered robot, a humanoid and a robot arm wait behind a closed barrier while a small spider robot has been let through."></p>

I build the part that says no: spending limits, trade checks and motion checks that run before an AI agent touches money or a motor. The code for everything below is public.

### Contributor to

Merged work in 10 open source projects:

| Project | Merged | What I worked on |
|---|---|---|
| **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | [15 commits](https://github.com/NousResearch/hermes-agent/commits?author=devorun) | Secret redaction, cron data loss, dashboard, email, Slack and WeCom fixes; Talaria Bench in the plugin catalog |
| **[FhenixProtocol/cofhesdk](https://github.com/FhenixProtocol/cofhesdk)** | [7 PRs](https://github.com/FhenixProtocol/cofhesdk/pulls?q=is%3Apr+is%3Amerged+author%3Adevorun) | Proving worker recovery, ABI decoding, access control |
| **[tempoxyz/pytempo](https://github.com/tempoxyz/pytempo)** | [4 PRs](https://github.com/tempoxyz/pytempo/pulls?q=is%3Apr+is%3Amerged+author%3Adevorun) | Stricter decoding of malformed addresses, token view helpers |
| **[0xMiden/node](https://github.com/0xMiden/node)** | [3 PRs](https://github.com/0xMiden/node/pulls?q=is%3Apr+is%3Amerged+author%3Adevorun) | RPC input validation, clearer genesis errors |
| **[nansen-ai/nansen-cli](https://github.com/nansen-ai/nansen-cli)** | [2 PRs](https://github.com/nansen-ai/nansen-cli/pulls?q=is%3Apr+is%3Amerged+author%3Adevorun) | Private file permissions, response cache fix |
| **[tempoxyz/mpp-specs](https://github.com/tempoxyz/mpp-specs)** | [2 PRs](https://github.com/tempoxyz/mpp-specs/pulls?q=is%3Apr+is%3Amerged+author%3Adevorun) | Machine Payments Protocol specification |
| **[agentcommercekit/ack](https://github.com/agentcommercekit/ack)** | [2 PRs](https://github.com/agentcommercekit/ack/pulls?q=is%3Apr+is%3Amerged+author%3Adevorun) | Credential proof tests, JWT docs |
| **[ProjectOpenSea/seaport-js](https://github.com/ProjectOpenSea/seaport-js)** | [1 PR](https://github.com/ProjectOpenSea/seaport-js/pulls?q=is%3Apr+is%3Amerged+author%3Adevorun) | Order validation tests |
| **[giwa-io/node](https://github.com/giwa-io/node)** | [1 PR](https://github.com/giwa-io/node/pulls?q=is%3Apr+is%3Amerged+author%3Adevorun) | Persistent peer identity across restarts |
| **[logos-co/logos-docs](https://github.com/logos-co/logos-docs)** | [1 PR](https://github.com/logos-co/logos-docs/pulls?q=is%3Apr+is%3Amerged+author%3Adevorun) | Documentation |

### Projects

<a href="https://github.com/devorun/halyard"><img src="assets/halyard.webp" width="100%" alt="Halyard. Give your AI agent a budget, not your keys."></a>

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
<a href="https://github.com/devorun/talaria-bench"><img src="assets/talaria.webp" width="100%" alt="Talaria Bench. Test your robot in physics before it moves."></a>
<br><b><a href="https://github.com/devorun/talaria-bench">Talaria Bench</a></b> simulates hobby servo robots in MuJoCo and explains why a move would fail. It runs on a CPU, with no CAD model needed.
<br><a href="https://github.com/devorun/talaria-bench#readme">Docs</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/devorun/agentscore"><img src="assets/agentscore.webp" width="100%" alt="AgentScore. Reputation earned only from paid, settled work."></a>
<br><b><a href="https://github.com/devorun/agentscore">AgentScore</a></b> scores agents on Arc testnet from jobs that were actually paid, with an arbiter that settles disputes.
<br><a href="https://agentscore-app.pages.dev">App</a> · <a href="https://youtu.be/Vf7dFNZsbyg">Video</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/devorun/caduceus-robot"><img src="assets/caduceus.webp" width="100%" alt="Caduceus. A voice-controlled robot made of foam board and foil, waving next to a photo of the real one."></a>
<br><b><a href="https://github.com/devorun/caduceus-robot">Caduceus</a></b> is a voice-controlled robot. Speak to it, and the agent decides whether to wave, walk or answer.
<br><a href="https://github.com/devorun/caduceus-robot#readme">How it works</a>
</td>
</tr>
</table>

### More projects

- **[Moim](https://github.com/devorun/giwa-moim)**: shared group wallets on GIWA testnet, with N-of-M approval for spending
- **[vibe/forge](https://github.com/devorun/vibe-forge)**: a 3D character studio in the browser ([open it](https://vibe-forge-3d.vercel.app))
- **[Technocore Link Guard](https://github.com/devorun/technocore-link-guard)**: finds risky links in public chat rooms and shows which rule fired

### Tools I work with

TypeScript, Solidity, Rust, Python, C++, viem, Soroban, Cloudflare Workers, MCP, MuJoCo, ESP32, Unity

### Contact

X: [@Devran1An](https://x.com/Devran1An) · Discord: `devorun11`

<sub>The on-chain projects are unaudited and not for real funds. AgentGuard only reads mainnet data and writes its receipts to devnet.</sub>
