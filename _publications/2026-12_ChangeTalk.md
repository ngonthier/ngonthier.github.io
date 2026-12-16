---
title: "The Change You Want To Talk About: Spatial and narrative Change Detection in Earth Observation with a single VLM architecture"
collection: publications
permalink: /publication/2026-12_ChangeTalk
excerpt: 'LOSCAR is a multi-task vision-language model that unifies natural-language description and spatial localization of changes between two Earth observation images under a single prompt-driven, open-vocabulary paradigm.'
date: 2026-12-01
venue: preprint
github: 
paperurl: https://arxiv.org/pdf/2612.03848.pdf
citation: 'Benidir Y. (2026). &quot; The Change You Want To Talk About: Spatial and narrative Change Detection in Earth Observation with a single VLM architecture&quot; <i>preprint</i>.'
teaser: OverviewLOSCAR.png
---

[Yanis Benidir](https://yb23.github.io/), [Elliot Vincent](https://elliotvincent.github.io/), [Clément Mallet](https://www.umr-lastig.fr/clement-mallet/) and  **Nicolas Gonthier**

[PDF](https://arxiv.org/abs/2612.03848) - [HF Dataset Page - Coming soon]() - [Project Page - Coming Soon](https://yb23.github.io/projects/cywta/) - [Code - Coming soon]()

Abstract
======

Bi-temporal change detection (CD) of Earth Observation images is fragmented into disconnected spatial and textual prediction tasks. While recent vision language models (VLM) explore open-vocabulary and query-driven challenges, their semantic flexibility is often constrained by decoupled, post-hoc matching pipelines. Besides, they often struggle to capture fine-grained temporal dynamics and remain restricted to isolated tasks, such as dense prediction, captioning, or grounding. We propose LOSCAR, a multi-task VLM capable of addressing diverse CD tasks under a unique paradigm, through specific prompting. By integrating a spatio-temporal architecture with a spatial decoder that translates multimodal features into dense image masks, our model jointly generates natural language descriptions and explicit spatial outputs under a continuous open-vocabulary regime. After multi-dataset training, our experiments show that LOSCAR achieves state-of-the-art results in change captioning while delivering accurate spatial localization and robust reasoning on complex semantic change trajectories.

Keywords
======
* Change Detection
* Vison-Language Model
* Change Captioning
* Open Vocabulary
* Very High Resolution

LOSCAR Overview.
# ![The Change You Want To Talk Overview.](https://ngonthier.github.io/images/OverviewLOSCAR.png)

LOSCAR jointly provides spatial and narrative information for the visual-questionanswering task (FSC-180k dataset). The answer comes with pre- and post- dense semantic masks, using the open vocabulary labels discovered from the labels available in the initial dataset.
# ![LOSCAR output.](https://ngonthier.github.io/images/LOSCAR_output.png)
