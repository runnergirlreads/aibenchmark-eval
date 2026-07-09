# Benchmark Evaluation Rubric — README

A single-file, interactive HTML tool for evaluating AI benchmark methodology before trusting a score. Built for fwd design co's brand system.

## What it is

`benchmark-evaluation-rubric.html` is a self-contained instrument — no build step, no dependencies to install, no server required. Open the file in any browser and it works.

It walks through 7 dimensions of benchmark quality:

1. Construct Validity
2. Data Integrity
3. Task Design
4. Scoring & Statistical Rigor
5. Saturation & Lifecycle
6. Gaming & Incentive Effects
7. Transferability

Each section has a checklist, a named red flag, a "why this matters" explainer, and a 1–5 score. A running scorecard totals your score and auto-flags caution if Construct Validity, Data Integrity, or Gaming Resistance scores ≤2 — those three are load-bearing regardless of how the rest score.

## How to use it

1. Open the `.html` file directly in a browser (double-click, or drag into a browser window).
2. Click a section header to expand it.
3. Click "Why this matters ▾" for the deeper explainer on any dimension.
4. Click a number (1–5) to score that dimension. Click the same number again to clear it.
5. Scroll down to the Scorecard for your running total and verdict.
6. Use "Save as PDF" (browser print dialog) to archive a static snapshot — useful for a Notion page or research file.
7. "Reset scores" clears everything and starts over.

Run it once per benchmark you're evaluating (Notion, and take a screenshot or PDF export per benchmark to keep a comparison log across benchmarks — see Limitations below).

## Structure of the file

Everything lives in one HTML file:

- `<style>` block — all CSS, using custom properties (`:root` variables) for the color and type system. Change a value once at the top, and it cascades everywhere.
- `SECTIONS` array in the `<script>` block — the actual rubric content (titles, checks, red flags, explainers). Edit this array to change wording without touching layout code.
- Render functions (`render()`, `renderTracker()`, `renderSummary()`) — rebuild the DOM from the `state` object whenever something changes. No framework, plain JS.

## Customizing

**Brand tokens** (top of `<style>`, inside `:root`):

| Variable | Current value | Role |
|---|---|---|
| `--ink` | `#1A1814` | Primary text |
| `--ink-dim` | `#6B6560` | Secondary text |
| `--ink-faint` | `#9E958C` | Tertiary / label text |
| `--bg` | `#F7F3EE` | Page background |
| `--bg-raised` | `#EFE7DB` | Slightly recessed panels |
| `--bg-card` | `#FFFFFF` | Card surfaces |
| `--rule` | `#E2D9CB` | Borders / dividers |
| `--accent` | `#D4576A` | Interactive states, active scores, positive markers |
| `--accent-deep` | `#A83B4C` | Caution / red-flag states |
| `--accent-tint` | `#F7E3E6` | (available, unused tint of accent) |
| `--serif` | Fraunces | Headlines, pull-quote |
| `--sans` | Inter | Body copy |
| `--mono` | IBM Plex Mono | Labels, data, numerals |

Pulled directly from fwddesign.co. If the brand system updates, update these values and the whole instrument restyles.

**Content:** edit the `SECTIONS` array — each object has `title`, `sub`, `checks` (array of `[label, description]` pairs), `redflag`, and `explain`. Add, remove, or reorder dimensions freely; the tracker, scorecard, and verdict logic all read from this array automatically.

## Limitations / known tradeoffs

- **No persistence.** Scores live in memory only and reset on page reload — there's no `localStorage` use by design (keeps the file portable and avoids browser storage quirks). If you want a running log across multiple benchmarks over time, that's a different build (a small database or spreadsheet companion) — worth doing separately if you find yourself wanting it.
- **Single benchmark per session.** The tool evaluates one benchmark at a time. For a comparison table across several benchmarks, export each session as PDF or manually transcribe scores into a spreadsheet.
- **Fonts load from Google Fonts** (Fraunces, Inter, IBM Plex Mono) via a CDN link in the `<head>`. Requires an internet connection on first load; falls back to system fonts if offline.
- **Satoshi / Cabinet Grotesk substitution.** Your site's font stack also includes Satoshi and Cabinet Grotesk (Fontshare fonts). Those don't have a reliable public CDN the way Google Fonts does, so Inter — already in your stack — stands in for body text here.

## File location

Save `benchmark-evaluation-rubric.html` and this README together. The tool has no external file dependencies beyond the Google Fonts CDN call, so it can live anywhere — Notion attachment, local folder, USB drive — and still open correctly.
