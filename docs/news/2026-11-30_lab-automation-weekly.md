# Lab automation weekly, 30 Nov 2026

24 Nov – 30 Nov 2026 · 4 stories · 0 papers · 0 filtered out · 🎯 your field (DMPK/ADME) · ✅ verified · 🟡 partly verified · ⚪ unverified · ⏳ not yet checked · ⚠️ technical claim questionable · ⛔ technical claim unsupported

## TL;DR
- **Quiet Thanksgiving week**: no verified lab-automation news dated 23-30 Nov; this brief is a learning issue ([run log](https://github.com/bum94587/LabAutoNews/blob/claude/youthful-cerf-r4nhgj/data/runs/2026-11-30.json)).
- **PyLabRobot week**: KingFisher Flex driver, Biomek labware, OT-2 modules, Mantis now dispensing ([PR](https://github.com/PyLabRobot/pylabrobot/pull/1627)).
- **Learn: liquid-level sanity checks**: the STAR driver now refuses a surface found above the plate's top ([PR](https://github.com/PyLabRobot/pylabrobot/pull/1691)).
- **Learn: step-linked device logs**: thermocycler temperature traces now carry the run step they belong to ([PR](https://github.com/PyLabRobot/pylabrobot/pull/1683)).

## Stories

### 1. PyLabRobot week: KingFisher Flex driver, Biomek labware, OT-2 modules, Mantis dispensing
✅ · community · PyLabRobot, Thermo Fisher, Beckman Coulter · 28 Nov

Between 23 and 28 Nov PyLabRobot merged an experimental Thermo Fisher KingFisher Flex driver, Biomek 5 labware definitions and OT-2 temperature and magnetic modules. Formulatrix Mantis work reached priming and dispensing into wells. **Why:** Biomek labware and a KingFisher driver widen what one open Python stack can script; the bead-prep step common in bioanalysis is now reachable.

Sources: [PyLabRobot PR #1627: KingFisher Flex driver](https://github.com/PyLabRobot/pylabrobot/pull/1627) · [PyLabRobot PR #1639: Beckman Coulter Biomek labware](https://github.com/PyLabRobot/pylabrobot/pull/1639) · [PyLabRobot PR #1589: OT-2 modules](https://github.com/PyLabRobot/pylabrobot/pull/1589) · [+3 in Details](#details)

> **Rate:** _/5 · **Tags:** _ · `LAN-20261130-01`

### 2. Explainer: PyLabRobot's STAR now rejects impossible liquid-level readings
✅ · other · PyLabRobot, Hamilton · 24 Nov

During liquid-level detection the STAR driver compares each found surface with the container's modelled top. A surface more than 1 mm above it is refused with an error naming the channel and container. **Why:** Liquid-level sanity checks in the driver catch mis-seated plates before a wrong volume reaches a microsomal or plasma incubation.

Sources: [PyLabRobot PR #1691: STAR liquid surface above top refused](https://github.com/PyLabRobot/pylabrobot/pull/1691) · [STAR pipettes.py at d229ebe](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/pylabrobot/hamilton/star/driver/features/pipettes.py)

> **Rate:** _/5 · **Tags:** _ · `LAN-20261130-02`

### 3. Explainer: PyLabRobot runs KingFisher Flex bead protocols without BindIt running
✅ · other · PyLabRobot, Thermo Fisher · 25 Nov

The new driver reads protocols exported from Thermo Fisher's BindIt, binds their plates to PyLabRobot resources and streams the commands over USB HID. Hardware testing covers only the 96-well head with 96DW plates. **Why:** Magnetic-bead cleanup could now sit in a scripted, schedulable workflow; Python-controlled bioanalysis sample prep is plausible but unproven (speculation).

Sources: [PyLabRobot PR #1627: KingFisher Flex driver](https://github.com/PyLabRobot/pylabrobot/pull/1627) · [KingFisher Flex hello-world notebook](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/docs/user_guide/thermo_fisher/kingfisher/flex/hello-world.ipynb) · [KingFisher Flex CLI docs](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/docs/user_guide/thermo_fisher/kingfisher/cli.md) · [+1 in Details](#details)

> **Rate:** _/5 · **Tags:** _ · `LAN-20261130-03`

### 4. Explainer: PyLabRobot's thermocycler now logs temperature traces tied to each run step
✅ · other · PyLabRobot, Inheco · 24 Nov

The Inheco ODTC driver now publishes batches of temperature samples on PyLabRobot's opt-in EventBus, labelled with the running operation. Field names follow a shared event-schema registry across devices. **Why:** Consistent, step-linked device logs are the raw material for audit trails and for AI agents judging whether a run went right.

Sources: [PyLabRobot PR #1683: ODTC firmware fix and correlated thermal telemetry](https://github.com/PyLabRobot/pylabrobot/pull/1683) · [PyLabRobot Event Schema Registry](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/docs/contributor_guide/event-schemas.md)

> **Rate:** _/5 · **Tags:** _ · `LAN-20261130-04`

## Signals to watch (analysis)
- **Guards keep moving into drivers**: after last week's traverse guard, a liquid-surface check; the safety net under AI-written protocols is the driver (analysis) ([PR](https://github.com/PyLabRobot/pylabrobot/pull/1691)).
- **Missed last week**: MegaRobo raised ~$200M on 19 Nov for AI-run labs; China's lab-robotics funding is worth tracking (analysis) ([TNW](https://thenextweb.com/news/megarobo-200m-oman-investment-authority-ai-lab-experiments)).
- **Shared event vocabulary** is the quiet prerequisite for agents reading lab data across vendors (speculation) ([registry](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/docs/contributor_guide/event-schemas.md)).

## Filtered out

Screened out during research:

- [MegaRobo raises ~$200M for AI-run lab experiments](https://thenextweb.com/news/megarobo-200m-oman-investment-authority-ai-lab-experiments) [web]: 19 Nov, just outside window; missed last week
- [Peak Analysis and Automation rebrands as AventaBio](https://www.news-medical.net/news/20261117/Peak-Analysis-and-Automation-Rebrands-as-AventaBio-Expanding-Access-to-Adaptive-Lab-Automation-for-Life-Science-Organizations.aspx) [trade-press]: 17 Nov, outside window; missed last week
- [Leash Biosciences raises $11M for automated data lab](https://hitconsultant.net/2026/11/25/leash-biosciences-raises-11m-training-environments-scientific-ai) [web]: in window but no primary source found; site blocked
- [Evonik Self Driving Labs rolled out across Health Care](https://elements.evonik.com/en/articles/OnlineOnly/self-driving-lab.html) [web]: magazine feature; CPHI award was Oct; no new fact
- [Lab Innovations 2026 record attendance](https://www.news-medical.net/news/20261127/Records-broken-as-the-industry-comes-together-at-Lab-Innovations-2026.aspx) [trade-press]: event recap of 4-5 Nov show
- [Automated microbiology / IVD / AI-for-science market reports](https://www.globenewswire.com/news-release/2026/11/27/3411356/28124/en/global-automated-microbiology-market-to-reach-9-5-billion-by-2033-as-demand-for-rapid-diagnostics-accelerates.html) [wires]: paid market-report releases, no news
- [Sereact dual-arm returns handling for fashion](https://globenewswire.com/news-release/2026/11/30/3411665/0/en/sereact-ms-direct-and-bestsecret-start-live-operations-of-nvidia-powered-dual-arm-returns-handling-program-for-fashion.html) [wires]: logistics robotics, not lab
- [ASRock RBK-100 Robotics-in-a-Box](https://www.therobotreport.com/) [web]: general robotics dev kit, not lab-specific
- [OpenAI BioBasicsBench wet-lab benchmark](https://openai.com/index/measuring-how-ai-agents-handle-wet-lab-science/) [web]: 6 Nov, outside 14-day window
- [Embodied AI for Scientific Discovery review (arXiv 2611.04371)](https://arxiv.org/pdf/2611.04371) [research]: posting date unconfirmable; arXiv blocked
- [Robotic safety in self-driving laboratories (SLAS Technology)](https://www.sciencedirect.com/science/article/pii/S2472630326000774) [slas-technology]: screened out twice before; online Aug
- [Plasma protein binding method framework (J Pharm Sci, PMID 42309206)](https://pubmed.ncbi.nlm.nih.gov/42309206/) [pubmed]: date unconfirmable (PubMed blocked); not automation-focused
- [Automated scalable chemoproteomics workflow (PMID 42717654)](https://pubmed.ncbi.nlm.nih.gov/42717654/) [pubmed]: could not open; date and details unconfirmed
- [Tecan agentic AI in Introspect with NVIDIA](https://www.tecan.com/customer-news/tecan-accelerates-data-driven-lab-journey-with-agentic-ai-developments-powered-by-nvidia-2412) [tecan]: 24 Jun 2026, outside window
- [HighRes and Cenevo co-marketing partnership](https://www.selectscience.net/article/highres-and-cenevo-announce-co-marketing-partnership-to-accelerate-the-agentic-connected-lab) [trade-press]: Jul 2026, outside window
- [Benchling Automation launch](https://www.benchling.com/blog/benchling-automation-closing-the-lab-in-a-loop) [web]: May 2026, outside window
- [Foehn open-hardware scheduling hub (HardwareX)](https://www.sciencedirect.com/science/article/pii/S2468067226000088) [hardwarex]: Feb 2026, outside window
- [SLAS San Diego meet-up / Technology Idea Exchange / NexusXp call](https://www.slas.org/events-calendar/) [slas]: event listings already screened
- [labautomation.io job posts, cryo-tube engraving thread](https://labautomation.io/c/job-postings/10) [labautomation-io]: forum chatter, no news
- [PyLabRobot Mantis arm fixes, tube carrier, nested tip racks guide](https://github.com/PyLabRobot/pylabrobot/pull/1704) [pylabrobot]: folded into roll-up LAN-20261130-01

## Scope: sites and companies

What each site and company produced in this window. To add or remove one, fill in the **Scope** line at the very bottom; the next run applies it to `config/`.

| Site | Tier | Cadence | Checked via | Candidates | Stories |
|---|---|---|---|---:|---:|
| [Labautomation.io (community forum)](https://labautomation.io) | core | daily | site-search | 3 | 0 |
| [PyLabRobot (open-source lab automation library)](https://github.com/PyLabRobot/pylabrobot) | core | daily | feed | 24 | 4 |
| [SLAS (Society for Laboratory Automation and Screening)](https://www.slas.org/news-highlights/news-center/) | core | daily | site-search | 3 | 0 |
| [LRIG (Laboratory Robotics Interest Group) and chapters](https://www.lrig.org) | core | daily | site-search | 1 | 0 |
| [ELRIG (European Laboratory Research & Innovation Group)](https://www.elrig.org) | core | daily | site-search | 1 | 0 |
| [Hamilton Company (Robotics / liquid handling)](https://www.hamiltoncompany.com/automated-liquid-handling) | core | daily | site-search | 1 | 0 |
| [Tecan (lab automation)](https://www.tecan.com/news-archive) | core | daily | site-search | 1 | 0 |
| [Agilent (automation & liquid handling only)](https://www.agilent.com/en/product/automated-liquid-handling) | core | daily | site-search | 1 | 0 |
| [Beckman Coulter (Life Sciences automation + clinical lab automation)](https://www.beckman.com/news) | core | daily | site-search | 1 | 0 |
| [SLAS Discovery (journal)](https://www.sciencedirect.com/journal/slas-discovery) | core | weekly | site-search | 0 | 0 |
| [SLAS Technology (journal)](https://www.sciencedirect.com/journal/slas-technology) | core | weekly | site-search | 2 | 0 |
| [HardwareX (journal, open hardware)](https://www.sciencedirect.com/journal/hardwarex) | core | weekly | site-search | 1 | 0 |
| [PubMed (DMPK/ADME automation first, then pharma/biotech lab automation)](https://pubmed.ncbi.nlm.nih.gov/) | core | weekly | site-search | 2 | 0 |
| Lab trade press | secondary | daily | site-search | 8 | 0 |
| [LinkedIn (posts and articles, via search only)](https://www.linkedin.com/feed/hashtag/labautomation/) | secondary | daily | site-search | 1 | 0 |
| Press-release wires | secondary | daily | site-search | 2 | 0 |
| Preprints and other journals | secondary | weekly | site-search | 2 | 0 |

**Companies watched** (stories this window):

- Core vendors: Hamilton 1 · Tecan 0 · Agilent 0 · Beckman Coulter 1
- Incumbents: Thermo Fisher 2 · Revvity 0 · Molecular Devices 0 · Eppendorf 0 · Sartorius 0 · Roche Diagnostics 0 · Siemens Healthineers 0 · Abbott 0 · Waters 0 · SPT Labtech 0 · Formulatrix 1 · Analytik Jena 0 · Gilson 0 · INTEGRA Biosciences 0
- Open source: PyLabRobot 4
- Growth: Opentrons 1 · Automata 0 · Biosero 0 · HighRes Biosolutions 0 · Synthace 0 · Benchling 0 · Emerald Cloud Lab 0 · Ginkgo Bioworks 0 · Cellares 0 · Retisoft 0 · Unchained Labs 0
- AI-native: Lila Sciences 0 · Periodic Labs 0 · Chemify 0 · Radical AI 0 · Medra 0 · Trilobio 0 · FutureHouse 0 · Arctoris 0 · Recursion 0

**In the news, not on the watchlist** (add?): Inheco

## Details <a id="details"></a>

**1. PyLabRobot week: KingFisher Flex driver, Biomek labware, OT-2 modules, Mantis dispensing** (`LAN-20261130-01`, liquid-handling, published 2026-11-28)
- KingFisher Flex driver merged 25 Nov (#1627); runs BindIt .bdz exports over USB HID [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1627)
- Beckman Coulter Biomek labware transcribed from Biomek 5 tip and labware classes, 24 Nov (#1639) [[2]](https://github.com/PyLabRobot/pylabrobot/pull/1639)
- OT-2 Temperature Module and Magnetic Module, GEN1 and GEN2, 23 Nov (#1589) [[3]](https://github.com/PyLabRobot/pylabrobot/pull/1589)
- Mantis pump: dispense into wells on v4 and v3 hardware, 28 Nov (#1704); priming and reagent recovery (#1692, #1703) [[4]](https://github.com/PyLabRobot/pylabrobot/pull/1704)
- Inheco ODTC firmware compatibility fix plus thermal telemetry, 24 Nov (#1683) [[5]](https://github.com/PyLabRobot/pylabrobot/pull/1683)
- STAR pipettes now refuse a liquid surface found >1 mm above its container's top (#1691) [[6]](https://github.com/PyLabRobot/pylabrobot/pull/1691)
- Verifier: facts verified, science sound. git log on main confirms each merge and date: #1589 (23 Nov), #1683, #1639 and #1691 (24 Nov), #1627 (25 Nov), #1692 (26 Nov), #1703 (27 Nov) and #1704 (28 Nov), all inside the 23-30 Nov window. Commit text confirms BindIt .bdz exports over USB HID, Biomek 5 tip and labware classes, OT-2 modules GEN1/GEN2, Mantis prime/recover/dispense on v3 and v4, and the STAR 1 mm guard. The KingFisher Flex driver is labelled experimental and was hardware-tested only with the 96DW head. The Mantis dispense tests replay captured frames rather than a reported hardware run.
- Sources: [1] [PyLabRobot PR #1627: KingFisher Flex driver](https://github.com/PyLabRobot/pylabrobot/pull/1627) (primary) · [2] [PyLabRobot PR #1639: Beckman Coulter Biomek labware](https://github.com/PyLabRobot/pylabrobot/pull/1639) (primary) · [3] [PyLabRobot PR #1589: OT-2 modules](https://github.com/PyLabRobot/pylabrobot/pull/1589) (primary) · [4] [PyLabRobot PR #1704: Mantis pump dispense](https://github.com/PyLabRobot/pylabrobot/pull/1704) (primary) · [5] [PyLabRobot PR #1683: ODTC telemetry](https://github.com/PyLabRobot/pylabrobot/pull/1683) (primary) · [6] [PyLabRobot PR #1691: STAR liquid surface guard](https://github.com/PyLabRobot/pylabrobot/pull/1691) (primary)

**2. Explainer: PyLabRobot's STAR now rejects impossible liquid-level readings** (`LAN-20261130-02`, liquid-handling, published 2026-11-24)
- New setting surface_limit_above_top = 1.0 mm, described in code as 'the seating error of a plate, no more' [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1691)
- Container tops are read from the deck model; with no deck the search raises RuntimeError [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1691)
- Error text: such a surface 'cannot be a liquid surface in this container'; every offending channel in the round is listed [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1691)
- Mirrors the existing search_limit_below_cavity_bottom of 1.0 mm, so detection is bounded above and below [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1691)
- Commit co-authored by an AI coding assistant (Claude Opus 5.5) per its trailer [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1691)
- Typical cause (analysis): a plate seated higher than modelled or a wrong labware definition, which would otherwise skew aspirated volumes [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1691)
- Verifier: facts verified, science sound. The #1691 diff (1e77ab1, 24 Nov) adds surface_limit_above_top = 1.0 with the comment 'the seating error of a plate, no more'. Container tops are read from the deck, and with no deck it raises RuntimeError. The error says 'cannot be a liquid surface in this container' and joins every offending channel. It mirrors search_limit_below_cavity_bottom = 1.0, carries a Claude Opus 5.5 trailer, and is unchanged at d229ebe. The volume-skew rationale is correctly labelled as analysis; it is a simple, plausible sanity bound on capacitive/pressure LLD.
- Sources: [1] [PyLabRobot PR #1691: STAR liquid surface above top refused](https://github.com/PyLabRobot/pylabrobot/pull/1691) (primary) · [2] [STAR pipettes.py at d229ebe](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/pylabrobot/hamilton/star/driver/features/pipettes.py) (primary)

**3. Explainer: PyLabRobot runs KingFisher Flex bead protocols without BindIt running** (`LAN-20261130-03`, liquid-handling, published 2026-11-25)
- Docs: 'BindIt does not need to be running during execution'; BindIt must be closed before PLR connects [[2]](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/docs/user_guide/thermo_fisher/kingfisher/flex/hello-world.ipynb)
- Tested on firmware 1.01.0 and macOS; mixing, bead collection/release, drying, 37 C heating, pauses and loops tested [[2]](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/docs/user_guide/thermo_fisher/kingfisher/flex/hello-world.ipynb)
- 24-well head and other formats untested; driver labelled experimental; command completion does not verify tip-comb attachment [[2]](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/docs/user_guide/thermo_fisher/kingfisher/flex/hello-world.ipynb)
- CLI 'plr dev kingfisher-flex bdz audit' checks .bdz files for compatibility without touching hardware [[3]](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/docs/user_guide/thermo_fisher/kingfisher/cli.md)
- Plate handoffs to a robot arm remain 'application-owned'; a ManualOperator handler confirms human loading steps [[2]](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/docs/user_guide/thermo_fisher/kingfisher/flex/hello-world.ipynb)
- USB vendor ID 0x0AB6; Flex product ID 0x02C7, Presto 0x02C9 [[4]](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/docs/user_guide/thermo_fisher/kingfisher/installation.md)
- Verifier: facts verified, science sound. The hello-world notebook in fc4d3a9 (#1627, 25 Nov) says 'BindIt does not need to be running' and was tested only on the 96DW head with firmware 1.01.0 on macOS. It lists the tested operations and the untested 24-well head, calls the driver experimental, warns that tip-comb attachment is not verified, and says robotic transfers are 'application-owned'. cli.md documents 'bdz audit', and installation.md gives VID 0x0AB6 and PIDs 0x02C7 (Flex) and 0x02C9 (Presto). The docs are candid about limits, and the bioanalysis use is correctly marked as speculation.
- Sources: [1] [PyLabRobot PR #1627: KingFisher Flex driver](https://github.com/PyLabRobot/pylabrobot/pull/1627) (primary) · [2] [KingFisher Flex hello-world notebook](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/docs/user_guide/thermo_fisher/kingfisher/flex/hello-world.ipynb) (primary) · [3] [KingFisher Flex CLI docs](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/docs/user_guide/thermo_fisher/kingfisher/cli.md) (primary) · [4] [KingFisher installation docs](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/docs/user_guide/thermo_fisher/kingfisher/installation.md) (primary)

**4. Explainer: PyLabRobot's thermocycler now logs temperature traces tied to each run step** (`LAN-20261130-04`, software-orchestration, published 2026-11-24)
- Event 'thermocycler.temperature_samples' carries elapsed time, target, current and lid temperature per sample [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1683)
- Change also fixes ODTC firmware compatibility; about 1,030 lines added, 141 removed across 11 files [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1683)
- Registry fixes canonical names (e.g. target_temperature vs current_temperature, volume, duration) and forbids aliases like 'volume_ul' [[2]](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/docs/contributor_guide/event-schemas.md)
- Operations log started/completed/failed records sharing an operation_id; failures keep error type and message [[2]](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/docs/contributor_guide/event-schemas.md)
- EventBus was added as opt-in in Aug 2026 (#1198) and its schemas formalised in #1210 [[2]](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/docs/contributor_guide/event-schemas.md)
- Verifier: facts verified, science sound. Commit 4af602d (#1683, 24 Nov) changes 11 files (+1030/-141). odtc.py emits 'thermocycler.temperature_samples' with elapsed, target, current and lid temperature. event-schemas.md defines the canonical vocabulary (it forbids 'volume_ul'), started/completed/failed records sharing operation_id, and error_type/error_message on failure. The dates of #1198 (15 Aug) and #1210 (19 Aug) come from git log, not from the cited registry page.
- Sources: [1] [PyLabRobot PR #1683: ODTC firmware fix and correlated thermal telemetry](https://github.com/PyLabRobot/pylabrobot/pull/1683) (primary) · [2] [PyLabRobot Event Schema Registry](https://github.com/PyLabRobot/pylabrobot/blob/d229ebe/docs/contributor_guide/event-schemas.md) (primary)

## Feedback

> **Brief:** _/5 · **Missed:** _ · **Notes:** _ · `LAN-W20261130`

> **Scope:** Add: _ · Remove: _ · `LAN-S20261130`

Rate stories 1-5 (5 = must-know) and tag freely (`must-know`, `useful`, `meh`, `off-topic`, `wrong`, `unsound`, `hype`, `stale`, `dup`, `shallow`, `great`, `more`, `less`). **Missed**: anything this brief should have had. **Scope**: sites, companies or topics to add or remove, e.g. `Add: Opentrons blog, Automata · Remove: Telescope Innovations`.
