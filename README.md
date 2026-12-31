# Code Mastery v1.1.1

An open-source engineering skill for AI coding agents. It helps an agent understand the request, make the smallest sound change, verify it in proportion to risk, and stop.

It works with any language or framework and is not tied to one AI model or vendor. It contains only Markdown instructions: no scripts, no dependencies, no network access and no added permissions.

## What it does

- **Controls scope:** the agent changes what was asked and reports other findings separately.
- **Matches effort to risk:** four levels, from a one-line edit (L1) to a new system (L4).
- **Limits verification loops:** the agent stops when the criteria pass, or after two attempts at the same failure without new evidence.
- **Reports honestly:** it separates verified, unverified, partial and blocked work.
- **Protects the project:** it covers secrets, untrusted content, uncommitted user changes and destructive operations.

## Install

Copy the whole `code-mastery` folder, not only `SKILL.md`. Choose the option that fits your agent.

### Option 1: Agents that support Agent Skills

Code Mastery follows the open [Agent Skills](https://agentskills.io/specification) format. Place the folder in your agent's skills directory:

| Agent | Project directory | User directory |
|---|---|---|
| Most agents, including Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, Windsurf, Cline, Roo Code, Kilo Code, Goose, Junie, Amp, Warp, Zed, Qwen Code, Kiro CLI and OpenHands | `.agents/skills/` | `~/.agents/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Antigravity | `.agents/skills/` | `~/.gemini/config/skills/` |
| OpenClaw | `.agents/skills/` | `~/.openclaw/skills/` |
| Hermes Agent | `.agents/skills/` | `~/.hermes/skills/` |
| Continue | `.continue/skills/` | `~/.continue/skills/` |
| Trae | `.trae/skills/` | `~/.trae/skills/` |

For example, the project path for most agents is `.agents/skills/code-mastery/SKILL.md`.

These paths come from the [Skills CLI agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md), checked on 2026-12-31, which also covers agents not shown here. Paths can change between versions, so check your agent's documentation if the skill does not appear.

You can also let the Skills CLI, a separate third-party tool that needs Node.js, choose the directory. Run this from your project, with the path to the extracted folder:

```bash
npx skills add ./code-mastery
```

Start a new session after installing. Ask for the skill by name, or use your agent's own syntax, such as `/code-mastery` in Claude Code or `$code-mastery` in Codex.

### Option 2: Agents that read a project instruction file

If your agent does not support skills but reads a file such as `AGENTS.md`, put the `code-mastery` folder in your repository and add this to the existing file, adjusting the path:

> For software engineering tasks, read and follow `code-mastery/SKILL.md`. Load its reference files only when needed.

### Option 3: Any other assistant, API or custom agent

If your app accepts skill uploads, upload the archive. Otherwise attach `SKILL.md`, or paste its text into the system prompt, custom instructions or chat. `SKILL.md` works without the reference files, which add depth.

An assistant without file or command access can still use the method, but it can only reason about code. The skill tells it to label checks it did not run.

## Use

```text
Use code-mastery. Fix the duplicate order bug. Do not change the public API.
```

```text
Use code-mastery to review this diff. Do not edit anything.
```

Your own instructions and your project's rules take priority over the skill.

## What is inside

- `SKILL.md`: the operating rules, stopping rules, delivery format and examples.
- `references/`: eight guides that the agent loads when needed.
- `evaluations/`: thirteen test scenarios and a scoring rubric.
- `CHANGELOG.md`: release history.
- `LICENSE`: the MIT License.

## Validation status

The package structure has been checked. The maintainer has used the skill and everything in it efficiently for more than a month, starting with version 1.0.0, and has run the behavioral scenarios in `evaluations/` on Codex. Nine of the thirteen scenarios were also run with version 1.1.0 on Claude Code using small fixtures, without a comparison run that left the skill out. No scores are published yet, so no measured improvement is claimed for any agent or model. To test it yourself, run the same tasks with and without the skill in a disposable repository.

## Support the project

Code Mastery is free. If it helps you, you can support its development with a cryptocurrency donation.

| Currency | Network | Address |
|---|---|---|
| USDT | Tron (TRC-20) | `TNTAzxMSVEVoFNccmeHEZd71WDXsTfLVwY` |
| BTC | Bitcoin | `bc1quzqg95vjlwtn6adnq8enyxu925z47f5c94wa2f` |
| ETH | Ethereum (ERC-20) | `0x18f9aD4D7A997b16B8063D5CB3e85d4d16aA68dA` |

Send each currency only on the network shown. Crypto transfers cannot be reversed, so check the full address before you send. Donations are voluntary and do not buy support, features or a different license.

## License

Released under the [MIT License](LICENSE). You may use, modify and share it for free, including in commercial work, as long as you keep the copyright and license notice.
