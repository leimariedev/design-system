# Design System — Tailwind CSS Edition

A token-based React + Tailwind component library with **25 components**, dark/light mode, and zero runtime overhead.

![Components](https://img.shields.io/badge/components-25-green)
![Tailwind](https://img.shields.io/badge/tailwind-CSS-blue)
![Dark Mode](https://img.shields.io/badge/dark%20mode-class%20strategy-purple)
![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)
![Setup](https://img.shields.io/badge/setup-2%20minutes-blue)

---

## ⚡ 2-Minute Setup

### 1. Copy files

```bash
git clone https://github.com/YOUR_USERNAME/design-system.git
cp -r design-system/src your-project/ds
cp design-system/tailwind.config.js your-project/
```

### 2. Import the CSS

```css
@import './ds/styles/globals.css';
```

### 3. Use components

```jsx
import { useTheme, Button, Badge, ThemeToggle } from "./ds";

function App() {
  const { mode, toggle } = useTheme("dark");

  return (
    <div className="min-h-screen bg-page text-txt font-sans">
      <ThemeToggle mode={mode} toggle={toggle} />
      <Button variant="primary" icon="search">Search</Button>
      <Badge variant="success" dot>Active</Badge>
    </div>
  );
}
```

**No context providers. No build step. Just import and use.**

---

## How It Works

```
globals.css          → CSS custom properties (tokens)
  ↓                    .dark class swaps all values
tailwind.config.js   → Maps CSS vars to Tailwind classes
  ↓                    bg-primary → var(--brand-primary)
Components           → Standard Tailwind utility classes
                       No dark: prefix needed!
```

---

## Dark Mode

Uses Tailwind's `class` strategy. The `useTheme` hook handles everything:

```jsx
const { mode, toggle, isDark } = useTheme("dark");
<ThemeToggle mode={mode} toggle={toggle} />
```

---

## Customize Brand Colors

Edit `src/styles/globals.css`:

```css
:root {
  --brand-primary: #3B82F6;       /* change to any color */
  --brand-primary-hover: #2563EB;
}
```

Every component updates instantly.

---

## Components (25)

### Form Controls
`Button` · `TextInput` · `Textarea` · `Select` · `Checkbox` · `RadioGroup` · `Toggle`

### Feedback
`Alert` · `ToastProvider` · `Modal` (with Escape key!) · `Progress` · `Spinner` · `Skeleton`

### Data Display
`Avatar` · `Badge` · `DataTable` · `StatsCard` · `Tabs` · `Accordion`

### Navigation
`NavItem` · `Breadcrumb` · `Pagination` · `Stepper` · `Tooltip` · `Divider`

### Utility
`ThemeToggle` · `Icon` (20+ icons) · `useTheme` hook

> See [QUICKSTART.md](QUICKSTART.md) for copy-paste examples.

---

## File Structure

```
design-system/
├── tailwind.config.js          ← Extend your Tailwind with tokens
├── src/
│   ├── index.js                ← Import everything from here
│   ├── styles/
│   │   └── globals.css         ← CSS custom properties (tokens + themes)
│   ├── hooks/
│   │   └── useTheme.js         ← Dark/light toggle
│   └── components/
│       ├── Button.jsx           ... 25 components
│       └── index.js            ← All exports
├── example/
│   └── App.jsx                 ← Working demo
├── QUICKSTART.md               ← Developer guide
└── skill/                      ← Claude AI skill
```

---

## License

MIT
