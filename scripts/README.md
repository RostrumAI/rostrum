# scripts

Repository support scripts, run through their root `package.json` commands.

- `review/` runs the automated code review (`bun run review`), records maintainer decisions on findings (`bun run review:adjudicate`), and summarizes past reviews (`bun run review:retrospective`). Its prompts and rules live in `.github/skills/code-review/`.
