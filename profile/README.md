<p align="center">
  <img src="https://raw.githubusercontent.com/agentic-control-plane/.github/main/profile/assets/banner.png" alt="Agentic Control Plane" width="820" />
</p>

<h1 align="center">Run your agents on auto. Keep a floor under them.</h1>

<p align="center">
  <a href="https://agenticcontrolplane.com">Website</a> ·
  <a href="https://agenticcontrolplane.com/docs">Docs</a> ·
  <a href="https://agenticcontrolplane.com/coverage">Coverage</a> ·
  <a href="https://agenticcontrolplane.com/trust">Trust</a> ·
  <a href="https://cloud.agenticcontrolplane.com/login">Console</a>
</p>

---

The few shell commands that can wreck your day wait for you: a force-push, destructive SQL, `curl | sh`, a recursive delete outside the project. Everything else runs, and every call lands in one log. The same rules cover Claude Code, Codex, Cursor and eleven more coding agents. Free for individuals.

```bash
npx -y @agenticcontrolplane/install
```

It finds the coding agents on your machine, asks which to cover, and opens a free workspace. Add `--local` if you don't want an account: nothing leaves your machine (macOS and Linux). The package checks the installer against a sha256 manifest before it runs anything. [What it writes](https://agenticcontrolplane.com/install-explained) · [what is stored](https://agenticcontrolplane.com/trust) · Windows: `irm https://agenticcontrolplane.com/install.ps1 | iex`

<p align="center">
  <img src="https://raw.githubusercontent.com/agentic-control-plane/acp-install/main/demo/acp-local-demo.gif" alt="Terminal recording: install.sh --local installs with no signup. A coding agent's force-push to main is held by the safety floor, a network call has to ask, and normal work runs and is logged. Codex hits the same floor. tail ~/.acp/audit.jsonl shows every call and its decision." width="860" />
</p>
<p align="center"><sub>Recorded from the live installer and the real CLIs: no account, the same floor on Claude Code and Codex. <a href="https://github.com/agentic-control-plane/acp-install/tree/main/demo">How it's made</a>.</sub></p>

**Not ready to install?** Run `npx audit-my-agents`. It reads the session logs Claude Code and Codex already keep and lists the force-pushes, credential reads and personal data your agents touched in the last 30 days. Read-only, no account. [Source](https://github.com/agentic-control-plane/agent-audit).

## What it does

The floor is on from the first call, with no rule to write. On Claude Code a held call is a prompt in your session. On the other harnesses it's blocked until you approve it in the console or by email, then the agent retries. `rm -rf` of your home or root is refused outright.

Your own rules are allow, ask first, or never, per tool, written once for every harness. They start in audit mode and enforce when you switch them on.

Every call goes in one log: what it touched, the decision that let it through, and what the run cost.

On Claude Code you can also switch on personal-data redaction: emails and phone numbers in a tool result become placeholders before the model sees them.

I run my own production agents through it. As of December 2026 it has made more than 1.75 million policy decisions.

## Wherever your agent runs

- **The hook**, on any machine you control. Each tool call the harness passes to it is checked before it runs and recorded.
- **The proxy**, in a connected workspace. Start the agent through its launcher (`claude-acp`, `codex-acp`) and every model call is priced.
- **MCP**, for agents with no place for a hook (Claude Desktop, ChatGPT). The agent asks ACP before it acts. That is advice, not a gate.

Building your own agent? The [SDKs](https://github.com/agentic-control-plane/acp-governance-sdks) wrap your tools for the Anthropic SDK, CrewAI, LangChain and LangGraph, and Pydantic AI.

## You already run auto mode and a sandbox

Keep both. A sandbox limits what the agent can reach. Auto mode decides each call inside one harness, by its vendor's rules. ACP gives you your own rules and one log across every harness you run. The check runs in a hook outside the model; if hooks are switched off on the machine, it doesn't run. By default the log keeps metadata, not command text or output.

[What happens when ACP is unreachable, and the other limits](https://agenticcontrolplane.com/trust).

## Open source

The plugins, the on-device engine and the GatewayStack modules are MIT licensed. The hosted gateway and console are not.

| Repo | What it is |
|------|------------|
| [acp-install](https://github.com/agentic-control-plane/acp-install) | The installer for every supported coding agent. |
| [claude-code-acp-plugin](https://github.com/agentic-control-plane/claude-code-acp-plugin) | The Claude Code plugin. |
| [codex-acp-plugin](https://github.com/agentic-control-plane/codex-acp-plugin) | The Codex CLI plugin. |
| [agent-audit](https://github.com/agentic-control-plane/agent-audit) | `npx audit-my-agents`: what your agents already did, from local session logs. |
| [acp-governance-sdks](https://github.com/agentic-control-plane/acp-governance-sdks) | TypeScript and Python SDKs: wrap tools, give subagents narrower keys. |
| [GatewayStack](https://github.com/agentic-control-plane/GatewayStack) | The open core: identity, policy, limits, routing, PII redaction and audit as npm modules. |

More harness plugins: `hermes-acp-plugin`, `openclaw-acp-plugin`, `pi-acp-plugin`, `grok-build-acp-plugin` and others. The [coverage table](https://agenticcontrolplane.com/coverage) shows what each harness sees.

Specs and research: [delegation-chain-spec](https://github.com/agentic-control-plane/delegation-chain-spec) (ADCS, agent-to-agent delegation with a human at the root), [agentgovbench](https://github.com/agentic-control-plane/agentgovbench) (a 48-scenario benchmark we score ourselves on), [acp-pr-reviewer-demo](https://github.com/agentic-control-plane/acp-pr-reviewer-demo).

---

Teams and Enterprise: [pricing](https://agenticcontrolplane.com/pricing) · [Blog](https://agenticcontrolplane.com/writing) · [Security disclosure](https://agenticcontrolplane.com/.well-known/security.txt) · [Discussions](https://github.com/orgs/agentic-control-plane/discussions)

<p align="center"><sub>Built by David Crowe · © Reducibl · <a href="https://agenticcontrolplane.com/privacy">Privacy</a> · <a href="https://agenticcontrolplane.com/terms">Terms</a></sub></p>
