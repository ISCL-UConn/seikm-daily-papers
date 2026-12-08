# SEIKM Daily Papers

**A daily, automated scan of new arXiv preprints, sorted into the topic areas of the ASME IDETC-CIE SEIKM technical committee.**

📄 **[Read it on the web →](https://iscl-uconn.github.io/seikm-daily-papers/)**  ·  [Archive](https://iscl-uconn.github.io/seikm-daily-papers/archive/)  ·  [RSS](https://iscl-uconn.github.io/seikm-daily-papers/feed.xml)

Every weekday morning this repository queries arXiv, filters out everything that
isn't plausibly engineering research, sorts what's left into the seven SEIKM
topic areas, and publishes the result as a web page, a Markdown file, and an RSS
feed. Nothing is hand-picked.

It exists to do three things for the committee:

1. **Give the TC a shared window** on what's moving in our topic areas between annual meetings.
2. **Pressure-test the 2027 topic structure.** If a topic area stays empty for weeks, or SEIKM General fills up with one recurring theme, that's evidence about where the tracks should go next.
3. **Surface corresponding authors** who are publishing in scope but haven't submitted to IDETC-CIE.

<!-- SEIKM:LATEST:START -->

### Latest issue — December 8, 2026

**60** new papers across **7** topic areas · [read on the web](https://iscl-uconn.github.io/seikm-daily-papers/) · [markdown](digests/2026-12-08.md)

**Informatics for Design and Manufacturing** (10)

- [SAMCAD: Text-guided understanding of CAD Drawings across raster and vector modalities](https://arxiv.org/abs/2612.09474)
- [CADeau: Multimodal Generation of CAD Models from Text and Images](https://arxiv.org/abs/2612.10754)
- [Interpretable Multi-Modal 3D CAD Retrieval with Symmetric Chamfer Contour Reranking](https://arxiv.org/abs/2612.08818)
- _…7 more_

**Design, Simulation and Optimization for Advanced Manufacturing** (7)

- [Convergent Additive Manufacturing Enables Multiscale and Multimaterial Printing of Microfluidics and Soft Robotics](https://arxiv.org/abs/2612.08031)
- [PAIG-Net: A Physics-Audited Interpretable Graph Neural Network for Spatiotemporal Thermomechanical Field Prediction in LPBF-Related Laser Scanning](https://arxiv.org/abs/2612.08859)
- [GeoFEM-Bench: benchmarkingAI agents on geotechnical finite element analysis](https://arxiv.org/abs/2612.09252)
- _…4 more_

**Digital Twins, Manufacturing Systems, and Supply Chains** (9)

- [Local Correction Mitigates Neural Constructive Suboptimality in Flexible Job-Shop Scheduling](https://arxiv.org/abs/2612.11039)
- [Encrypted-State Supervisory Control of Production Systems via Partially Homomorphic Encryption](https://arxiv.org/abs/2612.08262)
- [Bridging the Reality Gap: Automated Co-Evolution of Industrial Digital Twins Using Virtual Commissioning System Models](https://arxiv.org/abs/2612.08985)
- _…6 more_

**Engineering Knowledge and Physics-Informed AI/ML** (10)

- [MoE-DeepMONet: A mixture-of-experts deep operator network for multi-operator learning of partial differential equations with conformalized uncertainty quantification](https://arxiv.org/abs/2612.10672)
- [Physics-Informed Neural Networks for Field-Scale Groundwater Flow in Heterogeneous Aquifers: Multi-Scale Fourier Features and a Head-Stream Function Formulation](https://arxiv.org/abs/2612.08706)
- [VFNO: A Tensorized Volterra-Fourier Framework for Nonlinear Neural Operator Learning](https://arxiv.org/abs/2612.11041)
- _…7 more_

**Systems Design** (4)

- [MFL-HLS: Multi-Fidelity Learning for GNN-Based Quality-of-Result Prediction and Design Space Exploration in High-Level Synthesis](https://arxiv.org/abs/2612.10283)
- [Attributing Steering Outcomes: How Concept Selection Changes Method Comparisons](https://arxiv.org/abs/2612.09615)
- [RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Harness Co-Design](https://arxiv.org/abs/2612.11103)
- _…1 more_

**Emerging Topics in SEIKM** (10)

- [SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation](https://arxiv.org/abs/2612.11628)
- [Who Controls What in Human-Robot Manipulation? A Framework and Study of Shared Control](https://arxiv.org/abs/2612.09240)
- ["The Robot Was Listening to Me": Exploring Neurodivergent Users as Teachers in LLM-Powered Human-Robot Collaboration](https://arxiv.org/abs/2612.09151)
- _…7 more_

**SEIKM General** (10)

- [Secure Cyber-Physical Systems against Intent-Inference Attacks](https://arxiv.org/abs/2612.10617)
- [Bridging Precision and Scalability in Van der Waals Assembly Engineering via Lens-Enhanced Optical Transfer](https://arxiv.org/abs/2612.08347)
- [A differentiable, coupled finite-strain homogenisation framework for magnetorheological elastomer composites](https://arxiv.org/abs/2612.11261)
- _…7 more_

<!-- SEIKM:LATEST:END -->

---

## The topic areas

These follow the SEIKM 2027 track proposal. Each links to its live section.

| | Topic | Scope |
|---|---|---|
| `SEIKM-01` | **Systems Engineering and Complex Systems** | MBSE, system architecture, decomposition, integration and system analysis — including research that does not use AI. |
| `SEIKM-02` | **Informatics for Design and Manufacturing** | Engineering information and knowledge management, interoperability, LLMs and agent architectures. |
| `SEIKM-03` | **Design, Simulation and Optimization for Advanced Manufacturing** | Broadened beyond additive manufacturing while explicitly retaining it. Joint topic with AMS. |
| `SEIKM-04` | **Digital Twins, Manufacturing Systems, and Supply Chains** | Design-to-operation models, production planning, scheduling and supply-chain decisions. A digital twin is not required. |
| `SEIKM-05` | **Engineering Knowledge and Physics-Informed AI/ML** | Joint with AI/ML, including scientific machine learning. |
| `SEIKM-06` | **Systems Design** | Proposed joint topic with DTM: design methods and early design decisions connected to requirements, architectures, MBSE and trade-off analysis. |
| `SEIKM-07` | **Emerging Topics in SEIKM** | Human–AI teaming, robotics and physical AI; deployability, reproducibility and reuse; cyber-physical-social systems. |
| `SEIKM-GEN` | **SEIKM General** | Fundamental and applied SEIKM research outside the named topics — deliberately kept as the catch-all and as a source of future topic areas. |

## How it works

```
arXiv RSS  →  relevance gate  →  topic scoring  →  veto  →  caps  →  publish
 17 cats       engineering        weighted         drop        readable
 3 requests    context?           phrase           adjacent    per-topic
                                  evidence         ML work     limits
```

1. **Harvest.** arXiv's daily announcement feeds are read across seventeen categories, from `cs.CE` and `eess.SY` through `cs.LG` and `math.OC`, in three requests. Newly submitted and newly cross-listed papers are kept; revisions of older work are not. The feeds carry the full day's listing, so all the filtering happens locally in the steps below. (The search API is available as a fallback and for backfill, but arXiv returns HTTP 429 to shared cloud IP ranges — which includes every CI runner — so the feeds are the primary source.)
2. **Gate.** Each paper is scored against a list of engineering-context terms. Below the threshold it is dropped. This is what keeps the digest from filling with unrelated machine learning.
3. **Score.** Each of the seven topics carries `strong` / `medium` / `weak` phrase lists. A hit in the title counts double; repeated hits get diminishing returns, so one repeated phrase can't dominate. Highest-scoring topic becomes the paper's primary topic, runners-up become `also SEIKM-0x` tags.
4. **Veto.** A paper matching an out-of-scope marker (image generation, clinical, genomics…) is dropped unless its topic evidence is strong enough to override.
5. **Rank.** Papers that only just clear the gate are ranked down, so core SEIKM work outranks a generic agentic-AI paper that happened to match a few terms.
6. **General.** Anything that clears the gate but fits no named topic lands in SEIKM General rather than being discarded.

Papers already published in an earlier issue are never repeated (`data/seen.json`), and the harvest window is wider than a day so a failed run self-heals the next morning.

## Tuning it — no code required

**The taxonomy is one editable YAML file: [`config/topics.yaml`](config/topics.yaml).**

Adding a phrase to a topic's `strong` list is a one-line pull request. Thresholds, arXiv queries and per-topic caps live in [`config/settings.yaml`](config/settings.yaml).

Every change is checked against [a labelled set of 45 real papers](tests/fixtures.yaml) before it can merge, so widening one topic can't quietly break another. See [CONTRIBUTING.md](CONTRIBUTING.md).

```bash
git clone https://github.com/ISCL-UConn/seikm-daily-papers && cd seikm-daily-papers
pip install -r requirements.txt

python3 tests/test_classifier.py -v            # see how every fixture is classified
python3 scripts/run_daily.py --dry-run         # harvest + classify, write nothing
python3 scripts/run_daily.py --source api --lookback 7   # backfill a week
```

## Following it

- **Web** — <https://iscl-uconn.github.io/seikm-daily-papers/>
- **RSS** — <https://iscl-uconn.github.io/seikm-daily-papers/feed.xml>
- **GitHub** — *Watch → Custom → Releases + Pushes* for a notification each morning
- **Markdown archive** — [`digests/`](digests/), one file per issue
- **JSON** — [`docs/latest.json`](docs/latest.json), if you want to build on it

## Caveats, stated plainly

- **Inclusion is not endorsement.** These are unreviewed preprints selected by keyword matching, not by a person and not by peer review.
- **It will mis-file things.** The classifier reads titles and abstracts only. When it gets one wrong, that's a bug report against `config/topics.yaml`.
- **Quiet days are normal.** arXiv announces Sunday through Thursday at 20:00 US Eastern. Outside that cycle the feeds are empty and no issue is published — the previous one stays up rather than being replaced by a blank page.
- **arXiv is not all of SEIKM.** A great deal of the committee's work appears in ASME journals and conference proceedings that never touch arXiv. This digest sees preprints, and preprints skew toward AI/ML-adjacent work. Read the topic distribution with that in mind.
- **It is not an ASME publication.** This is a working tool maintained for the committee, not an official society product.

## Credits

Maintained for the **ASME IDETC-CIE Systems Engineering, Information and Knowledge Management** technical committee by [Farhad Imani](mailto:farhad.imani@uconn.edu), University of Connecticut.

Paper metadata comes from the [arXiv API](https://info.arxiv.org/help/api/index.html). Thank you to arXiv for use of its open access interoperability.

Code released under the MIT License; paper metadata and abstracts remain under their original terms.
