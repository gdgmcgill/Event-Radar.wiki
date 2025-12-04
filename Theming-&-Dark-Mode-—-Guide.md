This document explains how the theme toggle works in this project and best practices for adding new components or pages so they automatically follow the theme.

---

## Overview

- The app uses Tailwind CSS with class-based dark mode and semantic CSS variables.
- Theme switching is performed by toggling the `dark` class on the `<html>` element.
- Colors are defined as CSS variables in `src/app/globals.css` under `:root` (light) and `.dark` (dark) blocks.
- Tailwind tokens in `tailwind.config.ts` map to these variables (e.g. `background` -> `hsl(var(--background))`).

## How the toggle works

1. **Initial load (no flash)**
   - `src/app/layout.tsx` includes a small inline script (`themeScript`) that runs before React hydrates.
   - The script reads `localStorage.theme` and falls back to `prefers-color-scheme`.
   - It then adds or removes the `dark` class on `document.documentElement` so the correct CSS variables apply immediately.

2. **Runtime toggle**
   - `src/components/layout/ThemeToggle.tsx` is a client component that toggles a `theme` state, writes `localStorage.theme`, and adds/removes `document.documentElement.classList` (`"dark").
   - Because Tailwind is configured with `darkMode: ['class']` and colors are semantic variables, changing the `dark` class updates the entire UI instantly.

3. **Persistence**
   - Theme is persisted in `localStorage.theme` (`'dark'` or `'light'`).

## Key files

- `src/app/layout.tsx` — initial theme script
- `src/components/layout/ThemeToggle.tsx` — runtime toggle component
- `src/app/globals.css` — CSS variables for light and `.dark` blocks
- `tailwind.config.ts` — maps Tailwind color tokens to CSS variables
- `src/lib/constants.ts` — brand color constants (McGill palette)

---

## Best Practices for New Components & Pages

Follow these rules to ensure new UI elements automatically adapt to themes:

- **Use semantic tokens (preferred)**
  - Use Tailwind classes that map to variables: `bg-background`, `bg-card`, `text-foreground`, `text-muted-foreground`, `border-border`, `ring-ring`, `bg-popover`, `text-popover-foreground`, `bg-primary`, `text-primary-foreground`.
  - This ensures components pick up the light/dark values automatically.

- **Reuse core UI primitives**
  - Prefer components from `src/components/ui/` (Button, Card, Badge, Dialog, Sheet, Skeleton). They already use semantic tokens.

- **Only use `dark:` when necessary**
  - Add `dark:` variants only for specific visual overrides.
  - Example: `className="bg-white dark:bg-card"` (quick exception).

- **Icons & SVGs**
  - Color icons via Tailwind tokens (e.g. `className="text-primary/80"` or `text-foreground`) so they adapt automatically.

- **Borders & shadows**
  - Use `border-border` and `bg-card` rather than hard-coded greys. Avoid pure-black shadows—use subtle shadows suitable for both themes.

- **Avoid inline hexs**
  - If a color needs to be consistent across code, add it to `tailwind.config.ts` or `src/lib/constants.ts` rather than inlining hex colors in component files.

## Example (Before / After)

- Before (not theme-friendly):

```tsx
<div className="bg-white text-gray-900 p-4">...</div>
```

- After (preferred):

```tsx
<div className="bg-card text-foreground p-4">...</div>
```

- Quick `dark:` fallback alternative:

```tsx
<div className="bg-white dark:bg-card text-gray-900 dark:text-foreground p-4">...</div>
```

## Adding a custom color/token

- **One-off / quick:** use `dark:` override in the component.
- **Reusable / long-term:**
  1. Add a CSS variable in `src/app/globals.css` (both `:root` and `.dark` if needed).
  2. Reference it from `tailwind.config.ts` using `hsl(var(--your-token))` under `theme.extend.colors`.
  3. Use `bg-your-token` / `text-your-token` in components.

## Adding a new theme (multiple theme support)

- Add another class block in `globals.css`, e.g. `.theme-solarized { --background: ... }`.
- Update the theme toggle logic to apply the chosen theme class instead of only toggling `dark`.
- Persist the selected theme name in `localStorage` and read it in the inline script.

## Testing checklist

- Start local dev server:

```powershell
npm run dev
```

- If Next reports a stale lock or port issue:

```powershell
Remove-Item -Path .next\dev\lock -Force
npm run dev
```

- Manually verify:
  - Toggle theme with the UI and inspect: Header, Footer, Event list, Event details, Modal/Sheet, Cards.
  - Ensure no critical components still use `bg-white`, `text-gray-900`, or `border-gray-200` unless intended.
  - Run accessibility / contrast checks on important pages.

## Where to change the default dark palette

- Edit `src/app/globals.css` (the `.dark` block) to tune dark background, card, and muted colors.
- For brand colors (McGill), update `src/lib/constants.ts` or `tailwind.config.ts` palette.

---

If you want, I can:
- Run a repo scan and create a PR replacing the top hardcoded utilities with semantic tokens, or
- Add a short `THEMING.md` (this file) to the repo — already created.

If you'd like the PR, tell me how many files to change (e.g., top 10).