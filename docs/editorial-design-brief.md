# Editorial Design Pass — HITAB Coin Exchange

**Project**: Fictional Currencies — High Table Coin Exchange (HITAB)
**File**: `hitcoin-fintech-v4.html` (single-file HTML, root of repo)
**Branch**: `critique-fixes` (last commit `23ee87f`)
**Status**: Two critique rounds + clarify pass complete. Page scores 30/40 — "competent dashboard."
**Ask**: Push the visual identity off the generic Tailwind/dashboard floor and into a distinctive editorial register. Without changing the data, the chart, or the voice in the copy.

---

## What this is

A parody crypto-tracker for the John Wick universe gold coins. The conceit: treat the coin as a real tracked asset, even though canon establishes it as a favor token whose value depends entirely on the service rendered. Same coin buys an $18 bar drink and a $14,500 bespoke arsenal — implied per-coin value asymmetry of **805×**. That asymmetry is the page's headline insight.

The joke depends on tonal tension between **sober financial UI** and **absurd subject matter**. The Continental hotel system, the Sommelier, the Director, Berrada's mint in Casablanca — these are real touchpoints in the films that the page treats as if it were Bloomberg covering a commodity.

## Audience

- **Cinephiles** — recognize the canon, want the punchlines to land
- **Data nerds** — want to read the ledger, filter, export CSV
- **Design/product community** — will close the tab if it looks AI-generated

## Voice (do not change)

Deadpan editorial. The page is written from the position of an *unsanctioned observatory* that prices the coin without the Table's permission. Examples that work and should be preserved:

- "Observational · Unrated" (status pill)
- "The Table does not sanction this exchange." (footer)
- "Background checks take approximately one film." (acquire steps)
- "Pricing a coin is considered extremely rude." (FAQ)
- "Hold rating: speculative. Not financial advice. Not any advice." (hold thesis)
- The wax-seal rejection modal copy ("Your petition has been declined. The Table does not negotiate via web form.")

## What's been done — and the problem

Two critique passes stripped the AI fintech tells:
- Glassmorphism nav, gold-glow on every surface, blue→gold gradient meter, STRONG BUY pill, sparkline-as-decoration heatbars, decorative breadcrumb, fake ⌘K search, the four-cell hero metric grid, the colored-avatar Coinbase-style currency list — **all gone**.

A clarify pass fixed:
- Redundant primary buttons collapsed to one, fake dropdown chevrons removed, widget verbs unified (Acquire/Redeem/Hold), labels and microcopy tightened.

**Result**: clean, accessible, competent. And **interchangeable with every Tailwind dark-mode dashboard** — Linear, Vercel, Coinbase, Robinhood, any AI starter. The visual lane is the floor most generic competent designs land on.

The voice carries the joke. The visual system does not.

## What's specifically Tailwind-y about the current state

- **Sans-only typography** (Geist + Geist Mono). Geist is the new Inter — a safe default font pair.
- **Card-based grid** where every section looks like every other section.
- **Dark navy + single gold accent** = Vercel/Linear palette.
- **Symmetric two-column layout** with sticky sidebar.
- **No editorial moves**: no serif, no drop caps, no marginalia, no gutter rules, no numbered footnotes, no asymmetry, no signature ornament.
- **The wax-seal rejection modal is the only thing on the page that couldn't come from a template**. It needs siblings.

## What this brief is asking for

Editorial design grammar over dashboard layout. Specifically:

1. **Introduce a display serif** — something opinionated. Cardo, Lyon, Domaine, Tiempos, Söhne Mono, or a free alternative like EB Garamond / Source Serif / Newsreader treated with weight and care. Use sans (Geist or a different sans) for body, but the **hero headline, section H3s, and FAQ questions** should be in the display serif.
2. **Break the same-card monotony.** Give each section its own typographic treatment: hero is one thing, ledger is another, FAQ is a third. Not three variations on the same card pattern.
3. **Add ornaments that mean something.** The wax seal already exists in the rejection modal — extend its grammar: use the seal as a section divider, a number bullet, a verified-stamp affordance on the ledger. Repeating signature element.
4. **Break the symmetric grid intentionally** at least once. Asymmetric hero, off-center pull quote, a sidenote in the gutter — something that signals authored composition.
5. **Editorial details**: numbered footnotes on the ledger, a drop cap somewhere, hairline rules between sections, letter-spaced uppercase eyebrow labels.

## Direction options

Three concrete directions, any of which would land. Pick one and commit.

### A. High Table Dossier
Feels like an internal report from a clandestine bureaucracy.
- **Type**: Söhne / Söhne Mono pair, or Cardo serif for display + Inconsolata for tabular
- **Palette**: Cooler — black/cream/blood-red. Pull gold back to one moment.
- **Moves**: Classification stamps (`SANCTIONED · UNRATED · OBSERVATIONAL`) in margin gutter. Document number top-right of each section (`§ 04.2 · LEDGER`). Hairline rules everywhere. Tabular data set like a printed register.
- **Reference**: John le Carré paperbacks. The Departed dossier scenes. Severance corporate documents.

### B. Continental Concierge Book
Old hotel front-desk registry. Cream paper, hand-numbered.
- **Type**: Domaine or Lyon serif for display, the same serif at smaller weight for body, a single mono face for tabular.
- **Palette**: Inverted — cream/black with one deep oxblood accent. Gold only on a sigil mark.
- **Moves**: A repeating Continental sigil at the top of each section. Lot numbers (`Lot 003 · 2014`). Hand-numbered ledger rows. Light decorative borders around the whole page suggesting a leather portfolio.
- **Reference**: Sotheby's auction catalogs. The Continental TV series title cards. Wes Anderson's Grand Budapest Hotel without the pastels.

### C. Financial Broadsheet
The page reads like a clipping from the FT or WSJ reporting on a fictional commodity.
- **Type**: Newsreader or Source Serif Pro for body, a heavier serif (Bodoni-adjacent, like GT Sectra) for headlines, mono for data only.
- **Palette**: Off-white / black / pink (FT salmon). One muted gold for the coin specifically.
- **Moves**: Multi-column body text in the editorial sections. Italic byline ("By the Observational Desk · Filed 2026.05"). Numbered footnotes. Drop cap on the hero. Pull quotes set in serif italic.
- **Reference**: Financial Times Weekend edition. Bloomberg Businessweek long-form. The New Yorker's "Talk of the Town."

## Constraints

- **Single HTML file**. No framework. CSS inline. JS inline.
- **Working interactivity** — filters, tabs, modal, mobile menu, CSV export must continue to function.
- **Do not change**: ledger data structure (26 transactions in `LEDGER` array), candlestick chart engine, logo variants in tweaks panel, FAQ + "How to Acquire" copy bodies.
- **Can change**: every CSS token, every layout, the font stack, the palette, the typographic hierarchy, the section ordering, the ornaments, the symmetry.
- **Voice in copy stays**. Don't rewrite the witty parts unless they need to adapt to a new typographic structure.

## What success looks like

- A designer scanning the page in 2 seconds sees a **clear point of view**, not "competent dashboard."
- The visual system carries the joke alongside the copy — not after the copy does the heavy lifting.
- A repeating signature element (the wax seal, the sigil, the lot-number convention — whatever fits the chosen direction) appears in at least three places.
- The hero stat (805×) becomes a typographic event, not just a large number.
- The page scores 33+ on Nielsen heuristics. The aesthetic-and-minimalist score in particular should climb from 3 → 4.

## Reference files in the repo

- `hitcoin-fintech-v4.html` — current state
- `docs/john-wick-coin-ledger-notes.md` — canon research, schema decisions
- `docs/john-wick-coin-ledger-v1.csv` — full transaction data
- `ui-samples/files/` — v1 exploration sketches (terminal, noir, mint)
- `ui-samples/files-v2/` — v2 exploration sketches (crt, fintech, warroom)

## Suggested process

1. **Pick a direction** (A / B / C) and write a one-paragraph brand statement before touching CSS.
2. **Build a mood board** — 6-10 reference images, ideally from print design, editorial layout, or non-software design.
3. **Define the typographic system first**: display face + body face + tabular face. Lock the scale.
4. **Mockup the hero only** before touching anything else. Get that moment right, then propagate.
5. **Add the signature element** (seal/sigil/lot-number). Place it three times.
6. **Then** rebuild the layout grammar — sections, rules, gutters, asymmetry.
7. **Test on mobile** at every step. The editorial moves must adapt, not collapse.
