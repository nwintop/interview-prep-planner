# Interview Prep Planner — an Agent Skill

Turn any job role into a week-by-week plan to be interview-ready in a few weeks, then practice with scored mock interviews.

This is an [Agent Skill](https://agentskills.io): a folder with a `SKILL.md` file that AI agents load when a task matches. It works with any tool that supports the open Agent Skills standard (e.g. Claude, Claude Code, OpenAI Codex, Gemini CLI, GitHub Copilot, Cursor, VS Code and more).

## What it does

Tell your agent something like:

> MLOps Engineer, 7+ years, 2 weeks, targeting product companies

and it will:

1. **Ask a few quick questions** — role, experience, weeks, hours per day, target companies, current skills (sensible defaults if you skip them).
2. **Research the role** — current skills in job postings, usual interview rounds, common questions.
3. **Build a prep plan** with:
   - role snapshot and the interview rounds to expect
   - skills map (must-know / good-to-know / bonus)
   - day-by-day plan with weekly checkpoints
   - 15–25 likely questions with model answers (STAR for behavioural)
   - a worked example for the hardest round (mid/senior roles)
   - free resources, plus the top 2 paid Udemy courses ranked by ratings and enrolments
   - resume & LinkedIn keywords, day-before checklist
4. **Run a mock interview** — one question at a time, scored out of 10 with a stronger sample answer, then an overall report.

It stays realistic: if the timeline is too short it says so and focuses on high-impact topics, and it never promises a guaranteed job.

## Install

### With the `skills` CLI (many agents)

```bash
npx skills add nwintop/interview-prep-planner
```

### Claude Code

```bash
git clone https://github.com/nwintop/interview-prep-planner ~/.claude/skills/interview-prep-planner
```

### Claude (claude.ai / desktop app)

Download this repo as a ZIP and upload it in the Skills section of Claude's settings (if your plan allows custom skills).

### Other agents

Copy the `interview-prep-planner` folder into your agent's skills directory (check its docs for the path).

### Chat apps without skill support (ChatGPT, Gemini, etc.)

Paste the body of `SKILL.md` (everything below the `---` header) into custom instructions, a custom GPT or a Gem.

## Example prompts

- `Data Analyst, fresher, 4 weeks, 3 hours a day`
- `Java Backend Developer, 3 years, 3 weeks, product companies`
- `Give me a mock interview for Product Manager, 5 years experience`

## Contributing

Issues and pull requests are welcome — for example role-specific tweaks, better resource lists, or translations.

## License

[MIT](LICENSE)
