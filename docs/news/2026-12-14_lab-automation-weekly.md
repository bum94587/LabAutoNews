# Lab automation weekly, 14 Dec 2026

8 Dec – 14 Dec 2026 · 3 stories · 0 papers · 1 filtered out · 🎯 your field (DMPK/ADME) · ✅ verified · 🟡 partly verified · ⚪ unverified · ⏳ not yet checked · ⚠️ technical claim questionable · ⛔ technical claim unsupported

## TL;DR
- **Quiet news week** (London Bio-Innovation Week, no vendor automation launches found); PyLabRobot merged 21 changes, explained below ([commits](https://github.com/PyLabRobot/pylabrobot/commits/main)).
- **PyLabRobot's Hamilton STAR driver now enforces custom pressure-curve (TADM) limits**, aborting pipetting steps outside the band ([PR](https://github.com/PyLabRobot/pylabrobot/pull/1717)).
- **Learn**: a new PyLabRobot guide explains why running steps concurrently is not the same as scheduling them safely ([PR](https://github.com/PyLabRobot/pylabrobot/pull/1710)).

## Stories

### 1. 🎯 Explainer: how PyLabRobot enforces STAR pressure-curve (TADM) limits on pipetting
🟡 · community · PyLabRobot, Hamilton · 8 Dec

TADM records the pressure inside each channel during every aspirate and dispense and compares it with a stored band of limit curves. PyLabRobot can now load such bands, start monitoring per channel, and keep all or only failing curves. **Why:** PyLabRobot could already record STAR curves (since September); now it can enforce custom limit bands, objective per-well evidence for plasma or microsome transfers.

Sources: [PyLabRobot PR #1717: Expose TADM and pressure limit curve enforcement on single-channel pipettes](https://github.com/PyLabRobot/pylabrobot/pull/1717) · [PyLabRobot commit 036c607c](https://github.com/PyLabRobot/pylabrobot/commit/036c607c52fff2c1ba1626fa400022146adc10cf)

> **Rate:** _/5 · **Tags:** _ · `LAN-20261214-02`

### 2. PyLabRobot week: STAR TADM pressure checks, pre-move refusals, KingFisher progress events
🟡 · community · PyLabRobot, Hamilton, Thermo Fisher · 14 Dec

PyLabRobot merged 21 changes from 8 to 14 December. The Hamilton STAR driver can now load TADM pressure limit curves and monitor several channels at once, and refuses unsupported aspirate/dispense settings before moving. **Why:** Most work is safety and data plumbing on Hamilton STAR, a widely used liquid handler in ADME labs: checks before motion, and pressure evidence per pipetting step.

Sources: [PyLabRobot PR #1717: Expose TADM and pressure limit curve enforcement](https://github.com/PyLabRobot/pylabrobot/pull/1717) · [PyLabRobot PR #1759: aspirate and dispense refuse settings the firmware does not take](https://github.com/PyLabRobot/pylabrobot/pull/1759) · [PyLabRobot PR #1727: EventBus progress reporting for KingFisher Flex](https://github.com/PyLabRobot/pylabrobot/pull/1727) · [+4 in Details](#details)

> **Rate:** _/5 · **Tags:** _ · `LAN-20261214-01`

### 3. Explainer: PyLabRobot's new guide says concurrency is not a scheduler
🟡 · community · PyLabRobot · 10 Dec

A new PyLabRobot docs page shows how Python asyncio can set up several devices at once, or open an Inheco SCILA drawer while a STAR gripper picks up a plate. It warns that concurrency picks no safe movement order and that commands to one device must be awaited in turn. **Why:** Exactly the boundary AI agents driving robots will hit: code can overlap steps, but safe ordering still needs a scheduler and interlocks someone designed.

Sources: [PyLabRobot PR #1710: docs: add asyncio concurrency examples](https://github.com/PyLabRobot/pylabrobot/pull/1710) · [PyLabRobot docs: Concurrent device operations](https://github.com/PyLabRobot/pylabrobot/blob/ba9c375f/docs/user_guide/machine-agnostic-features/asyncio.md) · [PyLabRobot PR #1728: asyncio example waits for the drawer](https://github.com/PyLabRobot/pylabrobot/pull/1728)

> **Rate:** _/5 · **Tags:** _ · `LAN-20261214-03`

## Signals to watch (analysis)
- **Evidence per well**: pressure curves give each pipetting step an audit record; agent-run labs will likely need this before regulated use (speculation) ([PR](https://github.com/PyLabRobot/pylabrobot/pull/1717)).
- **Safety stays in code, not prompts**: STAR now refuses unsupported settings before any motion, the kind of check an AI agent cannot talk past (analysis) ([PR](https://github.com/PyLabRobot/pylabrobot/pull/1759)).

## Filtered out

Found but not shown as stories:

- **Preprint: 384-channel SPR imaging platform ranks AI-designed binders** (drop, facts partial): posted 28-29 Nov, before the 14-day literature window (verifier); authors unconfirmed [Rapid Validation of AI-designed Drugs via 384-channel Parallel Kinetic Analysis in an Autonomous Laboratory (bioRxiv)](https://doi.org/10.64898/2026.11.28.769932)

Screened out during research:

- [Tecan agentic control with NVIDIA OpenShell (BioProcess/Pharmaceutical Online reposts)](https://www.pharmaceuticalonline.com/doc/tecan-advances-secure-agentic-control-of-lab-automation-with-nvidia-openshell-0001) [tecan]: duplicate of LAN-20261207-01
- [SLAS-ELRIG Meet-Up / London Bio-Innovation Week (7-11 Dec)](https://elrig.org/leading-life-science-organisations-collaborate-for-second-london-bio-innovation-week/) [elrig]: event listing, no news; screened before
- [Lab Automation in Drug Discovery market report (TBRC via EIN Presswire, 10 Dec)](https://www.einnews.com/pr_news/959995137/lab-automation-in-drug-discovery-market-report-details-key-segments-regional-developments-and-leading-competitors) [wires]: paid market-report pitch, no news
- [NVIDIA and Lilly co-innovation AI lab](https://nvidianews.nvidia.com/news/nvidia-and-lilly-announce-co-innovation-lab-to-reinvent-drug-discovery-in-the-age-of-ai) [web]: date unclear (search said 1 Dec); outside 7-day window either way
- [Lab Automation Funding Tracker (NewMarketPitch, updated 1 Dec)](https://newmarketpitch.com/blogs/news/lab-automation-list-deals) [web]: aggregator tracker, outside window, no primary news
- [AI Agents for Biochemical Discovery review (ChemRxiv)](https://chemrxiv.org/doi/pdf/10.26434/chemrxiv.15012856/v1) [preprints]: posted 26 Nov, outside 14 days
- [Toward fully autonomous closed-loop molecular discovery (JAK, ChemRxiv)](https://chemrxiv.org/doi/pdf/10.26434/chemrxiv-2026-q7xdt) [preprints]: posted Jan 2026
- [Carterra HT-SPR validation of AI-designed proteins (Technology Networks)](https://www.technologynetworks.com/tn/product-news/ai-designed-proteins-pass-large-scale-lab-validation-415953) [trade-press]: date unconfirmed; vendor PR, not in window
- [Opentrons $40M raise (SiliconANGLE)](https://siliconangle.com/2026/10/29/science-robotics-startup-opentrons-raises-40m-to-standardize-laboratory-automation/) [web]: 29 Oct, outside window
- [Automata Series C, ChemLex, Atinary Boston, Chemspeed/SciY SDL, UniteLabs](https://www.businesswire.com/news/home/20260129548625/en) [web]: 2025-early 2026, outside window
- [PyLabRobot minor PRs (#1718 cw padding, #1706 lobind tubes, #1762 exports, #1628/#1728 docs, STAR default-speed refactors #1758/#1763/#1764)](https://github.com/PyLabRobot/pylabrobot/pull/1764) [pylabrobot]: folded into roll-up, not separate items

## Scope: sites and companies

What each site and company produced in this window. To add or remove one, fill in the **Scope** line at the very bottom; the next run applies it to `config/`.

| Site | Tier | Cadence | Checked via | Candidates | Stories |
|---|---|---|---|---:|---:|
| [Labautomation.io (community forum)](https://labautomation.io) | core | daily | site-search | 0 | 0 |
| [PyLabRobot (open-source lab automation library)](https://github.com/PyLabRobot/pylabrobot) | core | daily | feed | 21 | 3 |
| [SLAS (Society for Laboratory Automation and Screening)](https://www.slas.org/news-highlights/news-center/) | core | daily | site-search | 2 | 0 |
| [LRIG (Laboratory Robotics Interest Group) and chapters](https://www.lrig.org) | core | daily | site-search | 0 | 0 |
| [ELRIG (European Laboratory Research & Innovation Group)](https://www.elrig.org) | core | daily | site-search | 2 | 0 |
| [Hamilton Company (Robotics / liquid handling)](https://www.hamiltoncompany.com/automated-liquid-handling) | core | daily | site-search | 0 | 0 |
| [Tecan (lab automation)](https://www.tecan.com/news-archive) | core | daily | site-search | 1 | 0 |
| [Agilent (automation & liquid handling only)](https://www.agilent.com/en/product/automated-liquid-handling) | core | daily | site-search | 1 | 0 |
| [Beckman Coulter (Life Sciences automation + clinical lab automation)](https://www.beckman.com/news) | core | daily | site-search | 0 | 0 |
| [SLAS Discovery (journal)](https://www.sciencedirect.com/journal/slas-discovery) | core | weekly | site-search | 0 | 0 |
| [SLAS Technology (journal)](https://www.sciencedirect.com/journal/slas-technology) | core | weekly | site-search | 1 | 0 |
| [HardwareX (journal, open hardware)](https://www.sciencedirect.com/journal/hardwarex) | core | weekly | site-search | 0 | 0 |
| [PubMed (DMPK/ADME automation first, then pharma/biotech lab automation)](https://pubmed.ncbi.nlm.nih.gov/) | core | weekly | site-search | 0 | 0 |
| Lab trade press | secondary | daily | site-search | 5 | 0 |
| [LinkedIn (posts and articles, via search only)](https://www.linkedin.com/feed/hashtag/labautomation/) | secondary | daily | **not checked** | 0 | 0 |
| Press-release wires | secondary | daily | site-search | 4 | 0 |
| Preprints and other journals | secondary | weekly | **not checked** | 0 | 0 |

**Companies watched** (stories this window):

- Core vendors: Hamilton 2 · Tecan 1 · Agilent 0 · Beckman Coulter 0
- Incumbents: Thermo Fisher 1 · Revvity 0 · Molecular Devices 0 · Eppendorf 0 · Sartorius 0 · Roche Diagnostics 0 · Siemens Healthineers 0 · Abbott 0 · Waters 0 · SPT Labtech 0 · Formulatrix 0 · Analytik Jena 0 · Gilson 0 · INTEGRA Biosciences 0
- Open source: PyLabRobot 3
- Growth: Opentrons 0 · Automata 0 · Biosero 0 · HighRes Biosolutions 0 · Synthace 0 · Benchling 0 · Emerald Cloud Lab 0 · Ginkgo Bioworks 0 · Cellares 0 · Retisoft 0 · Unchained Labs 0
- AI-native: Lila Sciences 0 · Periodic Labs 0 · Chemify 0 · Radical AI 0 · Medra 0 · Trilobio 0 · FutureHouse 0 · Arctoris 0 · Recursion 0

## Details <a id="details"></a>

**1. Explainer: how PyLabRobot enforces STAR pressure-curve (TADM) limits on pipetting** (`LAN-20261214-02`, dmpk-adme, published 2026-12-08)
- set_tadm_limit_curves writes a named band: 1-2999 points, sample index 0-4999, lower/upper edges in Pa within ±9999 [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1717)
- With monitoring on, a pressure below the band aborts the step with firmware error 82, above it with error 83 [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1717)
- Storage levels: none, errors_only or all curves, kept in a per-channel FIFO that gives the oldest curve first [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1717)
- TADM mode must be on before tip pick-up, because the aspirate's pressure reference is set there [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1717)
- Limit curve index 0 is a default curve that never trips; sensors should be auto-adjusted first, or curves come out flat [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1717)
- Commands go to all channels in parallel; old single-channel methods are deprecated, removal planned January 2027 [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1717)
- The PR's code was co-authored with an AI coding assistant, per the commit trailer [[2]](https://github.com/PyLabRobot/pylabrobot/commit/036c607c52fff2c1ba1626fa400022146adc10cf)
- Verifier: facts partial, science sound. Every claim matches pipettes.py at 036c607c: 1-2999 points, indices 0-4999, +/-9999 Pa, errors 82/83, the three storage levels, the oldest-first FIFO, mode on before tip pick-up, index 0 never trips, sensor auto-adjust, asyncio.gather across channels, January 2027 removal, and the Claude co-author trailer. But why_it_matters is wrong: STAR curve recording and readback were already in PyLabRobot from #1344 (25 Sep). What is new is loading limit bands and multi-channel commands. Error codes come from docstrings and mocked tests, not a hardware run.
- Sources: [1] [PyLabRobot PR #1717: Expose TADM and pressure limit curve enforcement on single-channel pipettes](https://github.com/PyLabRobot/pylabrobot/pull/1717) (primary) · [2] [PyLabRobot commit 036c607c](https://github.com/PyLabRobot/pylabrobot/commit/036c607c52fff2c1ba1626fa400022146adc10cf) (primary)

**2. PyLabRobot week: STAR TADM pressure checks, pre-move refusals, KingFisher progress events** (`LAN-20261214-01`, liquid-handling, published 2026-12-14)
- #1717 (8 Dec): STAR single channels gain TADM limit curves and multi-channel monitoring; curve recording and readback existed since #1344 (Sept) [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1717)
- #1759 (13 Dec): STAR aspirate and dispense refuse settings the firmware does not take, before anything moves [[2]](https://github.com/PyLabRobot/pylabrobot/pull/1759)
- #1727 (10 Dec): EventBus progress reporting for KingFisher Flex protocols [[3]](https://github.com/PyLabRobot/pylabrobot/pull/1727)
- #1476 (14 Dec): Container gains nominal_volume, the rated working volume, distinct from physical max_volume [[4]](https://github.com/PyLabRobot/pylabrobot/pull/1476)
- #1710 (10 Dec): new docs page on running device operations concurrently with asyncio [[5]](https://github.com/PyLabRobot/pylabrobot/pull/1710)
- #1712, #1715 (13 Dec): Tecan EVO fixes: LiHa back-offset direction, and decks reload from JSON [[6]](https://github.com/PyLabRobot/pylabrobot/pull/1715)
- Count of 21 merged PRs is from the repository git log, 2026-12-08 to 2026-12-14 [[7]](https://github.com/PyLabRobot/pylabrobot/commits/main)
- Verifier: facts partial, science sound. Local git log confirms 21 merged commits 8-14 Dec and every cited PR, title and date except #1710, merged 10 Dec UTC (the 11 Dec is the author's +0800 timestamp). The summary overstates #1717: STAR TADM curve recording and readback already existed since #1344 (25 Sep); #1717 added limit-curve loading, multi-channel parallel TADM commands and TADM parameters on aspirate/dispense. The pre-motion refusal is shown in mocked tests, not on hardware.
- Sources: [1] [PyLabRobot PR #1717: Expose TADM and pressure limit curve enforcement](https://github.com/PyLabRobot/pylabrobot/pull/1717) (primary) · [2] [PyLabRobot PR #1759: aspirate and dispense refuse settings the firmware does not take](https://github.com/PyLabRobot/pylabrobot/pull/1759) (primary) · [3] [PyLabRobot PR #1727: EventBus progress reporting for KingFisher Flex](https://github.com/PyLabRobot/pylabrobot/pull/1727) (primary) · [4] [PyLabRobot PR #1476: Container nominal_volume](https://github.com/PyLabRobot/pylabrobot/pull/1476) (primary) · [5] [PyLabRobot PR #1710: asyncio concurrency examples](https://github.com/PyLabRobot/pylabrobot/pull/1710) (primary) · [6] [PyLabRobot PR #1715: load Tecan decks back from JSON](https://github.com/PyLabRobot/pylabrobot/pull/1715) (primary) · [7] [PyLabRobot commit history (main)](https://github.com/PyLabRobot/pylabrobot/commits/main) (primary)

**3. Explainer: PyLabRobot's new guide says concurrency is not a scheduler** (`LAN-20261214-03`, software-orchestration, published 2026-12-10)
- Examples use asyncio.gather to set up and stop devices together, with return_exceptions=True so one failing stop does not block the others [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1710)
- Overlap commands to different devices only; two commands to the same STAR share one connection (revised by #1728, 12 Dec) [[3]](https://github.com/PyLabRobot/pylabrobot/pull/1728)
- Cancelling a Python task does not necessarily stop a device that already received a command [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1710)
- #1728 (12 Dec) rewrote the example around a STAR plus SCILA drawer [[3]](https://github.com/PyLabRobot/pylabrobot/pull/1728)
- Verifier: facts partial, science sound. All four claims match asyncio.md as added in ba9c375f, which was merged 10 Dec UTC, not 11 Dec. Two days later #1728 (d7fee9d6, 12 Dec) rewrote the page. The incubator-door example became a STAR gripper plus SCILA drawer example, the 'unawaited tasks fail silently' line was removed, and the serial-link warning now says to overlap commands only across different devices. The current page still keeps the not-a-scheduler, interlock and cancellation points.
- Sources: [1] [PyLabRobot PR #1710: docs: add asyncio concurrency examples](https://github.com/PyLabRobot/pylabrobot/pull/1710) (primary) · [2] [PyLabRobot docs: Concurrent device operations](https://github.com/PyLabRobot/pylabrobot/blob/ba9c375f/docs/user_guide/machine-agnostic-features/asyncio.md) (primary) · [3] [PyLabRobot PR #1728: asyncio example waits for the drawer](https://github.com/PyLabRobot/pylabrobot/pull/1728) (primary)

## Feedback

> **Brief:** _/5 · **Missed:** _ · **Notes:** _ · `LAN-W20261214`

> **Scope:** Add: _ · Remove: _ · `LAN-S20261214`

Rate stories 1-5 (5 = must-know) and tag freely (`must-know`, `useful`, `meh`, `off-topic`, `wrong`, `unsound`, `hype`, `stale`, `dup`, `shallow`, `great`, `more`, `less`). **Missed**: anything this brief should have had. **Scope**: sites, companies or topics to add or remove, e.g. `Add: Opentrons blog, Automata · Remove: Telescope Innovations`.
