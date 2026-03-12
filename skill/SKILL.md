---
name: design-system
description: "Set up and apply the token-based design system to any project. Use this skill whenever the user asks to: create a new UI project, build React components, set up a design system, create a dashboard, build a web app interface, generate frontend code, apply brand tokens, or scaffold a new design. Also trigger when the user shares a Figma link and wants code generated, or says 'use my design system', 'apply my tokens', 'build with my components'. This skill MUST be used before writing any UI code to ensure consistency. Always run the Setup Wizard (Step 1-3) before generating components."
---

# Design System Skill

A token-based, theme-aware Tailwind CSS component library with 25 components, dark/light mode, and CSS custom properties architecture.

## When to Use This Skill

- User wants to build any UI (pages, dashboards, components, apps)
- User shares a Figma link and wants code
- User asks for consistent, reusable frontend code
- User mentions "design system", "tokens", or "components"
- User starts a new project that needs UI

## ⚡ Setup Wizard — ALWAYS Run This First

Before generating any components, you MUST walk the user through these 3 setup steps.

### Step 1: Colors 🎨

Ask the user to define their project's color assignments.

**Semantic roles to assign:**
```
primary      → (default: green500)  — Main action color
secondary    → (default: blue500)   — Secondary actions
danger       → (default: red500)    — Destructive actions
warning      → (default: orange500) — Caution states
accent       → (default: purple500) — Highlight/accent
success      → (default: green500)  — Success states
info         → (default: blue500)   — Informational
badge        → (default: red500)    — Notification badges
```

**How to ask the user:**
1. Ask: "What's your primary brand color?"
2. Ask if they want to customize secondary, danger, warning, accent — or keep defaults.
3. If a Figma link is available, try to pull colors from Figma.
4. Confirm the final color mapping before proceeding.

**If user says "just use defaults"** → Use the defaults and move to Step 2.

### Step 2: Typography 🔤

**Decisions needed:**
```
fontFamily     → (default: 'DM Sans', 'Segoe UI', sans-serif)
fontFamilyMono → (default: 'JetBrains Mono', monospace)
```

**If user says "just use defaults"** → Use DM Sans + JetBrains Mono.

### Step 3: Icons 🎯

**Options:**
1. **Inline SVG** (default) — Zero dependencies
2. **Lucide React** — Clean, consistent icon set
3. **Custom icons** — User provides their own

**If user says "just use defaults"** → Use inline SVG.

---

## After Setup: Generate the Design System

Once Steps 1-3 are confirmed, generate using the Tailwind template in `references/component-template.md`.

**Generation rules:**
1. Replace CSS custom property values in globals.css with user's colors from Step 1
2. Replace font families with user's choices from Step 2
3. Replace the Icon component approach based on Step 3
4. Keep ALL other values (spacing, radius, shadows, transitions) exactly as-is
5. Keep ALL 25 components exactly as they are
6. Dark mode uses `.dark` class strategy on document root

## Component Reference

See `references/component-template.md` for the full template.

**Component inventory (25 total):**

### Form Controls (7)
Button, TextInput, Textarea, Select, Checkbox, RadioGroup, Toggle

### Feedback (6)
Alert, ToastProvider, Modal, Progress, Spinner, Skeleton

### Data Display (6)
Avatar, Badge, DataTable, StatsCard, Tabs, Accordion

### Navigation (6)
NavItem, Breadcrumb, Pagination, Stepper, Tooltip, Divider

## Quick Start (for experienced users)

If the user says "skip setup" or "use defaults":
- Colors: green primary, blue secondary, standard danger/warning/accent
- Fonts: DM Sans + JetBrains Mono
- Icons: Inline SVG
- Generate the full design system immediately.
