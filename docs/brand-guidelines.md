# nax Brand Guidelines v1.0

Source of truth for how nax looks and sounds on the website, the docs, social images and
anywhere else nax is presented. The colour tokens live in `src/styles/global.css` (Tailwind 4
`@theme`); this document explains them and must change whenever they do.

## Quick Reference

| Item | Value |
|:-----|:------|
| Name | **nax**, always lowercase, even at the start of a sentence or a title |
| Tagline | The coding agent that finishes the feature. |
| Sign-off | — loops until done. |
| Background | `#020617` |
| Accent | `#22c55e` terminal green (on light backgrounds: `#16a34a`) |
| Display / body font | Inter |
| Code / wordmark font | JetBrains Mono (wordmark: ExtraBold, as outlines) |
| Logo | Prompt-to-check tile + `nax` wordmark |

---

## 1. Color Palette

nax is dark-first: the product lives in a terminal, so the brand does too. Green is the only
colour accent. It marks what is live or done: the prompt, the check, the cursor, a primary
action. Use it sparingly, so it keeps that meaning.

### Primary

| Token | Hex | Use |
|:------|:----|:----|
| `--color-background` | `#020617` | Page background |
| `--color-accent` | `#22c55e` | Check mark, prompts, primary action, section labels, focus ring |
| `--color-on-accent` | `#020617` | Text on an accent fill |

### Neutrals

| Token | Hex | Use |
|:------|:----|:----|
| `--color-surface` | `#0e1223` | Cards, terminal panels |
| `--color-elevated` | `#1a1e2f` | Badges, inline code chips |
| `--color-border` | `#1e293b` | Hairlines, section dividers |
| `--color-border-strong` | `#334155` | Card and button outlines, hover borders |
| `--color-foreground` | `#f8fafc` | Headings, primary text, logo strokes |
| `--color-fg-2` | `#cbd5e1` | Secondary text, nav links |
| `--color-muted` | `#94a3b8` | Descriptions, labels, comments |
| `--color-faint` | `#64748b` | Decorative glyphs only (arrows, separators), never text |

### Accessibility

Contrast on `#020617`: foreground 19.3:1, fg-2 13.6:1, muted 7.9:1, accent 8.9:1. All text must
meet WCAG AA (4.5:1, or 3:1 for large text). `faint` is 4.2:1, so it is for decoration only.
On light backgrounds use `#16a34a` for the logo's check (3.3:1 on white, which meets the 3:1
minimum for graphics) and `#15803d` for any green text (5.0:1). Never use `#22c55e` on white.

Components use the tokens (`bg-background`, `text-muted`, `border-border`, `text-accent`),
never raw hex values.

---

## 2. Typography

| Role | Font | Weight | Notes |
|:-----|:-----|:-------|:------|
| Headlines | Inter | 700-800 | Tight tracking (-0.02em to -0.03em) |
| Body | Inter | 400 | 15-17px, line-height 1.6-1.7 |
| Labels, eyebrows | JetBrains Mono | 400-500 | 11px uppercase, wide tracking, accent or muted |
| Commands and code | JetBrains Mono | 400 | Commands in foreground, comments in muted |
| Wordmark | JetBrains Mono | 800 | Converted to outlines; never retyped |

Minimum text size is 11px. Commands shown to readers are real, runnable nax commands.

---

## 3. Logo Usage

The mark is a rounded tile holding a `>` prompt whose underscore has become a green check: you
type, nax finishes. The wordmark is `nax` in JetBrains Mono ExtraBold.

### Variants

| File | Use |
|:-----|:----|
| `public/logo.svg` | Full logo, for dark backgrounds (default) |
| `public/logo-light.svg` | Full logo, for light backgrounds |
| `public/logo-icon.svg` | Mark only, for dark backgrounds |
| `public/logo-icon-light.svg` | Mark only, for light backgrounds |
| `public/favicon.svg` | Filled tile, readable on light and dark browser tabs |
| `src/components/Logo.astro` | Inline logo for the site (`currentColor` strokes, accent check) |

All files share one geometry on a 32 x 32 grid: tile `rx 7`, stroke 2.2; prompt and check
stroke 2.8 with round caps and joins.

### Clear Space

Keep clear space around the logo at least the height of the check mark (about a quarter of the
tile height) on every side.

### Minimum Size

| Variant | Minimum |
|:--------|:--------|
| Full logo | 72px wide (24px tall) |
| Mark only | 16px (favicon); 24px in UI |

### Don'ts

- Don't recolour the check anything but the accent, or the tile and prompt anything but
  foreground (dark backgrounds) or `#020617` (light backgrounds).
- Don't stretch, rotate, outline, add shadows or gradients to the logo.
- Don't retype the wordmark in another font or weight; use the files.
- Don't separate the check from the prompt, or put the mark on a busy background.
- Don't write the name as "Nax" or "NAX".

---

## 4. Voice & Tone

### Personality

Direct, precise, calm and confident. nax talks like a senior engineer who shows the work: plain
words, real commands, exact numbers. It never hypes.

| Dimension | Position |
|:----------|:---------|
| Formal ↔ Casual | Slightly casual |
| Simple ↔ Complex | Simple words for technical ideas |
| Serious ↔ Playful | Serious, with the occasional dry line ("A loop with teeth.") |
| Reserved ↔ Expressive | Reserved |

### Messaging

- **Positioning:** nax is a coding agent. Chat with it in your terminal, or give it a spec and
  `nax run` takes the feature to a pull request.
- **Key messages:**
  1. Your checks decide: deterministic gates, not an LLM's opinion, decide pass or fail.
  2. It finishes: implement, gate, review, fix, until the branch is ready, with bounded loops.
  3. You stay in control: guarded mode, OS sandbox, trusted folders, and nax never merges.
- **Proof points:** only claims the nax docs and code support. No invented metrics, users or
  testimonials.

### Tone by Context

| Context | Tone |
|:--------|:-----|
| Website | Confident and concrete; show the command |
| Docs | Precise and complete; facts over adjectives |
| Release notes | Plain changelog: what changed and why |
| Errors and warnings | Calm; say what happened and the next step |

### Prohibited Terms

"orchestrator" as the headline description (retired: nax is a coding agent), "revolutionary",
"magic", "10x", "seamless", "effortless", emoji in product copy.

---

## 5. Imagery

- **Icons:** simple line icons on the same stroke style as the logo (round caps and joins). No
  emoji as icons.
- **Backgrounds:** dark, with at most a faint grid and a soft green glow behind the hero.
- **Screenshots:** real terminal output from nax on the dark theme; never mocked-up results.
- **Social image:** `public/og.png` (1200 x 630), rendered from `public/og.svg`: the logo, tagline and
  sign-off on the dark grid. Edit the SVG, then re-export the PNG with JetBrains Mono loaded.
