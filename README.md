<div align="center">

<img src="assets/hero.png" alt="Claufig: describe your screens, Claude Code builds them with your design system and pushes them to Figma" width="100%">

# Claufig

**Describe your screens in plain language. Claude Code reads your design system and pushes the frames straight into Figma.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Build](https://github.com/Piheros/Claufig/actions/workflows/build.yml/badge.svg)](https://github.com/Piheros/Claufig/actions/workflows/build.yml)
[![Next.js 14](https://img.shields.io/badge/Next.js-14-000000.svg)](https://nextjs.org)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-agent-d97757.svg)](#prerequisites)
[![Figma MCP](https://img.shields.io/badge/Figma-MCP-a259ff.svg)](https://mcp.figma.com/mcp)
[![Runs locally](https://img.shields.io/badge/runs-locally-8ea4f5.svg)](#notes)

```sh
git clone https://github.com/Piheros/Claufig && cd Claufig && npm install && npm run dev
```

</div>

## Why Claufig

- **Specs in, Figma frames out**: write one short description per screen,
  pick a design system and a target file, press Generate. No token
  copy-paste, no manual frame building.
- **Your design system, not a generic one**: tokens (colors, spacing,
  typography, radius) are read from a Figma file or from any public design
  system docs site, and the agent is told never to hardcode hex or px values.
- **Consistent by construction**: all screens of a run are built in one
  Claude Code session, so they share the same tokens and visual language.
- **Explore layouts fast**: ask for 1, 2 or 3 layout variants per screen.
  Variants keep the same style and only change the arrangement.
- **Optional specs**: get a functional specification (`.md` and `.pdf`)
  written from the screens that were actually generated.

## What's in the box

| Feature | What it does |
|---|---|
| **Visual mode** | Builds each screen as HTML with your DS tokens as CSS variables, then captures it into Figma (`generate_figma_design`). Works with a Figma file or any docs URL. |
| **Native mode** | Builds the screen in Figma with the Plugin API (`use_figma`), placing **real instances** of your published library components (`importComponentByKeyAsync`). Needs a Figma DS file. |
| **Target file picker** | Lists your team's Figma files on startup (REST API + Personal Access Token). Inject into an existing file or create a new one. |
| **Layout variants** | 1, 2 or 3 spatial variants per screen, same tokens and style. |
| **Specs** | Writes `specifications.md` from a built-in template (overview, user journeys, data model, design), converts it to PDF, and adds download links. |
| **Live run view** | Progress bar with elapsed time, logs color-coded by tool (Figma, web, Claude), and a clickable link to the Figma file when it's detected. |

## See it in action

**You type** (one card per screen, design system: `polaris-react.shopify.com`):

> **Gallery**: Main gallery page for an art painting e-commerce site. Hero
> with title "Original Works" and CTA. 3-column product grid with image,
> artwork title, artist name, price, "Limited Edition" badge. Horizontal
> filters: All / Painting / Photography / Drawing.
>
> **Product**: Product page for a painting "Autumn Light". Large image left,
> details right: title, artist, dimensions, price, authenticity badge. Format
> selector. Add to cart + Add to wishlist CTAs.
>
> **Cart**: Shopping cart with 2 items, order summary, free shipping badge
> over €500, checkout CTA.

**Claufig runs one Claude Code session that:**

```text
1. Fetches the Polaris docs and extracts tokens (colors, spacing, typography, radius)
2. Builds "Gallery", "Product" and "Cart" with those tokens only
3. Pushes 3 frames to Figma, named exactly like your screens
4. (Specs on) writes specifications.md + specifications.pdf
5. Prints the Figma file URL  →  "Open Figma →" in the app
```

These three screens are the app's default example, so you can try a first
run without writing anything.

## How it works

```text
Your screen specs (plain text)
        ↓
Claufig (Next.js) writes CLAUDE.md + prompt + .mcp.json in a run folder
        ↓
Claude Code (headless, stream-json)
        ↓  reads the design system (Figma MCP or docs URL)
Design tokens extracted
        ↓
Visual mode: HTML screens → generate_figma_design
Native mode: Plugin API script with library components → use_figma
        ↓  Figma MCP
Frames in your Figma file  (+ optional specs .md / .pdf)
```

The agent's output is streamed back to the browser over Server-Sent Events.

## Prerequisites

| Needs | Why | How |
|---|---|---|
| Node.js + npm | Runs the Next.js app | [nodejs.org](https://nodejs.org) |
| Claude Code, signed in | The agent that builds the screens | `npm install -g @anthropic-ai/claude-code`, then `claude` |
| Figma MCP (official) | Lets Claude Code read and write Figma | `claude mcp add --transport http figma https://mcp.figma.com/mcp --scope user`, then in `claude`: `/mcp` → figma → Authenticate |
| Figma Personal Access Token | Lists your team files in the picker (server side only) | Figma → Settings → Personal access tokens |
| Figma Team ID | Where new files are created | In your team URL: `figma.com/files/team/<TEAM_ID>/...` |
| Python 3 | Visual mode serves the HTML locally before capture | Preinstalled on macOS and most Linux |

The Figma MCP needs a Dev or Full seat on a paid plan for regular use (the
Starter plan is limited to a few calls per month).

## Install

```sh
git clone https://github.com/Piheros/Claufig
cd Claufig
npm install
cp .env.example .env.local
```

Fill in `.env.local`:

```env
FIGMA_TOKEN=figd_your_personal_access_token
FIGMA_TEAM_ID=your_team_id
```

Start the app and open [http://localhost:3000](http://localhost:3000):

```sh
npm run dev
```

> Never commit `.env.local`. It is already in `.gitignore`.

## Usage

1. **Design System**: choose **Figma** and paste a file URL
   (`figma.com/design/...`), or choose **URL** and paste a docs site
   (e.g. `polaris-react.shopify.com`).
2. **Target file**: pick one of your team files, or "Create a new file".
3. **Mode**: **Visual** (HTML render + capture) or **Native** (real library
   components, Figma DS only).
4. **Output**: **UI only**, or **Specs** to also get the `.md` and `.pdf`.
5. **Screens**: one card per screen. Give it a name and a plain-language
   description. Use `1 / 2 / 3` for layout variants.
6. **Generate**, then **Open Figma →** when the run is done.

## Stack

| Layer | Tool |
|---|---|
| Agent | Claude Code (`--print --output-format stream-json`) |
| Figma read / write | Official Figma MCP (`mcp.figma.com/mcp`) |
| Figma file listing | Figma REST API v1 (Personal Access Token) |
| Interface | Next.js 14, Tailwind, Geist |
| Streaming | Server-Sent Events (`text/event-stream`) |
| Specs PDF | [`md-to-pdf`](https://github.com/simonhaenisch/md-to-pdf) (fetched with `npx` at run time) |

## Notes

- **Runs on your machine.** Claude Code uses your own Claude subscription:
  no Anthropic API key is needed.
- **Permissions are skipped.** The app starts Claude Code with
  `--dangerously-skip-permissions` so a run can finish without prompts. Run
  it only on your own machine, with design systems and specs you trust.
- Each run writes its files (generated `CLAUDE.md`, prompt, HTML, specs) to
  `~/spec-to-figma-output/run-<timestamp>/`.
- Variants share the same tokens and style: only the component arrangement
  changes.

## Repository layout

```text
app/
  page.tsx                    # the whole interface
  api/generate/route.ts       # builds the agent rules and streams Claude Code
  api/generate/SPEC_TEMPLATE.md   # template used for the optional specs
  api/figma/files/route.ts    # lists team files for the target picker
  api/download/route.ts       # serves specs .md / .pdf from the run folder
assets/                       # README banner
.env.example                  # FIGMA_TOKEN and FIGMA_TEAM_ID
```

## Related

[Product Skills for Claude](https://github.com/Piheros/product-skills):
28 open-source Claude skills for the product lifecycle, including
`figma-screen-builder` and `figma-to-prototype`.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Contributing

Issues and pull requests are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).
To report a security issue, see [SECURITY.md](SECURITY.md). If Claufig saves
you time, a star helps other designers and PMs find it.

## License

[MIT](LICENSE)
