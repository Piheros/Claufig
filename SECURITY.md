# Security

## Reporting a vulnerability

Please do not open a public issue. Use GitHub's
[private vulnerability reporting](https://github.com/Piheros/Claufig/security/advisories/new)
instead. You will get an answer as soon as possible.

## How Claufig runs

Claufig is meant to run **on your own machine only**. Keep these points in mind:

- It starts Claude Code with `--dangerously-skip-permissions`, so the agent
  can run commands and write files in the run folder without asking. Only use
  design system URLs and screen specs you trust, since the agent reads them.
- The Next.js server has no authentication. Do not expose port 3000 to a
  network or deploy it publicly.
- Your Figma Personal Access Token stays server side (`.env.local`) and is
  never sent to the browser. Never commit `.env.local`.
