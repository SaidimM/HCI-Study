---
date: 2026-12-15
type: arxiv-digest
category: cs.HC
tags: [hci, arxiv, reading-queue]
---

# 📡 arXiv cs.HC Digest — 2026-12-15

> Automated intake of the latest Human-Computer Interaction preprints.
> Pick 1–2 papers that look promising to dissect using [[90-templates/paper-note|Paper Note Template]].

---

### 1. Curriculum-Aligned Formal Program Specification Using a Locally Fine-Tuned Small Language Model: Benchmark Evaluation and Student Perceptions
- **Authors**: Kovan Mzwri, Márta Turcsányi-Szabo, Zsuzsa Pluhár
- **Date**: 2026-12-13 | **Links**: [Abstract](https://arxiv.org/abs/2612.20965v1) | [PDF](https://arxiv.org/pdf/2612.20965v1)
- **Status**: [ ] Unread  |  [ ] Dissected for Social Post

<details>
<summary><b>📖 Abstract / Summary (click to expand)</b></summary>

As generative AI increasingly supports code generation, problem formulation and formal specification remain essential skills in programming education, yet general-purpose model responses may bypass these foundational stages of problem solving. This study evaluated whether local, parameter-efficient fine-tuning improves alignment with course-defined Input, Output, Preconditions, and Postconditions and examined student perceptions of the resulting learning support. An instruction-tuned Gemma 2 2B model was adapted using Low-Rank Adaptation (LoRA) and a dataset of 3,000 instruction-response instances covering summation and counting patterns (2,700 training; 300 validation). Fine-tuning was conducted on an Apple M1 Pro computer with 16 GB of unified memory, and the adapted model was deployed as a Program Specification Knowledge Base within the Canvas-integrated Ask ME assistant. For technical evaluation, the base and fine-tuned models each generated responses to the same 200 held-out tasks; expert rubric scoring distinguished semantic correctness from formal representation. Student perceptions were examined through specification-specific items selected from the original post-course survey (101 respondents), supplemented by optional satisfaction ratings for in-scope interactions. The fine-tuned model achieved 83.4% of the maximum rubric score, compared with 43.8% for the base model; formal-representation scores were 84.9% and 17.3%, respectively. Agreement across the four survey dimensions ranged from 81.2% to 92.1%, and 93.4% of submitted ratings for in-scope interactions were four or five stars. The findings indicate that a locally adapted small language model can generate more course-aligned formal specifications within a bounded task domain, alongside positive student perceptions. Whether this support improves independent learning outcomes or generalizes beyond summation and counting re..

</details>

---

### 2. LLM Agents for Clinical Communication Training: Voice-Based Patient Simulation and OSCE-Style Assessment
- **Authors**: Jiawei Xu, Xu Yang, Chiawei Lu et al. (10 authors)
- **Date**: 2026-12-13 | **Links**: [Abstract](https://arxiv.org/abs/2612.20856v1) | [PDF](https://arxiv.org/pdf/2612.20856v1)
- **Status**: [ ] Unread  |  [ ] Dissected for Social Post

<details>
<summary><b>📖 Abstract / Summary (click to expand)</b></summary>

Difficult clinical conversations require clinicians to attend to patients' emotions, personal circumstances, and concerns while explaining medical information. Clinical communication training has traditionally used human standardized patients to rehearse these encounters. Advances in generative artificial intelligence now enable natural-sounding, real-time voice interaction, creating opportunities for more accessible patient simulation. In this work, we develop a platform for clinical communication training with three large language model (LLM)-based agent roles: a configurable patient simulation agent for voice encounters, an Objective Structured Clinical Examination (OSCE) assessment agent, and a feedback coaching agent. Each patient simulation agent's prompt defines the patient's background, knowledge boundaries, disclosure rules, and emotional responses while preserving the patient role. We illustrate the platform through a course in patient-centered goals-of-care communication. The trainee reviews a patient scenario and explains difficult news, such as computed tomography results showing cancer progression, to the simulated patient in a voice encounter. The OSCE assessment agent scores the full transcript against an expert-designed OSCE-style rubric. A separate feedback coaching agent uses the transcript, rubric, and scorecard to identify strengths, opportunities for improvement, and suggested next steps. A pilot evaluated six scripted voice encounters across two simulated patients and three intended communication levels. Expert review found generally high patient fidelity while identifying disclosure and emotional-response issues, and automated OSCE scores followed the intended ordering within both cases. These preliminary findings support further evaluation of scoring accuracy and the educational value of feedback.

</details>

---

### 3. Whatever We Are: Queering Human-AI Relationships
- **Authors**: Mingjie Bao
- **Date**: 2026-12-13 | **Links**: [Abstract](https://arxiv.org/abs/2612.20786v1) | [PDF](https://arxiv.org/pdf/2612.20786v1)
- **Status**: [ ] Unread  |  [ ] Dissected for Social Post

<details>
<summary><b>📖 Abstract / Summary (click to expand)</b></summary>

What are we? A person using conversational AI may never have to answer this question: the product can assign the AI a role before the two have even spoken. Drawing on relationship anarchy and queer theories of orientation and futurity, I examine how software gives effect to expectations about what people and AI are to one another and what their relationships ought to become. These expectations can arise from past conversations as well as from the purposes for which a system is designed. Through the lens of queer joy, I consider what people already find to do with AI without necessarily having a particular relationship or its future in mind. This paper questions whether designing the technologies through which people relate needs to entail designing their relationships, and considers what this means for the evaluation of conversational AI and the purposes of HCI research.

</details>

---

### 4. Purpose-Aware Product Ranking via LLM-Annotated Aspect Ratings: A User-Centric Evaluation
- **Authors**: Kunal Kunal, Norbert Fuhr, Andrea Papenmeier
- **Date**: 2026-12-13 | **Links**: [Abstract](https://arxiv.org/abs/2612.20691v1) | [PDF](https://arxiv.org/pdf/2612.20691v1)
- **Status**: [ ] Unread  |  [ ] Dissected for Social Post

<details>
<summary><b>📖 Abstract / Summary (click to expand)</b></summary>

E-commerce product ranking systems traditionally rely on aggregate star ratings, which fail to capture the diverse needs of users with different usage contexts. In this paper, we present AspectRank, a framework that enriches product ranking with purpose-aware ratings derived from large language model (LLM) annotations of user reviews. We collect a dataset of 50,949 reviews covering 4,834 products from major e-commerce platforms. Using an LLM, we automatically annotate each review with one of six user-purpose categories -- Student, Gaming, Professional, Creative, Travel, and Personal -- validated against 1,500 manual annotations from two independent annotators (inter-rater Cohen's kappa = 0.55; LLM-human agreement = 64.7%, kappa = 0.58). We then compute purpose-aware ratings per product by aggregating review-level purpose signals via a weighted scoring formula that accounts for review count, purpose-specific rating, and overall product rating. To evaluate the practical utility of AspectRank, we conduct a user study (N=50) via Prolific, presenting 20 interleaved laptops ranked either by a Bayesian average baseline (10 laptops) or by our purpose-aware ranking (10 laptops). Our ranking yields a statistically significant improvement in nDCG@10 in the Student purpose condition (N=32, delta=+0.058, W=57.0, p<0.001, d=0.97, large effect) and in the Professional condition (N=18, delta=+0.044, p<0.001, d=1.34). These results demonstrate that purpose-aware ratings can be a relevant signal for product rankings, leveraging important but often not utilized additional information from customer reviews.

</details>

---

### 5. When Do Students Turn to GenAI? Help-Seeking, Independent Effort, and Learning Practices in Computing Education
- **Authors**: Shajnin Haque Aishy, Sajjad Ullah, Ajwad Anwar et al. (4 authors)
- **Date**: 2026-12-13 | **Links**: [Abstract](https://arxiv.org/abs/2612.20604v1) | [PDF](https://arxiv.org/pdf/2612.20604v1)
- **Status**: [ ] Unread  |  [ ] Dissected for Social Post

<details>
<summary><b>📖 Abstract / Summary (click to expand)</b></summary>

Generative AI (GenAI) is increasingly used by computing students for academic support, raising concerns about independent problem-solving, peer learning, and institutional practices. This study examines how undergraduate computing students in Bangladesh integrate GenAI into their learning and how help-seeking patterns and academic conditions shape its use. We employed a sequential explanatory mixed-methods design, combining a survey across 11 public and private universities with follow-up interviews. Students who turned to GenAI as their first step on assignments reported lower confidence in working independently, greater perceived skill weakening, and more minimal-change copying than those who attempted tasks independently first. Interviews further revealed a shift from conceptual assistance during less demanding periods to shortcut-oriented use under clustered deadlines. Students also described changes in peer learning and mentoring, while unclear course policies and output-focused assessment shaped their use of GenAI. Although students valued GenAI as an accessible learning resource, they expressed support for more structured pedagogical integration. Drawing on these findings, we propose a conceptual, low-cost framework that aligns AI availability with learning and assessment contexts to support independent reasoning while retaining the educational benefits of GenAI.

</details>

---

### 6. ARM-RSPA: Augmented Reality Meeting with Real-Time Summarization and Playback Assistant
- **Authors**: Yu-Hsiang Chen, Xing-You Chen, Hsing-Yuan Wang et al. (6 authors)
- **Date**: 2026-12-13 | **Links**: [Abstract](https://arxiv.org/abs/2612.20534v1) | [PDF](https://arxiv.org/pdf/2612.20534v1)
- **Status**: [ ] Unread  |  [ ] Dissected for Social Post

<details>
<summary><b>📖 Abstract / Summary (click to expand)</b></summary>

Augmented Reality (AR) meetings enable immersive collaboration but impose high cognitive load because speech, visual context, and 3D spatial interactions aretransientanddifficulttoreview.Thisworkinvestigateswhetherreal- time summarization combined with spatial playback can improve understanding in synchronous AR collaboration. We propose ARM-RSPA, an AR meeting system that integrates Whisper, CLIP, LLaVA-Next, retrieval-augmented gener- ation, and an application-specific multi-agent orchestration pipeline. The system synchronizes user-specific views, records interaction events, retrieves relevant meeting segments from user queries, and reconstructs 3D object manipula- tions for contextual playback. A controlled user study (N=11) compared ARM-RSPA with traditional video meetings and AR-only meetings. ARM-RSPA significantly improved information recall (p <0.05) and usability while reducing cognitive load measured through the NASA Task Load Index (NASA-TLX). The results show that integrating multimodal summarization with spatial playback can mitigate the split-attention effect in AR meetings and provide an effective external memory mechanism for reviewing collaborative 3D interactions.

</details>

---

### 7. AI Reliance and Critical Thinking: A Taxonomy of Definitions and Measures
- **Authors**: Sahar Babaei, Saeed Nosratabadi, Parisa Omidmand
- **Date**: 2026-12-13 | **Links**: [Abstract](https://arxiv.org/abs/2612.20512v1) | [PDF](https://arxiv.org/pdf/2612.20512v1)
- **Status**: [ ] Unread  |  [ ] Dissected for Social Post

<details>
<summary><b>📖 Abstract / Summary (click to expand)</b></summary>

Relying on generative artificial intelligence (AI) may weaken critical thinking, but studies name, define and measure reliance differently. This systematic review compares these approaches and maps which links between the two have been tested. Searches with no start date, up to August 2026, yielded 69 empirical studies. AI dependence and AI reliance were the most common terms. More than half of the studies gave no definition, and the same terms were defined either as excessive or harmful use or as a neutral extent of reliance. Most studies used self-report; only 15 of 43 questionnaire studies reported their items. The link from AI reliance to critical thinking was tested often but almost always cross-sectionally, while its reverse direction, change over time and proposed explanations were rarely or never tested. The review offers a taxonomy of terms, definitions and measures, an item-level questionnaire inventory and a map of tested and assumed links.

</details>

---

### 8. Arc-Length Neural Swipe and Tap Decoding Across Alphabetic and Brahmic Keyboards
- **Authors**: Mike Sun
- **Date**: 2026-12-13 | **Links**: [Abstract](https://arxiv.org/abs/2612.20442v1) | [PDF](https://arxiv.org/pdf/2612.20442v1)
- **Status**: [ ] Unread  |  [ ] Dissected for Social Post

<details>
<summary><b>📖 Abstract / Summary (click to expand)</b></summary>

Neural swipe decoders trained on time-resampled touch streams perform well when touch callbacks arrive evenly, yet mobile event delivery can stall during host-app UI work, bunching samples together. Scaling a single keyboard binary across dozens of scripts also strains compact 1-byte tries once Indic abugidas exceed 64 non-ASCII symbols. We describe a zero-copy mmap C++ keyboard engine supporting tap and swipe input across 91 alphabetic and abugida languages (96 language packs, 180 layouts) within 320 KiB of dirty heap. Building on FUTO Swipe's 2D cosine-basis CTC spatial head, we discard touch timestamps and parameterize trajectories by equispaced arc-length differential geometry in a 1.49 MiB FP16 convolutional encoder. In matched-capacity comparisons, temporal resampling retains a 1.25 percentage-point advantage on low-jitter traces with language context, but an injected 80 ms UI stall lowers its Top-1 accuracy by 1.73 percentage points (3.23 percentage points context-free), whereas arc-length features remain unchanged and reach 93.03% Top-1 across 46,204 public English test swipes. Separately, reclaiming 90 UTF-8-disjoint byte codes under a 96-symbol per-pack ceiling preserves 1-byte trie transitions across all packs. On retargeted swipe trajectories for a 48-key Hindi Devanagari layout, the shared encoder achieves 96.01% in-vocabulary Top-3 recall without language-specific retraining.

</details>

---
