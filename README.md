<img src="assets/agent-skills-readme-visual.svg" alt="GitGuardian Agent Skills visual" width="1200">

# GitGuardian Agent Skills

> **Beta** — this distribution is pre-1.0. The skills work today, but they may change shape between releases: no stability guarantee yet on skill names, slash commands, or file layout.

Find exposed credentials before attackers abuse them, block new leaks before they ship, and plant honeytokens to detect future misuse. This repo ships skill files that teach AI coding agents how to use GitGuardian through the GitGuardian CLI ([`ggshield`](https://github.com/GitGuardian/ggshield)), the Developer MCP server, and API-backed workflows where appropriate - when to scan, which flags to use, how to interpret findings, how to walk the user through removal and rotation, and when and where to plant honeytokens.

Supported agents: [Claude Code](https://claude.ai/code), [Codex](https://openai.com/codex/), [Cursor](https://cursor.com), [VS Code (GitHub Copilot)](https://code.visualstudio.com/docs/copilot/overview), [Kiro](https://kiro.dev). Install into your agents with `curl -fsSL agents.gitguardian.com | sh` - details below.

## Skills and Commands

Four skills map to four slash commands:

<details open>
<summary><strong>Scan secrets</strong> — <code>/gitguardian:scan-secrets</code></summary>

[`scan-secrets`](skills/scan-secrets/SKILL.md)

Find hardcoded secrets in paths, staged changes, commits, full history, Docker images, and packages.

**Use when:** requesting a one-off scan, auditing existing files or history, or investigating a suspected leak.

**Key rule:** run the scan the user asked for, then remediate from the structured findings. Routine edits, commits, and pushes use hooks, not repeated agent scans.

</details>

<details>
<summary><strong>Create honeytokens</strong> — <code>/gitguardian:create-honeytokens</code></summary>

[`create-honeytokens`](skills/create-honeytokens/SKILL.md)

Generate and place decoy AWS credentials.

**Use when:** planting decoys in `.env.example`, docs, runbooks, archived repos, or other attractive leak surfaces.

**Key rule:** plant where attackers look, not where engineers import.

</details>

<details>
<summary><strong>Scan machine</strong> — <code>/gitguardian:scan-machine</code></summary>

[`scan-machine`](skills/scan-machine/SKILL.md)

Audit a whole developer machine for credentials across local repos, dotfiles, cloud CLI configs, shell history, AI agent caches, and abandoned project trees.

**Use when:** wiping, selling, returning, or auditing a developer machine.

**Key rule:** this is a broad endpoint scan and requires endpoint scanning on the GitGuardian workspace.

</details>

<details>
<summary><strong>Check HMSL</strong> — <code>/gitguardian:check-hmsl</code></summary>

[`check-hmsl`](skills/check-hmsl/SKILL.md)

Check known credentials against HasMySecretLeaked without exposing plaintext to the agent.

**Use when:** you already have a token, key, `.env`, vault inventory, or inherited credential list and want to know whether any value has appeared in indexed public leaks.

**Key rule:** user-run handoff only; the agent must not read or run against the credential file.

</details>

<details>
<summary><strong>Install hooks</strong> — <code>/gitguardian:install-hooks</code></summary>

[`install-hooks`](skills/install-hooks/SKILL.md)

Install recurring protection with ggshield. Pre-commit hooks check staged changes before a commit. Pre-push hooks check outgoing commits before a push. AI hooks check supported prompts and tool actions in Claude Code, Cursor, Codex, Copilot, and Mistral Vibe.

**Use when:** asking to install Claude/Cursor/Copilot hooks, setting up secret prevention on a repo, asking to block or stop secrets from being committed or pushed, configuring pre-commit hooks, or hardening after a secret was caught.

**Key rule:** check the existing protection, reuse a matching hook, and offer an installation or a repair one time. Keep existing hook managers. A global installation needs an explicit request or approval. A hook installation does not audit existing code or history.

</details>

<details>
<summary><strong>Triage incidents</strong> — <code>/gitguardian:triage-incidents</code></summary>

[`triage-incidents`](skills/triage-incidents/SKILL.md)

Read the secret incidents already detected in your GitGuardian dashboard, rank them by validity, severity, blast radius, and exposure, and drive remediation — rotation first, HMSL for unverifiable validity, history rewrite only when it earns its cost.

**Use when:** triaging or reviewing GitGuardian incidents, asking what's leaking in the org or what to fix first, remediating or rotating a credential flagged in an incident, responding to a Public Monitoring alert, or assigning/tagging/resolving incidents.

**Key rule:** the one MCP-first skill — it works through the GitGuardian Developer MCP server, not the `ggshield` CLI. Covers both internal and Public Monitoring incidents (non-interchangeable IDs). Never auto-resolves: writes are confirmation-gated and RESOLVED follows confirmed rotation.

</details>

<details>
<summary><strong>Manage honeytokens</strong> — <code>/gitguardian:manage-honeytokens</code></summary>

[`manage-honeytokens`](skills/manage-honeytokens/SKILL.md)

Run the honeytoken lifecycle at scale: deploy decoys into the sources GitGuardian already scans (Slack, Microsoft Teams, Jira, ServiceNow, Confluence, SharePoint, OneDrive, integrated repositories), reconcile what is deployed with what the server knows, see which ones triggered and whether the rest are still in place, then reset, revoke and clean up, or rotate them.

**Use when:** planting honeytokens across chat, ticketing, wiki, file-storage or repository sources, listing honeytokens or checking which triggered, resetting a false alarm, decommissioning a honeytoken, or rotating decoys after an offboarding or exposure change.

**Key rule:** same model as endpoint protection — a deployment is one honeytoken in one place, reconcile emits `write` / `delete`, every write is planned and shown first, and the key pair goes from the API straight into the source without ever entering the conversation. Each plant records its deployment on the honeytoken itself (custom tags plus a `GG-DEPLOYMENT` note); that registry is what reconcile, clean-up and rotation run on. The source must be monitored by the same workspace that minted the token. Endpoints stay with `ggshield honeytoken plant`.

</details>

Skills also route from context. Recurring protection while you edit credential-handling code or prepare commits and pushes belongs to `install-hooks`. An existing effective hook does the check, so the agent does not run another scan. An explicit scan or a suspected leak activates `scan-secrets`. A question about whether a known token has leaked activates `check-hmsl`.

## Quick Start

```bash
curl -fsSL agents.gitguardian.com | sh
```
Detects the agent CLIs on your machine, asks which ones to configure, and installs the skills along with the bundled Developer MCP server for each. To explore all available options, ask your agent: "read agents.gitguardian.com and explain how it works."

<details>
<summary><strong>Claude Code</strong></summary>

Add this repo as a plugin marketplace, then install the `gitguardian` plugin:

```text
/plugin marketplace add GitGuardian/agent-skills
```

```text
/plugin install gitguardian
```

For user-wide Claude Code protection after `ggshield` is installed and authenticated (ggshield 1.53.0+):

```bash
ggshield machine setup --no-git-hooks --no-honeytokens --agent claude-code
```

The hook checks supported prompt and tool events. A finding in a prompt or pre-tool event can block the action. A finding in a post-tool event gives a notification after the action. When a scan has an error, the action continues with a warning. See the [AI hook documentation](https://docs.gitguardian.com/ggshield-docs/integrations/ai-coding-tools/secret-scanning-for-ai-coding-tools).

</details>

<details>
<summary><strong>Codex</strong></summary>

Add the marketplace, then install `gitguardian` from the plugin browser:

```bash
codex plugin marketplace add GitGuardian/agent-skills
codex
/plugins
```

Requires Codex CLI v0.117.0 or later. Select the GitGuardian marketplace, open `gitguardian`, and choose **Install plugin**.

</details>

<details>
<summary><strong>VS Code with GitHub Copilot</strong></summary>

Open the Command Palette, run **Chat: Install Plugin From Source**, and paste:

```text
https://github.com/GitGuardian/agent-skills
```

Copilot detects the plugin manifest and installs the `gitguardian` plugin.

</details>

<details>
<summary><strong>Cursor and 50+ other agents</strong></summary>

Install with the [skills.sh](https://skills.sh) CLI:

```bash
npx skills add gitguardian/agent-skills
```

This works with Cursor, GitHub Copilot, OpenCode, Cline, Windsurf, Gemini CLI, Kiro CLI, and other supported agents.

</details>

<details>
<summary><strong>Kiro</strong></summary>

1. Open Kiro and go to **Powers -> Add Power**.
2. Choose **Add power from GitHub URL**.
3. Enter:

   ```text
   https://github.com/GitGuardian/agent-skills/tree/main/kiro
   ```

If your Kiro version does not accept a GitHub subdirectory, clone this repo and add the local `kiro/` folder instead.

</details>

## Example Prompts

### Scan For Secrets

```text
Scan this repo for hardcoded credentials
Audit the full git history for leaked secrets
Scan my staged changes once now, without committing
Find the secrets I leaked in commit abc1234
Scan this Docker image for embedded credentials
```

### Plant Honeytokens

```text
Drop a honeytoken in my .env.example before I publish this repo
Generate a decoy AWS credential for my Confluence runbook
Plant a tripwire credential so I know if anyone clones our archived repos
Create a honeytoken for the staging deploy script
```

### Manage Honeytokens

```text
Plant honeytokens in our Confluence OPS runbooks before we open the space to the vendor
Which of our honeytokens triggered this month, and are the others still where we put them?
That trigger was one of our devs — reset the honeytoken and allowlist the office IP
Rotate every honeytoken we have in Jira, the contractor just left
Remove the honeytoken from #infra-oncall and revoke it
```

### Scan A Whole Machine

```text
Audit my whole machine for credentials before I wipe it
Scan my home folder for AWS keys and SSH credentials
What credentials are sitting on this machine?
Check ~/.aws, ~/.kube and my shell history for live tokens
```

### Check Known Credentials With HMSL

```text
I inherited a .env from a former teammate. Check if any of these are compromised
Run an HMSL check on this list of API keys
Show me which of these credentials have appeared in public leaks
```

For HMSL, the agent should not run the check itself. It should hand you a command such as:

```bash
ggshield hmsl check /path/to/secrets.txt --json -n none
```

You run it locally, then paste back only sanitized `--json -n none` output or a human summary.

## How the Skills Work

Every skill is self-contained:

```text
skills/<skill>/
  SKILL.md              # entry point the agent reads first
  references/           # deeper workflow docs loaded only when needed
  evals/                # optional eval prompts and fixtures
```

Design choices:

- **CLI-first scanning.** Secret detection uses `ggshield` because it can scan paths, staged changes, history, commits, Docker images, and packages locally.
- **Progressive disclosure.** `SKILL.md` stays short enough to load quickly; long remediation, setup, and workflow details live in `references/`.
- **Structured remediation.** `scan-secrets` points to the GitGuardian Remediation Doctrine before advising on rotation, false positives, history rewrite, or HMSL follow-up.
- **HMSL handoff.** `check-hmsl` is intentionally user-run only. The agent prepares commands and interprets sanitized output, but it must not read credential files or invoke `ggshield hmsl` on them.
- **Cross-agent packaging.** The same skills ship through Claude Code, Codex, Cursor, VS Code Copilot, skills.sh, and Kiro-specific power files.

## Requirements

- A [GitGuardian account](https://dashboard.gitguardian.com/signup). The free tier is enough for repo scanning and basic setup.
- [`ggshield`](https://github.com/GitGuardian/ggshield) 1.49.0 or later for full hook support.
- The [GitGuardian Developer MCP server](https://github.com/GitGuardian/ggmcp) (ggmcp) 0.8.0 for MCP-backed flows such as incident triage. The hosted server tracks the latest release; CI checks every tool, argument and output field the skills name against the tool contracts of this pinned version.
- Additional workspace capabilities for some flows:
  - Honeytokens require Manager access and a token with `honeytokens:write`.
  - Machine scans require endpoint scanning enabled on the workspace.
  - Authenticated HMSL checks use the user's workspace quota; anonymous checks have lower quota.

## Bundled MCP Server

The plugin includes GitGuardian Developer MCP server configuration for supported hosts:

| Host | Config file |
|---|---|
| Claude Code | [`.mcp.json`](.mcp.json) |
| Codex | [`.codex-mcp.json`](.codex-mcp.json) |
| Cursor | [`mcp.json`](mcp.json) |

The MCP server adds GitGuardian API-backed tools for incident triage and honeytoken management. Secret scanning stays CLI-first through `ggshield`, because the skills need local path, staged-change, history, Docker image, and package scanning.

All three clients use the hosted server (`https://mcp.gitguardian.com/mcp`) with OAuth — no local install or token setup needed. Claude Code and Cursor trigger the browser login automatically on first use; Codex needs a one-time `codex mcp login GitGuardian`. For EU SaaS, use `https://mcp.eu1.gitguardian.com/mcp` instead. For self-hosted GitGuardian or CI/CD, see the [local stdio (PAT) instructions](https://github.com/GitGuardian/ggmcp#local-stdio-mode).

## Project Structure

```text
agent-skills/
|-- .claude-plugin/         # Claude Code plugin manifest and marketplace entry
|-- .cursor-plugin/         # Cursor plugin manifest and marketplace entry
|-- .codex-plugin/          # Codex plugin manifest
|-- .agents/plugins/        # Codex repo-scoped marketplace
|-- skills/                 # self-contained GitGuardian skills
|   |-- scan-secrets/       # secret detection and remediation
|   |-- create-honeytokens/ # honeytoken generation and planting
|   |-- scan-machine/       # endpoint-wide credential inventory
|   |-- check-hmsl/         # user-run public leak checks for known credentials
|   |-- install-hooks/      # install ggshield as a git or AI-assistant hook
|   |-- triage-incidents/   # triage & remediate dashboard incidents via the GG Developer MCP
|   `-- manage-honeytokens/ # deploy into integrated sources, reconcile, reset/revoke/rotate honeytokens
|-- kiro/                   # Kiro power (Agent Plugins format: plugin.json + skills/ + mcp.json)
|-- test/                   # install-flow sanity tests
`-- assets/                 # README visual assets
```

## Local Development

Load the repo directly while editing skills:

```bash
claude --plugin-dir /path/to/agent-skills
```

For Codex:

```bash
codex plugin marketplace add file:///path/to/agent-skills
codex
/plugins
```

For Cursor:

```bash
ln -s /path/to/agent-skills ~/.cursor/plugins/local/gitguardian
```

Reload the host after editing `SKILL.md` files. Claude Code can pick up changes with `/reload-plugins`.

## Testing

Install dependencies once:

```bash
npm install
```

Run the install-flow sanity suite:

```bash
npm run test:sanity
```

Other validation used in CI:

```bash
for f in $(find . -name '*.json' -not -path './.git/*' -not -path './node_modules/*'); do jq empty "$f"; done
find skills -mindepth 1 -maxdepth 1 -type d ! -name '*-workspace' -exec skills-ref validate {} \;
ggshield secret scan path -r -y .
```

CI also runs `claude plugin validate .` and a repo-wide `ggshield` scan to catch accidental secrets before merge.

## License

MIT
