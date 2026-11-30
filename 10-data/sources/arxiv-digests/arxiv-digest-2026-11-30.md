---
date: 2026-11-30
type: arxiv-digest
category: cs.HC
tags: [hci, arxiv, reading-queue]
---

# 📡 arXiv cs.HC Digest — 2026-11-30

> Automated intake of the latest Human-Computer Interaction preprints.
> Pick 1–2 papers that look promising to dissect using [[90-templates/paper-note|Paper Note Template]].

---

### 1. When Hospital Robots Ask Staff for Help: Forecasting Human Support in Robot Dispatch
- **Authors**: Krzysztof Siwek, Aleksandra Świetlicka
- **Date**: 2026-11-27 | **Links**: [Abstract](https://arxiv.org/abs/2611.37626v1) | [PDF](https://arxiv.org/pdf/2611.37626v1)
- **Status**: [ ] Unread  |  [ ] Dissected for Social Post

<details>
<summary><b>📖 Abstract / Summary (click to expand)</b></summary>

Hospital delivery robots still need people to load, receive, and clean them, so every robot mission is also a request for help addressed to the staff it is meant to relieve. We ask whether a dispatcher that forecasts this support chooses better robot missions or merely fewer of them, and what its choices ask of staff. A discrete event simulation replays 33,079 recorded requests of a university hospital, with robot missions supported by mobile transporters, by stationary local workers, or by both. Forecasting support lowers weighted tardiness by 0.163 weighted minutes per request relative to the same rollout with omitted support. Against random admission at matched coverage this benefit is almost entirely a volume effect, but at the same coverage the rule with omitted support is 0.090 weighted minutes per request worse than the support-aware rule, because it sends urgent requests to robots while the transporters needed for their handovers are busy; this comparison is unchanged when urgent requests make up 20 instead of 40% of demand. Seen from the staff side, a tardiness objective addresses most robot calls to busy people: 46% of the missions of the support-aware rule start when no transporter is idle, against 18\% under random admission, and released staff time overstates the relief of transporters, whose other duties are displaced as much as under human transport. A gate that admits a robot only when idle workers can serve it halves the calls to staff and lowers tardiness by a further 0.086 weighted minutes per request, mostly by admitting fewer robots. A CP-SAT scheduler adds no selection value beyond the rollout, and human transport keeps the lowest mean tardiness. Dispatch rules for hospital robots should therefore be judged by what they ask of staff as well as by the service they deliver.

</details>

---

### 2. Vibe Coding Reality: Rapid Prototyping of Spatially Aware Augmented Reality Applications
- **Authors**: Jan Kolberg, Michael Pabst, Shohei Mori et al. (4 authors)
- **Date**: 2026-11-27 | **Links**: [Abstract](https://arxiv.org/abs/2611.37505v1) | [PDF](https://arxiv.org/pdf/2611.37505v1)
- **Status**: [ ] Unread  |  [ ] Dissected for Social Post

<details>
<summary><b>📖 Abstract / Summary (click to expand)</b></summary>

Vibe coding, the creation of software through natural-language prompts, has transformed application prototyping. However, Augmented Reality (AR) has remained out of reach: Coding agents know nothing about the physical environment an AR application will run in. We close this gap by combining a semantic scene graph with a vibe coding agent. While writing code, the agent queries this structure for objects, spatial and semantic relationships. The vibe-coded application inspects the live environment model at runtime to stay consistent with reality. To demonstrate versatility, we recreate 16 published AR applications and evaluate 120 vibe coding examples. We report an expert study in which 10 participants created 40 spatially registered applications using devices connected to the Internet of Things. Overall, 87.5% of the participants' applications were rated successful at a median of two prompts, with a mean SUS score of 85, confirming the system as a rapid prototyping tool for situated AR.

</details>

---

### 3. Comparing Dialogue Management Strategies with a Modular Platform for Conversational Agent Voting Advice Applications
- **Authors**: Selene Báez Santamaría, Patric Salvisberg, Fynn Bachmann
- **Date**: 2026-11-27 | **Links**: [Abstract](https://arxiv.org/abs/2611.37484v1) | [PDF](https://arxiv.org/pdf/2611.37484v1)
- **Status**: [ ] Unread  |  [ ] Dissected for Social Post

<details>
<summary><b>📖 Abstract / Summary (click to expand)</b></summary>

Voting Advice Applications (VAAs) rely on questionnaires to recommend parties or candidates to voters. However, voters perceive some of the VAA statements as too complex to answer meaningfully. In this paper, we present a platform that integrates a conversational agent into a VAA to support users in asking questions, reflecting on their preferences, and giving better-informed responses. The LLM-based chatbot contains specialized modules for guardrails, query routing, factual retrieval, and per-turn stance classification. It supports two dialogue management strategies: a reactive assistant and a proactive interviewer. We evaluate the modules on dedicated datasets and compare the two strategies in a user study with 75 participants. Users of the assistant mainly ask factual questions, whereas users of the interviewer mainly answer the chatbot's yes/no questions and state their own opinion more often. At the same time, participants tend to rate the interviewer as revealing a political stance of its own and as steering them toward an answer more than the assistant, with no conclusive differences in usability ratings, political interest, or vote certainty. The open-source platform is intended to support the community in investigating how different dialogue management strategies in conversational VAAs affect users' political knowledge and engagement. \keywords{Voting Advice Applications \and Conversational Agents \and Stance Classification \and Dialogue Management \and Retrieval-Augmented Generation}

</details>

---

### 4. Towards Human-Like Interaction: A Structured Psychological Computation Framework for Persistent Personality, Dynamic Affect, and Experiential Learning
- **Authors**: Haotian Lan
- **Date**: 2026-11-27 | **Links**: [Abstract](https://arxiv.org/abs/2611.37352v1) | [PDF](https://arxiv.org/pdf/2611.37352v1)
- **Status**: [ ] Unread  |  [ ] Dissected for Social Post

<details>
<summary><b>📖 Abstract / Summary (click to expand)</b></summary>

Personality-conditioned large language models can exhibit distinctive social behavior, but how persistent psychological states shape decisions and develop through experience remains difficult to examine. We present the Psychological Modeling Module (PMM), a stateful psychological computing framework operating independently of the general-purpose language model responsible for linguistic interaction. PMM maintains personality, affective, cognitive, and experiential states and connects them to action evaluation, self-monitoring, and long-term updating. Five experiments examined personality conditioning, cognitive appraisal, affect-related behavior, record-grounded self-evaluation, and longitudinal learning. Experiments E01-E04 yielded 457 complete records. In E01, PMM achieved task quality comparable to persona prompting: 62 of 64 matched decisions retained the same core action, while mean final response length decreased by 67.98%, with substantially greater internal token use. E02 identified trait-specific contributions to action appraisal despite frequent convergence in final choices. E03 observed differences in expression and appraisal, alongside discrepancies between assigned and effective runtime affective states. E04 distinguished maintained choices, implementation adjustments, and core decision changes through record-grounded self-evaluation. In E05, 48 longitudinal trajectories comprising 576 events showed experience-dependent personality changes that preserved initial individual differences and increased changes in responsibility planning relative to memory-only learning. These findings provide a computational approach for tracing persistent psychological states through decision-making, short-term dynamics, self-evaluation, and experiential development.

</details>

---

### 5. Constraint-Aware Decision Support for Tactical Air Mission Planning
- **Authors**: Hasan Taha Bagci, Fatma Elif Yalcindag, Emre Koyuncu et al. (4 authors)
- **Date**: 2026-11-27 | **Links**: [Abstract](https://arxiv.org/abs/2611.37335v1) | [PDF](https://arxiv.org/pdf/2611.37335v1)
- **Status**: [ ] Unread  |  [ ] Dissected for Social Post

<details>
<summary><b>📖 Abstract / Summary (click to expand)</b></summary>

Planning an air strike means choosing a course of action (COA) under limits that are not negotiable: crewed aircraft must survive, fuel reserves must hold, and closed airspace must not be entered. This paper presents CONCORD, a framework in which a learned policy generates a complete COA in a single decision, with standing down as an explicit option, and in which the word "constraint" has one of three precise meanings: a limit that can be checked before the mission is flown, a limit on the violation rate averaged over scenarios, or a limit on the violation rate in every scenario. For the limit in every scenario we propose HardNet-PPO, in which the HardNet enforcement layer confines a proximal policy optimization (PPO) policy to a certified set, the COAs that a learned and calibrated risk model admits. We compare it with unconstrained PPO and five constrained baselines in the Command: Modern Operations (CMO) wargame simulator, each with the same budget of 8,000 training missions, on five scenarios and three seeds. Every trained policy is tested on 200 held-out draws per scenario, for the COA it recommends and for COAs sampled from it, with a one-sided 95% Clopper-Pearson bound on every violation rate against a level of 5%. Unconstrained PPO earns the highest reward but violates a constraint in 44% of its test missions, and a baseline that constrains the average can meet its budget and still violate almost four times too often in a single scenario. HardNet-PPO is the only learner whose estimated violation rate stays within the level in every case, for recommended and sampled COAs alike. It also incurs the fewest violations during training, 4% of its missions, and its reward is on par with the best constrained baseline.

</details>

---

### 6. AI Disclosure Penalizes Source Authenticity More Than Intended Use
- **Authors**: Minsu Park, Hyunwoo Kim, Yoonseo Choi et al. (5 authors)
- **Date**: 2026-11-27 | **Links**: [Abstract](https://arxiv.org/abs/2611.37021v1) | [PDF](https://arxiv.org/pdf/2611.37021v1)
- **Status**: [ ] Unread  |  [ ] Dissected for Social Post

<details>
<summary><b>📖 Abstract / Summary (click to expand)</b></summary>

AI disclosure policies aim to make the use of AI transparent to users. Research on AI aversion suggests that people often judge AI-labeled content, and especially its author, more negatively on dimensions such as authenticity, but whether this makes them less willing to use the content is unclear. We tested this in two randomized online experiments on advice (N = 1,732). Labeling an answer as AI-generated rather than human-written substantially reduced perceived author authenticity, as in previous work, while perceived information quality and willingness to use the advice changed much less. Intended use was most closely associated with perceived information quality and least with perceived authenticity, so the evaluation most affected by disclosure was the one least associated with use. This pattern held across questions independently rated as more suitable for human or AI advice. These results suggest that negative reactions to AI disclosure do not necessarily lead people to reject AI-generated advice: disclosure mainly changed how people viewed who produced the advice, while intended use was more closely related to the advice's perceived quality.

</details>

---

### 7. When Models Disagree with the Majority: Human-Supported Errors in Dynamic Facial Expression Recognition
- **Authors**: Yash Pandey, Mahsa Baktashmotlagh, Marius Portmann et al. (5 authors)
- **Date**: 2026-11-27 | **Links**: [Abstract](https://arxiv.org/abs/2611.36984v1) | [PDF](https://arxiv.org/pdf/2611.36984v1)
- **Status**: [ ] Unread  |  [ ] Dissected for Social Post

<details>
<summary><b>📖 Abstract / Summary (click to expand)</b></summary>

Annotators can assign different emotion labels to the same facial expression in a video. Yet dynamic facial expression recognition benchmarks typically score each prediction against a single reference label. A prediction may therefore be marked incorrect even when some annotators chose the same emotion. We examine how often these errors match an annotated alternative and whether the matches can be explained by the emotions each model commonly confuses. We evaluate Qwen3-VL-8B-Instruct and Gemma4-12B-IT using zero-shot inference on 11,697 DFEW test videos and 9,172 MAFW videos. To estimate the expected match rate, we shuffle incorrect predictions among videos with the same reference label and similar annotation characteristics. On DFEW videos where annotators disagreed, 61.69\% of the incorrect zero-shot predictions from Qwen3-VL matched a minority vote, compared with 43.13\% after shuffling. Across three fine-tuned Qwen3-VL methods, the observed rates ranged from 69.45\% to 70.51\%, compared with shuffled baselines of 40.83--43.69\%. For Gemma~4, the observed rate was 64.33\%, compared with 50.78\% after shuffling. On MAFW videos with multiple valid emotion labels, Qwen3-VL and Gemma~4 matched an annotated alternative in 29.73\% and 19.44\% of their errors, respectively. The corresponding shuffled baselines were 14.75\% and 11.64\%. We therefore recommend retaining individual annotations and reporting how often benchmark errors match an annotated alternative alongside standard accuracy.

</details>

---

### 8. Stitching Well-being: Negotiating Embodied Engagement with an Embroidery Toolkit among Female STEM Students
- **Authors**: Xinglin Sun, Yifan Yan, Yifan B. Feng et al. (6 authors)
- **Date**: 2026-11-27 | **Links**: [Abstract](https://arxiv.org/abs/2611.36961v1) | [PDF](https://arxiv.org/pdf/2611.36961v1)
- **Status**: [ ] Unread  |  [ ] Dissected for Social Post

<details>
<summary><b>📖 Abstract / Summary (click to expand)</b></summary>

Embodied interaction and soma-oriented design foreground bodily experience as a source of knowledge and reflection, yet tend to treat engagement as something a design elicits, leaving open how people themselves develop and sustain it. We present an exploratory design study of an Embodied Embroidery Toolkit with 11 female STEM students across two five-day use phases, combining interviews, journals, artifact making, and physiological measures. Participants developed diverse and personally meaningful ways of engaging: negotiating the structure the toolkit offered, using repetitive stitching to steady attention and open space for reflection, materializing bodily experience through somatic anchors, and adapting materials and optional e-textiles to their bodies, identities, and everyday routines. We contribute an account of embodied engagement as situated negotiation, in which people continually configure relationships among attention, bodily experience, materials, and context, and articulate design sensibilities for scaffolding rather than prescribing engagement, supporting diverse attentional possibilities, and enabling appropriation.

</details>

---
