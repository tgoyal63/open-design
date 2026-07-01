---
name: abhi-discord-operations-console
description: Use the Abhi Discord Operations Console design system for Discord staff dashboards, command-center interfaces, and operations marketing artifacts.
user-invocable: true
---

# Abhi Discord Operations Console

## What Is Inside

- `DESIGN.md` for canonical colors, typography, voice, imagery, and layout posture.
- `BRAND.md` for product positioning and copy guidance.
- `brand.json` for structured Open Design brand data.
- `colors_and_type.css` for direct CSS token reuse.
- `logos/` and `imagery/` for preserved source assets, including the current `/abhi-bot.png` logo/favicon.
- `system/` for generated kit pages and example artifacts.
- `context/` and `source_examples/` for provenance and local product evidence.

## Source Context

Primary source: https://abhi.gg/.

Local product context was also captured from `/Users/tushar/projects/discord-bots/aib-bot` through the bounded local design-context intake. Use those snapshots to understand dashboard modules, Message Center surfaces, owner console posture, sidebar density, and reusable UI primitives.

## When To Use

Use this system for:

- Discord operations dashboards.
- Staff consoles and moderation/ticketing tools.
- Slash-command workflow UIs.
- Module grids for roles, analytics, voice, rewards, messages, and AI controls.
- Product marketing pages for Abhi or adjacent Discord operations features.

## How To Use

1. Read `DESIGN.md` first.
2. Load `colors_and_type.css` in any standalone HTML artifact.
3. Preserve the dark command-center canvas, 8px radius, 1px navy borders, Sora UI type, and JetBrains Mono command fragments.
4. Use blurple for primary intent and selected/focus state. Use cyan only for live, automation, or secondary operational signals.
5. Keep copy concrete: permissions, modules, queues, audit trails, handoffs, staff workflows.

## Design System Highlights

- Dark navy-black operational UI, not a warm marketing canvas.
- Dense dashboard layouts with sidebars, cards, tables, queue lists, and command rails.
- Staff-safe copy and permission-aware affordances.
- Measured source colors and fonts from the live site CSS.
- Preserved product imagery and source evidence for future refinements.

## Provenance

Formalized by Open Design from candidate 462adfa1-df68-432e-a4af-f6eb59a95406.
