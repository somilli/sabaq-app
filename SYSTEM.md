# Sabaq Design System — v9 (the Revamp, Nov 29, 2026)

One system, every screen. This file is the contract: `style.css` implements
exactly this, and any future screen is built from these tokens — never from
a new layer pasted on top. (The pre-v9 stylesheet was six systems deep:
v1 tokens → v4b ink/gold → v5.1 motion → v5.2 glass → v5.3 deep canvas →
v6 white → v7 path → v8 Brilliant template → v8.1 glass dock → session
room, each overriding the last. v9 replaces the whole file.)

## The bar

Every screen must pass the $60 test: a parent seeing it for three seconds
believes it costs real money. Reference tier: Tarteel, Brilliant, Duolingo's
current builds. If a detail wouldn't survive that comparison, it doesn't ship.

## Color

| Token | Value | Role |
|---|---|---|
| `--canvas` | `#FFFFFF` | the app canvas — white leads |
| `--oat` | `#F5F3F1` | hero zones, grouped wells, path banners |
| `--ink` | `#0B120E` | primary text |
| `--ink-60` | `rgba(11,18,14,.62)` | secondary text |
| `--ink-40` | `rgba(11,18,14,.42)` | captions, hints |
| `--line` | `rgba(11,18,14,.09)` | the one hairline — every border |
| `--emerald` | `#0B7A55` | primary action, brand |
| `--emerald-deep` | `#065F46` | pressed/edge shades, done states |
| `--emerald-edge` | `#075E3F` | the hard bottom edge on the primary button |
| `--emerald-tint` | `#E9F5EF` | rationed: selected states + icon chips only |
| `--gold` | `#C5A059` | achievement, accepted words, XP, logo stand |
| `--gold-rich` | `#D9A441` | progress fills, celebration |
| `--gold-deep` | `#8A6D1F` | gold *text* on light (fills are never text) |
| `--red` | `#C0392B` | mistakes only — never decoration |
| `--red-tint` | `#FDECEA` | mistake surfaces only |
| `--navy` … | `#12263F` family | the session room only (see below) |

**Tint rationing rule:** a tinted background may appear at most once per
viewport, and only to mean something (selected, done, mistake). Color is
information, not wallpaper.

## Type — Sora (UI) · Scheherazade New / Alkalami / Noto Kufi (Quran, untouched)

| Style | Size / line | Weight | Use |
|---|---|---|---|
| display | 32 / 1.15, −0.02em | 600 | front-door headline |
| title | 25 / 1.2, −0.015em | 600 | screen titles |
| head | 19 / 1.3 | 600 | card titles, section heads |
| body | 16 / 1.55 | 400 | body copy |
| small | 14 / 1.5 | 400 | secondary copy |
| caption | 12.5 / 1.45 | 500 | captions, meta |
| kicker | 11.5 / 1.3, +0.09em, upper | 700 | eyebrows — emerald-deep or ink-40 |
| button | 16 / 1.25 | 600 | every button label |
| verse line | 30 / 2.1 (Arabic) | 400 | the practice caption line (Scheherazade) |
| verse detail | 34 / 1.9 (Arabic) | 400 | the current-word strip under the line |

Headlines are **600, never 800** — premium type is medium-weight and quiet;
shouting is what templates do.

## Spacing & shape

- 4px base rhythm: 4 · 8 · 12 · 16 · 20 · 24 · 32 · 40 · 48. Nothing else.
- Screen gutter 20px; card padding 20px; section gap 24px.
- Radius language: cards **20**, sheets **28** (top), inputs **14**, chips and
  buttons **pill**, path nodes **circle**. No other radii exist.
- Touch targets: **44px minimum**, everywhere, no exceptions.

## Elevation — flat first

Cards are `1px solid var(--line)` on white. **One** soft shadow exists
(`--shadow-float`) and is reserved for things that float: the top bar, the
bottom dock, sheets, the playback bar. Buttons don't use it — they use the
template's hard bottom edge (`0 3px 0` in the edge shade), which collapses
on press. Nothing else casts a shadow.

## Motion

Named, used everywhere, nothing ad-hoc:
`--dur-press 90ms` · `--dur-state 180ms` · `--dur-screen 260ms` ·
`--dur-sheet 340ms` · `--dur-reveal 300ms` (word lighting) ·
`--ease-out cubic-bezier(.22,.8,.32,1)`.
Only transform / opacity / color animate. Every control has a real pressed
state. `prefers-reduced-motion` turns all of it off.

## Icons & illustration

- One icon system: 24×24 viewBox, **stroke 2, round caps/joins**, drawn SVG.
  No system emoji anywhere (the ✕ glyphs became drawn strokes in v9).
- One illustration style: the **open book on the rehal** — single-weight
  (2.5px) emerald line work, cream page fill, gold rule-lines — drawn once
  and reused (front-door hero, progress empty state, recap). Warmth lives
  in the learning layer; **no illustration ever touches Quran text**.

## The session room (the one deliberate exception)

Recitation is a room inside the house: deep navy (`#12263F`), the passage
alone on one calm panel, concealed words as navy bars, lit words gold,
the miss in red, HUD as quiet pills over a hairline progress bar, one
circular control. Its shape is Tarteel's and stays; v9 brings its type,
spacing and controls onto this system's rhythm.

## What this system refuses

- A second primary-button style. A second card style. A second sheet style.
- Tint backgrounds as decoration. Shadows as decoration. Weights above 600
  in headlines. Copy longer than one warm sentence where a phrase works.
