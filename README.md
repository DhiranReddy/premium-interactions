<h1 align="center">Premium Interactions</h1>

<p align="center">
  <b>UI animations and navigation menus that feel considered, not generated.</b>
</p>

<p align="center">
  <a href="SKILL.md"><b>Read the skill</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#use-it">Use it</a> ·
  <a href="https://dhiranreddy.cyou">Portfolio</a>
</p>

<p align="center">
  <img alt="Claude skill" src="https://img.shields.io/badge/Claude-Skill-D97757">
  <img alt="Animations: 51" src="https://img.shields.io/badge/Animations-51-0a5c36">
  <img alt="Navigation patterns: 10" src="https://img.shields.io/badge/Navigation_patterns-10-6741d9">
  <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-000">
</p>

---

## What it does

Motion feels expensive when it explains something, and cheap when everything moves. This skill helps Claude choose one signature moment per screen and one navigation pattern per site, then build them to work with a keyboard, on touch, with reduced motion, and when interrupted halfway.

> By **Dhiran Reddy**.

## Before and after

![Two phone screens side by side. Before: a vote shows only after a delay, and picking a winner pushes the list down. After: the vote shows at once, and the winner is marked in its own row.](examples/before-after.gif)

A real voting screen from [WandrAI](https://wandrai.dhiranreddy.cyou), my travel planner. Both sides get the same taps, the same sample data and the same 600 ms server delay.

- **The vote shows at once.** It used to wait for the server. If saving fails, the vote goes back and a message says so.
- **Nothing jumps.** The button keeps its size, and the winner is marked in its own row, so the list stays where it was.
- **Numbers roll, bars slide, and the tick draws.** With reduced motion on, they change instantly.
- **One special moment.** Only picking a winner gets a bounce. Everyday votes no longer show a pop-up message.

### One moment, done properly

![Picking a name in Secret Santa. Before: three emoji shuffle at random. After: a folded paper slip is drawn, then opens to show the name.](examples/secret-santa.gif)

Drawing your name in [Secret Santa](https://github.com/DhiranReddy/secret-santa-repo), my gift exchange app.

- **The motion means something.** Random emoji became a folded slip, like a name drawn from a hat.
- **The surprise is safe.** The text below used to show the name while the emoji were still spinning. It now waits until the slip is open.
- **It works for everyone.** Screen readers hear the name once it is revealed, and with reduced motion on the slip is simply open.

## What it covers

| Area | Included |
|---|---|
| **When not to animate** | Frequency rules, press feedback, easing by job, hover flicker, arcs, shaky edges |
| **Animation principles** | Squash and stretch, anticipation, staging, follow through, secondary action, exaggeration, depth |
| **Animations** | Gliding tabs, rolling numbers, like burst, pay to tick, 3D tilt, grow from card, pill alerts, bouncy lists, word fade-in, pointer glow |
| **State changes** | Text and icon swaps, success check, checkbox, confetti, gooey reveal, avatar group, card stack, error shake, input clear, skeleton reveal, text reveal, shimmer, edge glow, menu morph, toast, step back, masked reveal, arrow stretch |
| **Physical controls** | Toggle squash, stretchy tab, button to progress, search unroll, skeleton handoff, drag tilt, elastic pull, liquid heart |
| **Task interactions** | Theme reveal, connected steps, live requirements, swipe actions, hold to confirm, selection toolbar, drag stack, empty state |
| **Lists, stacks and carousels** | Drag lift, delete collapse, avatar fan-out, toast stack, carousel depth, text decode, with tested code |
| **Native feel** | Smooth corners, optical centring, easy targets, password peek, tap to top, edge swipe back, undo send |
| **Navigation** | Morphing menu, top morph, minimal top morph, bottom morph, layered drawer, side drawer, serif drawer, diagonal full screen, page drop, push-down drawer |
| **Shared rules** | Timing, easing, interruption, reduced motion, touch |
| **Menu checklist** | Focus, Escape, `aria` states, scroll lock, fallbacks |

## Install

**Claude Code, for all your projects**

```bash
git clone https://github.com/DhiranReddy/premium-interactions ~/.claude/skills/premium-interactions
```

**With the skills CLI**

```bash
npx skills add DhiranReddy/premium-interactions
```

**Claude app:** download this repo as a ZIP and upload it where you manage your skills.

## Use it

Ask in plain words:

- "Make this checkout feel premium"
- "Give my portfolio a navigation that stands out"
- "Animate the tabs on this dashboard"
- "Let people drag this list into order"

## Limits

Motion cannot be judged from code. If Claude cannot see it running, it says the feel is unverified.

## More skills

[Design Polish](https://github.com/DhiranReddy/design-polish) ·
[Production Ready](https://github.com/DhiranReddy/production-ready) ·
[Site Legal Check](https://github.com/DhiranReddy/site-legal-check) ·
[Immersive Storefront](https://github.com/DhiranReddy/immersive-storefront) ·
[Remove AI Tells](https://github.com/DhiranReddy/remove-ai-tells) ·
[Design Translator](https://github.com/DhiranReddy/design-translator) ·
[SEO Launch](https://github.com/DhiranReddy/seo-launch) ·
[Site Motion](https://github.com/DhiranReddy/site-motion) ·
[UI Library Picker](https://github.com/DhiranReddy/ui-library-picker) ·
[Archive Film](https://github.com/DhiranReddy/archive-film) ·
[Animation Toolkit](https://github.com/DhiranReddy/animation-toolkit)

## License

[MIT](LICENSE) © 2026 Dhiran Reddy
