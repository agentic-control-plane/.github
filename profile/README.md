<p align="center">
  <img src="https://raw.githubusercontent.com/agentic-control-plane/.github/main/profile/assets/banner.png" alt="Agentic Control Plane" width="820" />
</p>

<h1 align="center">Agentic Control Plane</h1>

<p align="center"><strong>One set of allow / ask / deny rules and one log for every coding agent you run.</strong></p>

<p align="center">
  <a href="https://agenticcontrolplane.com">Website</a> ·
  <a href="https://cloud.agenticcontrolplane.com/login">Live dashboard</a> ·
  <a href="https://agenticcontrolplane.com/docs">Docs</a> ·
  <a href="https://agenticcontrolplane.com/trust">Trust &amp; security</a> ·
  <a href="https://agenticcontrolplane.com/contact">Contact</a>
</p>

---

Your agent can still read files. A force-push waits for your approval, and a few catastrophic commands such as `rm -rf /` are refused. ACP checks tool calls through hooks outside the model. [Coverage varies by agent](https://agenticcontrolplane.com/coverage).

[Find your agent’s plugin](#coding-agent-plugins) · [Audit past sessions without installing hooks](https://github.com/agentic-control-plane/agent-audit) · [Build with the SDKs](https://github.com/agentic-control-plane/acp-governance-sdks)

## Install

**Local, no account.** For Claude Code, Cursor, Codex, Qwen Code and Copilot on macOS or Linux with Node.js. Other agents need the connected install below. Decisions and the log stay on your machine. If `~/.acp/credentials` already exists, this machine stays connected and calls still go to that workspace, even with `--local`.

```bash
curl -sf https://agenticcontrolplane.com/install.sh | bash -s -- --local
```

**Connected, with shared rules and activity.** Approve the device in your browser. The hook prices Claude Code model turns. For Codex costs, start it with `codex-acp`.

```bash
curl -sf https://agenticcontrolplane.com/install.sh | bash
```

**Activate the hook:** Restart Claude Code. In Codex, run `/hooks` and review the ACP hook. Codex skips it until you trust it. Repeat this step after reinstalling.

**Verify it:** Ask the agent to run `pwd` using its shell tool. Look for that call in `tail ~/.acp/audit.jsonl` (local) or [Activity → Calls](https://cloud.agenticcontrolplane.com/activity) (connected).

[Read the installer](https://github.com/agentic-control-plane/acp-install/blob/main/install.sh) · [Windows and supported agents](https://github.com/agentic-control-plane/acp-install#requirements) · [Uninstall](https://github.com/agentic-control-plane/acp-install#uninstall)

## See the same rules in Claude Code and Codex

This 60-second recording shows local mode.

<p align="center">
  <img src="https://raw.githubusercontent.com/agentic-control-plane/acp-install/main/demo/acp-local-demo.gif" alt="Terminal recording: install.sh --local installs with no signup. A coding agent's force-push to main is held by the safety floor, a network call has to ask, and normal work runs and is logged. Codex hits the same floor. tail ~/.acp/audit.jsonl shows every call and its decision." width="860" />
</p>
<p align="center"><sub>Recorded from the live installer and the real CLIs. <a href="https://github.com/agentic-control-plane/acp-install/tree/main/demo">How it's made</a>.</sub></p>

We run our own production agents through it. This is a real workspace:

<p align="center">
  <img src="https://raw.githubusercontent.com/agentic-control-plane/.github/main/profile/assets/dashboard-overview.png" alt="ACP dashboard showing each agent's calls, cost, denials, and run-to-run variability" width="860" />
</p>

## Other ways to connect

- **Framework agents:** [wrap your tools in TypeScript or Python](https://github.com/agentic-control-plane/acp-governance-sdks).
- **MCP clients** (ChatGPT, Claude Desktop): [connect the MCP server](https://github.com/agentic-control-plane/acp-mcp-server) to ask whether a call would be allowed. The connector is advisory; it cannot enforce rules on other tools.
- **Anything else**: call the policy API directly with a bearer token.

## What it does

- **Records the calls ACP sees.** Filter connected activity by tool, agent or decision. For metered model calls, open a run to see which steps cost the most.
- **Applies your rules per tool:** each one is allow, ask first, or never. A small safety floor is on by default: `rm -rf /`, `mkfs` and fork bombs are always refused, and force-push, destructive SQL through a database CLI, `curl | sh` and deletes outside the project ask first. The check runs in a hook outside the model, so a prompt can't talk the agent past it. If hooks are switched off on the machine, it doesn't run.
- **Routes approval requests.** Claude Code can prompt you in the session. In connected Codex sessions, follow the approval link and retry the same call after approval. In local mode Codex can't ask, so a held call is blocked.

## Why this rather than auto mode plus a sandbox

Keep both. A sandbox limits where the agent can write and what it can reach. Auto mode uses a classifier to decide each call, and it blocks force-push and `curl | bash` by default. Both are per harness, and neither is your own rule set. ACP adds one set of allow / ask / deny rules and one log across Claude Code, Codex and the rest, and the safety floor runs in a hook outside the model.

**If the gateway is unreachable**, interactive calls may proceed without a workspace check. Offline protection and unattended behavior depend on the plugin, install route and whether the machine has connected before. Check [Claude Code’s outage behavior](https://github.com/agentic-control-plane/claude-code-acp-plugin#if-acp-is-unreachable) or [Codex’s limits](https://github.com/agentic-control-plane/codex-acp-plugin#what-codex-limits) before using ACP in CI.

## Open source

The plugins, the on-device engine and the GatewayStack modules are MIT licensed. You can read them and run them yourself. The hosted gateway, dashboard, team management and cost X-ray are closed source. Self-hosting the full gateway is an Enterprise option. [Details](https://agenticcontrolplane.com/trust).

### Coding agent plugins

Use [acp-install](https://github.com/agentic-control-plane/acp-install) for multiple agents. For a single agent, start with its guide below. [Compare coverage and approval behavior](https://agenticcontrolplane.com/coverage).

| Agent | What to know before setup |
|---|---|
| [Claude Code](https://github.com/agentic-control-plane/claude-code-acp-plugin) | Restart after installing. Disabling hooks disables ACP. |
| [Codex CLI](https://github.com/agentic-control-plane/codex-acp-plugin) | Review the hook in `/hooks`. Hosted tools such as web search bypass local hooks. |
| [OpenClaw](https://github.com/agentic-control-plane/openclaw-acp-plugin) | Use the current plugin with a connected workspace. |
| [Hermes Agent](https://github.com/agentic-control-plane/hermes-acp-plugin) | Read a local cost report without an account. Sign in for policy checks. |
| [DeepSeek Harness](https://github.com/agentic-control-plane/dsh-acp-plugin) | The current plugin implements deny in the pre-execution hook. Check your installed version before relying on it. |
| [Google Antigravity](https://github.com/agentic-control-plane/antigravity-acp-plugin) | `--dangerously-skip-permissions` bypasses the hook. |
| [Muse Code](https://github.com/agentic-control-plane/muse-code-acp-plugin) | Beta plugin; requires `MUSE_EXPERIMENTAL_PLUGINS=1`. |
| [Grok Build](https://github.com/agentic-control-plane/grok-build-acp-plugin) | The hook also runs in `--always-approve` mode. |
| [pi](https://github.com/agentic-control-plane/pi-acp-plugin) | Native extension with no dependencies. |
| [Prime Agent](https://github.com/agentic-control-plane/prime-agent-acp-plugin) | Add tool permissions through the ACP extension. |

### Audit, build and evaluate

| Repository | Start here to… |
|---|---|
| [agent-audit](https://github.com/agentic-control-plane/agent-audit) | Inspect existing Claude Code and Codex session logs locally, read-only. |
| [acp-agent-skill](https://github.com/agentic-control-plane/acp-agent-skill) | Teach an agent to set up ACP and delegate with narrower permissions. |
| [acp-mcp-server](https://github.com/agentic-control-plane/acp-mcp-server) | Ask for a policy decision from an MCP client. |
| [acp-governance-sdks](https://github.com/agentic-control-plane/acp-governance-sdks) | Wrap tools and scope subagents in TypeScript or Python. |
| [**delegation-chain-spec**](https://github.com/agentic-control-plane/delegation-chain-spec) | ADCS, an open spec for agent-to-agent delegation: scope narrowing, a human at the root of every chain, per-hop scope intersection. |
| [**agentgovbench**](https://github.com/agentic-control-plane/agentgovbench) | A 48-scenario benchmark for identity, policy and audit across agent frameworks. We wrote it and score ourselves on it. |
| [**acp-pr-reviewer-demo**](https://github.com/agentic-control-plane/acp-pr-reviewer-demo) | A PR reviewer that delegates to scoped sub-agents, with every hop audited. |
| [**GatewayStack**](https://github.com/agentic-control-plane/GatewayStack) | The open core: identity, policy, limits, routing, PII redaction and audit as npm modules. |

## Who the agent is acting for

A backend sees a service token, not the person the agent works for, so it can't tell who the agent is acting for, whether the action was authorized, or what it cost. ACP checks at the tool call, where that context still exists. [The longer argument](https://agenticcontrolplane.com/what-is-an-agentic-control-plane).

## Pricing

Free for up to 5 initiating agents, with unlimited calls and free subagents. Team is $100 a month for up to 25 agents, Scale is $1,000 a month for up to 250, and Enterprise is by quote (SSO, self-host, compliance exports). [Pricing](https://agenticcontrolplane.com/pricing).

## Contact

[Blog](https://agenticcontrolplane.com/writing) · [Trust & security](https://agenticcontrolplane.com/trust) · [Security disclosure](https://agenticcontrolplane.com/.well-known/security.txt) · [GitHub Discussions](https://github.com/orgs/agentic-control-plane/discussions) · [Community](https://agenticcontrolplane.com/community)

<p align="center"><sub>© Reducibl · <a href="https://agenticcontrolplane.com/privacy">Privacy</a> · <a href="https://agenticcontrolplane.com/terms">Terms</a></sub></p>
