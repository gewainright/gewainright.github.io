# osrep.ai

The OSREP website. One self-contained `index.html` served by GitHub Pages (styles, script, fonts, and images are all inline). To update the site, replace `index.html`.

## Design rules

The look is dark, instrument-panel, engineering-grade: monospace type, hairline rules, flat surfaces, one orange signal color. It should read like it was built by people who fix machines, not a SaaS template.

**Color**
- Black ground, blue for identity and structure, orange only for signal and CTAs.
- Orange marks CTAs, focus rings, selection, and abnormal readouts. Nothing else.
- Green, amber, and red appear only when a machine state is literally nominal, degrading, or fault. Never as decoration.
- `--brand-deep` is for the logo only, never text.
- No pure `#000` or `#fff`. No gradients, glows, or glassmorphism.
- Every text/background pair clears WCAG AA; body text clears AAA.

**Type**
- One family: JetBrains Mono. No second font.
- Headings 700 to 800 weight, tracking -0.03em, in `--brand`.
- Body 15px, line-height 1.65, max 62 characters wide. Minimum text size 12px.

**Layout**
- 1140px max wrapper, 24px side padding (16px under 480px).
- Sections: 96px vertical padding (64px under 860px), separated by a 1px `--boundary-1` rule.
- Depth comes from surface steps and 1px hairlines, not shadows.
- Corners square or nearly so: chips 2px, everything else 0 to 4px. No pill buttons.
- Prefer ledger rows (heading left, text right) over card grids. Left-align text.
- Buttons: primary is solid `--signal` with `--surface-0` text, 48px min height. Ghost is a 1px `--boundary-2` border, hover to `--brand`.
- Callouts: 2px `--signal` left border, 16px padding.
- Diagrams: static inline SVG using the same tokens. No chart libraries.

**Motion**
- Hover 140ms, layout 280ms. Nothing else moves except the load splash.
- No scroll reveals, parallax, particle canvases, or count-up numbers.
- Everything is off under `prefers-reduced-motion`.

**Copy**
- Plain, specific, engineer to engineer. Claims must be true today.
- Headlines are full sentences that make a claim, not slogans.
- Machine states are always **nominal, degrading, fault**.
- Lead with neuromorphic edge compute: a spiking neural network on a neuromorphic processor at each process.
- Never call Orca a "small box", "box", or anything similar. Hardware units are Orca nodes; the site hub is the fleet captain.
- Savings are single, sourced numbers, not ranges. Weight downtime prevention equally with efficiency.
- No pricing on the site. No partner names (non-publicity agreements).
- No em dashes, no hype words ("seamless", "cutting-edge", "AI-powered").
- No customer names or logos without written permission. No invented metrics, testimonials, or "trusted by" strips.
- One primary CTA wording everywhere: "Request a site assessment".

**Structure**
- The home page tells one story, like the Orca story video: two bearings, same alarm, take the speed out, "Process." vs "Machine." Plain full sentences, one idea per section, real data charts (Univ. of Ottawa bearings, CC BY 4.0, credit required; label the speed fit as not Orca output). Big words alone are not enough; every headline gets a sentence that explains it. Detail lives on the other pages (How it works, Why Orca, Where we stand, Team), which are hash routes inside the one index.html.

**Accessibility**
- Skip link, landmarks, correct heading order, visible `:focus-visible` (2px signal outline, 3px offset), 44px minimum targets, real labels, forms that work with JS off.

## Colors

| Token | Hex | Use |
|---|---|---|
| `--surface-0` | `#07090C` | Page ground |
| `--surface-1` | `#0B0E12` | Raised surface (cards, forms) |
| `--surface-2` | `#10141A` | Second elevation |
| `--boundary-1` | `#161B22` | Hairline rules |
| `--boundary-2` | `#232B36` | Stronger borders, ghost buttons |
| `--ink-1` | `#ECEFEA` | Primary text |
| `--ink-2` | `#9AA7B2` | Secondary text, ledes |
| `--ink-3` | `#7A8996` | Captions, meta (12px minimum) |
| `--brand-deep` | `#202EBB` | Logo blue only |
| `--brand` | `#7A8CF5` | Headings, links, structure |
| `--signal` | `#E05A1C` | CTAs, focus, abnormal |
| `--signal-ink` | `#F5813F` | Orange text on dark |
| `--state-ok` | `#35B26A` | Nominal |
| `--state-warn` | `#C89A1E` | Degrading |
| `--state-fault` | `#E25B4B` | Fault |

The page CSS also defines OKLCH values for each color, with the hex as fallback.

## Tokens

```css
:root{
  --surface-0:#07090C; --surface-1:#0B0E12; --surface-2:#10141A;
  --boundary-1:#161B22; --boundary-2:#232B36;
  --ink-1:#ECEFEA; --ink-2:#9AA7B2; --ink-3:#7A8996;
  --brand-deep:#202EBB; --brand:#7A8CF5;
  --signal:#E05A1C; --signal-ink:#F5813F;
  --state-ok:#35B26A; --state-warn:#C89A1E; --state-fault:#E25B4B;

  --font:'JetBrains Mono','JBM Fallback',ui-monospace,monospace;
  --text-xs:.75rem; --text-sm:.875rem; --text-base:.9375rem; --text-lg:1.25rem;
  --text-xl:clamp(1.6rem,1.2rem + 1.6vw,2.1rem);
  --text-2xl:clamp(2.1rem,1.5rem + 2.8vw,3.4rem);
  --text-hero:clamp(2.5rem,1.7rem + 4.2vw,4.6rem);
  --leading-tight:1.12; --leading-body:1.65; --tracking-display:-0.03em;

  /* 4px spacing scale */
  --s-1:4px; --s-2:8px; --s-3:12px; --s-4:16px; --s-6:24px;
  --s-8:32px; --s-12:48px; --s-16:64px; --s-24:96px;

  --t-fast:140ms cubic-bezier(.2,0,0,1);
  --t-move:280ms cubic-bezier(.2,0,0,1);
}
```
