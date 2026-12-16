# Thread ICM

A portable, text-only [Agent Skill](https://agentskills.io/specification) for keeping assignments, evidence and handoffs in a single thread. Load context by event instead of copying a channel into every task. No service, API keys, scripts or dependencies.

## Set up one account

1. Download [thread-icm.zip](https://github.com/4keles/thread-icm/releases/download/v1.0.0/thread-icm.zip) or check out the reviewed revision. Inspect the files before use. The package contains a `thread-icm/` folder with `SKILL.md` and `references/`.
2. **Claude Duet:** if personal skills are enabled, use the [Claude skill upload](https://support.claude.com/en/articles/12512180-use-skills-in-claude) for that account and confirm the skill is available in Duet. If the host requires human approval, do not bypass it.
3. **Dot or another workspace:** in the agent's own authorized workspace, keep the folder intact and select [SKILL.md](SKILL.md) as the entry point for scoped assignments. Do not change global instructions or connect a local computer. If storage is unavailable, read the files for this task only and report `read-only`.
4. Run [the offline setup check](references/smoke.md) from that account. Report the actual mode, not the desired mode. A successful exercise does not certify persistence, Slack delivery, or private connector access.

## Operate

Keep a separate, access-controlled roster using [the task contract](references/contract.md). A coordinator sends one bounded assignment to one account. That worker returns evidence in the same thread. The coordinator verifies it before closing. Keep real task data out of this repository, its issues and pull requests.

This package does not listen to Slack, grant permissions, synchronize state, or wake an agent. If a host ignores bot mentions, an authorized human must start the assignment through a supported interface.
