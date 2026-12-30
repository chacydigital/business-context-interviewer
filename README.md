# Business Context Interviewer — a free Agent Skill for Claude

A free [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that interviews you in about 12 plain-English questions about your business, audience, offers, voice and boundaries, then writes a personalized `CLAUDE.md` and a matching Claude Project Instructions block. Every other prompt or skill you use afterward gets accurate, on-brand context.

Built for solopreneurs and small service businesses.

## What it does

- Runs a short interview in 4 rounds of 3 questions, so you can answer in rough notes.
- Never invents business facts. Anything you skip becomes a `[fill in: ...]` placeholder.
- Outputs a ready-to-save `CLAUDE.md` and Project Instructions, plus a short checklist of gaps.

## Install

**Claude apps (claude.ai / desktop):** download [`business-context-interviewer.zip`](https://skills.chacydigital.com/free/business-context-interviewer.zip?utm_source=github&utm_medium=referral&utm_campaign=free_interviewer), then go to Settings → Capabilities → Skills and upload the ZIP. Skills must be enabled for your plan.

**Claude Code:** copy the `business-context-interviewer/` folder into `~/.claude/skills/` (personal) or `.claude/skills/` in your project.

Then ask Claude: *"Interview me to set up my business context."*

## Want more?

This is the free first skill from the **Solopreneur Skills Kit** (for Claude), a set of ready-to-use skills for running a one-person business. [See the full kit](https://skills.chacydigital.com/?utm_source=github&utm_medium=referral&utm_campaign=free_interviewer).

## License

MIT. See [LICENSE](LICENSE). Not affiliated with or endorsed by Anthropic. Claude is a trademark of Anthropic.
