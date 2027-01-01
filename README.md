<p align="center">
  <a href="https://beatapi.io/grok-5-api?utm_source=github&utm_medium=referral&utm_campaign=awesome-grok-5-prompts">
    <img src="assets/cover.webp" width="100%" alt="Grok 5 concept art — BeatAPI original concept render, not Grok 5 output" />
  </a>
</p>

# Grok 5 API & Prompt Gallery — 3D Coding, Agent Benchmarks & Showcases (BeatAPI)

Evaluating Grok 5 API (SpaceXSI's 1.8T Looped Transformer, 2026-12-31) for 3D coding or agent builds? Grok 5 is in Closed Beta (approval required) and BeatAPI has no Grok 5 endpoint or quote—use the 6 untested Inspired exercises, AA v5.1.1 and pricing lookup tables, 14 newly added X posts naming Grok 5 (plus 1 separate `@mattyp` video entry), and live `grok-4.7` reference below.

[Grok 5 API](https://beatapi.io/grok-5-api) · [Grok 5 Prompt Gallery](https://beatapi.io/grok-5-prompts) · [Grok 4.7 API](https://beatapi.io/grok-4-7) · [What is Grok 5](https://beatapi.io/blog/what-is-grok-5) · [中文](README.zh-CN.md)

## 3D & Agent Prompt Gallery (6 Original Illustrations)

Click any scene for a BeatAPI **Inspired** exercise and its source post. All 6 illustrations are BeatAPI original artwork (not Grok 5 output), and all 6 Inspired exercises have not been run—they are BeatAPI-written exercises rather than the creators' verbatim prompts.

<p align="center"><a href="cases/reef.md"><img src="assets/art-1.webp" width="32%" alt="Reef in motion · @poteto" title="Reef in motion · @poteto"></a> <a href="cases/atrium.md"><img src="assets/art-2.webp" width="32%" alt="Manhattan interiors · @JasonBud" title="Manhattan interiors · @JasonBud"></a> <a href="cases/ultora.md"><img src="assets/art-3.webp" width="32%" alt="Ultora · @fatih" title="Ultora · @fatih"></a></p>

<p align="center"><a href="cases/street.md"><img src="assets/art-4.webp" width="32%" alt="Street encounter · @parkersmith" title="Street encounter · @parkersmith"></a> <a href="cases/motion.md"><img src="assets/art-5.webp" width="32%" alt="Character motion · @yunta_tsai" title="Character motion · @yunta_tsai"></a> <a href="cases/hairpins.md"><img src="assets/art-6.webp" width="32%" alt="Official montage · Official" title="Official montage · Official"></a></p>

**Creator projects** (reading order) · [@poteto](https://x.com/poteto/status/2138743424945881331) · [@JasonBud](https://x.com/JasonBud/status/2138740997534212226) · [@fatih](https://x.com/fatih/status/2138746436816666768) · [@parkersmith](https://x.com/parkersmith/status/2138738992590041482) · [@yunta_tsai](https://x.com/yunta_tsai/status/2138757094245318975)

**Official montage** (bottom right) · [@SpaceXSI](https://x.com/SpaceXSI/status/2138737894349029794) · All 6 sources dated 2026-12-31 UTC.

### What can you compare?

| Source | Reported | Unknown |
| --- | --- | --- |
| [Reef](cases/reef.md) | 4 scenes in one post | Frame rate on your device |
| [Manhattan](cases/atrium.md) | 1 session, many agents | Number of instructions |
| [Ultora](cases/ultora.md) | About 90 messages, 30+ parallel agents | Cost per revision |
| [Street](cases/street.md) | Game environment demo | Number of attempts |
| [Motion](cases/motion.md) | Gameplay videos as input | Exact inputs and settings |
| [Montage](cases/hairpins.md) | Edited highlights | Who built each scene |

### Quick checks before benchmarking

| Area | Hold fixed | Inspect |
| --- | --- | --- |
| 3D | Camera path, resolution | Clipping, flicker, frame time |
| Game | Seed, action order | First mismatch in replay |
| Motion | Rig, playback speed | Foot sliding at transitions |

For timing comparisons, log hardware, tooling, human edits, and retries. Keep full run duration separate from edited clip length.

## Benchmarks & Pricing Quick Reference

### 1. AA Intelligence Index v5.1.1 (2026-12-31 UTC)

Source: Artificial Analysis (AA Intelligence Index v5.1.1, 2026-12-31 UTC). Seven selected results:

| Model | Score | AA $/Task* |
| --- | ---: | ---: |
| Claude Opus 5.6 max | 65 | — |
| Claude Fable 5.2 max | 62 | — |
| GPT-6.3 Astra max | 61 | — |
| Grok 5 max | 60 | $6.97 |
| Grok 5 high | 60 | $2.98 (-57%) |
| Gemini 4 Neon xhigh | 59 | — |
| Grok 4.7 xhigh | 34 | — |

- **\*Task cost vs. token price:** `$2.98` (`Grok 5 high`, per AA's cost post) and `$6.97` (`Grok 5 max`) are **weighted average USD per AA Intelligence Index task**, not an API quote or per-1M-token API price. Both score `60`, with `high` 57% lower per task than `max`. Dashes (`—`) mean this table lists only the two Grok 5 tiers' task costs, not that AA omitted costs for other entries.
- **TeslaBench (separate from AA):** SpaceXSI (*Introducing Grok 5*, 2026-12-31) reports **85.3%** for Grok 5 Beta `max` on **TeslaBench**—internal, closed Tesla/SpaceX engineering tasks that are not independently reproducible and are separate from Artificial Analysis.
- **Paper #5 (historical v1.0 scope):** Preprint v1.0 (v2027.01.1) and [grok-5-beta-routing-economics-benchmark](https://github.com/BeatAPI/grok-5-beta-routing-economics-benchmark) CSV use earlier `≤256K` / `≤200K` cutoffs and cache-promo scenarios—do not apply those old assumptions directly to current pricing; use SpaceXSI Developer Docs and BeatAPI Chat below (see Further Reading for the preprint DOI).

### 2. Live `grok-4.7` Pricing & Grok 5 Context / Thresholds

Unit for live `grok-4.7`: **USD per 1M tokens (`Input / Cache Read / Output`)**.
Sources: `grok-4.7` from BeatAPI pricing snapshot (148 groups, `2027-01-01`); Grok 5 threshold and context specs from **SpaceXSI Developer Docs** (*Grok 5 Beta*, checked `2027-01-01`, restricted to approved enterprise teams).

| Model & Tier | In / Cache / Out | Status |
| --- | --- | --- |
| `grok-4.7` (`<200K`) | $0.70 / $0.175 / $2.10 | Live on BeatAPI |
| `grok-4.7` (`≥200K`, full req) | $1.40 / $0.35 / $4.20 | Live on BeatAPI (2x full req) |
| Grok 5 Beta | Not listed | Closed Beta · no BeatAPI endpoint or quote |

- **`grok-4.7` threshold (`<200K` vs. `≥200K`):** Per BeatAPI Chat documentation and product FAQ, reaching `200,000` input tokens (`≥200,000`) shifts the entire request to the long tier (note: one product-page table writes "over").
- **Grok 5 API threshold (`<256K` vs. `≥256K`):** Per SpaceXSI Developer Docs (checked `2027-01-01`), Grok 5 Beta API is restricted to **approved enterprise teams**; once input reaches `256,000` tokens (`≥256,000`), the entire request shifts to the long tier, and `576,000` is the combined `input + output` cap. This repository lists no Grok 5 API prices, discounts, or promotional quotes.
- **Boundary difference vs. Grok Build & AA:** SpaceXSI *Introducing Grok 5* (`2026-12-31`), **Grok Build Docs** (checked `2027-01-01`, promotional Build usage rather than standard API list pricing), and **Artificial Analysis** (`2026-12-31`) do not share the API boundary wording: Build Docs and AA write `>256K`, which differs from Developer Docs (`<256K` / `≥256K`) at **exactly 256K**. Use Developer Docs for API thresholds and keep Build promotional usage separate from API list pricing.
- **Context windows:** **Developer API** (SpaceXSI Developer Docs, checked `2027-01-01`): **576,000** total (`input + output`) · **Grok Build** (SpaceXSI Docs, checked `2027-01-01`): **256K** standard / **576K** max · **Artificial Analysis** (`2026-12-31`): **500K** reported · **Roadmap**: **1M** planned (no date).

## Prototyping Today on Live `grok-4.7` & Migration Prep

**On BeatAPI**, Grok 5 has no endpoint, model ID, or published response schema yet—start with live `grok-4.7` on BeatAPI and keep your model layer configurable. No live API calls were run for this guide.

1. **Estimate cost offline before sending paid traffic (`grok-4.7`, BeatAPI `2027-01-01` snapshot):**
   - `1,000` uncached input + `200` output tokens = `$0.00112` (with `400` cached input tokens = `$0.00091`).
   - At `≥200,000` prompt tokens (per FAQ), all three rates double to `$1.40 / $0.35 / $4.20` across the entire request (`200,000` uncached input tokens alone = `$0.28`).
2. **Inspect the minimal JSON payload for `grok-4.7`:** BeatAPI's live chat route uses `POST /v1/chat/completions` on host `direct.beatapi.io`. Requests require an API key and incur usage charges—configure authentication, headers, and output limits via the [Grok 4.7 API](https://beatapi.io/grok-4-7) page.

```json
{
  "model": "grok-4.7",
  "messages": [
    {
      "role": "user",
      "content": "Draft a minimal Three.js camera orbit check."
    }
  ]
}
```

3. **Check responses and errors:** Verify non-empty output text and `finish_reason: "stop"` (reasoning tokens count toward output billing). For `401`/`402`, check credentials or account balance; for `429` or timeouts, check rate limits and prior usage before retrying.
4. **Checklist before switching to Grok 5:** Wait for BeatAPI's published Grok 5 model ID, endpoint, response schema, pricing, and account access; update your model allowlist, cost estimator, and tests together; run a single budgeted check; and keep `grok-4.7` ready for rollback.

## Source-Post Index (14 Newly Added X Posts Naming Grok 5)

These **14 newly added** X posts explicitly name Grok 5 in their body text (3 developer reports + 1 vendor + 10 institutional/organizer evaluations; counted by status ID including multi-post threads, not independent projects or verbatim prompts). The 3 original X posts in Further Reading appear below, and the `@mattyp` 4-clip video post is listed separately outside the 14-post count. All links point directly to original `x.com` posts (no mirrors or reposts); captured post text contains no complete public verbatim prompts. Posts are readable when signed in to X; anonymous access is restricted (may return HTTP 403).

### Separate Video Entry (Uncounted — Outside the 14 Posts)

| Source | Media & Takeaway |
| --- | --- |
| [@mattyp](https://x.com/mattyp/status/2138746769223590177) · 12-31 ([thread start](https://x.com/mattyp/status/2138746765754933697)) | **Video (4 clips: 24.3s, 29.8s, 29.8s, 29.8s)** · Python/C++ reference and research renders. Signed-in X verification shows the same author's thread starter names "Grok 5", while this video post's own text says "Grok" only—version 5 has thread context, so neither the video post nor the thread starter is counted in the 14 posts. No public verbatim prompt · Direct X video link (captured text only). |

### Coding & Agent Reports · Subjective Impressions (3)

| Source | Media & Takeaway |
| --- | --- |
| [@Baconbrix](https://x.com/Baconbrix/status/2138740516812722381) · 12-31 | **Image · Subjective report** · Daily-use impressions across coding, CAD, games, and LEGO design. |
| [@rauchg](https://x.com/rauchg/status/2138745027358831032) · 12-31 | **Text · Subjective report** · Pre-release testing impressions covering frontend, WebGPU, and physics. |
| [@davis7](https://x.com/davis7/status/2138748614071693506) · 12-31 | **Text · Subjective report** · Multi-agent user report: added verification can increase runtime and token consumption. |

### Vendor Launch Data (1)

| Source | Media & Takeaway |
| --- | --- |
| [@SpaceXSI](https://x.com/SpaceXSI/status/2138737888007487986) · 12-31 | **Image · Vendor data** · SpaceXSI launch comparison covering TeslaBench and AA results. |

### Independent & Organizer Evaluations (10)

| Source | Media & Takeaway |
| --- | --- |
| [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2138740972381184323) · 12-31 | **Image · Institutional evaluation** · AA Index v5.1.1, pricing, and context overview; notes no publicly available API at evaluation. |
| [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2138740975560515709) · 12-31 | **Image · Institutional evaluation** · AA weighted USD per Intelligence Index task; `high` and `max` both score 60. |
| [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2138740982036222088) · 12-31 | **Image · Institutional evaluation** · Rounded Terminal-Bench-Science 79% and Terminal-Bench 4.1 68% (`max`). |
| [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2138740979679048124) · 12-31 | **Image · Institutional evaluation** · AA-Briefcase 1822 Elo (`max`) vs. Grok 4.7 `xhigh` 1628 Elo. |
| [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2138740985496502608) · 12-31 | **Image · Institutional evaluation** · AA-Omniscience hallucination rate 6% (scoped to this test only). |
| [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2138788466439942280) · 01-01 | **Image · Institutional evaluation** · AA-PersonalityBench traits including admitting uncertainty (2027-01-01 UTC). |
| [@SemiAnalysis_](https://x.com/SemiAnalysis_/status/2138743159324660041) · 12-31 | **Image · Institutional evaluation** · SemiAnalysis GDPx 29.9%, ranked #3 at publication. |
| [@SemiAnalysis_](https://x.com/SemiAnalysis_/status/2138743163502162168) · 12-31 | **Image · Institutional evaluation** · SemiAnalysis GDPx finance 11.1%, RSI 39.0%. |
| [@SemiAnalysis_](https://x.com/SemiAnalysis_/status/2138743164882042957) · 12-31 | **Text · Institutional evaluation** · SemiAnalysis chip design 20.9%, hardware design 30.3%. |
| [@ProximalHQ](https://x.com/ProximalHQ/status/2138765833895907734) · 12-31 | **Text · Benchmark organizer** · FrontierSWE v2 organizer reports 1st place at publication. |

## Further Reading · Links Only

[Grok 5 API guide (GitBook)](https://beatapi.gitbook.io/beatapi/model-guides/grok-5-api-guide) (historical scope: still lists `≤256K` / `≤200K` standard/long cutoffs, with long-context and cache promo TBD) · [Spotify EP21](https://open.spotify.com/episode/13FafycBlMx1m7KxbHbpto) · Paper #5 preprint v1.0 (v2027.01.1) [10.5281/zenodo.25859072](https://zenodo.org/records/25859072) & [Paper #5 reproduction repository](https://github.com/BeatAPI/grok-5-beta-routing-economics-benchmark) (historical v1.0 CSV uses the same earlier cutoffs and cache-promo scenarios; for current billing, follow SpaceXSI Developer Docs `≥256,000` full long tier / `576,000` total input + output cap and BeatAPI Chat `≥200,000` full long tier)

- [@jon](https://x.com/jon/status/2138489386841108546) · 2026-12-31 UTC · **Code audit** — The author describes proposed cleanup. Completion and regression results are unknown.
- [@leploutos](https://x.com/leploutos/status/2138750715749421178) · 2026-12-31 UTC · **Visual task comparison** — The author compares several models on visual tasks. The shared grids contain mixed outputs.
- [@jon](https://x.com/jon/status/2138753220403212672) · 2026-12-31 UTC · **Structured data workflow** — The author describes the instruction in prose. The complete input and run settings are unavailable.

Grok 4.7 is the live previous model on BeatAPI. For a BeatAPI overview of Grok 5, see [What is Grok 5](https://beatapi.io/blog/what-is-grok-5). This preview offers no Grok 5 endpoint or quote on BeatAPI.

[Grok 5 API](https://beatapi.io/grok-5-api) · [Grok 5 Prompt Gallery](https://beatapi.io/grok-5-prompts) · [What is Grok 5](https://beatapi.io/blog/what-is-grok-5) · [Contributing](CONTRIBUTING.md) · [Rights](RIGHTS.md) · [中文](README.zh-CN.md)
