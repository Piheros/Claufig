# Contributing

Issues and pull requests are welcome.

## Run it locally

```sh
npm install
cp .env.example .env.local   # add FIGMA_TOKEN and FIGMA_TEAM_ID
npm run dev
```

You also need Claude Code and the Figma MCP set up (see the
[README](README.md#prerequisites)).

## Before you open a pull request

1. Check that the app builds: `npm run build`. The same check runs on every
   pull request.
2. Keep one change per pull request, and say what you tested (mode, design
   system source, new or existing file).
3. Add a line under `## [Unreleased]` in [CHANGELOG.md](CHANGELOG.md).
4. Never commit `.env.local`, tokens, Figma file keys, team IDs or files from
   `~/spec-to-figma-output/`.

## Where things live

| Change | File |
|---|---|
| Interface | `app/page.tsx` |
| Agent rules and prompts (Visual and Native modes) | `app/api/generate/route.ts` |
| Specs document structure | `app/api/generate/SPEC_TEMPLATE.md` |
| Figma file picker | `app/api/figma/files/route.ts` |
| Specs download | `app/api/download/route.ts` |

## Ideas

Bugs and feature ideas go in [issues](https://github.com/Piheros/Claufig/issues/new/choose).
