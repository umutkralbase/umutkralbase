# Registry fallback: when magicui.design blocks this machine

Local addition (not part of the upstream Magic UI skill).

magicui.design is hosted on Vercel and can answer HTTP 403 to requests from
cloud machines, so `npx shadcn add @magicui/<slug>` fails there. The same
registry files are committed to the official repository and served by GitHub:

    https://raw.githubusercontent.com/magicuidesign/magicui/main/apps/www/public/r/<slug>.json

Point the `@magicui` namespace at GitHub in the project's `components.json`:

```json
"registries": {
  "@magicui": "https://raw.githubusercontent.com/magicuidesign/magicui/main/apps/www/public/r/{name}.json"
}
```

Then install as usual; `@magicui/*` dependencies between components resolve
through the same URL:

```bash
npx shadcn@latest add @magicui/shimmer-button @magicui/marquee --yes
```

If `npx shadcn init` cannot run (it needs ui.shadcn.com), write
`components.json` by hand (style `new-york`, `tsx: true`, Tailwind css path,
aliases `@/components`, `@/components/ui`, `@/lib/utils`, `@/lib`, `@/hooks`,
plus the `registries` block above), create `src/lib/utils.ts` with the `cn()`
helper (clsx + tailwind-merge), and install the packages init normally adds:

```bash
npm i clsx tailwind-merge class-variance-authority lucide-react
```

Components with `registryDependencies: ["button"]` (bento-grid, confetti, ...)
pull shadcn's button, which imports from the `cn` npm package (published by
shadcn-ui); the CLI installs it.

Checked in a Vite + React 19 + Tailwind v4 project (shadcn CLI 4.24.1):
shimmer-button, marquee, aurora-text, number-ticker, dot-pattern, border-beam,
bento-grid and confetti-fireworks installed, built and rendered without errors.
