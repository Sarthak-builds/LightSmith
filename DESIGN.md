# LightSmith design system

Based on Vercel's [Geist](https://vercel.com/geist/introduction.md). Read this before any work in `web/`.

LightSmith borrows Geist's type, colour and spacing. It is not a Vercel product: never use the Vercel name, logo or triangle in the UI. Do not follow `vercel.com/design.md` here; that file is for Vercel-authored brand pages and excludes product interfaces.

## Stack

- Tailwind CSS + shadcn/ui, themed with the tokens below. `@vercel/geistcn`, Vercel's own component package, is not on public npm (checked 2026-12-23), so do not import it.
- Fonts: the `geist` npm package (OFL-1.1), self-hosted. No font or icon CDN; our CSP blocks remote assets.
- Icons: `lucide-react`.
- Any Geist page is readable as Markdown by adding `.md`, e.g. `https://vercel.com/geist/table.md`. Look there for component behaviour.

## Colour

Each scale runs 100 to 1000, and the step sets the use:

| Step | Use |
|---|---|
| 100 / 200 / 300 | Component background: default / hover / active |
| 400 / 500 / 600 | Border: default / hover / active |
| 700 / 800 | High-contrast fill: default / hover |
| 900 / 1000 | Text and icons: secondary / primary |

```css
:root {
  color-scheme: light dark;
  --ds-background-100: light-dark(#ffffff, #0a0a0a);
  --ds-background-200: light-dark(#fafafa, #000000);

  --ds-gray-100: light-dark(#f2f2f2, #1a1a1a);
  --ds-gray-200: light-dark(#ebebeb, #1f1f1f);
  --ds-gray-300: light-dark(#e6e6e6, #292929);
  --ds-gray-400: light-dark(#ebebeb, #2e2e2e);
  --ds-gray-500: light-dark(#c9c9c9, #454545);
  --ds-gray-600: light-dark(#a8a8a8, #878787);
  --ds-gray-700: #8f8f8f;
  --ds-gray-900: light-dark(#4d4d4d, #a1a1a1);
  --ds-gray-1000: light-dark(#171717, #ededed);

  --ds-blue-100: light-dark(oklch(97.32% 0.0141 251.56), oklch(22.17% 0.069 259.89));
  --ds-blue-400: light-dark(oklch(91.58% 0.0473 245.116), oklch(34.1% 0.121 254.74));
  --ds-blue-700: light-dark(oklch(57.61% 0.2508 258.23), oklch(57.61% 0.2321 258.23));
  --ds-blue-900: light-dark(oklch(53.18% 0.2399 256.99), oklch(71.7% 0.1648 250.794));

  --ds-red-100: light-dark(oklch(96.5% 0.0223 13.09), oklch(22.1% 0.0657 15.11));
  --ds-red-400: light-dark(oklch(91.51% 0.0471 19.8), oklch(35.27% 0.1273 21.23));
  --ds-red-700: light-dark(oklch(62.56% 0.2524 23.03), oklch(62.56% 0.2234 23.03));
  --ds-red-900: light-dark(oklch(54.99% 0.232 25.29), oklch(69.96% 0.2136 22.03));

  --ds-amber-100: light-dark(oklch(97.48% 0.0331 85.79), oklch(22.46% 0.0538 76.04));
  --ds-amber-400: light-dark(oklch(91.02% 0.1322 88.25), oklch(35.53% 0.0903 66.297));
  --ds-amber-700: oklch(81.87% 0.1969 76.46);
  --ds-amber-900: light-dark(oklch(52.79% 0.1496 54.65), oklch(77.21% 0.1991 64.28));

  --ds-green-100: light-dark(oklch(97.59% 0.0289 145.42), oklch(23.09% 0.0716 149.68));
  --ds-green-400: light-dark(oklch(91.49% 0.0976 146.24), oklch(34.39% 0.1039 147.78));
  --ds-green-700: light-dark(oklch(64.58% 0.1746 147.27), oklch(64.58% 0.199 147.27));
  --ds-green-900: light-dark(oklch(51.75% 0.1453 147.65), oklch(73.1% 0.2158 148.29));
}
```

### Colour carries status, not decoration

The interface is neutral. A coloured element means something needs reading.

| Colour | Means |
|---|---|
| Red | Error, blocked call, high-severity finding, judge fail |
| Amber | Approval pending, interrupted run, medium-severity finding, uncalibrated judge |
| Green | Judge pass. A run that merely succeeded stays gray |
| Blue | Links, focus, selection, a running span |

- Pair every status colour with an icon or a word.
- Tell span kinds (`agent`, `llm`, `tool`, `retriever`...) apart by icon and label, not hue.
- In the flow graph, label legs in words: `untrusted`, `private`, `outbound`. Only a completed path turns red.

## Type

Geist Sans for interface text. Geist Mono for IDs, tool names, model names, JSON, tokens, cost and durations.

| Role | Size / line height | Weight |
|---|---|---|
| Page title | 24 / 32, tracking -0.04em | 600 |
| Section title | 16 / 24, tracking -0.02em | 600 |
| Default text | 14 / 20 | 400, 500 for emphasis |
| Table cells, secondary | 13 / 18 | 400 |
| Badges, axis labels | 12 / 16 | 500 |

Use `tabular-nums` for every number in a table, and right-align numeric columns.

## Space and shape

- Spacing: 4, 8, 12, 16, 24, 32, 40, 48, 64 px.
- Radius: 6px for controls and flat surfaces, 12px for menus and dialogs.
- Separate regions with a 1px `gray-400` border. Reserve shadows for things that float: menus, dialogs, tooltips.
- Do not nest cards. No gradients, glows or decorative icons.
- Dense by default: table rows 36-40px, waterfall rows 28px.

## Screen rules

- **Overview** opens on the riskiest runs, not on stat tiles.
- **Trace** puts the tree and waterfall on the left and the selected span on the right. The selected span lives in the URL.
- **Findings** always show `deterministic` or `heuristic`, and `monitor` or `enforce`.
- **Scores** show their calibration state. An uncalibrated judge never looks as certain as a calibrated one.
- **Unknown is not zero.** Render a missing cost as `unknown`, never `$0.00`.
- Use skeletons shaped like the content. Empty states give the next command to run.
- Trace content is hostile: render it as escaped text only (see `CLAUDE.md`).

## Accessibility

WCAG AA in both themes, visible focus, full keyboard use of the tree (arrow keys) and `prefers-reduced-motion` respected. The waterfall exposes duration as text. Run `/web-design-guidelines` on changed UI files before calling them done.
