# GitShitDone — Project Context

A single source of truth for product vision, design, and technical decisions.

---

## Overview

**GitShitDone** is a to-do / task management app inspired by **Getting Things Done (GTD)** by David Allen. Built with **Expo** and **React** so we can ship to iOS, Android, and web from one codebase.

- **Repo:** `gitshitdone-remake`
- **Stack:** Expo (React Native) + React
- **Design:** Figma — designs and design system live in Figma; we use Figma MCP to pull specs, tokens, and assets.

---

## Design & Figma

- **Designs:** All UI and flows are designed in Figma.
- **Design system:** Colors, typography, spacing, and components are defined in Figma.
- **Integration:** We connect via **Figma MCP** to:
  - Reference screens and components
  - Pull design tokens (colors, type, spacing)
  - Sync assets and stay aligned with the design system

When making UI changes, prefer checking Figma (via MCP) first so implementation matches the design system.

---

## GTD Concepts (Reference)

The app is based on GTD. Core ideas we may reflect in features:

- **Capture:** Quick add of tasks and ideas (inbox).
- **Clarify:** Turn items into clear next actions (what’s the next step?).
- **Organize:** Lists by context, project, or priority (e.g. Today, Next, Someday, Waiting).
- **Reflect:** Review lists and priorities regularly.
- **Engage:** Do work from trusted lists.

We can map these to screens and flows (e.g. Inbox, Projects, Contexts, Review) as we build.

---

## Workflow Diagram & Methodology (Get Shit Done / GTD)

The app implements the workflow from our reference diagram: a single pipeline from **Capture** to a central **Next Up** queue so users always know what to do next.

![GTD workflow: Capture → Is it actionable? → Trash / Reference / Someday Maybe (No) or Do now / Delegate / Schedule (Yes) → Next Up, Calendar, Projects](assets/images/workflow-diagram.png)

**Source:** The workflow is based on **Getting Things Done (GTD)** by David Allen. The diagram captures the “control” side of GTD: capture everything, clarify (is it actionable?), then organize into the right bucket. **Next Up** is the main action queue (next actions + today’s calendar + chosen project items).

**Flow in short:**

- **Capture** — All inputs (things, ideas, tasks, assignments) go into one place.
- **Clarify: “Is it actionable?”**
  - **No** → **Trash** | **Reference / Lists** (archive) | **Someday Maybe** (revisit later; can manually promote to Next Up).
  - **Yes** → **Do it now** | **Delegate** (Waiting on… → when unblocked, flows to Next Up) | **Schedule**:
    - **ASAP** → **Next Up**
    - **Specific date/time** → **Calendar** (when due date is today → Next Up)
    - **Add to project** → **Projects** (due today or manually “next up” → Next Up).
- **Next Up** = primary list to work from (List view + Schedule view; Today / Select any day).

| Diagram element      | GTD concept              | App implication                                              |
|----------------------|--------------------------|--------------------------------------------------------------|
| Capture              | Inbox                    | Quick add / inbox screen                                     |
| Is it actionable?    | Clarify                  | Processing step (yes/no)                                     |
| No → Trash           | Delete                   | Remove or archive as trash                                   |
| No → Reference/Lists | Reference material       | “Lists” or reference folder                                   |
| No → Someday Maybe   | Incubation               | Someday/Maybe list; manually promote to Next Up when ready   |
| Yes → Do it now      | Quick / immediate action | Mark done or do in-app                                       |
| Yes → Delegate       | Waiting For              | “Waiting on” list; when unblocked → Next Up                  |
| Yes → Schedule ASAP  | Next actions (no date)   | Goes straight to Next Up                                     |
| Yes → Specific date  | Calendar                 | Calendar; “due date is today” → appears in Next Up            |
| Yes → Add to project | Projects                 | Project list; due today or manual “next up” → Next Up         |
| Next Up              | Next Action list         | Main queue: List view + Schedule view; Today / Select any day|

**Note on naming:** The app name “GitShitDone” is a play on GTD. A different book, *Get Sh*t Done* by Jeffrey Gitomer (productivity, procrastination, profitability), uses a different system; our design follows **David Allen’s GTD** workflow.

---

## Tech Stack

| Layer        | Choice        | Notes                          |
|-------------|----------------|---------------------------------|
| Framework   | Expo           | React Native, OTA updates       |
| Language    | TypeScript     | Type safety across the app      |
| Navigation  | Expo Router    | File-based routing              |
| Design      | Figma + MCP    | Design system and assets        |

(Add state management, data persistence, and APIs here once chosen.)

---

## Project Structure

```
gitshitdone-remake/
├── PROJECT.md          # This file — product & project context
├── app/                # Expo Router screens (file-based routes)
│   ├── _layout.tsx     # Root layout
│   ├── (tabs)/         # Tab navigator (index, two — rename for GTD)
│   ├── +not-found.tsx
│   ├── +html.tsx       # Web HTML shell
│   └── modal.tsx
├── components/         # Reusable UI (align with Figma design system)
├── constants/          # Theme, design tokens (sync from Figma via MCP)
├── hooks/              # Custom React hooks (app-specific)
├── lib/                # Utilities, API client, persistence
├── assets/             # Images, fonts, static assets
├── app.json            # Expo config
├── package.json
└── tsconfig.json
```

We’ll refine this as we add Figma tokens, theming, and GTD screens.

---

## Decisions & Notes

- **Figma first:** New UI should align with Figma; use MCP to resolve questions.
- **GTD-first UX:** Structure flows (capture → clarify → organize → do) around GTD.
- **Single codebase:** One Expo app for iOS, Android, and web.

---

## Changelog

- **2026-02-08:** Workflow diagram & methodology section added (GTD flow, diagram reference, diagram→app mapping table, Get Shit Done vs Gitomer note). Add the workflow diagram image as `assets/images/workflow-diagram.png` to display it in this file.
- **2025-02-08:** Project context and Expo structure created; Figma MCP and GTD framing added.
