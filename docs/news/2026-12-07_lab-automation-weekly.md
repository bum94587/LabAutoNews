# Lab automation weekly, 7 Dec 2026

1 Dec – 7 Dec 2026 · 5 stories · 0 papers · 1 filtered out · 🎯 your field (DMPK/ADME) · ✅ verified · 🟡 partly verified · ⚪ unverified · ⏳ not yet checked · ⚠️ technical claim questionable · ⛔ technical claim unsupported

## TL;DR
- **Tecan lets AI agents drive its automation** inside NVIDIA's OpenShell sandbox, which keeps credentials away from the agent and logs every access ([News-Medical](https://www.news-medical.net/news/20261202/Tecan-advances-secure-agentic-control-of-lab-automation-with-NVIDIA-OpenShell.aspx)).
- **Novo Nordisk opens a $250M Waltham site** with what it calls a 24/7 autonomous "Lab of the Future" ([release](https://www.prnewswire.com/news-releases/novo-opens-state-of-the-art-ai-lab-and-launches-global-incubator-program-302954682.html)).
- **PyLabRobot week**: Formulatrix Mantis now swaps chips from LC3 carousels, read by RFID ([PR](https://github.com/PyLabRobot/pylabrobot/pull/1689)).
- **Learn**: how an agent sandbox and a driver interlock each stop a robot doing the wrong thing ([OpenShell](https://github.com/ai-openshell/openshell/blob/46b354e/README.md)).

## Stories

### 1. Novo Nordisk opens $250M Waltham site with what it calls a 24/7 autonomous lab
✅⚠️ · other · Novo Nordisk · 2 Dec

Novo Nordisk opened a $250 million, 200,000 sq ft R&D facility in Waltham, Massachusetts, whose 'Lab of the Future' combines robotics, automation, machine learning and AI. It also launched Novo Horizon, a global incubator whose first site is Waltham. **Why:** Another top-ten pharma building in-house round-the-clock automation; worth watching whether ADME/PK assays sit inside the loop or stay in separate DMPK groups (speculation).

Sources: [Novo press release (PR Newswire)](https://www.prnewswire.com/news-releases/novo-opens-state-of-the-art-ai-lab-and-launches-global-incubator-program-302954682.html) · [Fierce Biotech](https://www.fiercebiotech.com/biotech/novo-opens-250m-ai-focused-rd-facility-alongside-incubator-program) · [pharmaphorum](https://pharmaphorum.com/news/novo-opens-250m-ai-lab-massachusetts)

> **Rate:** _/5 · **Tags:** _ · `LAN-20261207-02`

### 2. Tecan runs AI agents on its automation inside NVIDIA's OpenShell sandbox
🟡⚠️ · product · Tecan, NVIDIA · 1 Dec

Tecan announced agentic control of its lab automation, with agents planning, simulating and running protocols while NVIDIA's open-source OpenShell runtime confines them. OpenShell holds lab-system credentials, limits outbound connections to approved destinations and logs every access request. **Why:** A core vendor puts a security boundary, not just an API, between an LLM agent and a liquid handler; auditability is what regulated DMPK labs will ask for.

Sources: [News-Medical: Tecan press release repost](https://www.news-medical.net/news/20261202/Tecan-advances-secure-agentic-control-of-lab-automation-with-NVIDIA-OpenShell.aspx) · [Zenopa: Tecan adds NVIDIA OpenShell agentic control](https://zenopa.com/us/news/tecan-adds-nvidia-openshell-agentic-control-to-lab-automation) · [Tecan: agentic AI in Introspect (June 2026)](https://www.tecan.com/customer-news/tecan-accelerates-data-driven-lab-journey-with-agentic-ai-developments-powered-by-nvidia-2412?hsLang=en) · [+1 in Details](#details)

> **Rate:** _/5 · **Tags:** _ · `LAN-20261207-01`

### 3. Explainer: how OpenShell fences in an AI agent that drives lab instruments
🟡 · other · NVIDIA, Tecan · 7 Dec

OpenShell, NVIDIA's runtime behind Tecan's agent work, runs each agent in a kernel-confined sandbox where every network connection passes a policy check. Agents never see real credentials, and policy changes granting new access are formally checked and held for human review. **Why:** Explains the mechanism behind 'secure agentic control': who can touch an instrument is enforced outside the model, not by prompt instructions.

Sources: [OpenShell README at 46b354e](https://github.com/ai-openshell/openshell/blob/46b354e/README.md) · [OpenShell PR #4745: audit credential disclosure reads](https://github.com/ai-openshell/openshell/pull/4745)

> **Rate:** _/5 · **Tags:** _ · `LAN-20261207-06`

### 4. PyLabRobot week: Mantis LC3 chip carousels, faster Mantis tests, deck query fix
✅ · community · PyLabRobot, Formulatrix · 5 Dec

A quiet week of four merges. Formulatrix Mantis LC3 carousels became a driver feature that reads chips by RFID and lets the arm pick and place them; resource queries now find plates on carriers. **Why:** Mantis nanolitre dispensing plus carousel chip changes moves PyLabRobot toward unattended assay-plate setup with several reagents.

Sources: [PyLabRobot PR #1688: LC3 carousel as driver feature](https://github.com/PyLabRobot/pylabrobot/pull/1688) · [PyLabRobot PR #1689: carousel chip pick-up and place](https://github.com/PyLabRobot/pylabrobot/pull/1689) · [PyLabRobot PR #1709: Mantis tests](https://github.com/PyLabRobot/pylabrobot/pull/1709) · [+2 in Details](#details)

> **Rate:** _/5 · **Tags:** _ · `LAN-20261207-04`

### 5. Explainer: how PyLabRobot stops a Mantis carousel turning with the head inside
✅ · other · PyLabRobot, Formulatrix · 4 Dec

Before the Mantis arm enters an LC3 carousel slot, the driver reads the slot's RFID tag, turns the slot to the head and reads back position and status. A lock then stops the carousel turning until the head is back at idle. **Why:** These read-before-move interlocks are what make unattended runs safe; the same pattern applies whether a script or an AI agent issues the command.

Sources: [Mantis carousel.py at 5534b83](https://github.com/PyLabRobot/pylabrobot/blob/5534b83/pylabrobot/formulatrix/mantis/driver/features/carousel.py) · [PyLabRobot PR #1689: carousel chip pick-up and place](https://github.com/PyLabRobot/pylabrobot/pull/1689) · [PyLabRobot PR #1688: LC3 carousel RFID reads](https://github.com/PyLabRobot/pylabrobot/pull/1688)

> **Rate:** _/5 · **Tags:** _ · `LAN-20261207-05`

## Signals to watch (analysis)
- **Guardrails at two layers**: OpenShell polices what an agent may call; driver interlocks police what the hardware may do. Labs will need both (analysis) ([PR](https://github.com/PyLabRobot/pylabrobot/pull/1689)).
- **Pharma autonomous labs multiply** (Danaher in October, Novo now), but neither has said which assays run inside; watch for ADME (speculation) ([Fierce](https://www.fiercebiotech.com/biotech/novo-opens-250m-ai-focused-rd-facility-alongside-incubator-program)).

## Filtered out

Found but not shown as stories:

- **XtalPi offers early-career researchers credits on its robotic wet labs** (drop, facts partial): first unveiled 16 Nov 2026 in Beijing; December release is a re-announcement outside window [XtalPi press release (PR Newswire)](https://www.prnewswire.com/news-releases/xtalpi-introduces-xtalpi-scientists-program-opening-ai-and-robotic-wet-labs-to-early-career-researchers-tackling-industry-challenges-302955587.html)

Screened out during research:

- [SLAS-ELRIG December Meet-Up, London (9 Dec)](https://elrig.org/portfolio/slas-elrig-joint-meet-up-2026/) [elrig]: event listing, no news; screened before
- [SLAS Discovery special issue deadline 15 Dec](https://www.slas.org/publications/call-for-papers/) [slas]: call for papers, not news
- [SLAS OMB comment / Sloan grant](https://www.slas.org/news-highlights/news-center/2026-news-releases/) [slas]: older 2026 releases, outside window
- [Flexible lab automation in drug discovery (Technology Networks)](https://www.technologynetworks.com/drug-discovery/articles/how-lab-automation-is-redefining-experimental-design-in-drug-discovery-418716) [trade-press]: general feature, no new fact
- [When AI directs lab experiments, who signs off on safety? (Lab Manager)](https://www.labmanager.com/when-ai-directs-lab-experiments-who-signs-off-on-safety-36003) [trade-press]: opinion piece; date unconfirmed
- [Who is accountable when AI agents run lab robots? (Drug Discovery News)](https://www.drugdiscoverynews.com/who-is-accountable-when-ai-agents-run-lab-robots-17707) [trade-press]: commentary; date unconfirmed, page blocked
- [Waters Andrew+ 12-channel pipetting](https://www.labmanager.com/andrew-robot-native-12-channel-pipetting-comes-to-waters-lab-automation-platform-36107) [trade-press]: 14 Oct, outside window
- [Danaher AI-powered autonomous lab at Abcam](https://www.prnewswire.com/news-releases/danaher-accelerates-life-sciences-research-with-new-ai-powered-autonomous-lab-302900563.html) [wires]: 7 Oct, outside window
- [Palomino Laboratories design centres; Agility business call](https://www.globenewswire.com/news-release/2026/12/07/3416184/0/en/palomino-laboratories-announces-new-silicon-valley-and-bangalore-design-centers-to-accelerate-development-of-next-generation-ai-interconnect-technologies.html) [wires]: chips / humanoid robots, not lab
- [Atinary, ChemLex, Lila, Periodic, Autoscience funding](https://www.prnewswire.com/news-releases/ai-for-science-startup-chemlex-raises-usd-45m-launching-self-driving-lab-for-drug-discovery-in-singapore-302634808.html) [web]: 2025-early 2026, outside window
- [Acoustic ejection MS metabolic stability assay (J Pharm Anal, PMID 43022672)](https://pubmed.ncbi.nlm.nih.gov/43022672/) [pubmed]: online May 2026, outside 14 days
- [96-well Caco-2 automation platform (PMID 41468180)](https://pubmed.ncbi.nlm.nih.gov/41468180/) [pubmed]: online Dec 2025, outside window
- [MetaboFIMS automated metabolic screening (PMID 43124328)](https://pubmed.ncbi.nlm.nih.gov/43124328) [pubmed]: clinical metabolomics, not lab automation for drug discovery
- [Automated quenching/extraction for E. coli metabolomics (PMID 42975179)](https://pubmed.ncbi.nlm.nih.gov/42975179) [pubmed]: date unconfirmed (PubMed blocked); microbial metabolomics
- [ChemRxiv SDL preprints (RoboChem-Flex, Qubot, synthesis workflow)](https://chemrxiv.org/doi/full/10.26434/chemrxiv.15010111/v1) [research]: posted May-Oct 2026, outside window
- [labautomation.io jobs, repo-sync, plate-rotator threads](https://labautomation.io/c/general/1) [labautomation-io]: forum chatter, November
- [Novo lab described as Ginkgo-built](https://emergent.sh/news/novo-nordisk-opens-250m-autonomous-ai-lab) [web]: single unsourced claim; left out of item

## Scope: sites and companies

What each site and company produced in this window. To add or remove one, fill in the **Scope** line at the very bottom; the next run applies it to `config/`.

| Site | Tier | Cadence | Checked via | Candidates | Stories |
|---|---|---|---|---:|---:|
| [Labautomation.io (community forum)](https://labautomation.io) | core | daily | site-search | 3 | 0 |
| [PyLabRobot (open-source lab automation library)](https://github.com/PyLabRobot/pylabrobot) | core | daily | feed | 5 | 2 |
| [SLAS (Society for Laboratory Automation and Screening)](https://www.slas.org/news-highlights/news-center/) | core | daily | site-search | 3 | 0 |
| [LRIG (Laboratory Robotics Interest Group) and chapters](https://www.lrig.org) | core | daily | site-search | 1 | 0 |
| [ELRIG (European Laboratory Research & Innovation Group)](https://www.elrig.org) | core | daily | site-search | 2 | 0 |
| [Hamilton Company (Robotics / liquid handling)](https://www.hamiltoncompany.com/automated-liquid-handling) | core | daily | site-search | 0 | 0 |
| [Tecan (lab automation)](https://www.tecan.com/news-archive) | core | daily | site-search | 1 | 1 |
| [Agilent (automation & liquid handling only)](https://www.agilent.com/en/product/automated-liquid-handling) | core | daily | site-search | 0 | 0 |
| [Beckman Coulter (Life Sciences automation + clinical lab automation)](https://www.beckman.com/news) | core | daily | site-search | 1 | 0 |
| [SLAS Discovery (journal)](https://www.sciencedirect.com/journal/slas-discovery) | core | weekly | site-search | 0 | 0 |
| [SLAS Technology (journal)](https://www.sciencedirect.com/journal/slas-technology) | core | weekly | site-search | 0 | 0 |
| [HardwareX (journal, open hardware)](https://www.sciencedirect.com/journal/hardwarex) | core | weekly | site-search | 0 | 0 |
| [PubMed (DMPK/ADME automation first, then pharma/biotech lab automation)](https://pubmed.ncbi.nlm.nih.gov/) | core | weekly | site-search | 6 | 0 |
| Lab trade press | secondary | daily | site-search | 5 | 0 |
| [LinkedIn (posts and articles, via search only)](https://www.linkedin.com/feed/hashtag/labautomation/) | secondary | daily | **not checked** | 0 | 0 |
| Press-release wires | secondary | daily | site-search | 3 | 1 |
| Preprints and other journals | secondary | weekly | site-search | 4 | 0 |
| Open web search (not a listed site) | — | daily | web-search | — | 1 |

**Companies watched** (stories this window):

- Core vendors: Hamilton 0 · Tecan 2 · Agilent 0 · Beckman Coulter 0
- Incumbents: Thermo Fisher 0 · Revvity 0 · Molecular Devices 0 · Eppendorf 0 · Sartorius 0 · Roche Diagnostics 0 · Siemens Healthineers 0 · Abbott 0 · Waters 0 · SPT Labtech 0 · Formulatrix 2 · Analytik Jena 0 · Gilson 0 · INTEGRA Biosciences 0
- Open source: PyLabRobot 2
- Growth: Opentrons 0 · Automata 0 · Biosero 0 · HighRes Biosolutions 0 · Synthace 0 · Benchling 0 · Emerald Cloud Lab 0 · Ginkgo Bioworks 0 · Cellares 0 · Retisoft 0 · Unchained Labs 0
- AI-native: Lila Sciences 0 · Periodic Labs 0 · Chemify 0 · Radical AI 0 · Medra 0 · Trilobio 0 · FutureHouse 0 · Arctoris 0 · Recursion 0

**In the news, not on the watchlist** (add?): NVIDIA · Novo Nordisk

## Details <a id="details"></a>

**1. Novo Nordisk opens $250M Waltham site with what it calls a 24/7 autonomous lab** (`LAN-20261207-02`, self-driving-labs, published 2026-12-02)
- $250M facility, 200,000 sq ft, Waltham MA; opened 2 Dec 2026 [[1]](https://www.prnewswire.com/news-releases/novo-opens-state-of-the-art-ai-lab-and-launches-global-incubator-program-302954682.html)
- Autonomous lab designed to run experiments 24 hours a day; Novo says it will speed discovery and reduce human error [[1]](https://www.prnewswire.com/news-releases/novo-opens-state-of-the-art-ai-lab-and-launches-global-incubator-program-302954682.html)
- Novo Horizon incubator: lab space, expertise, networks and funding; Waltham open to Greater Boston companies in diabetes, obesity and cardiometabolic disease [[1]](https://www.prnewswire.com/news-releases/novo-opens-state-of-the-art-ai-lab-and-launches-global-incubator-program-302954682.html)
- Incubator applications open Q1 2027; more sites expected later in 2027 [[2]](https://www.fiercebiotech.com/biotech/novo-opens-250m-ai-focused-rd-facility-alongside-incubator-program)
- No technical detail released (workcell count, vendors, assays) [[3]](https://pharmaphorum.com/news/novo-opens-250m-ai-lab-massachusetts)
- Verifier: facts verified, science questionable. Fierce Biotech, pharmaphorum, the Boston Globe and chemXplore confirm the $250M, 200,000 sq ft Waltham site opening on 2 Dec. The Novo Horizon page confirms its terms, with Q1 2027 applications and more sites in 2027. The '24/7 autonomous lab' is Novo's own wording with no technical detail, and one secondary report describes the AI as computational modelling only.
- Sources: [1] [Novo press release (PR Newswire)](https://www.prnewswire.com/news-releases/novo-opens-state-of-the-art-ai-lab-and-launches-global-incubator-program-302954682.html) (primary) · [2] [Fierce Biotech](https://www.fiercebiotech.com/biotech/novo-opens-250m-ai-focused-rd-facility-alongside-incubator-program) (secondary) · [3] [pharmaphorum](https://pharmaphorum.com/news/novo-opens-250m-ai-lab-massachusetts) (secondary)

**2. Tecan runs AI agents on its automation inside NVIDIA's OpenShell sandbox** (`LAN-20261207-01`, software-orchestration, published 2026-12-01)
- Announced 1 Dec 2026 as the next step of Tecan's Data-Driven Labs collaboration with NVIDIA (announced March 2026) [[1]](https://www.news-medical.net/news/20261202/Tecan-advances-secure-agentic-control-of-lab-automation-with-NVIDIA-OpenShell.aspx)
- Coverage says OpenShell holds secrets such as a lab results API token, so they never reach the agent (example unconfirmed by verifier) [[1]](https://www.news-medical.net/news/20261202/Tecan-advances-secure-agentic-control-of-lab-automation-with-NVIDIA-OpenShell.aspx)
- Every access request is logged, allowed or blocked [[1]](https://www.news-medical.net/news/20261202/Tecan-advances-secure-agentic-control-of-lab-automation-with-NVIDIA-OpenShell.aspx)
- Coverage says Tecan has demonstrated agents directing its Fluent platform (single secondary source) [[2]](https://zenopa.com/us/news/tecan-adds-nvidia-openshell-agentic-control-to-lab-automation)
- Builds on June 2026 agentic AI in Tecan's Introspect analytics, using NVIDIA BioNeMo Agent Toolkit [[3]](https://www.tecan.com/customer-news/tecan-accelerates-data-driven-lab-journey-with-agentic-ai-developments-powered-by-nvidia-2412?hsLang=en)
- No customers, availability date or independent performance data given [[1]](https://www.news-medical.net/news/20261202/Tecan-advances-secure-agentic-control-of-lab-automation-with-NVIDIA-OpenShell.aspx)
- Verifier: facts partial, science questionable. Search snippets of the release confirm the Männedorf 1 Dec 2026 dateline (reposts dated 2 Dec), the OpenShell step in the March 2026 collaboration, managed credentials, outbound limits and logging of every allowed or blocked request; the June Introspect/BioNeMo item is confirmed. I could not confirm the 'lab results API token' example or the Fluent demo, because Zenopa is blocked and no other source names Fluent. It is a vendor press release with no demo data, customers or availability.
- Sources: [1] [News-Medical: Tecan press release repost](https://www.news-medical.net/news/20261202/Tecan-advances-secure-agentic-control-of-lab-automation-with-NVIDIA-OpenShell.aspx) (secondary) · [2] [Zenopa: Tecan adds NVIDIA OpenShell agentic control](https://zenopa.com/us/news/tecan-adds-nvidia-openshell-agentic-control-to-lab-automation) (secondary) · [3] [Tecan: agentic AI in Introspect (June 2026)](https://www.tecan.com/customer-news/tecan-accelerates-data-driven-lab-journey-with-agentic-ai-developments-powered-by-nvidia-2412?hsLang=en) (primary) · [4] [OpenShell repository (README)](https://github.com/ai-openshell/openshell) (primary)

**3. Explainer: how OpenShell fences in an AI agent that drives lab instruments** (`LAN-20261207-06`, software-orchestration, published 2026-12-07)
- Kernel controls confine which files an agent can access and which system calls it can make [[1]](https://github.com/ai-openshell/openshell/blob/46b354e/README.md)
- OpenShell adds credentials only to requests bound for approved endpoints; the agent never holds them [[1]](https://github.com/ai-openshell/openshell/blob/46b354e/README.md)
- Formal verification flags risky new access in a policy change, e.g. a new host with credentials or a new API method, for human review [[1]](https://github.com/ai-openshell/openshell/blob/46b354e/README.md)
- Project now part of CNCF; Apache-2.0 per README; Python SDK via 'uv add openshell' [[1]](https://github.com/ai-openshell/openshell/blob/46b354e/README.md)
- Open PR #4745 adds audit events for credential-disclosure reads; its branch also audits disclosures over the supervisor stream (16 Nov); unmerged as of 7 Dec [[2]](https://github.com/ai-openshell/openshell/pull/4745)
- Lab mapping (analysis): instrument APIs become approved endpoints; protocol-changing calls can require sign-off [[1]](https://github.com/ai-openshell/openshell/blob/46b354e/README.md)
- Verifier: facts partial, science sound. README at 46b354e (7 Dec) confirms the kernel file and syscall confinement, the per-connection policy check, credentials injected only for approved endpoints, formal checks of policy changes held for human review, CNCF, Apache-2.0 and 'uv add openshell'. PR #4745 is real and unmerged (fetched via git). Its branch already has commit f852087d (16 Nov), 'audit credential disclosures over ConnectSupervisor', so the 'supervisor stream not yet covered' review point looks out of date. I could not see the review comments.
- Sources: [1] [OpenShell README at 46b354e](https://github.com/ai-openshell/openshell/blob/46b354e/README.md) (primary) · [2] [OpenShell PR #4745: audit credential disclosure reads](https://github.com/ai-openshell/openshell/pull/4745) (primary)

**4. PyLabRobot week: Mantis LC3 chip carousels, faster Mantis tests, deck query fix** (`LAN-20261207-04`, liquid-handling, published 2026-12-05)
- LC3 carousel moved into the Mantis driver as left_carousel / right_carousel, with RFID slot reads, 4 Dec (#1688) [[1]](https://github.com/PyLabRobot/pylabrobot/pull/1688)
- pick_up_chip / place_chip now reach carousel slots, with checks before the head enters, 4 Dec (#1689) [[2]](https://github.com/PyLabRobot/pylabrobot/pull/1689)
- Mantis tests no longer wait out real timeouts; driver sleeps became constants tests can zero, 4 Dec (#1709) [[3]](https://github.com/PyLabRobot/pylabrobot/pull/1709)
- resources.utils.query now searches below non-matching resources, so query(deck, Plate) finds a plate on a carrier, 5 Dec (#1708) [[4]](https://github.com/PyLabRobot/pylabrobot/pull/1708)
- Mantis dispense into wells (#1704, 28 Nov) was covered last week [[5]](https://github.com/PyLabRobot/pylabrobot/pull/1704)
- Verifier: facts verified, science sound. The local git history confirms all four merges and their dates: c3039fb (#1688, 4 Dec) adds left_/right_carousel and RFID slot reads; 5534b83 (#1689, 4 Dec) adds pick_up_chip/place_chip with pre-entry checks; 636c2ea (#1709, 4 Dec) makes the driver sleeps zeroable constants; 7570815 (#1708, 5 Dec) fixes query() for a plate on a carrier. #1704 (d229ebe, 28 Nov) was in the 2026-11-30 items.
- Sources: [1] [PyLabRobot PR #1688: LC3 carousel as driver feature](https://github.com/PyLabRobot/pylabrobot/pull/1688) (primary) · [2] [PyLabRobot PR #1689: carousel chip pick-up and place](https://github.com/PyLabRobot/pylabrobot/pull/1689) (primary) · [3] [PyLabRobot PR #1709: Mantis tests](https://github.com/PyLabRobot/pylabrobot/pull/1709) (primary) · [4] [PyLabRobot PR #1708: resources.utils.query fix](https://github.com/PyLabRobot/pylabrobot/pull/1708) (primary) · [5] [PyLabRobot PR #1704: Mantis pump dispense](https://github.com/PyLabRobot/pylabrobot/pull/1704) (primary)

**5. Explainer: how PyLabRobot stops a Mantis carousel turning with the head inside** (`LAN-20261207-05`, liquid-handling, published 2026-12-04)
- A carousel turns, homing included, only once the arm is brought up and the head reads at idle (request_is_parked); otherwise nothing is sent [[1]](https://github.com/PyLabRobot/pylabrobot/blob/5534b83/pylabrobot/formulatrix/mantis/driver/features/carousel.py)
- Slot tag must show a chip for a pick-up and none for a placement; a timed-out or malformed RFID read raises rather than counting as empty [[3]](https://github.com/PyLabRobot/pylabrobot/pull/1688)
- Position read back must be within 0.01 motor units of target; homed, still and fault-free required [[1]](https://github.com/PyLabRobot/pylabrobot/blob/5534b83/pylabrobot/formulatrix/mantis/driver/features/carousel.py)
- The carousel's lock is held from that read until the head is back at idle [[2]](https://github.com/PyLabRobot/pylabrobot/pull/1689)
- v4 instruments refuse carousel chip moves because none has run them; driving arm and carousel from separate tasks is an open point [[2]](https://github.com/PyLabRobot/pylabrobot/pull/1689)
- Commits co-authored by an AI coding assistant (Claude Opus 5.5) per their trailers [[2]](https://github.com/PyLabRobot/pylabrobot/pull/1689)
- Verifier: facts verified, science sound. carousel.py at 5534b83 confirms the checks: _check_head_clear calls request_is_parked, _POSITION_TOLERANCE is 0.01 native motor units, it requires homed, not moving and no faults, and holds _operation_lock. The commit messages confirm the tag rules, the v4 refusal, the single-task open point and the Claude Opus 5.5 co-author trailers. The rule that a timed-out RFID read raises comes from #1688 (c3039fb), not from the cited #1689. These checks run in tests against captured replies, not on a hardware run.
- Sources: [1] [Mantis carousel.py at 5534b83](https://github.com/PyLabRobot/pylabrobot/blob/5534b83/pylabrobot/formulatrix/mantis/driver/features/carousel.py) (primary) · [2] [PyLabRobot PR #1689: carousel chip pick-up and place](https://github.com/PyLabRobot/pylabrobot/pull/1689) (primary) · [3] [PyLabRobot PR #1688: LC3 carousel RFID reads](https://github.com/PyLabRobot/pylabrobot/pull/1688) (primary)

## Feedback

> **Brief:** _/5 · **Missed:** _ · **Notes:** _ · `LAN-W20261207`

> **Scope:** Add: _ · Remove: _ · `LAN-S20261207`

Rate stories 1-5 (5 = must-know) and tag freely (`must-know`, `useful`, `meh`, `off-topic`, `wrong`, `unsound`, `hype`, `stale`, `dup`, `shallow`, `great`, `more`, `less`). **Missed**: anything this brief should have had. **Scope**: sites, companies or topics to add or remove, e.g. `Add: Opentrons blog, Automata · Remove: Telescope Innovations`.
