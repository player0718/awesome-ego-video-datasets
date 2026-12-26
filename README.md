<div align="center">

# 🎥 Awesome Egocentric Video Datasets

**📜 A Curated List of Egocentric (First-Person) Video Datasets, Benchmarks, and Tools**

<p align="center">
  <img src="banner.svg" alt="First-person view of hands building a toy house, surrounded by icons for the eight research themes" width="100%">
</p>

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Papers & Surveys](https://img.shields.io/badge/Papers-Surveys-blue.svg)](#papers--surveys)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

</div>

## Overview

<p align="center">
  <img src="overview.png" alt="Overview of egocentric video datasets" width="100%">
</p>

This catalog groups datasets and benchmarks into eight themes by their main training objective or evaluation task. Each dataset has one primary entry, with cross-links for related tasks.

Flagship resources (⭐) appear first in dataset lists, benchmark tables, and Papers & Surveys. Within each group, entries run from newest to oldest by publication date or, for data-only resources, the date of the official data card or release announcement. Dates show the available precision.

- 📚 [Papers & Surveys](#papers--surveys)
- 💬 [Vision-Language Understanding & Reasoning](#vision-language-understanding-reasoning)
- 🤖 [Human-to-Robot Learning & Skill Transfer](#human-to-robot-learning-skill-transfer)
- 🧩 [Planning, Procedures & Assistance](#planning-procedures-assistance)
- 🧠 [Memory & Long-Horizon Understanding](#memory-long-horizon-understanding)
- ⏱️ [Action Understanding, Captioning & Anticipation](#action-understanding-captioning-anticipation)
- ✋ [Hand-Object Interaction, Contact & Affordances](#hand-object-interaction-contact-affordances)
- 🗺️ [Spatial Understanding & Physical Reasoning](#spatial-understanding-physical-reasoning)
- 🎬 [Video Generation & World Models](#video-generation-world-models)
- 🛠️ [Tools & Libraries](#tools-and-libraries) | 🔗 [Related Awesome Lists](#-related-awesome-lists) | 🤝 [Contributing](#-contributing) | ❤️ [Contact](#contact) | 📄 [License](#license)

## Papers & Surveys

For a general introduction, see the [survey by Li et al.](#survey-egocentric-vision).

- [⭐️] **Challenges and Trends in Egocentric Vision: A Survey** (2025-03-19)<a name="survey-egocentric-vision"></a> — Li et al., 2025 survey of datasets, tasks, benchmarks, and open challenges in egocentric vision.
  [![arXiv](https://img.shields.io/badge/arXiv-2503.15275-b31b1b.svg)](https://arxiv.org/abs/2503.15275)

- [⭐️] **Ego4D: Around the World in 3,000 Hours of Egocentric Video** (2022-06) — Flagship corpus paper introducing the large-scale Ego4D benchmark suite.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/CVPR2022/html/Grauman_Ego4D_Around_the_World_in_3000_Hours_of_Egocentric_Video_CVPR_2022_paper.html) [![arXiv](https://img.shields.io/badge/arXiv-2110.07058-b31b1b.svg)](https://arxiv.org/abs/2110.07058)

- [⭐️] **Rescaling Egocentric Vision: Collection, Pipeline and Challenges for EPIC-KITCHENS-100** (2021-10-20) — Canonical kitchen benchmark paper for action recognition, detection, and anticipation.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://link.springer.com/article/10.1007/s11263-021-01531-2)

- **From Egocentric Human Video to Robot Manipulation in the Era of Embodied Intelligence** (2026-11-10)<a name="survey-human-to-robot"></a> — Four-paradigm survey of human-video supervision, embodiment transfer, representation pretraining, and latent action/dynamics learning, with related datasets and evaluation considerations.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.13610-b31b1b.svg)](https://arxiv.org/abs/2611.13610)

- **When the Past Shapes Action: Understanding Embodied Memory** (2026-10-30)<a name="survey-embodied-memory"></a> — Survey of embodied memory requirements, representations, and architectures, emphasizing which benchmarks require historical evidence for decisions.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.41688-b31b1b.svg)](https://arxiv.org/abs/2610.41688)

- **AI Smart Glasses for Wearable Intelligence: From Egocentric Sensing to Agentic Personalization** (2026-09-17)<a name="survey-wearable-intelligence"></a> — Survey of smart-glasses sensing, constrained computing, interaction, personalized assistance, and application-driven evaluation.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.19793-b31b1b.svg)](https://arxiv.org/abs/2609.19793)

- **From Seeing to Acting: Smart Glasses as First-Person Intelligence Platforms** (2026-08-25)<a name="survey-first-person-platforms"></a> — Survey connecting first-person perception, persistent context, interaction, and action, with device capabilities, datasets, deployment criteria, and evaluation frameworks.
  [![arXiv](https://img.shields.io/badge/arXiv-2608.24877-b31b1b.svg)](https://arxiv.org/abs/2608.24877) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/zhangzjn/awesome-smart-glasses)

- **Vision-Language Models for Egocentric Video: From Hand-Object Interaction to Embodied AI** (2026-08-19)<a name="survey-egocentric-vlms"></a> — Survey of egocentric VLMs spanning datasets, hand-object interaction, temporal reasoning, multimodal learning, wearable assistance, and human-to-robot transfer.
  [![arXiv](https://img.shields.io/badge/arXiv-2608.18671-b31b1b.svg)](https://arxiv.org/abs/2608.18671)

- **Position: Life-Logging Video Streams Make the Privacy-Utility Trade-off Inevitable** (2026-05-11)<a name="paper-lifelogging-privacy"></a> — Position paper arguing that privacy leakage in always-on wearable video should be evaluated across the full data and model pipeline with standardized metrics and benchmarks.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.10404-b31b1b.svg)](https://arxiv.org/abs/2605.10404)

- **Building Egocentric Procedural AI Assistant: Methods, Benchmarks, and Challenges** (2025-11-17)<a name="survey-procedural-assistance"></a> — Li et al., 2025 survey and benchmark paper of egocentric procedural activity understanding, focus on building egocentric procedural AI assistant.
  [![arXiv](https://img.shields.io/badge/arXiv-2511.13261-b31b1b.svg)](https://arxiv.org/abs/2511.13261) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/z1oong/Building-Egocentric-Procedural-AI-Assistant)

- **Bridging Perspectives: A Survey on Cross-view Collaborative Intelligence with Egocentric-Exocentric Vision** (2025-06-06)<a name="survey-ego-exo-vision"></a> — Cross-view survey covering ego-exo collaboration, paired capture, and collaborative perception.
  [![arXiv](https://img.shields.io/badge/arXiv-2506.06253-b31b1b.svg)](https://arxiv.org/abs/2506.06253)

- **HD-EPIC: A Highly-Detailed Egocentric Video Dataset** (2025-02-06) — Dataset paper introducing fine-grained kitchen understanding with dense multimodal annotations.
  [![arXiv](https://img.shields.io/badge/arXiv-2502.04144-b31b1b.svg)](https://arxiv.org/abs/2502.04144)

- **Ego-Exo4D: Understanding Skilled Human Activity from First- and Third-Person Perspectives** (2024-06) — Large-scale paired ego-exo dataset paper spanning skilled activity and multiview understanding.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/CVPR2024/html/Grauman_Ego-Exo4D_Understanding_Skilled_Human_Activity_from_First-_and_Third-Person_Perspectives_CVPR_2024_paper.html) [![arXiv](https://img.shields.io/badge/arXiv-2311.18259-b31b1b.svg)](https://arxiv.org/abs/2311.18259)

- **EgoExoLearn: A Dataset for Bridging Asynchronous Ego- and Exo-centric View of Procedural Activities in Real World** (2024-06) — Procedural ego-exo paper focused on asynchronous activity alignment in real environments.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/CVPR2024/html/Huang_EgoExoLearn_A_Dataset_for_Bridging_Asynchronous_Ego-_and_Exo-centric_View_CVPR_2024_paper.html)

- **EgoSchema: A Diagnostic Benchmark for Very Long-form Video Language Understanding** (2023-08-17) — Benchmark paper targeting long-form memory and reasoning over egocentric video.
  [![arXiv](https://img.shields.io/badge/arXiv-2308.09126-b31b1b.svg)](https://arxiv.org/abs/2308.09126)

- **Charades-Ego: A Large-Scale Dataset of Paired Third and First Person Videos** (2018-04-25) — Early paired ego-exo benchmark for activity transfer and alignment.
  [![arXiv](https://img.shields.io/badge/arXiv-1804.09626-b31b1b.svg)](https://arxiv.org/abs/1804.09626)

<a name="vision-language-understanding-reasoning"></a>

## 💬 Vision-Language Understanding & Reasoning

> Video–language alignment, general question answering, multimodal reasoning, and instruction data for egocentric video.

### Datasets at a glance

| Name | Date | Scale | Key tasks | Paper | Link |
| --- | --- | --- | --- | --- | --- |
| ⭐ HD-EPIC | 2025-02-06 | ~41 h / dense labels | Fine-grained kitchen, VQA | [Paper](https://arxiv.org/abs/2502.04144) | [Site](https://hd-epic.github.io/) |
| ⭐ Ego4D | 2022-06 | ~3,670 h | Video–language alignment, temporal grounding of natural language queries, activity forecasting | [Paper](https://openaccess.thecvf.com/content/CVPR2022/html/Grauman_Ego4D_Around_the_World_in_3000_Hours_of_Egocentric_Video_CVPR_2022_paper.html) · [arXiv](https://arxiv.org/abs/2110.07058) | [Site](https://ego4d-data.org/) |
| EgoIDK | 2026-12-07 | 490 Ego4D clips / 490 questions | Abstention under missing visual evidence | [Paper](https://arxiv.org/abs/2612.11598) | [Site](https://berasidavide.github.io/EgoIDK) · [Code](https://github.com/BerasiDavide/EgoIDK) · [HF](https://huggingface.co/datasets/daviBera/EgoIDK) |
| GROW | 2026-12-01 | ~10 h / 8 crops / 17 operations | Orchard decision reasoning | [Paper](https://arxiv.org/abs/2612.00853) | [Site](https://dahlian00.github.io/GROWPage/) · [Repository](https://github.com/dahlian00/GROW) |
| EgoSPARK | 2026-11-30 | 29.8K QA pairs / 13 ego datasets | Grounded causal video reasoning | [Paper](https://arxiv.org/abs/2611.40737) | N/A |
| EgoChemBench | 2026-11-20 | 14 task types | Laboratory video understanding | N/A | [Site](https://ankitala.github.io/EgoChem/) · [Code](https://github.com/ankitala/EgoChem) · [HF](https://huggingface.co/datasets/ankilok/EgoChemBench) · [HF full](https://huggingface.co/datasets/ankilok/EgoChemBench-Full) |
| EgoOmniWorld | 2026-10-13 | 24,166 QA groups / 20,284 train / 3,882 test | Unified ego–action–world understanding | [Paper](https://arxiv.org/abs/2610.18499) | N/A |
| STOU | 2026-10-13 | 2,902 paper queries / 1,952 released instances | Safety understanding across harm targets | [Paper](https://arxiv.org/abs/2610.17728) | [Site](https://onedayoneyeah.github.io/safety-for-whom/) · [HF](https://huggingface.co/datasets/Chloeing/STOU) |
| TempCloze | 2026-09-01 | 1,521 videos / 7 sources | Visual temporal cloze reasoning | [Paper](https://arxiv.org/abs/2609.01515) | [Code](https://github.com/CedricPei/Temporal-Cloze) · [HF](https://huggingface.co/datasets/CedPei/TempCloze) |
| ClearText-Video (CTVid) | 2026-08-28 | 4,639 videos / 220K+ QA | Scene-text VideoQA, restoration | [Paper](https://arxiv.org/abs/2608.28784) | [Site](https://jinlong17.github.io/CTVid-Bench/) · [Code](https://github.com/jinlong17/CTVid-Bench) · [HF](https://huggingface.co/datasets/jinlong17/CTVid-Bench) |
| CrossView | 2026-08-16 | ~6K questions / 4 domains | Multi-camera video QA | [Paper](https://arxiv.org/abs/2608.15539) | [Site](https://utaustin-swarmlab.github.io/CrossView/) |
| RealTimeVideo-Instruct-112K | 2026-08-13 | 112,102 instruction samples | Streaming QA and captioning | [Paper](https://arxiv.org/abs/2608.13416) | [HF](https://huggingface.co/datasets/zeyun-zhong/RealTimeVideo-Instruct-112K) |
| EgoCross | 2026-08-05 | 798 clips / 957 QA | Cross-domain egocentric VideoQA | [Paper](https://arxiv.org/abs/2608.04589) | [Site](https://egocross-benchmark.github.io/) · [Code](https://github.com/EgoCross-Benchmark/EgoCrossCodes) |
| EgoSafe-Bench | 2026-07-29 | 3K clips / 12K evaluation samples | Visual safety, forensic reasoning | [Paper](https://arxiv.org/abs/2607.26518) | N/A |
| LongEgoRefer | 2026-07-02 | 1,498 refs / avg. 45 min | Long-form video REC, grounding | [Paper](https://arxiv.org/abs/2607.02096) | [GitHub](https://github.com/shunya-kato/LongEgoRefer) |
| EgoSAT | 2026-06-23 | 1,997 videos / 165 h / 4.8K QA | Streaming interaction understanding | [Paper](https://arxiv.org/abs/2606.24422) | [Site](https://leiyj23.github.io/EgoSAT/) |
| MM-Conv | 2026-05-20 | 6.7 h / 4,211 expressions | Context-aware 3D dialogue grounding | [Paper](https://arxiv.org/abs/2605.21796) | N/A |
| EgoCoT-Bench | 2026-05-19 | 351 videos / 3,172 QA | Grounded operation-centric CoT QA | [Paper](https://arxiv.org/abs/2605.19559) | [Site](https://dstardust.github.io/EgoCoT/) |
| EgoIntrospect | 2026-05-17 | 180 h / 60 subjects | Internal-state reasoning, memory | [Paper](https://arxiv.org/abs/2605.17262) | [Site](https://ego-introspect.github.io/) |
| Minerva-Ego | 2026-05-14 | 1,160 QA / 156 videos | Spatiotemporal reasoning traces | [Paper](https://arxiv.org/abs/2605.15342) | [GitHub](https://github.com/google-deepmind/neptune) |
| EgoEsportsQA | 2026-04-14 | 1,745 QA pairs | Esports VideoQA, reasoning | [Paper](https://arxiv.org/abs/2604.12320) | N/A |
| GameplayQA | 2026-03-25 | ~2.4K QA / 15 task categories | POV-synced multi-video gameplay QA | [Paper](https://arxiv.org/abs/2603.24329) | [Site](https://hats-ict.github.io/gameplayqa/) |
| EgoNight | 2025-10-07 | 90 videos / 3,658 QA pairs | Nighttime VQA, day–night robustness | [Paper](https://arxiv.org/abs/2510.06218) | [Site](https://insait-institute.github.io/EgoNight/) |
| E³ (Exploring Embodied Emotion) | 2024-12-16 | 50+ h | Emotion, multimodal ego | [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/d611d5c0251d9680f869c5d2c46c6fcd-Abstract-Datasets_and_Benchmarks_Track.html) | [GitHub](https://github.com/Exploring-Embodied-Emotion-official/E3) |
| EgoClip | 2022-06-03 | 3.8M clip–text pairs | Video-language pretraining | [Paper](https://arxiv.org/abs/2206.01670) | [GitHub](https://github.com/showlab/EgoVLP) |
| EgoCom | 2020 | 38.5 h conversation | Multiperson ego dialog | [Paper](https://doi.org/10.1109/TPAMI.2020.3025105) | [GitHub](https://github.com/facebookresearch/EgoCom-Dataset) |
| EgoVQA | 2019-10 | 600+ QAs | Video QA | [Paper](https://openaccess.thecvf.com/content_ICCVW_2019/html/EPIC/Fan_EgoVQA_-_An_Egocentric_Video_Question_Answering_Benchmark_Dataset_ICCVW_2019_paper.html) | N/A |

### Entries

- [⭐️] **HD-EPIC** (2025-02-06) — ~41 h of densely labeled cooking video with recipe steps, audio events, gaze, 3D grounding, and VQA supervision.
  [![arXiv](https://img.shields.io/badge/arXiv-2502.04144-b31b1b.svg)](https://arxiv.org/abs/2502.04144) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://hd-epic.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/hd-epic/hd-epic-annotations)

- [⭐️] **Ego4D** (2022-06)<a name="resource-ego4d"></a> — A multi-task corpus of about 3,670 hours of first-person video with timestamped text narrations. In the Natural Language Queries (NLQ) task, models locate the interval in a past recording that answers a free-form question.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/CVPR2022/html/Grauman_Ego4D_Around_the_World_in_3000_Hours_of_Egocentric_Video_CVPR_2022_paper.html) [![arXiv](https://img.shields.io/badge/arXiv-2110.07058-b31b1b.svg)](https://arxiv.org/abs/2110.07058) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ego4d-data.org/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/facebookresearch/Ego4d)

- **EgoIDK** (2026-12-07) — Each 20-second clip has a human-verified question. Of the 490 questions, 239 are answerable and 251 lack sufficient visual evidence. The release includes annotations, video IDs, clip preparation scripts and evaluation code. The source videos require Ego4D access.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.11598-b31b1b.svg)](https://arxiv.org/abs/2612.11598) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://berasidavide.github.io/EgoIDK) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/BerasiDavide/EgoIDK) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/daviBera/EgoIDK)

- **GROW** (2026-12-01) — Egocentric fieldwork with complementary external views and expert explanations across 30 crop-operation combinations. Reasoning, visual-evidence, and agricultural-knowledge questions diagnose distinct components of cultivation decisions. Official code and dataset release are pending.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.00853-b31b1b.svg)](https://arxiv.org/abs/2612.00853) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://dahlian00.github.io/GROWPage/) [Repository](https://github.com/dahlian00/GROW)

- **EgoSPARK** (2026-11-30) — Questions pair answers with key-event intervals, interaction-participant boxes and functional roles, associations, and typed event dependencies. Provides 25.9K training and 3.9K evaluation questions, including 1.6K with human-verified evidence. A separate public download was not verified.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.40737-b31b1b.svg)](https://arxiv.org/abs/2611.40737)

- **EgoChemBench** (2026-11-20) — The benchmark tests how models interpret first-person recordings of real chemistry experiments across 14 task types. The project provides evaluation code and a leaderboard. Both the standard and full datasets require approval.
  [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ankitala.github.io/EgoChem/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/ankitala/EgoChem) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/ankilok/EgoChemBench) [![🤗 full](https://img.shields.io/badge/%F0%9F%A4%97-full-yellow.svg)](https://huggingface.co/datasets/ankilok/EgoChemBench-Full)

- **EgoOmniWorld** (2026-10-13) — Evidence-grounded video/audio questions organized by states, directed relations, dependency chains, and feedback loops. Supports single- and multi-turn interaction understanding; the paper announces data, code, and model release.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.18499-b31b1b.svg)](https://arxiv.org/abs/2610.18499)

- **STOU** (2026-10-13) — Egocentric audiovisual/text queries separate harm to the wearer, nearby people, and wider society, scoring risk understanding independently of refusal. The gated release contains 1,952 instances over 713 source clips with queries, labels, and synthesized speech; obtain source video separately.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.17728-b31b1b.svg)](https://arxiv.org/abs/2610.17728) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://onedayoneyeah.github.io/safety-for-whom/) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Chloeing/STOU)

- **TempCloze** (2026-09-01)<a name="resource-tempcloze"></a> — Missing-middle video selection with semantic, temporal-alignment, and progression distractors. Primarily long-take and egocentric footage from seven sources; includes third-person material. Public metadata and evaluation code are available; source recordings are obtained separately.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.01515-b31b1b.svg)](https://arxiv.org/abs/2609.01515) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/CedricPei/Temporal-Cloze) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/CedPei/TempCloze)

- **ClearText-Video (CTVid)** (2026-08-28) — Text-rich egocentric videos with 550K+ frames, 1.6M human-verified text annotations, and Chinese/English QA. Matched original, degraded, and restored versions evaluate text fidelity and reasoning across video quality conditions. The public evaluation release contains GT, blur, and downsample_x4 videos plus QA v2; other paper conditions are outside that download.
  [![arXiv](https://img.shields.io/badge/arXiv-2608.28784-b31b1b.svg)](https://arxiv.org/abs/2608.28784) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://jinlong17.github.io/CTVid-Bench/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/jinlong17/CTVid-Bench) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/jinlong17/CTVid-Bench)

- **CrossView** (2026-08-16) — ~6K multi-camera video questions across autonomous driving, surveillance, ego/exo activity, and robotics, including 4–7 synchronized Ego-Exo4D cameras per egocentric question.
  [![arXiv](https://img.shields.io/badge/arXiv-2608.15539-b31b1b.svg)](https://arxiv.org/abs/2608.15539) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://utaustin-swarmlab.github.io/CrossView/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/UTAustin-SwarmLab/CrossView) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/SWARM-Lab/CrossView)

- **RealTimeVideo-Instruct-112K** (2026-08-13) — StreamTTT training annotations whose questions are posed when evidence first becomes visible. Includes Ego4D, Aria Digital Twin, and EgoTimeQA alongside general-video sources; source videos are obtained separately. Provides 22,493 Ego4D and 6,861 ADT samples.
  [![arXiv](https://img.shields.io/badge/arXiv-2608.13416-b31b1b.svg)](https://arxiv.org/abs/2608.13416) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/zeyun-zhong/StreamTTT) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/zeyun-zhong/RealTimeVideo-Instruct-112K)

- **EgoCross** (2026-08-05) — 798 clips and 957 human-verified QA pairs across surgery, industrial assembly, extreme sports, and animal perspectives, designed to test cross-domain generalization beyond daily-life egocentric video.
  [![arXiv](https://img.shields.io/badge/arXiv-2608.04589-b31b1b.svg)](https://arxiv.org/abs/2608.04589) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egocross-benchmark.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/EgoCross-Benchmark/EgoCrossCodes) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/myuniverse/EgoCross)

- **EgoSafe-Bench** (2026-07-29) — 12K evaluation samples formed from 3K mobile-captured first-person clips and hierarchical QA chains for feature anchoring, blind-spot deduction, intent inference, and logically consistent visual-safety reasoning.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.26518-b31b1b.svg)](https://arxiv.org/abs/2607.26518)

- **LongEgoRefer** (2026-07-02)<a name="resource-longegorefer"></a> — 1,498 referring expressions over long-form Ego4D videos averaging 45 minutes, requiring temporal and spatial localization of sparse referred objects in untrimmed egocentric recordings.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.02096-b31b1b.svg)](https://arxiv.org/abs/2607.02096) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/shunya-kato/LongEgoRefer)

- **EgoSAT** (2026-06-23) — 1,997 Ego4D videos (165 h) with ~4.8K QA pairs for streaming egocentric interaction understanding, covering retrospective, present, and prospective reasoning under partial observability.
  [![arXiv](https://img.shields.io/badge/arXiv-2606.24422-b31b1b.svg)](https://arxiv.org/abs/2606.24422) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://leiyj23.github.io/EgoSAT/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/leiyj23/EgoSAT) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/YijiaLeithu/EgoSAT)

- **MM-Conv** (2026-05-20) — 6.7 h of egocentric VR interaction with synchronized speech, motion, gaze, 3D scene geometry, and 4,211 verified referring expressions for context-aware conversational grounding; full public release is described as following camera-ready.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.21796-b31b1b.svg)](https://arxiv.org/abs/2605.21796)

- **EgoCoT-Bench** (2026-05-19) — 3,172 verifiable QA pairs over 351 first-person videos (sourced from Ego4D, EPIC-KITCHENS, Charades-Ego, MECCANO, and HD-EPIC) with step-by-step rationale annotations for evaluating grounded operation-centric chain-of-thought reasoning in MLLMs.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.19559-b31b1b.svg)](https://arxiv.org/abs/2605.19559) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://dstardust.github.io/EgoCoT/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/DStardust/EgoCoT) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/DStardust/EgoCoT-Bench)

- **EgoIntrospect** (2026-05-17) — 180 h of user-driven egocentric recordings from 60 subjects with synchronized video, audio, gaze, motion, and physiological signals for affective experience, request intent, and cognitive-memory reasoning; the paper states data will be made public.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.17262-b31b1b.svg)](https://arxiv.org/abs/2605.17262) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ego-introspect.github.io/)

- **Minerva-Ego** (2026-05-14) — 1,160 hand-crafted multiple-choice questions over 156 HD-EPIC egocentric videos, paired with dense spatiotemporal human reasoning traces and object masks for diagnosable video reasoning.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.15342-b31b1b.svg)](https://arxiv.org/abs/2605.15342) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/google-deepmind/neptune)

- **EgoEsportsQA** (2026-04-14) — 1,745 expert QA pairs from first-person shooter esports videos for testing fast virtual-scene perception and tactical reasoning.
  [![arXiv](https://img.shields.io/badge/arXiv-2604.12320-b31b1b.svg)](https://arxiv.org/abs/2604.12320)

- **GameplayQA** (2026-03-25) — ~2.4K QA pairs across 15 task categories and 3 cognitive levels for decision-dense, POV-synced multi-video understanding of multi-agent 3D gameplay, with densely labeled first-person player viewpoints (1.22 labels/sec); egocentric viewpoints are virtual/synthetic. ACL 2026.
  [![arXiv](https://img.shields.io/badge/arXiv-2603.24329-b31b1b.svg)](https://arxiv.org/abs/2603.24329) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://hats-ict.github.io/gameplayqa/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/HATS-ICT/GameplayQA) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/wangyz1999/GameplayQA)

- **EgoNight** (2025-10-07) — Real and synthetic first-person videos with aligned day–night subsets and an additional night-only subset; 12 QA types evaluate low-light understanding. Introduced in a 2025 preprint and published at ICLR 2026, with auxiliary depth and day–night retrieval tasks.
  [![arXiv](https://img.shields.io/badge/arXiv-2510.06218-b31b1b.svg)](https://arxiv.org/abs/2510.06218) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://insait-institute.github.io/EgoNight/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/insait-institute/EgoNight) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/INSAIT-Institute/EgoNight)

- **E³ (Exploring Embodied Emotion)** (2024-12-16) — 50+ h; Emotion, multimodal ego.
  [![Paper](https://img.shields.io/badge/Paper-NeurIPS24-b31b1b.svg)](https://proceedings.neurips.cc/paper_files/paper/2024/hash/d611d5c0251d9680f869c5d2c46c6fcd-Abstract-Datasets_and_Benchmarks_Track.html) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Exploring-Embodied-Emotion-official/E3)

- **EgoClip** (2022-06-03) — 3.8M clip–text pairs; Video-language pretraining.
  [![arXiv](https://img.shields.io/badge/arXiv-2206.01670-b31b1b.svg)](https://arxiv.org/abs/2206.01670) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/showlab/EgoVLP)

- **EgoCom** (2020) — 38.5 h conversation; Multiperson ego dialog.
  [![Paper](https://img.shields.io/badge/Paper-DOI-b31b1b.svg)](https://doi.org/10.1109/TPAMI.2020.3025105) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/facebookresearch/EgoCom-Dataset)

- **EgoVQA** (2019-10) — 600+ QAs; Video QA.
  [![Paper](https://img.shields.io/badge/Paper-ICCVW19-b31b1b.svg)](https://openaccess.thecvf.com/content_ICCVW_2019/html/EPIC/Fan_EgoVQA_-_An_Egocentric_Video_Question_Answering_Benchmark_Dataset_ICCVW_2019_paper.html)

*See also* · [EgoTools-Data / EgoTools-Bench](#resource-egotools) (tool-use QA) · [HowToDIV](#resource-howtodiv) (procedural dialogue) · [EgoSchema](#resource-egoschema) (long-video QA) · [RekaDaily-10k](#resource-rekadaily-10k) (captioned clips for video–language pretraining) · [EgoLayout-Bench](#resource-egolayout-bench) (3D layout from sparse views)

*Related reading* · [Egocentric vision–language models](#survey-egocentric-vlms)

### Benchmarks built on these datasets

| Benchmark | Capability | Primary data | Official link | Notes |
| --- | --- | --- | --- | --- |
| ⭐ HD-EPIC (2025-02-06) | Fine-grained kitchen understanding, VQA | HD-EPIC | [Site](https://hd-epic.github.io/) | Dataset+benchmark |
| ⭐ Ego4D (2022-06) | Episodic memory, including temporal grounding of natural language queries | Ego4D | [Site](https://ego4d-data.org/) · [NLQ task](https://ego4d-data.org/docs/benchmarks/episodic-memory/) | The suite also covers forecasting, hand–object interaction, audiovisual diarization, and social interaction |
| EgoIDK (2026-12-07) | Abstention with missing visual evidence | Ego4D | [Paper](https://arxiv.org/abs/2612.11598) · [Site](https://berasidavide.github.io/EgoIDK) · [Code](https://github.com/BerasiDavide/EgoIDK) · [HF](https://huggingface.co/datasets/daviBera/EgoIDK) | 490 questions with answerability labels and reasons for missing evidence. |
| GROW (2026-12-01) | Orchard decision reasoning | GROW | [Paper](https://arxiv.org/abs/2612.00853) · [Site](https://dahlian00.github.io/GROWPage/) · [Repository](https://github.com/dahlian00/GROW) | Agricultural ego/exo recordings; data/code pending |
| EgoSPARK (2026-11-30) | Grounded causal video reasoning | EgoSPARK | [Paper](https://arxiv.org/abs/2611.40737) | Derived annotations and causal-evidence benchmark |
| GlassGround (2026-11-25) | GUI grounding from wearable camera observations | 3,250 paired tasks / 4 devices / 4 viewing conditions | [Paper](https://arxiv.org/abs/2611.33760) · [Code](https://github.com/yunnw/GlassGround) · [HF](https://huggingface.co/datasets/yunnwa/GlassGround) | Image-only wearable/screenshot benchmark; data and scorer released |
| EgoChemBench (2026-11-20) | Laboratory video reasoning | EgoChemBench | [Site](https://ankitala.github.io/EgoChem/) · [Code](https://github.com/ankitala/EgoChem) · [HF](https://huggingface.co/datasets/ankilok/EgoChemBench) · [HF full](https://huggingface.co/datasets/ankilok/EgoChemBench-Full) | 14 task types with a public leaderboard. Both data packages require approval. |
| Ego-ExBind (2026-11-19) | Pretraining exposure versus verb–noun binding | EgoClip exposure ledger + EPIC-KITCHENS-100 MIR | [Paper](https://arxiv.org/abs/2611.26120) | Diagnostic splits and noun/verb-swap controls |
| AgentVQA (2026-10-22) | Offline agentic visual understanding | 1,000 examples / 23 source datasets / 5 domains | [Paper](https://arxiv.org/abs/2610.31494) · [Site](https://zlab-princeton.github.io/AgentVQA/) · [Code](https://github.com/zlab-princeton/AgentVQA) · [HF](https://huggingface.co/datasets/AgentVQA/AgentVQA) | Mixed web, robot, ego-video, game, and spatial-planning domains |
| EgoOmniWorld (2026-10-13) | Unified ego–action–world understanding | EgoOmniWorld | [Paper](https://arxiv.org/abs/2610.18499) | Data/code/model release announced |
| STOU (2026-10-13) | Safety understanding across harm targets | STOU | [Paper](https://arxiv.org/abs/2610.17728) · [Site](https://onedayoneyeah.github.io/safety-for-whom/) · [HF](https://huggingface.co/datasets/Chloeing/STOU) | Gated annotation/audio release; source video separate |
| TempCloze (2026-09-01) | Visual temporal cloze reasoning | TempCloze | [Official](https://arxiv.org/abs/2609.01515) · [Code](https://github.com/CedricPei/Temporal-Cloze) · [HF](https://huggingface.co/datasets/CedPei/TempCloze) | Dataset+benchmark |
| ClearText-Video (CTVid) (2026-08-28) | Scene-text VideoQA, restoration | ClearText-Video (CTVid) | [Official](https://arxiv.org/abs/2608.28784) · [Site](https://jinlong17.github.io/CTVid-Bench/) · [Code](https://github.com/jinlong17/CTVid-Bench) · [HF](https://huggingface.co/datasets/jinlong17/CTVid-Bench) | Dataset+benchmark |
| Wearable privacy–utility benchmark (TGAP) (2026-08-26) | Utility QA versus private-attribute leakage | 3,221 paired image-question records | [Paper](https://arxiv.org/abs/2608.28691) | Image-based wearable-VLM privacy evaluation |
| CrossView (2026-08-16) | Multi-camera evidence integration across four domains | Ego-Exo4D / nuScenes / MEVA / AgiBot | [Site](https://utaustin-swarmlab.github.io/CrossView/) | Standalone |
| EgoCross (2026-08-05) | Cross-domain egocentric VideoQA in surgery, industry, sports, and animal views | EgoCross | [Site](https://egocross-benchmark.github.io/) · [Code](https://github.com/EgoCross-Benchmark/EgoCrossCodes) | Dataset+challenge |
| EgoSafe-Bench (2026-07-29) | Hierarchical visual-safety and forensic reasoning | EgoSafe-Bench | [Paper](https://arxiv.org/abs/2607.26518) | Dataset+benchmark |
| LongEgoRefer (2026-07-02) | Long-form egocentric spatiotemporal referring expression comprehension | Ego4D | [GitHub](https://github.com/shunya-kato/LongEgoRefer) | Standalone |
| EgoSAT (2026-06-23) | Retrospective, present, and prospective streaming VideoQA | Ego4D | [Site](https://leiyj23.github.io/EgoSAT/) | Standalone |
| MM-Conv (2026-05-20) | Context-aware grounding in spontaneous 3D dialogue | MM-Conv | [Paper](https://arxiv.org/abs/2605.21796) | Dataset+benchmark |
| EgoCoT-Bench (2026-05-19) | Grounded operation-centric chain-of-thought QA | Ego4D / EPIC-KITCHENS / Charades-Ego / MECCANO / HD-EPIC | [Site](https://dstardust.github.io/EgoCoT/) | Standalone |
| EgoBabyVLM / Machine-DevBench (2026-05-18) | Cross-modal learning from naturalistic egocentric video | Naturalistic infant/adult ego video corpora | [Paper](https://arxiv.org/abs/2605.19130) · [Code](https://github.com/facebookresearch/egobabyvlm) | Standalone |
| EgoIntrospect (2026-05-17) | User internal-state reasoning over multimodal egocentric streams | EgoIntrospect | [Site](https://ego-introspect.github.io/) | Dataset+benchmark |
| EgoWearBench (2026-05-15)<a name="benchmark-egowearbench"></a> | EgoLongQA, EgoConv, and EgoProactive | 700 validation samples per task | [HF](https://huggingface.co/datasets/facebook/wearable-ai) | Gated access; CC BY-NC 4.0; includes evaluation starter kit |
| Minerva-Ego (2026-05-14) | Egocentric multi-step VideoQA with spatiotemporal reasoning traces | HD-EPIC | [GitHub](https://github.com/google-deepmind/neptune) | Standalone |
| EgoEsportsQA (2026-04-14) | Esports VideoQA and tactical reasoning | EgoEsportsQA | [Paper](https://arxiv.org/abs/2604.12320) | Standalone |
| GameplayQA (2026-03-25) | Decision-dense POV-synced multi-video gameplay QA | GameplayQA | [Site](https://hats-ict.github.io/gameplayqa/) | Dataset+benchmark |
| EgoExoBench (2025-07-24) | Cross-perspective video understanding in MLLMs | Ego-Exo4D / LEMMA / EgoExoLearn / TF2023 / EgoMe / CVMHAT | [Paper](https://arxiv.org/abs/2507.18342) · [GitHub](https://github.com/ayiyayi/EgoExoBench) | Standalone |
| E³ (Exploring Embodied Emotion) (2024-12-16) | Emotion recognition, classification, localization, reasoning | E³ | [GitHub](https://github.com/Exploring-Embodied-Emotion-official/E3) | Standalone |
| EgoVQA (2019-10) | Egocentric video QA | EgoVQA | [Open Access (ICCVW 2019 / EPIC)](https://openaccess.thecvf.com/content_ICCVW_2019/html/EPIC/Fan_EgoVQA_-_An_Egocentric_Video_Question_Answering_Benchmark_Dataset_ICCVW_2019_paper.html) | Standalone |

<a name="human-to-robot-learning-skill-transfer"></a>

## 🤖 Human-to-Robot Learning & Skill Transfer

> Human demonstrations for robot learning, including action retargeting, imitation learning, vision–language–action training, and skill transfer across embodiments.

### Datasets at a glance

| Name | Date | Scale | Key tasks | Paper | Link |
| --- | --- | --- | --- | --- | --- |
| ⭐ Human-1M-100K | 2026-11-04 | 100K h public subset / 1M h collection | Human-experience pretraining for physical AI | N/A | [Data card](https://huggingface.co/datasets/nvidia/PhysicalAI-Human-1M-100K) |
| ⭐ Gen-HumanEgo | 2026-09-23 | 1,800+ h / 10,000+ tasks | Robot learning from 3D hand motion and subtask annotations | N/A | [Site](https://www.genrobot.ai/blog/gen-human-ego) · [HF](https://huggingface.co/datasets/genrobot2025/Gen-HumanEgo) |
| ⭐ EgoDex | 2025-05-16 | 829 h / 30K trajectories | Dexterous manipulation, pose | [Paper](https://arxiv.org/abs/2505.11709) | [GitHub](https://github.com/apple-aiml-research/ml-egodex) |
| Skilled Work Stereo | 2026-12-22 | 2.5 h / 61 episodes / 13 trades | Robot learning from skilled workshop work | N/A | [Data card](https://huggingface.co/datasets/augmentdata/skilled-work-stereo) |
| EgoAtlas | 2026-12-10 | ~1,000 h / 118 sites / 21 industries | Robot learning from skilled work | [Report](https://www.alphaxiv.org/abs/2612.egoatlas-egocentric-stereo-skilled-work) | [Site](https://www.fpvlabs.ai/egoatlas) · [HF](https://huggingface.co/datasets/fpvlabs/ego-atlas) · [HF 100 h](https://huggingface.co/datasets/fpvlabs/ego-atlas-100) |
| Lend Me Your Hands | 2026-12-09 | 3,153.4 h of released annotations | Egocentric pretraining for world action models | [Paper](https://arxiv.org/abs/2612.15069) | [Site](https://kevin2000a.github.io/lend_me_your_hands/) · [Code](https://github.com/kevin2000A/LendMeYourHands) · [HF](https://huggingface.co/datasets/kevin0002/LendMeYourHands-data) |
| WE-Dream | 2026-12-07 | 10K h pretraining / 563 G1 segments | Human-to-humanoid whole-body manipulation | [Paper](https://arxiv.org/abs/2612.10741) | [Site](https://yuewangwe.github.io/WE-Dream/) · [Code](https://github.com/YueWangWE/WE-Dream) · [HF pretraining](https://huggingface.co/datasets/we-dream/pretraining-data) · [HF G1](https://huggingface.co/datasets/we-dream/g1-post-training-dataset) |
| Kairos-Data | 2026-12-01 | 11.4K h egocentric / 14.8K h robot | Instruction-conditioned world action pretraining | [Paper](https://arxiv.org/abs/2612.00978) | [Site](https://kairos-agi.github.io/kairos32_website/) · [Code](https://github.com/kairos-agi/kairos32) · [HF](https://huggingface.co/datasets/ACERobotics/Kairos-Data) |
| ZEGO | 2026-11-27 | 5.12M clips / 39,400.16 h indexed footage | Web manipulation video curation | [Paper](https://arxiv.org/abs/2611.37282) | [HF](https://huggingface.co/datasets/zatt-ai/ZEGO) |
| EgoLoAF | 2026-11-24 | 1,000 h / 128,400 episodes / 1,284 tasks | Human-to-humanoid loco-manipulation | [Paper](https://arxiv.org/abs/2611.32260) | [Site](https://egoloaf.github.io/) · [Repository](https://github.com/EgoLoAF/EgoLoAF-Official) |
| LIBERO-Ego | 2026-11-24 | 2,000 VR human demonstrations / 40 tasks | Human-to-robot manipulation transfer | N/A | [Site](https://libero-ego.github.io/) · [Code](https://github.com/LIBERO-EGO/LIBERO-Ego) · [Data card](https://huggingface.co/datasets/LIBERO-Ego/LIBERO-Ego) |
| Awaken-Human | 2026-11-19 | 200 h public / 800 h by request | Human-to-humanoid manipulation and locomotion | [Paper](https://arxiv.org/abs/2611.26420) | [HF 200 h](https://huggingface.co/datasets/EngineAI-Embodied/Awaken-Human) · [HF 800 h](https://huggingface.co/datasets/EngineAI-Embodied/Awaken-Human-800h) |
| HubEgo-100K | 2026-11-16 | 30,120 h / 24,333 contributors | Skilled-work ego pretraining | [Paper](https://arxiv.org/abs/2611.21938) | [HF](https://huggingface.co/datasets/HubLabs/HubEgo-100K) |
| RoboMoCap | 2026-11-07 | 200+ h / 14 participants | Whole-body loco-manipulation learning | [Paper](https://arxiv.org/abs/2611.10994) | [Site](https://bitrobot-foundation.github.io/robomocap/) · [Code](https://github.com/MAGICLAB-NUS/RoboMoCap) · [HF](https://huggingface.co/datasets/BitRobot/robomocap) |
| VREgo | 2026-11-05 | 123 demonstrations / 2 tabletop tasks | Robot policy learning from headset video | [Paper](https://arxiv.org/abs/2611.07272) | [Site](https://vrego.chuange.org/) · [Code](https://github.com/luffy-yu/VREgo) · [HF](https://huggingface.co/datasets/pVcixq/VREgo) |
| Open-HumanWAM-50K | 2026-11-04 | 50,000 h of egocentric video | World action model pretraining | [Paper](https://arxiv.org/abs/2611.06817) | [Site](https://dagroup-pku.github.io/open-humanwam/) · [Code](https://github.com/DAGroup-PKU/HumanNet/tree/Open-HumanWAM) · [HF](https://huggingface.co/datasets/DAGroup-PKU/Open-HumanWAM-50K) |
| HumanTouch / SparkArena | 2026-10-15 | 1,000 h tactile human manipulation (paper) | Visual–tactile pretraining and dexterous control | [Paper](https://arxiv.org/abs/2610.22342) | [Site](https://xsparkai.com/Spark-0) · [Code](https://github.com/XsparkAI/Spark-0) |
| EgoExplorer | 2026-10-13 | 100 h corpus / 18-recording, 66-min preview | Professional human loco-manipulation | [Paper](https://arxiv.org/abs/2610.18872) | [Site](https://internrobotics.github.io/egoexplorer.github.io/) · [Code](https://github.com/InternRobotics/EgoExplorer) · [HF](https://huggingface.co/datasets/InternRobotics/EgoExplorer) |
| EgoLynx | 2026-10-13 | 10K h web video / 2,000 robot-navigation clips | Human-video pretraining for robot navigation | [Paper](https://arxiv.org/abs/2610.18373) | [Site](https://developer.deeprobotics.cn/research/articles/dr-vla/index.html) |
| HumanVerse / λ₀ | 2026-10-13 | 500 h human loco-manipulation (paper) | Human-to-humanoid whole-body skill transfer | [Paper](https://arxiv.org/abs/2610.18950) | [Site](https://lambdahumanoid.github.io/) · [Code](https://github.com/LambdaHumanoid/openlambda) |
| EXYLOS VR Capture 20h Sample | 2026-09-22 | 195 episodes / 21.14 h | Multimodal motion and manipulation | N/A | [Data card](https://huggingface.co/datasets/ExylosAi/egocentric-vr-capture-20h-multimodal-sample) |
| EgoWild | 2026-09-20 | 538.9 h / 179,049 episodes | Dexterous human-to-robot transfer | [Paper](https://arxiv.org/abs/2609.23755) | [Site](https://mmlab.hk/egowild2dex) |
| AtomEgo | 2026-09-18 | ~2,659 h curated corpus | Ego–robot co-training, embodied pretraining | [Paper](https://arxiv.org/abs/2609.21461) | [Code](https://github.com/Agentic-Intelligence-Lab/Atom-0) |
| BaseMatrix EGO Binocular v1 | 2026-09-06 | 14 episodes / 77,511 frames / ~43 min | Stereo hand motion and EMG | N/A | [Data card](https://huggingface.co/datasets/basematrix/ego-binocular-v1) |
| EgoViz-120 | 2026-08-28 | 120 h / MCAP multimodal recordings | Workplace manipulation pretraining | N/A | [Data card](https://huggingface.co/datasets/humaidtech/EgoViz-120) |
| EgoSuite-Open100K | 2026-08-26 | 10K h announced / 50 h sample / 100K h target | Multimodal human activity pretraining | N/A | [Site](https://egosuite100k.lightwheel.ai/) · [Collection](https://huggingface.co/collections/LightwheelAI/egosuite-open100k) · [HF sample](https://huggingface.co/datasets/LightwheelAI/EgoDemo) |
| Ego2Robot | 2026-08-03 | 18,561 h / 15 robot morphologies | Ego-to-robot data synthesis, VLA pretraining | [Paper](https://arxiv.org/abs/2608.02580) | [Site](https://www-ye.github.io/ego2robot_blog/) |
| Open-AoE | 2026-07-15 | ~2,000 h / 500+ contributors | Manipulation pretraining, data toolchain | [Paper](https://arxiv.org/abs/2607.14183) | [GitHub](https://github.com/ant-research/Open-AoE) |
| H-Tac | 2026-07-01 | 160 h / 135K episodes / 98 samples | Tactile-action pretraining | [Paper](https://arxiv.org/abs/2607.01067) | [HF sample](https://huggingface.co/datasets/BeingBeyond/H-Tac_Sample) |
| VLK | 2026-06-29 | 48K synthetic paired trajectories | Humanoid loco-manipulation, VLK | [Paper](https://arxiv.org/abs/2606.30645) | [Site](https://vision-language-kinematics.github.io/) |
| ForceBand | 2026-06-24 | 10 h collected / 8.61 h cleaned / 6.37 h with RGB | sEMG-to-force, forceful manipulation | [Paper](https://arxiv.org/abs/2606.26093) | [Site](https://forceband-emg.github.io/) · [Code](https://github.com/Bottle101/ForceBand) · [HF](https://huggingface.co/datasets/boootaooo/forceband-emg2force) |
| EgoSteer / EgoSmith Data | 2026-06-21 | 1.54M human episodes / 192 h robot data | Bimanual human-to-robot learning | [Paper](https://arxiv.org/abs/2607.09701) | [Site](https://egosteer.github.io/) |
| WM-H (Wh0) | 2026-06-20 | 50K generated HOI episodes | Synthetic dexterous VLA data | [Paper](https://arxiv.org/abs/2606.22136) | [Site](https://chenyt31.github.io/wh0.github.io/) |
| EgoDex-R | 2026-06-06 | 4.3M RGB-D frames / 5.6K seq. | Dexterous manipulation, hand-object pose | [Paper](https://arxiv.org/abs/2606.08057) | N/A |
| HumanEgo | 2026-05-24 | Minutes-per-task Aria demonstrations | Human-to-robot policy learning | [Paper](https://arxiv.org/abs/2605.24934) | [Site](https://humanego-ai.github.io/) · [Code](https://github.com/TX-Leo/HumanEgo) · [HF](https://huggingface.co/datasets/Leo-TX/HumanEgo) |
| EgoSPT | 2026-05-19 | 11,515 episodes / 112 task folders | Spatially prompted manipulation trajectories | [Paper](https://arxiv.org/abs/2605.20085) | [HF](https://huggingface.co/datasets/JackYFL233/EgoSPT) |
| SABER | 2026-05-10 | 100+ h / 44.8K samples | Retail VLA adaptation | [Paper](https://arxiv.org/abs/2605.09613) | [Site](https://dreamvu.ai/saber/) |
| HumanNet | 2026-05-07 | ~1M h mixed views / ~200K h egocentric | VLA / embodied pretraining | [Paper](https://arxiv.org/abs/2605.06747) | [Site](https://dagroup-pku.github.io/HumanNet/) · [Code](https://github.com/DAGroup-PKU/HumanNet) · [HF](https://huggingface.co/datasets/DAGroup-PKU/HumanNet) · [ModelScope](https://www.modelscope.cn/datasets/DAGroup-PKU/HumanNet) |
| MobileEgo Anywhere | 2026-05-07 | 200 h smartphone-collected long-horizon ego | Long-horizon ego data infra, VLA | [Paper](https://arxiv.org/abs/2605.05945) | [Code](https://github.com/fpv-labs/stera-sdk) · [HF](https://huggingface.co/datasets/fpvlabs/stera-10m) |
| EgoLive | 2026-04-26 | Large-scale real-world task routines | Robot manipulation learning | [Paper](https://arxiv.org/abs/2604.23570) | N/A |
| EgoVerse | 2026-04-08 | 1,362 h / ~80K episodes | Robot learning, manipulation skills | [Paper](https://arxiv.org/abs/2604.07607) | [Site](https://egoverse.ai/) |
| Ropedia Xperience-10M | 2026-03-11 | Large multi-stream experiences | Multimodal ego learning | N/A | [Data card](https://huggingface.co/datasets/ropedia-ai/xperience-10m) |
| EgoScale | 2026-02-18 | 20k+ h labeled manipulation (paper) | Action, dexterous transfer | [Paper](https://arxiv.org/abs/2602.16710) | [Site](https://research.nvidia.com/labs/gear/egoscale/) |
| World In Your Hands | 2025-12-30 | 1000+ h labeled manipulation (paper) | Action, dexterous transfer, VLA training | [Paper](https://arxiv.org/abs/2512.24310) | [GitHub](https://github.com/tars-robotics/World-In-Your-Hands) |
| EgoMimic | 2024-10-31 | Human and robot manipulation demonstrations | Imitation learning from egocentric human demonstrations | [Paper](https://arxiv.org/abs/2410.24221) | [Site](https://egomimic.github.io/) · [Code](https://github.com/SimarKareer/EgoMimic) · [HF](https://huggingface.co/datasets/gatech/EgoMimic) |

### Entries

- [⭐️] **Human-1M-100K** (2026-11-04) — NVIDIA’s released slice of Human-1M pairs egocentric manipulation video with language annotations and head/hand motion. The card reports 3,405,573 episodes in the 100K-hour subset, distributed through a linked Hugging Face storage bucket; the dataset repository provides previews, schemas, and samples. CC BY 4.0.
  [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/nvidia/PhysicalAI-Human-1M-100K)

- [⭐️] **Gen-HumanEgo** (2026-09-23) — Six synchronized cameras capture first-person demonstrations across more than 10,000 tasks. The release pairs video with reconstructed 3D hand motion, depth, and time-aligned task and subtask annotations. Data are available under CC BY-SA 4.0 after an access form.
  [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://www.genrobot.ai/blog/gen-human-ego) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/genrobot-ai/das-datakit) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/genrobot2025/Gen-HumanEgo)

- [⭐️] **EgoDex** (2025-05-16) — 829 h / 30K trajectories; Dexterous manipulation, pose.
  [![arXiv](https://img.shields.io/badge/arXiv-2505.11709-b31b1b.svg)](https://arxiv.org/abs/2505.11709) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/apple-aiml-research/ml-egodex)

- **Skilled Work Stereo** (2026-12-22) — Workshop workers in 13 trades, among them metal fabrication, carpentry, footwear, tailoring and motorcycle repair, wear a cap with two calibrated cameras and an IMU while they do their usual jobs. The 61 episodes come in LeRobot v3 format with camera calibration, motion data and a task description for each episode. Data are available after a short access form, under a license that allows commercial model training.
  [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/augmentdata/skilled-work-stereo)

- **EgoAtlas** (2026-12-10) — Workers wear calibrated stereo cameras and IMUs while performing tasks across 21 industries. FPV Labs offers the first 1,000 h and a smaller 100 h sample by request. The collection target is 100,000 h.
  [![Report](https://img.shields.io/badge/Report-alphaXiv-b31b1b.svg)](https://www.alphaxiv.org/abs/2612.egoatlas-egocentric-stereo-skilled-work) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://www.fpvlabs.ai/egoatlas) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/fpvlabs/ego-atlas) [![🤗 100 h](https://img.shields.io/badge/%F0%9F%A4%97-100%20h-yellow.svg)](https://huggingface.co/datasets/fpvlabs/ego-atlas-100)

- **Lend Me Your Hands** (2026-12-09) — The authors pretrained a world action model on 17,500 h of human video. The public package provides processed annotations for 1,494.4 h of Open-AoE and 1,659.0 h of Gen-HumanEgo. Obtain the videos from the two source datasets and use the supplied script to align the annotations.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.15069-b31b1b.svg)](https://arxiv.org/abs/2612.15069) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://kevin2000a.github.io/lend_me_your_hands/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/kevin2000A/LendMeYourHands) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/kevin0002/LendMeYourHands-data)

- **WE-Dream** (2026-12-07) — The pretraining guide links latent-action and hand-pose annotations for EgoDex and EgoVerse. The 10,000 h training mixture also includes private EgoWE footage. The gated Unitree G1 release pairs 5.07 h of head-camera video with states, actions and instructions across nine household task families.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.10741-b31b1b.svg)](https://arxiv.org/abs/2612.10741) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://yuewangwe.github.io/WE-Dream/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/YueWangWE/WE-Dream) [![🤗 pretraining](https://img.shields.io/badge/%F0%9F%A4%97-pretraining-yellow.svg)](https://huggingface.co/datasets/we-dream/pretraining-data) [![🤗 G1](https://img.shields.io/badge/%F0%9F%A4%97-G1-yellow.svg)](https://huggingface.co/datasets/we-dream/g1-post-training-dataset)

- **Kairos-Data** (2026-12-01)<a name="resource-kairos-data"></a> — Kairos 3.2 pairs video clips with hierarchical instructions and captions aligned to action intervals. The 16 sources contribute 2.3M human egocentric clips and 4.3M robot clips. Each Parquet record contains video and annotations. Source-specific licenses apply.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.00978-b31b1b.svg)](https://arxiv.org/abs/2612.00978) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://kairos-agi.github.io/kairos32_website/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/kairos-agi/kairos32) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/ACERobotics/Kairos-Data)

- **ZEGO** (2026-11-27) — Curated high-resolution egocentric manipulation clips from 686,914 source videos, with structured action/object/tool annotations. ZEGO-Clean indexes 2.58M clips / 21,018.85 h without overlays. The gated release distributes source IDs, cut boundaries, and annotations; users obtain and reconstruct the original platform footage separately.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.37282-b31b1b.svg)](https://arxiv.org/abs/2611.37282) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/zatt-ai/ZEGO)

- **EgoLoAF** (2026-11-24) — Egocentric human demonstrations with camera poses and hand–object affordances are converted into humanoid trajectories and rendered robot observations for policy learning. The paper reports the full collection; the project currently marks dataset and code release as coming soon.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.32260-b31b1b.svg)](https://arxiv.org/abs/2611.32260) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egoloaf.github.io/) [Repository](https://github.com/EgoLoAF/EgoLoAF-Official)

- **LIBERO-Ego** (2026-11-24) — Quest 3 recordings inside LIBERO scenes pair first-person video, per-frame head camera, and tracked hands. Demonstrations are retained when a fixed hand-to-gripper replay completes the corresponding robot task. The first release provides video and tracking; per-frame simulator state and full scene assets are planned separately.
  [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://libero-ego.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/LIBERO-EGO/LIBERO-Ego) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/LIBERO-Ego/LIBERO-Ego)

- **Awaken-Human** (2026-11-19) — Awaken-HI describes about 50,000 h of human demonstrations. The 200 h release pairs left-eye video with body and hand tracking, calibration and temporal action labels in the original archive format and LeRobot v3.0. An additional 800 h research release requires approval.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.26420-b31b1b.svg)](https://arxiv.org/abs/2611.26420) [![🤗 200 h](https://img.shields.io/badge/%F0%9F%A4%97-200%20h-yellow.svg)](https://huggingface.co/datasets/EngineAI-Embodied/Awaken-Human) [![🤗 800 h](https://img.shields.io/badge/%F0%9F%A4%97-800%20h-yellow.svg)](https://huggingface.co/datasets/EngineAI-Embodied/Awaken-Human-800h)

- **HubEgo-100K** (2026-11-16) — Head-mounted cameras record workplace and household activities with synchronized 100 Hz IMU and machine-generated action and language labels. The first three releases total 30,120 h as of December 8, 2026, toward a 100,000 h target. Users complete an access form to download LeRobot and MCAP files under CC BY 4.0.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.21938-b31b1b.svg)](https://arxiv.org/abs/2611.21938) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/HubLabs/HubEgo-100K)

- **RoboMoCap** (2026-11-07) — Six head-mounted cameras, wrist cameras and inertial sensors capture whole-body movement alongside 120 Hz optical motion capture. The authors provide data processing code, footstep reconstruction code and [FMF checkpoints](https://github.com/MAGICLAB-NUS/RoboMoCap/releases/tag/v1.0) for learning locomotion and manipulation.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.10994-b31b1b.svg)](https://arxiv.org/abs/2611.10994) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://bitrobot-foundation.github.io/robomocap/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/MAGICLAB-NUS/RoboMoCap) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/BitRobot/robomocap)

- **VREgo** (2026-11-05) — Participants used both PICO 4 Ultra and Project Aria Gen 1 to record a pick-and-place task in 41 matched layouts. Another 41 PICO demonstrations cover a stacking task. The authors provide the recordings and code for training manipulation policies.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.07272-b31b1b.svg)](https://arxiv.org/abs/2611.07272) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://vrego.chuange.org/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/luffy-yu/VREgo) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/pVcixq/VREgo)

- **Open-HumanWAM-50K** (2026-11-04) — The authors curated human manipulation videos with hand motion and language annotations to study how pretraining scale affects robot policies. Users can download the data after accepting the access terms. The project links the training recipe and model weights.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.06817-b31b1b.svg)](https://arxiv.org/abs/2611.06817) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://dagroup-pku.github.io/open-humanwam/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/DAGroup-PKU/HumanNet/tree/Open-HumanWAM) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/DAGroup-PKU/Open-HumanWAM-50K)

- **HumanTouch / SparkArena** (2026-10-15) — HumanTouch supplies full-hand tactile manipulation supervision for Spark-0. The companion SparkArena evaluates vision-only simulation and tactile-conditioned real-robot tasks on one dexterous embodiment. Framework code is available; a public HumanTouch corpus download was not verified.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.22342-b31b1b.svg)](https://arxiv.org/abs/2610.22342) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://xsparkai.com/Spark-0) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/XsparkAI/Spark-0)

- **EgoExplorer** (2026-10-13) — Vision–motion–touch recordings with step-level descriptions and coordinated whole-body activity. The current gated preview covers ten laboratory/household task templates with aligned multimodal streams; the larger collection is being opened in stages. Capture and processing tooling is public.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.18872-b31b1b.svg)](https://arxiv.org/abs/2610.18872) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://internrobotics.github.io/egoexplorer.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/InternRobotics/EgoExplorer) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/InternRobotics/EgoExplorer)

- **EgoLynx** (2026-10-13) — DR-VLA learns navigation from 10,000 h of first-person web video in EgoLynx-Web and adapts to 2,000 teleoperated delivery clips in EgoLynx-Robot. The project shows trajectories and robot demonstrations and lists code as forthcoming.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.18373-b31b1b.svg)](https://arxiv.org/abs/2610.18373) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://developer.deeprobotics.cn/research/articles/dr-vla/index.html)

- **HumanVerse / λ₀** (2026-10-13) — Open-world human demonstrations pairing egocentric video with synchronized body and hand motion for coordinated locomotion and manipulation. The project provides openlambda tooling and links a sample; full-corpus download access was not verified.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.18950-b31b1b.svg)](https://arxiv.org/abs/2610.18950) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://lambdahumanoid.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/LambdaHumanoid/openlambda)

- **EXYLOS VR Capture 20h Sample** (2026-09-22) — Consumer-VR human demonstrations with synchronized egocentric RGB, audio, headset/camera/body/hand tracking, and temporal annotations in a LeRobot-style package. Publicly accessible inspection sample under a proprietary evaluation license.
  [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/ExylosAi/egocentric-vr-capture-20h-multimodal-sample)

- **EgoWild** (2026-09-20) — EgoWild2Dex uses head-camera demonstrations from homes, factories and pharmacies with 125,961 task descriptions and 1,282 object categories. The project presents examples and training results. Public downloads of the corpus, models and code remain unconfirmed.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.23755-b31b1b.svg)](https://arxiv.org/abs/2609.23755) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://mmlab.hk/egowild2dex)

- **AtomEgo** (2026-09-18) — Curated human egocentric interaction corpus and processing pipeline supporting VLA and world–action model pretraining through co-training, embodiment alignment, and joint video–action modeling. The paper reports approximately 2,659 h. Atom-0 provides the training implementations; a public corpus download remains unverified.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.21461-b31b1b.svg)](https://arxiv.org/abs/2609.21461) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Agentic-Intelligence-Lab/Atom-0)

- **BaseMatrix EGO Binocular v1** (2026-09-06) — Head-mounted stereo manipulation sample with 3D hand tracking, camera/wrist poses, and six-channel surface EMG in 11 of 14 episodes. Released in LeRobot v3 format under CC BY-NC 4.0; annotations include estimated action representations.
  [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/basematrix/ego-binocular-v1)

- **EgoViz-120** (2026-08-28) — On-the-job recordings of cleaning, food preparation, and laundry with head stereo, two wrist cameras, depth, head odometry, IMUs, hand tracking, and action annotations. The publisher distributes the corpus through a Hugging Face storage bucket.
  [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/humaidtech/EgoViz-120)

- **EgoSuite-Open100K** (2026-08-26) — Lightwheel [announced](https://huggingface.co/blog/LightwheelAI/egosuite-open100k) an initial 10,000 h toward a 100,000 h target. EgoStandard includes head video and hand pose. EgoPro adds wrist views, and selected subsets include body pose. The gated collection includes a 50 h EgoDemo sample. Bucket manifests list current coverage. The terms allow commercial training and prohibit resale.
  [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egosuite100k.lightwheel.ai/) [![🤗 Collection](https://img.shields.io/badge/%F0%9F%A4%97-Collection-yellow.svg)](https://huggingface.co/collections/LightwheelAI/egosuite-open100k) [![🤗 sample](https://img.shields.io/badge/%F0%9F%A4%97-sample-yellow.svg)](https://huggingface.co/datasets/LightwheelAI/EgoDemo)

- **Ego2Robot** (2026-08-03) — 18,561 h of synthetic robot training data across 15 morphologies, generated from curated and in-the-wild egocentric manipulation video through action retargeting, robot-arm compositing, and multi-level quality curation.
  [![arXiv](https://img.shields.io/badge/arXiv-2608.02580-b31b1b.svg)](https://arxiv.org/abs/2608.02580) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://www-ye.github.io/ego2robot_blog/)

- **Open-AoE** (2026-07-15) — ~2,000 h of smartphone-collected manipulation video from 500+ contributors with bilingual text, MANO hand pose, camera trajectory, and atomic-action annotations, plus capture-to-training tools for VLA and world-model research.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.14183-b31b1b.svg)](https://arxiv.org/abs/2607.14183) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/ant-research/Open-AoE) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/inclusionAI/OpenAoE-2000h)

- **H-Tac** (2026-07-01) — The paper describes 135K human episodes across 300+ tasks with egocentric video, tactile readings and action data. The public sample covers 14 desk-task episodes and 84 robot episodes with overhead video.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.01067-b31b1b.svg)](https://arxiv.org/abs/2607.01067) [![🤗 sample](https://img.shields.io/badge/%F0%9F%A4%97-sample-yellow.svg)](https://huggingface.co/datasets/BeingBeyond/H-Tac_Sample)

- **VLK** (2026-06-29) — 48K synthetic vision-language-kinematics trajectories rendered as egocentric observations in reconstructed indoor 3DGS scenes, paired with language commands and whole-body humanoid kinematic trajectories for loco-manipulation.
  [![arXiv](https://img.shields.io/badge/arXiv-2606.30645-b31b1b.svg)](https://arxiv.org/abs/2606.30645) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://vision-language-kinematics.github.io/)

- **ForceBand** (2026-06-24) — ForceBand pairs wrist sEMG and IMU signals with fingertip force during manipulation. The public EMG2Force pretraining set contains 8.61 h of cleaned signals from 53 recordings, including 6.37 h with synchronized RGB video. The repository also provides code, validation data and a pretrained checkpoint.
  [![arXiv](https://img.shields.io/badge/arXiv-2606.26093-b31b1b.svg)](https://arxiv.org/abs/2606.26093) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://forceband-emg.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Bottle101/ForceBand) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/boootaooo/forceband-emg2force)

- **EgoSteer / EgoSmith Data** (2026-06-21) — The human release provides hand/camera annotations and language for 1,544,579 episodes from eight source datasets, with source video obtained separately. Its companion RealWorld release contains 54,454 teleoperated episodes across 193 tasks with robot head/chest RGB-D. Source-specific human-data licenses and Apache 2.0 robot-data terms apply.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.09701-b31b1b.svg)](https://arxiv.org/abs/2607.09701) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egosteer.github.io/) [![Code](https://img.shields.io/badge/Code-Link-black.svg)](https://github.com/egosteer/egosmith) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/EgoSteer/EgoSteer-Egocentric)

- **WM-H (Wh0)** (2026-06-20) — 50K world-model-generated egocentric human-object manipulation episodes conditioned on language, objects, and scenes, then converted into robot-trainable supervision for dexterous VLA adaptation.
  [![arXiv](https://img.shields.io/badge/arXiv-2606.22136-b31b1b.svg)](https://arxiv.org/abs/2606.22136) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://chenyt31.github.io/wh0.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/chenyt31/Wh0)

- **EgoDex-R** (2026-06-06) — 4.3M egocentric RGB-D frames across 5,600 manipulation sequences (1,000+ objects, 200+ daily task categories) with MANO hand poses, 6-DoF object trajectories, reconstructed meshes, and contact annotations, introduced in the EgoAERO paper; distinct from Apple's EgoDex.
  [![arXiv](https://img.shields.io/badge/arXiv-2606.08057-b31b1b.svg)](https://arxiv.org/abs/2606.08057)

- **HumanEgo** (2026-05-24) — Minutes-per-task human egocentric demonstrations collected with Aria glasses for zero-shot human-to-robot manipulation-policy learning via interaction-centric spatial representations.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.24934-b31b1b.svg)](https://arxiv.org/abs/2605.24934) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://humanego-ai.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/TX-Leo/HumanEgo) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Leo-TX/HumanEgo)

- **EgoSPT** (2026-05-19) — 11,515 processed egocentric manipulation episodes for spatially prompted visual trajectory prediction, with RGB video, end-effector poses, gripper widths, and valid-frame masks.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.20085-b31b1b.svg)](https://arxiv.org/abs/2605.20085) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/JackYFL233/EgoSPT)

- **SABER** (2026-05-10) — 100+ h of natural in-store retail activity with head-mounted egocentric video, 360-degree exocentric video, and 44.8K action samples for VLA adaptation.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.09613-b31b1b.svg)](https://arxiv.org/abs/2605.09613) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://dreamvu.ai/saber/) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/DreamVu/SABER-10K)

- **HumanNet** (2026-05-07) — HumanNet combines first- and third-person video with language, motion and interaction annotations for VLA pretraining. The authors list about 200,000 h of HumanNet Ego on ModelScope. Hugging Face hosts about 10,000 h of that subset.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.06747-b31b1b.svg)](https://arxiv.org/abs/2605.06747) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://dagroup-pku.github.io/HumanNet/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/DAGroup-PKU/HumanNet) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/DAGroup-PKU/HumanNet) [ModelScope](https://www.modelscope.cn/datasets/DAGroup-PKU/HumanNet)

- **MobileEgo Anywhere** (2026-05-07) — 200 h of hour-plus egocentric trajectories collected on commodity smartphones, released with an open-source mobile capture app and a processing pipeline aimed at VLA pretraining.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.05945-b31b1b.svg)](https://arxiv.org/abs/2605.05945) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/fpv-labs/stera-sdk) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/fpvlabs/stera-10m)

- **EgoLive** (2026-04-26) — Large-scale annotated egocentric recordings of real-world human task routines for robot manipulation learning.
  [![arXiv](https://img.shields.io/badge/arXiv-2604.23570-b31b1b.svg)](https://arxiv.org/abs/2604.23570)

- **EgoVerse** (2026-04-08) — 1,362 h of egocentric human demonstrations spanning ~80K episodes and 1,965 tasks for robot learning from human manipulation experience.
  [![arXiv](https://img.shields.io/badge/arXiv-2604.07607-b31b1b.svg)](https://arxiv.org/abs/2604.07607) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egoverse.ai/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/GaTech-RL2/EgoVerse)

- **Ropedia Xperience-10M** (2026-03-11) — 10M multimodal experiences with 6 RGB streams, stereo depth, pose/SLAM, hand-body mocap, audio, and IMU for large-scale ego pretraining.
  [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ropedia.com/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Ropedia/HOMIE-toolkit) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/ropedia-ai/xperience-10m)

- **EgoScale** (2026-02-18) — 20k+ h labeled manipulation (paper); Action, dexterous transfer.
  [![arXiv](https://img.shields.io/badge/arXiv-2602.16710-b31b1b.svg)](https://arxiv.org/abs/2602.16710) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://research.nvidia.com/labs/gear/egoscale/)

- **World In Your Hands** (2025-12-30) — 1000+ h of labeled human manipulation data with video-language annotations for action understanding, dexterous transfer, and VLA training.
  [![arXiv](https://img.shields.io/badge/arXiv-2512.24310-b31b1b.svg)](https://arxiv.org/abs/2512.24310) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://wiyh.tars-ai.com/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/tars-robotics/World-In-Your-Hands)

- **EgoMimic** (2024-10-31) — Project Aria video and 3D hand trajectories are aligned with robot demonstrations to train a shared manipulation policy. The paper evaluates single-arm and bimanual tasks and generalization to new scenes.
  [![arXiv](https://img.shields.io/badge/arXiv-2410.24221-b31b1b.svg)](https://arxiv.org/abs/2410.24221) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egomimic.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/SimarKareer/EgoMimic) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/gatech/EgoMimic)

*See also* · [CometData / CometBench](#benchmark-cometbench) (physical reasoning in CometVLA) · [BrainCo CoMaR RevoHuman](#resource-revohuman) (tactile human demonstrations)

*Related reading* · [Human video for robot manipulation](#survey-human-to-robot)

### Benchmarks built on these datasets

| Benchmark | Capability | Primary data | Official link | Notes |
| --- | --- | --- | --- | --- |
| WE-Dream (2026-12-07) | Generalization to new environments and skill combinations | WE-Dream / Unitree G1 | [Paper](https://arxiv.org/abs/2612.10741) · [Site](https://yuewangwe.github.io/WE-Dream/) · [Code](https://github.com/YueWangWE/WE-Dream) · [HF pretraining](https://huggingface.co/datasets/we-dream/pretraining-data) · [HF G1](https://huggingface.co/datasets/we-dream/g1-post-training-dataset) | Nine task families covering familiar settings, changed positions, objects and backgrounds, and unseen skill combinations. |
| EgoLoAF (2026-11-24) | Human-to-humanoid loco-manipulation | EgoLoAF | [Paper](https://arxiv.org/abs/2611.32260) · [Site](https://egoloaf.github.io/) · [Repository](https://github.com/EgoLoAF/EgoLoAF-Official) | Reported corpus; code/data pending |
| RoboMoCap (2026-11-07) | Whole-body loco-manipulation learning | RoboMoCap | [Paper](https://arxiv.org/abs/2611.10994) · [Site](https://bitrobot-foundation.github.io/robomocap/) · [Code](https://github.com/MAGICLAB-NUS/RoboMoCap) · [HF](https://huggingface.co/datasets/BitRobot/robomocap) | Processing code and FMF checkpoints are available. |
| HumanTouch / SparkArena (2026-10-15) | Visual–tactile pretraining and dexterous control | HumanTouch / SparkArena | [Paper](https://arxiv.org/abs/2610.22342) · [Site](https://xsparkai.com/Spark-0) · [Code](https://github.com/XsparkAI/Spark-0) | Mixed human/robot resource; framework code available |
| EgoExplorer (2026-10-13) | Professional human loco-manipulation | EgoExplorer | [Paper](https://arxiv.org/abs/2610.18872) · [Site](https://internrobotics.github.io/egoexplorer.github.io/) · [Code](https://github.com/InternRobotics/EgoExplorer) · [HF](https://huggingface.co/datasets/InternRobotics/EgoExplorer) | Gated 66-min preview; full collection staged |
| EgoLynx (2026-10-13) | Human-video pretraining for robot navigation | EgoLynx | [Paper](https://arxiv.org/abs/2610.18373) · [Site](https://developer.deeprobotics.cn/research/articles/dr-vla/index.html) | DR-VLA uses human web videos and robot delivery clips. The project shows navigation examples. |
| HumanVerse / λ₀ (2026-10-13) | Human-to-humanoid whole-body skill transfer | HumanVerse / λ₀ | [Paper](https://arxiv.org/abs/2610.18950) · [Site](https://lambdahumanoid.github.io/) · [Code](https://github.com/LambdaHumanoid/openlambda) | Paper reports 500 h; project links sample access |
| Ego2Robot / RoboTwin2.0 extension (2026-08-03) | OOD visual, spatial, embodiment, and semantic generalization | Ego2Robot | [Site](https://www-ye.github.io/ego2robot_blog/) | Dataset+benchmark |
| H-Tac (2026-07-01) | Human-to-robot tactile-action pretraining and future tactile prediction | H-Tac | [Paper](https://arxiv.org/abs/2607.01067) · [HF sample](https://huggingface.co/datasets/BeingBeyond/H-Tac_Sample) | The 98-episode sample mixes desk and robot tasks with overhead video. |
| VLK (2026-06-29) | Vision-language-kinematics policy learning for humanoid navigation and object transport | Synthetic 3DGS trajectories | [Site](https://vision-language-kinematics.github.io/) | Dataset+benchmark |
| ForceBand / EMG2Force (2026-06-24) | sEMG-to-fingertip-force prediction and forceful manipulation policy learning | ForceBand | [Paper](https://arxiv.org/abs/2606.26093) · [Site](https://forceband-emg.github.io/) · [Code](https://github.com/Bottle101/ForceBand) · [HF](https://huggingface.co/datasets/boootaooo/forceband-emg2force) | The EMG2Force pretraining release includes 6.37 h of synchronized RGB. |
| Wh0 / WM-H (2026-06-20) | Synthetic egocentric dexterous manipulation data for VLA adaptation | WM-H | [Site](https://chenyt31.github.io/wh0.github.io/) | Dataset+training resource |
| HumanEgo (2026-05-24) | Zero-shot human-to-robot manipulation from egocentric video | HumanEgo | [Site](https://humanego-ai.github.io/) · [Code](https://github.com/TX-Leo/HumanEgo) · [HF](https://huggingface.co/datasets/Leo-TX/HumanEgo) | Dataset+benchmark |
| EgoSPT / SP-VTP (2026-05-19) | Spatially prompted visual trajectory prediction for manipulation | EgoSPT | [HF](https://huggingface.co/datasets/JackYFL233/EgoSPT) | Dataset+benchmark |
| EgoMimic (2024-10-31) | Single-arm and bimanual manipulation from joint human–robot training | EgoMimic | [Paper](https://arxiv.org/abs/2410.24221) · [Site](https://egomimic.github.io/) · [Code](https://github.com/SimarKareer/EgoMimic) · [HF](https://huggingface.co/datasets/gatech/EgoMimic) | Policy evaluation reported in the dataset paper |

<a name="robot-simulation-benchmarks"></a>

### Related robot and simulation benchmarks

| Benchmark | Capability | Primary data | Official link | Notes |
| --- | --- | --- | --- | --- |
| MobileRUA (2026-12-09) | Household mobile manipulation | 100 BEHAVIOR-1K tasks and 100 RobotAgentBench episodes across 37 tasks | [Paper](https://arxiv.org/abs/2612.14377) · [Site](https://kaname-madoka18.github.io/mobilerua-page/) · [Code](https://github.com/kaname-madoka18/MobileRUA) · [HF](https://huggingface.co/datasets/MobileRUA/MobileRUA-Dataset) | The released robot rollouts include head and wrist camera views for BEHAVIOR-1K, trajectories and evaluation metadata. |
| RoboDeliberator (2026-12-07) | Planning, memory and verification | 240 tasks in BEHAVIOR-based simulation | [Paper](https://arxiv.org/abs/2612.10561) | A simulated humanoid acts from egocentric RGB and execution feedback across three levels of task complexity. |
| HIVE-Bench (2026-11-23) | Patch-level visual representation utility for policies | 24 egocentric bimanual robot tasks / 20 encoders | [Paper](https://arxiv.org/abs/2611.30813) · [Code](https://github.com/KolaKivy/HIVE-Bench) · [HF](https://huggingface.co/datasets/zhengtu666/HIVE-Bench-Data) | Robot-view policy evaluation with shared-policy adaptation and scaling protocols. Data and code released. |
| TAVIS (2026-05-08) | Active-vision imitation learning with TAVIS-Head, TAVIS-Hands, and the GALT anticipatory-gaze metric | Simulated GR1T2 and Reachy2 humanoid robots in IsaacLab | [Paper](https://arxiv.org/abs/2605.07943) · [Code](https://github.com/spiglerg/tavis) | Standalone benchmark |
| GM-100 (2026-01-16) | Detail-oriented robot manipulation evaluation | GM-100, with 13K+ teleoperated trajectories across 100+ detail-oriented tasks | [Paper](https://arxiv.org/abs/2601.11421) · [Site](https://www.rhos.ai/research/gm-100) · [Code](https://github.com/rhos-ai/GM-X) · [HF](https://huggingface.co/datasets/rhos-ai/gm100-cobotmagic-lerobot) | Robot first-person camera views for embodied skill evaluation |

<a name="planning-procedures-assistance"></a>

## 🧩 Planning, Procedures & Assistance

> Task decomposition, procedural steps, tool selection, error detection and recovery, interactive guidance, and proactive assistance.

### Datasets at a glance

| Name | Date | Scale | Key tasks | Paper | Link |
| --- | --- | --- | --- | --- | --- |
| ⭐ VISTA | 2026-10-16 | 997 clips / 10 assistive task categories | Multimodal accessibility assistance | [Paper](https://arxiv.org/abs/2610.22822) | [Site](https://harvard-ai-and-robotics-lab.github.io/VISTA/) · [Code](https://github.com/Harvard-AI-and-Robotics-Lab/VISTA) · [HF](https://huggingface.co/datasets/harvardairobotics/VISTA) |
| ⭐ EgoExoLearn | 2024-06 | 120 h ego+exo | Procedural, async views | [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Huang_EgoExoLearn_A_Dataset_for_Bridging_Asynchronous_Ego-_and_Exo-centric_View_CVPR_2024_paper.html) | [GitHub](https://github.com/OpenGVLab/EgoExoLearn) |
| EgoProof | 2026-12-03 | 5,010 MCQs / 242 temporal-localization questions | Procedural hallucination and evidence consistency | [Paper](https://arxiv.org/abs/2612.04816) | [Code](https://github.com/chen-psi/EgoProof) · [HF](https://huggingface.co/datasets/zhhchen/EgoProof) |
| IntentVideo / SayCan+ | 2026-12-03 | 832 videos / 99.65 h / 3,916 queries | State-aware visual intention grounding | [Paper](https://arxiv.org/abs/2612.05391) | [Code](https://github.com/Gaoxing-art/SayCan-Plus-Release) · [HF](https://huggingface.co/datasets/520zzm/IntentVideo) |
| EgoSOS | 2026-12-01 | 380 clips / 2,249 human-verified questions | Off-screen sound understanding and proactive alerts | [Paper](https://arxiv.org/abs/2612.01461) | [Site](https://cyongong.github.io/egosos/) |
| AIRIS | 2026-11-25 | 357 clips / 8,000 questions / 36 capabilities | Causal streaming social intelligence | [Paper](https://arxiv.org/abs/2611.34347) | [Site](https://airis-bench.github.io/) · [Code](https://github.com/AIRIS-bench/AIRIS) |
| EgoUseBench | 2026-11-25 | 74+ h of source video / 693 tasks | Computer use under evolving first-person context | [Paper](https://arxiv.org/abs/2611.34466) | [HF](https://huggingface.co/datasets/yurun-chen/EgoUseBench) |
| HEIR | 2026-11-12 | 300 sessions / 38.56 h / 1,838 episodes | Intent grounding and human–robot assistance | [Paper](https://arxiv.org/abs/2611.17238) | [Site](https://heir-project.github.io/) · [HF](https://huggingface.co/datasets/BAAI/HEIR-Dataset) |
| ToolDex | 2026-11-06 | 10,853 trials / 60 task signatures | Creative physical tool use | [Paper](https://arxiv.org/abs/2611.09036) | [Site](https://tooluse-dataset.github.io/) |
| Omni-Life | 2026-11-02 | 400 videos / 555 intervention events | Real-time omnimodal assistance | [Paper](https://arxiv.org/abs/2611.02835) | [Code](https://github.com/todayai-labs/omni-life) |
| CPMBench / ProMemAgent | 2026-10-19 | 1,000 timelines / 500 audiovisual cases | Context-aware prospective memory | [Paper](https://arxiv.org/abs/2610.27400) | N/A |
| SocialCoAct-Bench | 2026-10-17 | 423 human-verified MCQs / 3 subtasks | Egocentric social co-action | [Paper](https://arxiv.org/abs/2610.24559) | N/A |
| MemoProBench / MemoProAgent | 2026-10-15 | 1,804 pairs / 800 evaluation histories | Memory-driven proactive intervention | [Paper](https://arxiv.org/abs/2610.22671) | [Code](https://github.com/facebookresearch/Memo-Pro-Agent) · [HF](https://huggingface.co/datasets/facebook/MemProBench) |
| EgoVoice | 2026-10-08 | 1,249 train sessions / 170 benchmark sessions | Proactive spoken assistance | [arXiv](https://arxiv.org/abs/2610.12248) · [EMNLP](https://aclanthology.org/2026.emnlp-main.1277/) | [Site](https://egocentricvoice.github.io/) |
| EgoTools-Data / EgoTools-Bench | 2026-09-30 | 100 h / 1,000 benchmark QA | Tool-use procedural and causal reasoning | [Paper](https://arxiv.org/abs/2609.39378) | [Site](https://ropedia.github.io/egotools/) |
| DYAD | 2026-09-08 | 20 sessions / 851 assistance records | Co-located procedural assistance | [Paper](https://arxiv.org/abs/2609.09023) | N/A |
| EgoArgus | 2026-08-26 | 7,767 examples / 5 understanding scenarios | Modality-grounded assistance, intervention | [Paper](https://arxiv.org/abs/2608.25561) | [HF](https://huggingface.co/datasets/tommytyc/EgoArgus) |
| HumanCLAW-Bench | 2026-07-29 | 1,218 episodes / 41 scenes | Closed-loop embodied action intelligence | [Paper](https://arxiv.org/abs/2607.27180) | [Site](https://human-claw.github.io/) · [HF](https://huggingface.co/datasets/HumanCLAW/HumanCLAW-HSSD) |
| VIABench | 2026-07-16 | 761 videos / 46.9 h / 14.5K annotations | Visual-impairment assistance | [Paper](https://arxiv.org/abs/2607.14660) | [GitHub](https://github.com/MCG-NJU/VIABench) · [HF](https://huggingface.co/datasets/MCG-NJU/VIABench) |
| EgoProceVQA | 2026-07-15 | 3,600 QA / 31 tasks / 4 scenarios | Key-step procedural reasoning | [Paper](https://arxiv.org/abs/2607.13792) | [Site](https://z1oong.github.io/EgoProceVQA/) |
| EgoServe | 2026-07-13 | 3K+ service instances / 4 horizons | Proactive continuous-video assistance | [Paper](https://arxiv.org/abs/2607.11523) | [Site](https://sitonggong.github.io/EgoServe-page/) |
| EgoGapBench | 2026-07-01 | 1,000 action-selection items | Egocentric action selection | [Paper](https://arxiv.org/abs/2607.00547) | [GitHub](https://github.com/jhCOR/EgoGapBench) |
| EgoSafetyBench | 2026-06-30 | 1,200 robot-view scenarios | Streaming safety guards | [Paper](https://arxiv.org/abs/2607.00218) | [Code](https://github.com/AIM-Intelligence/EgoSafetyBench) · [HF](https://huggingface.co/datasets/AIM-Intelligence/EgoSafetyBench) |
| EgoProactive / Pro²Bench | 2026-06-03 | 700 recordings (22–55 min) / 42K eval instances | Proactive procedural assistance | [Paper](https://arxiv.org/abs/2606.04970) | [HF](https://huggingface.co/datasets/facebook/wearable-ai) |
| NoRA | 2026-06-03 | 1,420 clips / support graphs | Normative action reasoning | [Paper](https://arxiv.org/abs/2606.04806) | [Site](https://mint-philosophy.github.io/NoRA-benchmark/) · [Code](https://github.com/mint-philosophy/NoRA-benchmark) · [HF](https://huggingface.co/datasets/MINTLABJHUANU/NoRA) |
| Causal-Plan-1M | 2026-06-01 | 1M QA / 22.2K clips / 770+ h | Physically grounded planning QA | [Paper](https://arxiv.org/abs/2606.01810) | [HF](https://huggingface.co/datasets/anonymous-causal-plan/Causal_Plan) |
| Pause-and-Think | 2026-05-30 | 10K QA clips + 300-sample benchmark | Assistive action suggestion | [Paper](https://arxiv.org/abs/2606.00616) | [GitHub](https://github.com/sssshivvvv/pause-and-think) |
| EgoTL | 2026-04-10 | 100+ daily household tasks | Long-horizon reasoning, spatial QA | [Paper](https://arxiv.org/abs/2604.09535) | [Site](https://ego-tl.github.io/) · [HF](https://huggingface.co/datasets/luuuulinnnn/EgoTL-DATA) |
| Ego2Web | 2026-03-23 | 500 video-instruction pairs | Egocentric video-grounded web agents | [Paper](https://arxiv.org/abs/2603.22529) | [HF](https://huggingface.co/datasets/Shoubin/Ego2Web) |
| Ego-EXTRA | 2026-03 | 50 h / 15K+ VQA | Expert-trainee assistance | [Paper](https://openaccess.thecvf.com/content/WACV2026/html/Ragusa_Ego-EXTRA_video-language_Egocentric_Dataset_for_EXpert-TRAinee_assistance_WACV_2026_paper.html) | [Site](https://fpv-iplab.github.io/Ego-EXTRA/) |
| EgoEMS | 2025-11-13 | 20+ h emergency scenarios | EMS QA, multimodal | [Paper](https://arxiv.org/abs/2511.09894) | [GitHub](https://github.com/UVA-DSA/EgoEMS) |
| HowToDIV | 2025-08-15 | ~24 h instructional | Dialog, procedural QA | [Paper](https://arxiv.org/abs/2508.11192) | [GitHub](https://github.com/google/howtodiv) |
| CaptainCook4D | 2024-12-16 | 384 recordings / 94.5 h | Procedural errors, multistep localization, procedure learning | [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/f4a04396c2ed1342a5d8d05e94cb6101-Abstract-Datasets_and_Benchmarks_Track.html) | [Site](https://captaincook4d.github.io/captain-cook/) · [Code](https://github.com/CaptainCook4D) |
| EgoPlan-Bench2 | 2024-12-05 | 4 domains / 24 daily-life scenarios | Next-step planning from task progress | [Paper](https://arxiv.org/abs/2412.04447) | [Site](https://qiulu66.github.io/egoplanbench2/) · [Code](https://github.com/qiulu66/EgoPlan-Bench2) · [HF](https://huggingface.co/datasets/qiulu66/EgoPlan-Bench2) |
| EgoSurgery-Phase | 2024-05-30 | 15 h / 9 surgical phases | Procedural phase recognition | [Paper](https://arxiv.org/abs/2405.19644) | [Code](https://github.com/Fujiry0/EgoSurgery) |
| IndustReal | 2024-01 | ~6 h industrial | Procedure steps, errors | [Paper](https://openaccess.thecvf.com/content/WACV2024/html/Schoonbeek_IndustReal_A_Dataset_for_Procedure_Step_Recognition_Handling_Execution_Errors_WACV_2024_paper.html) | [Site](https://timschoonbeek.github.io/industreal.html) · [Code](https://github.com/TimSchoonbeek/IndustReal) |
| HoloAssist | 2023-10 | 169 h | Interactive assistants | [Paper](https://openaccess.thecvf.com/content/ICCV2023/html/Wang_HoloAssist_an_Egocentric_Human_Interaction_Dataset_for_Interactive_AI_Assistants_ICCV_2023_paper.html) | [Site](https://holoassist.github.io/) |
| EgoTaskQA | 2022-10-08 | ~2K videos / 40K QA | Causal & task QA | [Paper](https://arxiv.org/abs/2210.03929) | [Site](https://sites.google.com/view/egotaskqa) |
| EgoProceL | 2022-07-22 | 62 videos / 16 tasks | Procedure learning | [Paper](https://arxiv.org/abs/2207.10883) | [Site](https://sid2697.github.io/egoprocel/) |
| Assembly101 | 2022-06 | 513 h multiview | Assembly, procedure | [Paper](https://openaccess.thecvf.com/content/CVPR2022/html/Sener_Assembly101_A_Large-Scale_Multi-View_Video_Dataset_for_Understanding_Procedural_Activities_CVPR_2022_paper.html) | [Site](https://assembly-101.github.io/) · [Code](https://github.com/assembly-101/assembly101-download-scripts) · [HF](https://huggingface.co/datasets/cvml-nus/assembly101) |
| AssistQ | 2022-03-08 | 100 long videos / 529 QA | Instructional QA | [Paper](https://arxiv.org/abs/2203.04203) | [GitHub](https://github.com/showlab/AssistQ) |
| EPIC-Tent | 2019-10 | 7+ h, tent assembly | Procedural, dual HMD + gaze | [Paper](https://openaccess.thecvf.com/content_ICCVW_2019/html/EPIC/Jang_EPIC-Tent_An_Egocentric_Video_Dataset_for_Camping_Tent_Assembly_ICCVW_2019_paper.html) | [Site](https://data.bris.ac.uk/data/dataset/2ite3tu1u53n42hjfh3886sa86) |

### Entries

- [⭐️] **VISTA** (2026-10-16) — Project Aria recordings with 1,063 scene descriptions, 1,191 QA pairs, and 2,067 goal–instruction pairs for blind and low-vision assistance. Public train/validation/test splits contain 497/50/450 clips, with synchronized visual, audio, inertial, gaze, and trajectory resources.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.22822-b31b1b.svg)](https://arxiv.org/abs/2610.22822) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://harvard-ai-and-robotics-lab.github.io/VISTA/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Harvard-AI-and-Robotics-Lab/VISTA) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/harvardairobotics/VISTA)

- [⭐️] **EgoExoLearn** (2024-06)<a name="resource-egoexolearn"></a> — 120 h ego+exo; Procedural, async views.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/CVPR2024/html/Huang_EgoExoLearn_A_Dataset_for_Bridging_Asynchronous_Ego-_and_Exo-centric_View_CVPR_2024_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://openaccess.thecvf.com/content/CVPR2024/html/Huang_EgoExoLearn_A_Dataset_for_Bridging_Asynchronous_Ego-_and_Exo-centric_View_CVPR_2024_paper.html) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/OpenGVLab/EgoExoLearn) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/hyf015/EgoExoLearn)

- **EgoProof** (2026-12-03) — IMPACT, EgoOops, and HoloAssist-derived questions test four instruction conditions and dependency-complete accuracy over procedural judgments and supporting visual facts. Public question banks, media, inference, and scoring resources are available.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.04816-b31b1b.svg)](https://arxiv.org/abs/2612.04816) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/chen-psi/EgoProof) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/zhhchen/EgoProof)

- **IntentVideo / SayCan+** (2026-12-03) — Queries refer to 5,281 object–state groups in first-person video. Models identify an evidence frame and localize an object in the requested state. Annotation timestamps refer to the released 6 fps clips, split into 416 training, 208 validation and 208 test videos.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.05391-b31b1b.svg)](https://arxiv.org/abs/2612.05391) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Gaoxing-art/SayCan-Plus-Release) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/520zzm/IntentVideo)

- **EgoSOS** (2026-12-01) — Ego4D and EPIC-KITCHENS clips support paired perception and intervention questions about the same sound sources. Tests source identity, state change, visibility, and when to alert the wearer. The project marks the benchmark as coming soon.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.01461-b31b1b.svg)](https://arxiv.org/abs/2612.01461) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://cyongong.github.io/egosos/)

- **AIRIS** (2026-11-25) — Time-anchored attention, intention, reaction, and interaction questions across 11 contexts, scored for calibrated waiting and complete reactions. Public annotations, scorer, source references, and local media-reconstruction tools are available; source video/audio are obtained separately.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.34347-b31b1b.svg)](https://arxiv.org/abs/2611.34347) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://airis-bench.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/AIRIS-bench/AIRIS)

- **EgoUseBench** (2026-11-25) — The 693 tasks test computer use with instructions alone or with evolving offline and online first-person context. The release includes evaluation code, 293 distinct task definitions and 20,410 sampled frames. The default plan runs 690 evaluations, excluding three provisional tasks.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.34466-b31b1b.svg)](https://arxiv.org/abs/2611.34466) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/yurun-chen/EgoUseBench)

- **HEIR** (2026-11-12) — [HEIR v1.1](https://huggingface.co/datasets/BAAI/HEIR-Dataset/blob/main/manifest/sessions_manifest.csv) pairs spoken requests, gaze and egocentric video with robot navigation and manipulation. The release contains six synchronized video streams per session, robot trajectories and annotations for 1,838 request-level episodes and 6,415 execution subtasks.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.17238-b31b1b.svg)](https://arxiv.org/abs/2611.17238) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://heir-project.github.io/) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/BAAI/HEIR-Dataset)

- **ToolDex** (2026-11-06) — Ego–exo human demonstrations systematically vary tools, actions, and target objects to study repurposing and affordance transfer. The project provides a task table, dataset visualizer, and multiview annotation descriptions; full downloadable media access was not verified.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.09036-b31b1b.svg)](https://arxiv.org/abs/2611.09036) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://tooluse-dataset.github.io/)

- **Omni-Life** (2026-11-02) — 290 videos require assistance and 110 require silence throughout. Real-world recordings and controlled synthetic hazards share a timing protocol for intervention coverage, response content, latency, and unwanted output. Covers device-dependent daily-life observations rather than ego-only capture.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.02835-b31b1b.svg)](https://arxiv.org/abs/2611.02835) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/todayai-labs/omni-life)

- **CPMBench / ProMemAgent** (2026-10-19) — Long-horizon proactive-assistance benchmark for remembering delayed intentions from past sensory contexts and acting when an appropriate opportunity appears. Introduced with ProMemAgent across eight everyday categories; CPMBench-Omni pairs 500 timeline instances with event-level egocentric clips and synthesized speech.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.27400-b31b1b.svg)](https://arxiv.org/abs/2610.27400)

- **SocialCoAct-Bench** (2026-10-17) — Continuous multi-party interaction recordings support long-episode understanding, speaker-intention understanding, and coordinated action planning for VLM-based humanoid agents. The authors announce code and benchmark release upon publication.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.24559-b31b1b.svg)](https://arxiv.org/abs/2610.24559)

- **MemoProBench / MemoProAgent** (2026-10-15) — Egocentric video paired with distractor-rich year-long user memory, human-verified trigger windows, and joint timing/content evaluation. The public MemProBench repository provides 800 frozen evaluation memory histories; source Ego4D videos are obtained separately.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.22671-b31b1b.svg)](https://arxiv.org/abs/2610.22671) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/facebookresearch/Memo-Pro-Agent) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/facebook/MemProBench)

- **EgoVoice** (2026-10-08) — HoloAssist sessions pair first-person video with resynthesized speech, intervention times and spoken guidance. The paper describes 91.7 h for training and a 12.9 h benchmark for deciding when to speak and what to say. The authors plan to release code, models and data.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.12248-b31b1b.svg)](https://arxiv.org/abs/2610.12248) [![Paper](https://img.shields.io/badge/Paper-EMNLP-b31b1b.svg)](https://aclanthology.org/2026.emnlp-main.1277/) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egocentricvoice.github.io/)

- **EgoTools-Data / EgoTools-Bench** (2026-09-30)<a name="resource-egotools"></a> — Tool-centric egocentric recordings with synchronized audio, dense captions, reasoning-oriented narrations, and supplementary 3D information. Four benchmark tracks evaluate perception/grounding, geometry, procedural progress, and causal effects of tool use.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.39378-b31b1b.svg)](https://arxiv.org/abs/2609.39378) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ropedia.github.io/egotools/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Ropedia/EgoTools) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/ropedia-ai/egotools-data)

- **DYAD** (2026-09-08) — HoloLens 2 gearbox-assembly sessions linking 528 task-step intervals and 611 performer requests to verbal/physical help, triggers, and outcomes. Synchronized egocentric and workspace sensing supports causal step understanding, intervention-mode anticipation, and response generation.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.09023-b31b1b.svg)](https://arxiv.org/abs/2609.09023)

- **EgoArgus** (2026-08-26) — The released benchmark contains 6,978 understanding examples over 3,719 source-derived clips and 789 intervention decisions over 311 hosted videos. It tests visual–dialogue evidence conflicts, modality trust, and when assistance is warranted; source videos for understanding require separate access.
  [![arXiv](https://img.shields.io/badge/arXiv-2608.25561-b31b1b.svg)](https://arxiv.org/abs/2608.25561) [![Code](https://img.shields.io/badge/Code-Link-black.svg)](https://github.com/NYCU-NLP-Lab/EgoArgus) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/tommytyc/EgoArgus)

- **HumanCLAW-Bench** (2026-07-29) — 1,218 long-horizon find–navigate–interact episodes across 41 simulated indoor scenes for evaluating whether VLMs can select and sequence actions from a continuously updated egocentric body view.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.27180-b31b1b.svg)](https://arxiv.org/abs/2607.27180) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://human-claw.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Human-CLAW/HumanCLAW) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/HumanCLAW/HumanCLAW-HSSD)

- **VIABench** (2026-07-16) — 761 first-person videos (46.9 h) recorded or shared by blind individuals with 14,526 curated annotations for proactive reminders, visual question answering, and vision-guided interaction in online and offline settings.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.14660-b31b1b.svg)](https://arxiv.org/abs/2607.14660) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/MCG-NJU/VIABench) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/MCG-NJU/VIABench)

- **EgoProceVQA** (2026-07-15) — 3,600 key-step-centric questions across 31 everyday tasks and four procedural scenarios, covering six question types generated with EgoProceGen and human-checked for procedural reasoning evaluation.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.13792-b31b1b.svg)](https://arxiv.org/abs/2607.13792) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://z1oong.github.io/EgoProceVQA/)

- **EgoServe** (2026-07-13) — 3K+ manually verified proactive-service instances over EgoLife, HoloAssist, and CaptainCook4D, organized into 10 assistance categories and four temporal horizons from instant alerts to multi-day habit coaching.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.11523-b31b1b.svg)](https://arxiv.org/abs/2607.11523) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://sitonggong.github.io/EgoServe-page/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/SitongGong/EgoMemo) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/SitongGong/EgoServe)

- **EgoGapBench** (2026-07-01) — 1,000 egocentric action-selection items from multi-agent scenes without first-person body cues, designed to test whether VLMs choose actions from the correct self/other perspective.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.00547-b31b1b.svg)](https://arxiv.org/abs/2607.00547) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/jhCOR/EgoGapBench)

- **EgoSafetyBench** (2026-06-30) — 1,200 egocentric robot-view scenarios annotated at half-second granularity, split into situational and visual-channel tracks for evaluating runtime VLM safety guards.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.00218-b31b1b.svg)](https://arxiv.org/abs/2607.00218) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/AIM-Intelligence/EgoSafetyBench) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/AIM-Intelligence/EgoSafetyBench)

- **EgoProactive / Pro²Bench** (2026-06-03) — 700 Ray-Ban Meta smart-glasses recordings (22–55 min each) of cooking, crafts, DIY, and tutorial sessions with per-decision-point interrupt/silent labels and Out-of-Plan deviation-recovery annotations for proactive procedural assistance; Pro²Bench unifies five existing egocentric benchmarks into 42K evaluation and 250K training instances.
  [![arXiv](https://img.shields.io/badge/arXiv-2606.04970-b31b1b.svg)](https://arxiv.org/abs/2606.04970) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/facebook/wearable-ai)

- **NoRA** (2026-06-03) — NoRA connects observed facts, reasons and candidate actions in Ego4D-derived scenes. The release includes 1,230 model-annotated training examples and 190 human-annotated test examples. The code retrieves pre-action frame montages separately under the source dataset terms.
  [![arXiv](https://img.shields.io/badge/arXiv-2606.04806-b31b1b.svg)](https://arxiv.org/abs/2606.04806) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://mint-philosophy.github.io/NoRA-benchmark/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/mint-philosophy/NoRA-benchmark) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/MINTLABJHUANU/NoRA)

- **Causal-Plan-1M** (2026-06-01) — 1M QA pairs with four-stage causal reasoning-trace annotations over 22,201 egocentric clips (770+ h curated from Ego4D, EPIC-KITCHENS, HoloAssist, MECCANO, and others), plus the 1,200-instance Causal-Plan-Bench for physically grounded embodied planning.
  [![arXiv](https://img.shields.io/badge/arXiv-2606.01810-b31b1b.svg)](https://arxiv.org/abs/2606.01810) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/THUSI-Lab/Causal-Reasoner) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/anonymous-causal-plan/Causal_Plan)

- **Pause-and-Think** (2026-05-30) — 10,051 reasoning-annotated training QA clips and a 300-sample benchmark curated from EPIC-KITCHENS, Ego4D, and Assembly101 with structured thinking/answer supervision for video-grounded assistive action suggestion and goal planning.
  [![arXiv](https://img.shields.io/badge/arXiv-2606.00616-b31b1b.svg)](https://arxiv.org/abs/2606.00616) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/sssshivvvv/pause-and-think)

- **EgoTL** (2026-04-10) — 100+ daily household tasks with think-aloud chains, navigation and manipulation annotations, and metric spatial labels for long-horizon egocentric reasoning and QA.
  [![arXiv](https://img.shields.io/badge/arXiv-2604.09535-b31b1b.svg)](https://arxiv.org/abs/2604.09535) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ego-tl.github.io/) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/luuuulinnnn/EgoTL-DATA)

- **Ego2Web** (2026-03-23) — 500 egocentric video-instruction pairs for evaluating web agents that must ground real-world first-person visual context before executing online tasks.
  [![arXiv](https://img.shields.io/badge/arXiv-2603.22529-b31b1b.svg)](https://arxiv.org/abs/2603.22529) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ego2web.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Yui010206/Ego2Web) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Shoubin/Ego2Web)

- **Ego-EXTRA** (2026-03) — 50 h of unscripted expert-trainee egocentric procedural assistance across bike workshop, kitchen, bakery, and assembly scenarios, with dialogue transcripts and 15K+ VQA sets.
  [![Paper](https://img.shields.io/badge/Paper-WACV26-b31b1b.svg)](https://openaccess.thecvf.com/content/WACV2026/html/Ragusa_Ego-EXTRA_video-language_Egocentric_Dataset_for_EXpert-TRAinee_assistance_WACV_2026_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://fpv-iplab.github.io/Ego-EXTRA/)

- **EgoEMS** (2025-11-13) — 20+ h emergency scenarios; EMS QA, multimodal.
  [![arXiv](https://img.shields.io/badge/arXiv-2511.09894-b31b1b.svg)](https://arxiv.org/abs/2511.09894) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/UVA-DSA/EgoEMS)

- **HowToDIV** (2025-08-15)<a name="resource-howtodiv"></a> — ~24 h instructional; Dialog, procedural QA.
  [![arXiv](https://img.shields.io/badge/arXiv-2508.11192-b31b1b.svg)](https://arxiv.org/abs/2508.11192) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/google/howtodiv)

- **CaptainCook4D** (2024-12-16) — First-person kitchen recordings pair correct recipe executions with executions containing errors. About 5.3K step annotations and 10K fine-grained action annotations support error recognition, temporal localization, and procedure learning.
  [![arXiv](https://img.shields.io/badge/arXiv-2312.14556-b31b1b.svg)](https://arxiv.org/abs/2312.14556) [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://proceedings.neurips.cc/paper_files/paper/2024/hash/f4a04396c2ed1342a5d8d05e94cb6101-Abstract-Datasets_and_Benchmarks_Track.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://captaincook4d.github.io/captain-cook/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/CaptainCook4D)

- **EgoPlan-Bench2** (2024-12-05) — Human-verified planning questions use first-person observations of everyday tasks to test which action should come next given the goal and progress so far.
  [![arXiv](https://img.shields.io/badge/arXiv-2412.04447-b31b1b.svg)](https://arxiv.org/abs/2412.04447) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://qiulu66.github.io/egoplanbench2/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/qiulu66/EgoPlan-Bench2) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/qiulu66/EgoPlan-Bench2)

- **EgoSurgery-Phase** (2024-05-30)<a name="resource-egosurgery-phase"></a> — Open-surgery recordings pair a surgeon’s egocentric video and gaze with nine phase labels for surgical workflow recognition.
  [![arXiv](https://img.shields.io/badge/arXiv-2405.19644-b31b1b.svg)](https://arxiv.org/abs/2405.19644) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Fujiry0/EgoSurgery)

- **IndustReal** (2024-01) — ~6 h industrial; Procedure steps, errors.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/WACV2024/html/Schoonbeek_IndustReal_A_Dataset_for_Procedure_Step_Recognition_Handling_Execution_Errors_WACV_2024_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://timschoonbeek.github.io/industreal.html) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/TimSchoonbeek/IndustReal)

- **HoloAssist** (2023-10) — 169 h; Interactive assistants.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/ICCV2023/html/Wang_HoloAssist_an_Egocentric_Human_Interaction_Dataset_for_Interactive_AI_Assistants_ICCV_2023_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://holoassist.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Ember-HoloAssist/holoassist-release)

- **EgoTaskQA** (2022-10-08) — ~2K videos / 40K QA; Causal & task QA.
  [![arXiv](https://img.shields.io/badge/arXiv-2210.03929-b31b1b.svg)](https://arxiv.org/abs/2210.03929) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://sites.google.com/view/egotaskqa) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Buzz-Beater/EgoTaskQA)

- **EgoProceL** (2022-07-22) — 62 videos / 16 tasks; Procedure learning.
  [![arXiv](https://img.shields.io/badge/arXiv-2207.10883-b31b1b.svg)](https://arxiv.org/abs/2207.10883) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://sid2697.github.io/egoprocel/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Sid2697/EgoProceL-egocentric-procedure-learning)

- **Assembly101** (2022-06) — 513 h multiview; Assembly, procedure.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/CVPR2022/html/Sener_Assembly101_A_Large-Scale_Multi-View_Video_Dataset_for_Understanding_Procedural_Activities_CVPR_2022_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://assembly-101.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/assembly-101/assembly101-download-scripts) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/cvml-nus/assembly101)

- **AssistQ** (2022-03-08) — 100 long videos / 529 QA; Instructional QA.
  [![arXiv](https://img.shields.io/badge/arXiv-2203.04203-b31b1b.svg)](https://arxiv.org/abs/2203.04203) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/showlab/AssistQ)

- **EPIC-Tent** (2019-10) — 7+ h, tent assembly; Procedural, dual HMD + gaze.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content_ICCVW_2019/html/EPIC/Jang_EPIC-Tent_An_Egocentric_Video_Dataset_for_Camping_Tent_Assembly_ICCVW_2019_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://data.bris.ac.uk/data/dataset/2ite3tu1u53n42hjfh3886sa86) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/youngkyoonjang/EPIC_Tent2019)

*See also* · [EgoSurgery-HTS](#resource-egosurgery-hts) (hand–tool segmentation) · [EgoSurgery-Tool](#resource-egosurgery-tool) (surgical tool detection) · [Ego-Exo4D](#resource-ego-exo4d) (skilled activities) · [ADT (Aria Digital Twin)](#resource-adt) (3D grounding for task assistance)

*Related reading* · [Wearable intelligence](#survey-wearable-intelligence) · [First-person intelligence platforms](#survey-first-person-platforms) · [Egocentric procedural assistants](#survey-procedural-assistance)

### Benchmarks built on these datasets

| Benchmark | Capability | Primary data | Official link | Notes |
| --- | --- | --- | --- | --- |
| ⭐ VISTA (2026-10-16) | Multimodal accessibility assistance | VISTA | [Paper](https://arxiv.org/abs/2610.22822) · [Site](https://harvard-ai-and-robotics-lab.github.io/VISTA/) · [Code](https://github.com/Harvard-AI-and-Robotics-Lab/VISTA) · [HF](https://huggingface.co/datasets/harvardairobotics/VISTA) | Dataset and inference resources available |
| EgoProof (2026-12-03) | Procedural hallucination and evidence consistency | EgoProof | [Paper](https://arxiv.org/abs/2612.04816) · [Code](https://github.com/chen-psi/EgoProof) · [HF](https://huggingface.co/datasets/zhhchen/EgoProof) | Questions/media/evaluation released |
| IntentVideo / SayCan+ (2026-12-03) | State-aware visual intention grounding | IntentVideo / SayCan+ | [Paper](https://arxiv.org/abs/2612.05391) · [Code](https://github.com/Gaoxing-art/SayCan-Plus-Release) · [HF](https://huggingface.co/datasets/520zzm/IntentVideo) | Evaluation uses the released 6 fps videos and their matching timestamps. |
| EgoSOS (2026-12-01) | Off-screen sound understanding and proactive alerts | EgoSOS | [Paper](https://arxiv.org/abs/2612.01461) · [Site](https://cyongong.github.io/egosos/) | Audio-video streaming benchmark; data pending |
| EmbodiedExploreBench / EmbodiedExploreGym (2026-11-26) | Exploration, interaction, and persistent task memory | 307 tasks / 12 task types / 11 scenes | [Paper](https://arxiv.org/abs/2611.36464) | UnrealZoo first-person simulation environment; paper entry |
| AIRIS (2026-11-25) | Causal streaming social intelligence | AIRIS | [Paper](https://arxiv.org/abs/2611.34347) · [Site](https://airis-bench.github.io/) · [Code](https://github.com/AIRIS-bench/AIRIS) | Annotations/evaluation released; source media separate |
| EgoUseBench (2026-11-25) | Computer use under evolving first-person context | EgoUseBench | [Paper](https://arxiv.org/abs/2611.34466) · [HF](https://huggingface.co/datasets/yurun-chen/EgoUseBench) | The replay package includes sampled frames, 293 task definitions and code for 690 default runs. |
| PA-EgoQA / PAVE (2026-11-24) | Preference-aligned blind/low-vision assistance | Rewritten reference answers over EgoBlind videos and authentic queries | [Paper](https://arxiv.org/abs/2611.32996) | Code and dataset announced upon acceptance |
| ToolDex (2026-11-06) | Creative physical tool use | ToolDex | [Paper](https://arxiv.org/abs/2611.09036) · [Site](https://tooluse-dataset.github.io/) | Tool-use dataset; project visualizer and statistics available |
| Omni-Life (2026-11-02) | Real-time omnimodal assistance | Omni-Life | [Paper](https://arxiv.org/abs/2611.02835) · [Code](https://github.com/todayai-labs/omni-life) | Real + synthetic multimodal assistance benchmark |
| StreamVibe-Bench (2026-10-26) | Explicit, implicit, and evolving user-intent assistance | 4.1K evaluation / 85K training samples | [Paper](https://arxiv.org/abs/2610.34662) · [Site](https://stream-vibe.github.io/) | Mixed physical/egocentric and GUI tasks |
| InteractiveBench / InteractiveWorld (2026-10-25) | Closed-loop wearable-assistant guidance | 120 multi-turn tasks / 6 categories | [Paper](https://arxiv.org/abs/2610.33966) · [Site](https://meta-interactiveworld.github.io/) · [Code](https://github.com/facebookresearch/InteractiveWorld) | Simulator with a human agent and state-based rewards |
| CPMBench / ProMemAgent (2026-10-19) | Context-aware prospective memory | CPMBench / ProMemAgent | [Paper](https://arxiv.org/abs/2610.27400) | Paper-described benchmark; download not verified |
| SocialCoAct-Bench (2026-10-17) | Egocentric social co-action | SocialCoAct-Bench | [Paper](https://arxiv.org/abs/2610.24559) | Release announced upon publication |
| MemoProBench / MemoProAgent (2026-10-15) | Memory-driven proactive intervention | MemoProBench / MemoProAgent | [Paper](https://arxiv.org/abs/2610.22671) · [Code](https://github.com/facebookresearch/Memo-Pro-Agent) · [HF](https://huggingface.co/datasets/facebook/MemProBench) | Public memory histories; source video separate |
| EgoVoice (2026-10-08) | Proactive spoken assistance | HoloAssist | [arXiv](https://arxiv.org/abs/2610.12248) · [EMNLP](https://aclanthology.org/2026.emnlp-main.1277/) · [Site](https://egocentricvoice.github.io/) | The EMNLP paper is available. The project lists code, models and data as forthcoming. |
| EgoTools-Data / EgoTools-Bench (2026-09-30) | Tool-use procedural and causal reasoning | EgoTools-Data / EgoTools-Bench | [Official](https://ropedia.github.io/egotools/) | Dataset+benchmark |
| PROVIA full-trial protocol (2026-09-17) | Online procedural mistake/recovery detection with false-alarm budgets | CaptainCook4D / IndustReal / HoloAssist / IMPACT-ego | [Paper](https://arxiv.org/abs/2609.20638) · [Code](https://github.com/Kratos-Wen/PROVIA) | New evaluation protocol over existing recordings |
| PuzzleMate (2026-09-13) | Puzzle-state perception and sequential next-step guidance | Egocentric jigsaw-puzzle user study | [Paper](https://arxiv.org/abs/2609.14473) | Benchmark described in paper; download not verified |
| DYAD (2026-09-08) | Co-located procedural assistance | DYAD | [Official](https://arxiv.org/abs/2609.09023) | Dataset+benchmark |
| EgoArgus (2026-08-26) | Modality-grounded assistance, intervention | EgoArgus | [Official](https://github.com/NYCU-NLP-Lab/EgoArgus) | Dataset+benchmark |
| EgoErrorVQA (2026-08-25) | Procedural-error understanding through open and multiple-choice QA | CaptainCook4D / EPIC-Tent / EgoOops / Assembly101 | [Official](https://github.com/z1oong/EgoErrorVQA) · [Paper](https://arxiv.org/abs/2608.24134) | Released annotations and evaluator; obtain source videos separately |
| HumanCLAW-Bench (2026-07-29) | Closed-loop find–navigate–interact action intelligence | HSSD simulated scenes | [Site](https://human-claw.github.io/) · [HF](https://huggingface.co/datasets/HumanCLAW/HumanCLAW-HSSD) | Standalone |
| VIABench (2026-07-16) | Proactive reminder, VQA, and vision-guided assistance | VIABench | [GitHub](https://github.com/MCG-NJU/VIABench) · [HF](https://huggingface.co/datasets/MCG-NJU/VIABench) | Dataset+benchmark |
| EgoProceVQA (2026-07-15) | Key-step procedural understanding across six QA types | EgoProceVQA | [Site](https://z1oong.github.io/EgoProceVQA/) | Dataset+benchmark |
| EgoServe (2026-07-13) | Proactive assistance over instant, short-term, episodic, and long-term context | EgoLife / HoloAssist / CaptainCook4D | [Site](https://sitonggong.github.io/EgoServe-page/) | Standalone |
| EgoGapBench (2026-07-01) | Egocentric action selection in multi-agent scenes | EgoGapBench | [GitHub](https://github.com/jhCOR/EgoGapBench) | Standalone |
| EgoSafetyBench (2026-06-30) | Runtime safety-guard evaluation over egocentric robot-view video | EgoSafetyBench | [Paper](https://arxiv.org/abs/2607.00218) · [Code](https://github.com/AIM-Intelligence/EgoSafetyBench) · [HF](https://huggingface.co/datasets/AIM-Intelligence/EgoSafetyBench) | Standalone |
| EgoProactive / Pro²Bench (2026-06-03) | Proactive intervention timing and Out-of-Plan recovery guidance | EgoProactive + Ego4D / EPIC-KITCHENS / Ego-Exo4D / HoloAssist / HowTo100M | [HF](https://huggingface.co/datasets/facebook/wearable-ai) | Dataset+benchmark |
| NoRA (2026-06-03) | Grounded normative action reasoning | Ego4D | [Paper](https://arxiv.org/abs/2606.04806) · [Site](https://mint-philosophy.github.io/NoRA-benchmark/) · [Code](https://github.com/mint-philosophy/NoRA-benchmark) · [HF](https://huggingface.co/datasets/MINTLABJHUANU/NoRA) | Fact, reason and action graphs are available. Obtain visual inputs separately. |
| Causal-Plan-Bench (2026-06-01) | Physically grounded embodied planning QA | Causal-Plan-1M | [HF](https://huggingface.co/datasets/anonymous-causal-plan/Causal_Plan) | Dataset+benchmark |
| Pause-and-Think (2026-05-30) | Video-grounded assistive action suggestion | EPIC-KITCHENS / Ego4D / Assembly101 | [GitHub](https://github.com/sssshivvvv/pause-and-think) | Dataset+benchmark |
| EgoTL-Bench (2026-04-10) | Long-horizon planning, action reasoning, perceptual-metric understanding | EgoTL | [Site](https://ego-tl.github.io/) | Dataset+benchmark |
| Ego2Web (2026-03-23) | Egocentric video-grounded web-agent execution | Ego2Web | [Site](https://ego2web.github.io/) | Dataset+benchmark |
| Ego-EXTRA (2026-03) | Expert-trainee procedural assistance and VQA | Ego-EXTRA | [Site](https://fpv-iplab.github.io/Ego-EXTRA/) | Dataset+benchmark |
| EgoEMS (2025-11-13) | EMS QA, multimodal assessment | EgoEMS | [GitHub](https://github.com/UVA-DSA/EgoEMS) | Dataset+benchmark |
| HowToDIV (2025-08-15) | Multi-turn instructional dialog & QA | HowToDIV | [GitHub](https://github.com/google/howtodiv) | Standalone |
| CaptainCook4D (2024-12-16) | Supervised error recognition, multistep localization, and procedure learning | CaptainCook4D | [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/f4a04396c2ed1342a5d8d05e94cb6101-Abstract-Datasets_and_Benchmarks_Track.html) · [Site](https://captaincook4d.github.io/captain-cook/) · [Code](https://github.com/CaptainCook4D) | Correct executions and recordings with procedural deviations |
| EgoPlan-Bench2 (2024-12-05) | Multimodal next-step planning in everyday tasks | EgoPlan-Bench2 | [Paper](https://arxiv.org/abs/2412.04447) · [Site](https://qiulu66.github.io/egoplanbench2/) · [Code](https://github.com/qiulu66/EgoPlan-Bench2) · [HF](https://huggingface.co/datasets/qiulu66/EgoPlan-Bench2) | Human-verified questions across four domains |
| EgoTaskQA (2022-10-08) | Causal, predictive, explanatory, counterfactual QA | EgoTaskQA | [Site](https://sites.google.com/view/egotaskqa) | Standalone |
| AssistQ (2022-03-08) | Instructional affordance-centric QA | AssistQ | [GitHub](https://github.com/showlab/AssistQ) | Standalone |

<a name="memory-long-horizon-understanding"></a>

## 🧠 Memory & Long-Horizon Understanding

> Retrieval of past events, persistent object and state tracking, cross-session memory, long-video summarization, and reasoning from remembered evidence.

### Datasets at a glance

| Name | Date | Scale | Key tasks | Paper | Link |
| --- | --- | --- | --- | --- | --- |
| ⭐ EgoProbe | 2026-10-12 | 671 egocentric videos / 2,366 QA items | Long-range recall and event-specific memory in streaming video | [Paper](https://arxiv.org/abs/2610.17128) | [Site](https://egoprobe.github.io/) · [HF](https://huggingface.co/datasets/hkkkpang/EgoProbe) |
| ⭐ EMBER-Bench | 2026-10-04 | 189 tasks / 699 QA | Cross-event causal memory | [Paper](https://arxiv.org/abs/2610.05013) | [Site](https://zhaoalexgoat.github.io/EMBER-Bench/) · [HF](https://huggingface.co/datasets/Alexzhao0605gt/EMBER-Bench) |
| RePin | 2026-12-01 | 5,669 questions / 20,653 question-reference combinations | Interaction-grounded object memory | [Paper](https://arxiv.org/abs/2612.01173) | [Site](https://vjwq.github.io/RePin) |
| WM-Bench | 2026-11-28 | 101 recordings / 11.55 h / 54 memory policies | Working-memory retention and retrieval | [Paper](https://arxiv.org/abs/2611.38397) | N/A |
| EgoWitness | 2026-11-19 | 8,453 QA / ~324 h source video | Instance-level spatial memory | [Paper](https://arxiv.org/abs/2611.25849) | [Site](https://egowitness.github.io/) · [Repository](https://github.com/egowitness/EgoWitness) |
| ReSpaceBench / RS-30K | 2026-11-16 | 3,244 questions / 590 synthetic and real-home scenes | Persistent spatial memory across revisits | [Paper](https://arxiv.org/abs/2611.21485) | N/A |
| VideoMemBench | 2026-10-29 | 326 videos / 2,476 dialogue turns | In-context memory in video conversations | [Paper](https://arxiv.org/abs/2610.40131) | [Site](https://videomembench.github.io/) · [Code](https://github.com/Oliiveralien/VideoMemBench) · [HF](https://huggingface.co/datasets/VideoMemBench/data) |
| ProactEgoMem | 2026-10-21 | 400 clips / 1,500 memory-quality QA | Proactive streaming memory | [Paper](https://arxiv.org/abs/2610.30089) | [Site](https://proactegomem.github.io/) · [Code](https://github.com/mayhugotong/ProactEgoMem) · [HF](https://huggingface.co/datasets/Meikel/ProactEgoMem) |
| SENRI-Bench | 2026-10-18 | 10 videos / 25.3 h / 500 MCQs | Space–event memory in long video | [Paper](https://arxiv.org/abs/2610.25309) | [Site](https://senri-video.github.io/) · [HF](https://huggingface.co/datasets/lannn2333/senri-bench) · [Repository](https://github.com/lan-kehan/senri) |
| Ego-SpaCR / SpaC-MEM | 2026-10-04 | 620 sessions / 95 conversations / 3,100 queries | Spatially grounded conversational memory | [Paper](https://arxiv.org/abs/2610.05526) | [Code](https://github.com/joeliang0520/SAPCR-MEM) |
| APM-Bench | 2026-09-29 | 549 sessions / 104 trajectories / 2,719 candidates | Cross-session persistent streaming memory | [Paper](https://arxiv.org/abs/2609.37559) | [Site](https://jianguo-huang11.github.io/APM-Bench/) · [Repository](https://github.com/Jianguo-Huang11/APM-Bench) · [HF](https://huggingface.co/datasets/Jianguo-Huang11/APM-Bench) |
| Beyond3D | 2026-09-28 | 135 videos / 9 participants / 9,000 questions | Out-of-sight spatiotemporal reasoning | [Paper](https://arxiv.org/abs/2609.34630) | [Site](https://beyond3d-bench.github.io/website/) · [Code](https://github.com/Beyond3D-bench/vlm-evaluation) · [HF](https://huggingface.co/datasets/Ffffangzhu/BEYOND3D) |
| CapMem | 2026-09-15 | 75 videos / 33.7 h / 1,000 MCQs | Caption-based episodic memory | [Paper](https://arxiv.org/abs/2609.17688) | N/A |
| EgoMonth | 2026-08-13 | 301 h / 738 clips / 1,443 QA | Month-level spatiotemporal memory | [Paper](https://arxiv.org/abs/2608.13113) | [HF](https://huggingface.co/datasets/anonymous-egomonth/egomonth-dataset) |
| MEMORA-Bench | 2026-07-15 | 45 h / 18 participants | Embodied action memory, planning | [Paper](https://arxiv.org/abs/2607.14252) | [Code](https://github.com/yuzihaowashu/MEMORA) |
| SuperMemory-VQA | 2026-05-30 | 52.9 h / 4,853 QA | Long-horizon memory VQA | [Paper](https://arxiv.org/abs/2606.00825) | [HF](https://huggingface.co/datasets/OSU-AIoT-MLSys-Lab/SuperMemory-VQA) |
| EgoStream | 2026-05-29 | 2,245 Q / 8,490 evals, streams up to 45.3 h | Streaming episodic memory | [Paper](https://arxiv.org/abs/2605.31557) | [Site](https://coai-iplab.github.io/EgoStream/) · [Code](https://github.com/coai-iplab/EgoStream) · [HF](https://huggingface.co/datasets/coai-iplab/EgoStream) |
| EgoExoMem | 2026-05-18 | 2.6K MCQs / 390 videos | Cross-view memory reasoning | [Paper](https://arxiv.org/abs/2605.18734) | [GitHub](https://github.com/RuipingL/EgoExoMem) |
| EgoMemReason | 2026-05-11 | 500 MCQs over EgoLife | Week-long memory reasoning | [Paper](https://arxiv.org/abs/2605.09874) | [HF](https://huggingface.co/datasets/Ted412/EgoMemReason) |
| LifeDialBench / EgoMem | 2026-04-13 | EgoMem + LifeMem JSON released | Lifelog memory, online eval | [Paper](https://arxiv.org/abs/2604.11182) | [GitHub](https://github.com/RayNeo-AI-2025/LifeDialBench) |
| EgoEverything | 2026-04-09 | 100+ h / 5K+ MCQs | Long-context AR VideoQA | [Paper](https://arxiv.org/abs/2604.08342) | [Site](https://sai-lab-nyu.github.io/EgoEverything/) · [Code](https://github.com/SAI-Lab-NYU/EgoEverything-Dataset) · [HF](https://huggingface.co/datasets/roxqtang/EgoEverything) |
| MyEgo | 2026-04-02 | 541 long videos / 5K QA | Personalized VideoQA, ego-grounding | [Paper](https://arxiv.org/abs/2604.01966) | [GitHub](https://github.com/Ryougetsu3606/MyEgo) |
| MA-EgoQA | 2026-03-10 | 1,741 QA / 6 agents / 7 days | Multi-agent egocentric QA | [Paper](https://arxiv.org/abs/2603.09827) | [Site](https://ma-egoqa.github.io/) · [HF](https://huggingface.co/datasets/KangsanKim71/MA-EgoQA) |
| EgoLife | 2025-03-05 | ~266–300 h daily life | Long-form assistants, memory | [Paper](https://arxiv.org/abs/2503.03803) | [Site](https://egolife-ai.github.io/) |
| VidChapters-7M | 2023-09-25 | 817K videos / 7M chapters | Chaptering (not ego-only) | [Paper](https://arxiv.org/abs/2309.13952) | [Site](https://antoyang.github.io/vidchapters.html) |
| EgoSchema | 2023-08-17 | 250+ h / 5K QA | Long-form video QA | [Paper](https://arxiv.org/abs/2308.09126) | [Site](https://egoschema.github.io/) |
| Multi-Ego | 2022-01 | ~12 h / 41 seq. | Multi-wearer, summarization | [Paper](https://openaccess.thecvf.com/content/WACV2022/html/Elfeki_Multi-Stream_Dynamic_Video_Summarization_WACV_2022_paper.html) | [GitHub](https://github.com/M-Elfeki/Multi-DPP) |
| DoMSEV | 2018-06 | 80 h, 48 seq. | Semantic fast-forward, first-person video | [Paper](https://openaccess.thecvf.com/content_cvpr_2018/html/Silva_A_Weighted_Sparse_CVPR_2018_paper.html) | [Site](https://www.verlab.dcc.ufmg.br/semantic-hyperlapse/cvpr2018-dataset/) |
| UT Ego | 2012-06 | ~17 h, 4 long videos | Summarization, long-form ego | [Paper](https://doi.org/10.1109/CVPR.2012.6247820) | [Site](http://vision.cs.utexas.edu/projects/egocentric_data/UT_Egocentric_Dataset.html) |
| VINST / Visual Diaries | 2011-06 | 31 egocentric videos capturing daily commutes; used for temporal segmentation and video summarization | Temporal segmentation and video summarization | [Paper](https://doi.org/10.1109/CVPR.2011.5995731) | [Site](https://www.csc.kth.se/cvap/vinst/NovEgoMotion.html) |

### Entries

- [⭐️] **EgoProbe** (2026-10-12) — EgoProbe-Base tests recall when no similar event intervenes. EgoProbe-Echo asks models to recall a specific event and its details after similar events have occurred, using single-turn questions and two-turn dialogues. Across the benchmark, recall intervals reach 138.54 hours.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.17128-b31b1b.svg)](https://arxiv.org/abs/2610.17128) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egoprobe.github.io/) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/hkkkpang/EgoProbe)

- [⭐️] **EMBER-Bench** (2026-10-04) — Newly recorded household tasks with event and causal-chain annotations, covering progress, recovery, external interventions, and distant prerequisites. Paired next-action prediction and causal traceback test how past events constrain current action. The public test release includes 699 video histories, current-frame images, and reference answers, with evaluation software; raw originals and a training split are outside this release.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.05013-b31b1b.svg)](https://arxiv.org/abs/2610.05013) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://zhaoalexgoat.github.io/EMBER-Bench/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/ZHAOAlexGoat/EMBER-Bench) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Alexzhao0605gt/EMBER-Bench)

- **RePin** (2026-12-01) — HD-EPIC-derived questions link a past use event to an object instance, its latest resting place, and that place’s direction from the current view. Matched questions diagnose updates after object moves. The project announces release of questions, reference images, and evaluation code.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.01173-b31b1b.svg)](https://arxiv.org/abs/2612.01173) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://vjwq.github.io/RePin)

- **WM-Bench** (2026-11-28) — Fixed VLM object-name streams isolate reporting, admission, retention, retrieval, and reader use under bounded memory capacity. Future-action labels are reserved for scoring and offline references. Cached streams, replay code, and evaluation materials are planned upon acceptance.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.38397-b31b1b.svg)](https://arxiv.org/abs/2611.38397)

- **EgoWitness** (2026-11-19) — Week-long EgoLife and shorter Ego4D-derived recordings support seven object/room identity, history, witness, and visit-reasoning abilities. Reviewed masks and room timelines ground persistent instances across people and days. The project currently marks code, dataset, and annotations as coming soon.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.25849-b31b1b.svg)](https://arxiv.org/abs/2611.25849) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egowitness.github.io/) [Repository](https://github.com/egowitness/EgoWitness)

- **ReSpaceBench / RS-30K** (2026-11-16) — Nine tasks test room association, state updates, and downstream reasoning across separated visits, with similar-looking room distractors and object changes. RS-30K is a separate synthetic training resource with scene, route, template, and video separation from the benchmark.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.21485-b31b1b.svg)](https://arxiv.org/abs/2611.21485)

- **VideoMemBench** (2026-10-29) — Multi-turn dialogues contain 1,387 turns that depend on earlier visual episodes or earlier answers, with necessity and non-leakage checks. Released videos, dialogue annotations, and evaluation code support testing cross-turn memory; this is a general-video resource, not ego-only.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.40131-b31b1b.svg)](https://arxiv.org/abs/2610.40131) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://videomembench.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Oliiveralien/VideoMemBench) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/VideoMemBench/data)

- **ProactEgoMem** (2026-10-21) — Daily and scientific tracks contain 300 and 100 clips, paired with 1,000 and 500 QA. Information capture, state tracking, and location tracking are evaluated at notification and tool-intervention levels. Version 1.0 data and evaluation resources are public, with held-out scoring through Codabench.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.30089-b31b1b.svg)](https://arxiv.org/abs/2610.30089) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://proactegomem.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/mayhugotong/ProactEgoMem) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Meikel/ProactEgoMem)

- **SENRI-Bench** (2026-10-18) — Uninterrupted self-recorded daily-life videos with six tasks linking event cues to spaces and spatial regions or trajectories back to events. Videos and questions are public; SENRI-Agent and evaluation code are still being prepared.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.25309-b31b1b.svg)](https://arxiv.org/abs/2610.25309) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://senri-video.github.io/) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/lannn2333/senri-bench) [Repository](https://github.com/lan-kehan/senri)

- **Ego-SpaCR / SpaC-MEM** (2026-10-04)<a name="resource-ego-spacr"></a> — ScanNet-derived video sessions augmented with task-oriented dialogue for cross-scene recall and counterfactual spatial queries. SpaC-MEM supplies reconstruction, memory, and evaluation code plus an Ego-SpaCR v1.0 annotation ZIP with 3,218 questions (3,100 in the official evaluation); ScanNet recordings are obtained separately.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.05526-b31b1b.svg)](https://arxiv.org/abs/2610.05526) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/joeliang0520/SAPCR-MEM)

- **APM-Bench** (2026-09-29) — The benchmark groups interrupted activities into 104 trajectories to test cross-session recall and proactive assistance. Hugging Face hosts all 549 session videos from EgoLife and HD-EPIC. The authors are preparing the annotations and evaluation code.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.37559-b31b1b.svg)](https://arxiv.org/abs/2609.37559) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://jianguo-huang11.github.io/APM-Bench/) [Repository](https://github.com/Jianguo-Huang11/APM-Bench) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Jianguo-Huang11/APM-Bench)

- **Beyond3D** (2026-09-28)<a name="resource-beyond3d"></a> — HD-EPIC-derived questions target objects that have been relocated and then left the field of view. Eight question types connect visibility, last-seen/last-placed times, fixture-based localization, and 3D relations using object, camera, and scene annotations. The public release provides QA annotations and evaluation code; source recordings require HD-EPIC access.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.34630-b31b1b.svg)](https://arxiv.org/abs/2609.34630) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://beyond3d-bench.github.io/website/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Beyond3D-bench/vlm-evaluation) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Ffffangzhu/BEYOND3D)

- **CapMem** (2026-09-15) — Human-annotated egocentric video benchmark spanning 16 scenarios, comparing direct video QA with reusable caption memory and caption-guided retrieval over long recordings.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.17688-b31b1b.svg)](https://arxiv.org/abs/2609.17688)

- **EgoMonth** (2026-08-13) — 301 h across 738 wearable-camera clips from 20 participants recorded over 20–120 days, paired with 1,443 human-authored questions spanning schema consolidation, episodic indexing, and cascading reasoning.
  [![arXiv](https://img.shields.io/badge/arXiv-2608.13113-b31b1b.svg)](https://arxiv.org/abs/2608.13113) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/anonymous-egomonth/egomonth-dataset)

- **MEMORA-Bench** (2026-07-15) — 45 h of EPIC-KITCHENS-100 extension video from 18 participants for memory-grounded planning toward seen and unseen goals, plus structured assessment of environment, entity, activity, and inferred-knowledge memory.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.14252-b31b1b.svg)](https://arxiv.org/abs/2607.14252) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/yuzihaowashu/MEMORA)

- **SuperMemory-VQA** (2026-05-30) — 52.9 h of everyday Meta Aria recordings with RGB, processed gaze, IMU, SLAM trajectories, point clouds, redacted transcripts, and 4,853 human-verified long-horizon memory QA pairs.
  [![arXiv](https://img.shields.io/badge/arXiv-2606.00825-b31b1b.svg)](https://arxiv.org/abs/2606.00825) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/OSU-AIoT-MLSys-Lab/SuperMemory-VQA)

- **EgoStream** (2026-05-29) — 2,245 released questions expanded to 8,490 recall-conditioned evaluations via Answer Validity Windows over egocentric streams up to 45.3 h (curated from Ego4D, EgoLife, EgoTempo, Multi-Hop EgoQA, and HD-EPIC), spanning seven cognitive memory dimensions for diagnosing streaming episodic memory in video-language models.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.31557-b31b1b.svg)](https://arxiv.org/abs/2605.31557) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://coai-iplab.github.io/EgoStream/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/coai-iplab/EgoStream) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/coai-iplab/EgoStream)

- **EgoExoMem** (2026-05-18) — 2.6K human-verified MCQs over 390 synchronized egocentric and exocentric videos from EgoExo4D and LEMMA for cross-view memory reasoning.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.18734-b31b1b.svg)](https://arxiv.org/abs/2605.18734) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/RuipingL/EgoExoMem)

- **EgoMemReason** (2026-05-11) — 500 multiple-choice questions over week-long EgoLife video for entity, event, and behavior memory reasoning, with public questions and leaderboard evaluation.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.09874-b31b1b.svg)](https://arxiv.org/abs/2605.09874) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egomemreason.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Ziyang412/EgoMemReason) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Ted412/EgoMemReason)

- **LifeDialBench / EgoMem** (2026-04-13) — Lifelog memory benchmark with EgoMem derived from EgoLife and LifeMem from a simulated community. Both subsets are released as dialogue-session and QA JSON in the repository; evaluation scripts and baselines remain forthcoming.
  [![arXiv](https://img.shields.io/badge/arXiv-2604.11182-b31b1b.svg)](https://arxiv.org/abs/2604.11182) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/RayNeo-AI-2025/LifeDialBench)

- **EgoEverything** (2026-04-09) — 100+ h of AR egocentric video with 5K+ multiple-choice questions for human-behavior-inspired long-context video understanding. VQA annotations and generation/evaluation code are public; the dataset card documents source-video access separately.
  [![arXiv](https://img.shields.io/badge/arXiv-2604.08342-b31b1b.svg)](https://arxiv.org/abs/2604.08342) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://sai-lab-nyu.github.io/EgoEverything/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/SAI-Lab-NYU/EgoEverything-Dataset) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/roxqtang/EgoEverything)

- **MyEgo** (2026-04-02) — 541 long egocentric videos with 5K personalized questions about the camera wearer, their activities, and past context.
  [![arXiv](https://img.shields.io/badge/arXiv-2604.01966-b31b1b.svg)](https://arxiv.org/abs/2604.01966) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Ryougetsu3606/MyEgo)

- **MA-EgoQA** (2026-03-10) — 1,741 QA pairs over six temporally aligned EgoLife egocentric streams spanning seven days, targeting multi-agent social interaction, task coordination, theory-of-mind, temporal reasoning, and environmental interaction.
  [![arXiv](https://img.shields.io/badge/arXiv-2603.09827-b31b1b.svg)](https://arxiv.org/abs/2603.09827) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ma-egoqa.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/KangsanKim07/MA-EgoQA) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/KangsanKim71/MA-EgoQA)

- **EgoLife** (2025-03-05) — ~266-300 h of daily-life capture in EgoHouse with Meta Aria, third-person cameras, and mmWave sensors for persistent assistant memory.
  [![arXiv](https://img.shields.io/badge/arXiv-2503.03803-b31b1b.svg)](https://arxiv.org/abs/2503.03803) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egolife-ai.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/EvolvingLMMs-Lab/EgoLife) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/lmms-lab/EgoLife)

- **VidChapters-7M** (2023-09-25) — 817K videos / 7M chapters; Chaptering (not ego-only).
  [![arXiv](https://img.shields.io/badge/arXiv-2309.13952-b31b1b.svg)](https://arxiv.org/abs/2309.13952) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://antoyang.github.io/vidchapters.html) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/antoyang/VidChapters)

- **EgoSchema** (2023-08-17)<a name="resource-egoschema"></a> — 250+ h of long-form Ego4D video with 5K QA pairs designed to probe memory and causal understanding over extended clips.
  [![arXiv](https://img.shields.io/badge/arXiv-2308.09126-b31b1b.svg)](https://arxiv.org/abs/2308.09126) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egoschema.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/egoschema/EgoSchema)

- **Multi-Ego** (2022-01) — ~12 h / 41 seq; Multi-wearer, summarization.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/WACV2022/html/Elfeki_Multi-Stream_Dynamic_Video_Summarization_WACV_2022_paper.html) [![arXiv](https://img.shields.io/badge/arXiv-1812.00108-b31b1b.svg)](https://arxiv.org/abs/1812.00108) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/M-Elfeki/Multi-DPP)

- **DoMSEV** (2018-06) — 80 h, 48 seq; Semantic fast-forward, first-person video.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content_cvpr_2018/html/Silva_A_Weighted_Sparse_CVPR_2018_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://www.verlab.dcc.ufmg.br/semantic-hyperlapse/cvpr2018-dataset/)

- **UT Ego** (2012-06) — ~17 h, 4 long videos; Summarization, long-form ego.
  [![Paper](https://img.shields.io/badge/Paper-DOI-b31b1b.svg)](https://doi.org/10.1109/CVPR.2012.6247820) [![Project](https://img.shields.io/badge/Project-Link-blue.svg)](http://vision.cs.utexas.edu/projects/egocentric_data/UT_Egocentric_Dataset.html)

- **VINST / Visual Diaries** (2011-06) — 31 egocentric videos of daily commutes used for temporal segmentation and video summarization.
  [![Paper](https://img.shields.io/badge/Paper-DOI-b31b1b.svg)](https://doi.org/10.1109/CVPR.2011.5995731) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://www.csc.kth.se/cvap/vinst/NovEgoMotion.html)

*See also* · [Ego4D](#resource-ego4d) (episodic memory and natural language queries) · [LongEgoRefer](#resource-longegorefer) (referring expressions over long recordings) · [EgoWearBench](#benchmark-egowearbench) (wearable long-video QA)

*Related reading* · [Embodied memory](#survey-embodied-memory) · [Privacy in lifelogging video](#paper-lifelogging-privacy)

### Benchmarks built on these datasets

| Benchmark | Capability | Primary data | Official link | Notes |
| --- | --- | --- | --- | --- |
| ⭐ EgoProbe (2026-10-12) | Recall of past events and their details under interference | Ego4D (via QaEgo4D) and EgoLife | [Paper](https://arxiv.org/abs/2610.17128) · [Site](https://egoprobe.github.io/) · [HF](https://huggingface.co/datasets/hkkkpang/EgoProbe) | 3,595 evaluation tasks, including 1,229 two-turn Echo dialogues. Annotations are public. Source videos are available from the original providers. |
| ⭐ EMBER-Bench (2026-10-04) | Cross-event causal memory | EMBER-Bench | [Official](https://zhaoalexgoat.github.io/EMBER-Bench/) · [HF](https://huggingface.co/datasets/Alexzhao0605gt/EMBER-Bench) | Public 699-example test split and evaluation code available |
| RePin (2026-12-01) | Interaction-grounded object memory | RePin | [Paper](https://arxiv.org/abs/2612.01173) · [Site](https://vjwq.github.io/RePin) | HD-EPIC-derived; full artifacts announced |
| WM-Bench (2026-11-28) | Working-memory retention and retrieval | WM-Bench | [Paper](https://arxiv.org/abs/2611.38397) | Diagnostic object-memory protocol; release pending acceptance |
| EgoWitness (2026-11-19) | Instance-level spatial memory | EgoWitness | [Paper](https://arxiv.org/abs/2611.25849) · [Site](https://egowitness.github.io/) · [Repository](https://github.com/egowitness/EgoWitness) | Code/data/annotations pending |
| ReSpaceBench / RS-30K (2026-11-16) | Persistent spatial memory across revisits | ReSpaceBench / RS-30K | [Paper](https://arxiv.org/abs/2611.21485) | Mixed synthetic/real walkthroughs; paper entry |
| MemInStream (2026-11-11) | Evidence-controlled streaming memory | 3,799 questions / 17 tasks | [Paper](https://arxiv.org/abs/2611.15640) · [Site](https://hkust-longgroup.github.io/MemInStream/) · [Code](https://github.com/HKUST-LongGroup/MemInStream) · [HF](https://huggingface.co/datasets/zizi32/MemInStream) | Mixed videos; tests evidence solvability and memory necessity |
| VideoMemBench (2026-10-29) | In-context memory in video conversations | VideoMemBench | [Paper](https://arxiv.org/abs/2610.40131) · [Site](https://videomembench.github.io/) · [Code](https://github.com/Oliiveralien/VideoMemBench) · [HF](https://huggingface.co/datasets/VideoMemBench/data) | Mixed-video extension; media and dialogue annotations released |
| ProactEgoMem (2026-10-21) | Proactive streaming memory | ProactEgoMem | [Paper](https://arxiv.org/abs/2610.30089) · [Site](https://proactegomem.github.io/) · [Code](https://github.com/mayhugotong/ProactEgoMem) · [HF](https://huggingface.co/datasets/Meikel/ProactEgoMem) | Public v1.0; held-out evaluation on Codabench |
| SENRI-Bench (2026-10-18) | Space–event memory in long video | SENRI-Bench | [Paper](https://arxiv.org/abs/2610.25309) · [Site](https://senri-video.github.io/) · [HF](https://huggingface.co/datasets/lannn2333/senri-bench) · [Repository](https://github.com/lan-kehan/senri) | Videos/QA released; agent and evaluation code pending |
| Ego-SpaCR / SpaC-MEM (2026-10-04) | Spatially grounded conversational memory | Ego-SpaCR / SpaC-MEM | [Official](https://arxiv.org/abs/2610.05526) · [Code](https://github.com/joeliang0520/SAPCR-MEM) | Annotation ZIP and code released; obtain ScanNet separately |
| APM-Bench (2026-09-29) | Cross-session persistent streaming memory | APM-Bench | [Paper](https://arxiv.org/abs/2609.37559) · [Site](https://jianguo-huang11.github.io/APM-Bench/) · [Repository](https://github.com/Jianguo-Huang11/APM-Bench) · [HF](https://huggingface.co/datasets/Jianguo-Huang11/APM-Bench) | All 549 session videos are available. Annotations and evaluation code are pending. |
| Beyond3D (2026-09-28) | Out-of-sight spatiotemporal reasoning | Beyond3D | [Official](https://arxiv.org/abs/2609.34630) · [Site](https://beyond3d-bench.github.io/website/) · [Code](https://github.com/Beyond3D-bench/vlm-evaluation) · [HF](https://huggingface.co/datasets/Ffffangzhu/BEYOND3D) | QA annotations and evaluation code released; HD-EPIC access required |
| CapMem (2026-09-15) | Caption-based episodic memory and retrieve-and-verify QA | CapMem | [Paper](https://arxiv.org/abs/2609.17688) | 1,000 MCQs / 16 scenarios |
| EgoMonth (2026-08-13) | Month-level schema, episodic, spatial, and cross-day memory reasoning | EgoMonth | [HF](https://huggingface.co/datasets/anonymous-egomonth/egomonth-dataset) | Dataset+benchmark |
| MEMORA-Bench (2026-07-15) | Embodied action memory formation, consolidation, retrieval, and planning | EPIC-KITCHENS-100 extension | [Paper](https://arxiv.org/abs/2607.14252) · [Code](https://github.com/yuzihaowashu/MEMORA) | Standalone |
| SuperMemory-VQA (2026-05-30) | Long-horizon egocentric memory VQA with answerability checks | SuperMemory-VQA | [HF](https://huggingface.co/datasets/OSU-AIoT-MLSys-Lab/SuperMemory-VQA) | Dataset+benchmark |
| EgoStream (2026-05-29) | Streaming episodic memory diagnosis | Ego4D / EgoLife / EgoTempo / Multi-Hop EgoQA / HD-EPIC | [Site](https://coai-iplab.github.io/EgoStream/) · [Code](https://github.com/coai-iplab/EgoStream) · [HF](https://huggingface.co/datasets/coai-iplab/EgoStream) | Standalone |
| EgoExoMem (2026-05-18) | Cross-view memory reasoning over synchronized ego-exo videos | EgoExo4D / LEMMA | [GitHub](https://github.com/RuipingL/EgoExoMem) | Standalone |
| EgoMemReason (2026-05-11) | Week-long entity, event, and behavior memory reasoning | EgoLife | [HF](https://huggingface.co/datasets/Ted412/EgoMemReason) | Standalone |
| LifeDialBench / EgoMem (2026-04-13) | Lifelog memory and online evaluation | EgoMem | [GitHub](https://github.com/RayNeo-AI-2025/LifeDialBench) | Dataset+benchmark |
| EgoEverything (2026-04-09) | Long-context AR VideoQA | EgoEverything | [Paper](https://arxiv.org/abs/2604.08342) · [Site](https://sai-lab-nyu.github.io/EgoEverything/) · [Code](https://github.com/SAI-Lab-NYU/EgoEverything-Dataset) · [HF](https://huggingface.co/datasets/roxqtang/EgoEverything) | Standalone |
| MyEgo (2026-04-02) | Personalized egocentric VideoQA | MyEgo | [GitHub](https://github.com/Ryougetsu3606/MyEgo) | Dataset+benchmark |
| MA-EgoQA (2026-03-10) | Multi-agent egocentric video QA over week-long streams | EgoLife | [Site](https://ma-egoqa.github.io/) · [HF](https://huggingface.co/datasets/KangsanKim71/MA-EgoQA) | Standalone |
| EgoSchema (2023-08-17) | Long-form video-language understanding | Ego4D | [Site](https://egoschema.github.io/) | Standalone |

<a name="action-understanding-captioning-anticipation"></a>

## ⏱️ Action Understanding, Captioning & Anticipation

> Action recognition, detection, segmentation, temporal localization, dense action captioning, and anticipation.

### Datasets at a glance

| Name | Date | Scale | Key tasks | Paper | Link |
| --- | --- | --- | --- | --- | --- |
| ⭐ EgoActionBench | 2026-11-02 | 1,407 videos / 41,132 action annotations | Atomic action captioning and temporal localization | [Paper](https://arxiv.org/abs/2611.03646) | [Site](https://egoaction-bench.github.io/) · [Code](https://github.com/player0718/EgoActionBench) · [HF](https://huggingface.co/datasets/play0718/EgoActionBench) |
| ⭐ Ego-Exo4D | 2024-06 | 1,286+ h ego+exo | Skilled activity, many tasks | [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Grauman_Ego-Exo4D_Understanding_Skilled_Human_Activity_from_First-_and_Third-Person_Perspectives_CVPR_2024_paper.html) · [arXiv](https://arxiv.org/abs/2311.18259) | [Site](https://ego-exo4d-data.org/) |
| ⭐ EPIC-KITCHENS-100 | 2021-10-20 | 100 h / 90K segments | Action recognition, many | [Paper](https://link.springer.com/article/10.1007/s11263-021-01531-2) | [Site](https://epic-kitchens.github.io/) |
| Ego-Engine | 2026-12-09 | 402 videos / 9.1 h / 5,188 events | Temporal action detection and description | [Paper](https://arxiv.org/abs/2612.15254) | N/A |
| YeegooAI Stereo Video & IMU | 2026-12-08 | 55.648 h / 729 sessions | Household manipulation and motion analysis | N/A | [HF](https://huggingface.co/datasets/yeegooai/ego_data) |
| EgoHome | 2026-12-04 | 137 clips / 1.99 h | Dense household action annotation | [Paper](https://arxiv.org/abs/2612.08218) | [Site](https://www.perceptron.inc/blog/egohome) · [Code](https://github.com/perceptron-ai-inc/egohome_public_release) · [HF](https://huggingface.co/datasets/PerceptronAI/EgoHome) |
| EgoPVA | 2026-12-02 | 220 recordings / 23.9 h | Precise visual-attention event understanding | [Paper](https://arxiv.org/abs/2612.04747) | N/A |
| EgoCARBS | 2026-11-25 | 15 participants / 11.4 h / 4,019 action annotations | Kitchen action recognition, detection, anticipation | [Paper](https://arxiv.org/abs/2611.33565) | [Site](https://saif-mahmud.github.io/projects/ego-carbs) |
| EgoCaptioner | 2026-11-19 | 50K training examples / 8 source datasets | Time-aligned fine-grained action captioning | [Paper](https://arxiv.org/abs/2611.26380) | [Code](https://github.com/cactusqq/EgoCaptioner) |
| HumanCOIN | 2026-11-19 | 12,500 h corpus / 602.24 h catalogued | Intent-aware multimodal manipulation pretraining | [Paper](https://arxiv.org/abs/2611.26434) | [Site](https://flagopen.github.io/HumanCOIN/) · [Code](https://github.com/FlagOpen/HumanCOIN) · [Data](https://flagopen.github.io/HumanCOIN-DataManager) |
| BiScopeCap-100K | 2026-11-11 | 102,747 video-level captions | Hand-role-aware sub-action understanding | [Paper](https://arxiv.org/abs/2611.16056) | [Site](https://andrewjohngilbert.github.io/BiScopeNet/) · [Repository](https://github.com/SadeghRahmaniB/biscopenet) · [HF](https://huggingface.co/datasets/SadeghRahmaniB/BiScopeCap) |
| MotorSense | 2026-10-30 | 100 h paper corpus / 70.4 h public package | Video–EMG action representation learning | [Paper](https://arxiv.org/abs/2610.41127) | [Site](https://www.cs.umd.edu/~edessale/motorsense/) · [Code](https://github.com/edess442/MotorSense) · [HF](https://huggingface.co/datasets/edessa/motorsense) |
| Egocentric Tennis (Tennis Vision) | 2026-10-27 | Ego + 5 allocentric views / 7 prediction tasks | Dynamic sports perception and anticipation | [Paper](https://arxiv.org/abs/2610.37619) | [Site](https://tennis-vision.csail.mit.edu/) |
| SOMA | 2026-10-26 | 1,632 human-verified questions | Fine-grained body-motion understanding | [Paper](https://arxiv.org/abs/2610.36384) | [Site](https://cnai.epfl.ch/soma) · [Repository](https://github.com/amathislab/soma) |
| FPV-CRASH | 2026-10-14 | 1,052 drone FPV clips / 526 crash + 526 normal | Offline crash-moment localization | [Paper](https://arxiv.org/abs/2610.19785) | N/A |
| NextMe-800 / NextAct | 2026-10-01 | ~800 h / 126 days / 1 volunteer | Personalized long-horizon action anticipation | [Paper](https://arxiv.org/abs/2610.01461) | [Site](https://kkkkawayi.github.io/nextme-800/) |
| Online TTM Dataset | 2026-09-12 | 406 clips / ~900K annotated frames | Online social interaction, talk-to-me detection | [Paper](https://arxiv.org/abs/2609.14118) | N/A |
| Eidon Tracker POV | 2026-09-11 | 13,451 MP4 recordings / 7 IMU slots | Egocentric video–inertial learning | N/A | [Data card](https://huggingface.co/datasets/eidon-ai/tracker-pov) |
| RevalExo | 2026-09-08 | 27 participants / 5.1 h paired video–IMU | Locomotion modes, cross-population transfer | [Paper](https://arxiv.org/abs/2609.08090) | [Site](https://revalexo.github.io/) · [Code](https://github.com/revalexo/revalexo) · [Data](https://rdr.kuleuven.be/dataset.xhtml?persistentId=doi:10.48804/OWJOID) |
| HUI360 | 2026-08-11 | 71 h captured / 11 h filtered / 1M annotations | Human-robot interaction anticipation | [Paper](https://arxiv.org/abs/2608.11051) | [Site](https://hucebot.github.io/hui360/) · [Code](https://github.com/hucebot/HUI360-Baselines) · [HF](https://huggingface.co/datasets/rlorlou/HUI360) |
| EventKitchen | 2026-08-05 | 5.5 h / 10.8K action segments | Event-based action recognition, detection | [Paper](https://arxiv.org/abs/2608.04865) | [Site](https://chengmingf.github.io/EventKitchen.github.io/) · [Code](https://github.com/ChengmingF/EventKitchen_toolkit) |
| Humyn Labs APAC Egocentric Monocular (Labeled) | 2026-08-02 | 12 clips / ~12 min / 252 segments | Verb–object action recognition, dense captioning | N/A | [Data card](https://huggingface.co/datasets/humyn-labs/APAC-Egocentric-Monocular-Labeled) |
| Humyn Labs APAC Egocentric Residential Voiceover | 2026-08-02 | 10 clips / ~39 min / 430 caption cues | Narrated activity understanding, audio-visual | N/A | [Data card](https://huggingface.co/datasets/humyn-labs/APAC-Egocentric-Residential-Voiceover) |
| Humyn Labs APAC Egocentric Stereo (Labeled) | 2026-08-02 | 12 clips / ~12 min | Stereo-depth HOI, action labels | N/A | [Data card](https://huggingface.co/datasets/humyn-labs/APAC-Egocentric-Stereo-Labeled) |
| Humyn Labs LATAM Egocentric Residential (IMU) | 2026-08-02 | 20 clips / ~39 min | Household activity recognition, video + IMU | N/A | [Data card](https://huggingface.co/datasets/humyn-labs/LATAM-Egocentric-Residential-IMU) |
| CoMind | 2026-07-07 | Dual ego + 2 exo views / 55 environments | Collaborative activity, social reasoning | [Paper](https://arxiv.org/abs/2607.06691) | [Site](https://comind.ethz.ch/) |
| EgoPolice | 2026-07-07 | 180+ h / 9 action classes | Body-camera action recognition, VideoQA | [Paper](https://arxiv.org/abs/2607.06468) | [GitHub](https://github.com/princetonvisualai/egopolice) |
| Ego-METAS | 2026-05-29 | 100+ h / 5 modalities | Online action segmentation, sensor routing | [Paper](https://arxiv.org/abs/2606.02246) | [HF](https://huggingface.co/datasets/Ego-METAS/Ego-METAS) |
| CogDrive (EyeCue) | 2026-05-08 | Multi-scenario driving clips | Driver cognitive-distraction detection, gaze + ego | [Paper](https://arxiv.org/abs/2605.07859) | [Code](https://github.com/langzhang2000/EyeCue) |
| EgoMAGIC | 2026-04-23 | 3,355 videos / 50 medical tasks | Field medicine, action detection | [Paper](https://arxiv.org/abs/2604.22036) | [Zenodo](https://doi.org/10.5281/zenodo.19239154) |
| ChildLens | 2026-04-13 | 108.58 h / 354 videos | Child activity analysis | [Paper](https://link.springer.com/article/10.3758/s13428-026-02982-6) | [Data](https://doi.org/10.17617/4.fe) |
| EgoCampus | 2025-12-08 | ~32 h / campus paths (paper) | Gaze, pedestrian ego | [Paper](https://arxiv.org/abs/2512.07668) | [GitHub](https://github.com/ComputerVisionRutgers/EgoCampus) |
| InterVLA | 2025-08-06 | 11.4 h interactions | Instruction, ego–exo mocap | [Paper](https://arxiv.org/abs/2508.04681) | [Site](https://liangxuy.github.io/InterVLA/) |
| EgoYC2 / Exo2EgoDVC | 2025-02 | ~43 h cooking | Dense captioning, procedural | [Paper](https://openaccess.thecvf.com/content/WACV2025/html/Ohkawa_Exo2EgoDVC_Dense_Video_Captioning_of_Egocentric_Procedural_Activities_using_Web_WACV_2025_paper.html) · [arXiv](https://arxiv.org/abs/2311.16444) | [GitHub](https://github.com/ut-vision/Exo2EgoDVC) |
| Nymeria | 2024-06-14 | 300 h / 264 participants / 50 locations | Human motion understanding, action recognition, and narration | [Paper](https://arxiv.org/abs/2406.09905) | [Site](https://www.projectaria.com/datasets/nymeria/) |
| EgoExo-Fitness | 2024-06-13 | 32 h / 1,276 seq. | Full-body action, quality assessment | [Paper](https://arxiv.org/abs/2406.08877) | [GitHub](https://github.com/iSEE-Laboratory/EgoExo-Fitness) |
| EGOFALLS | 2023-09-08 | Fall samples / AV | Fall detection | [Paper](https://arxiv.org/abs/2309.04579) | [Site](https://dataverse.nl/dataset.xhtml?persistentId=doi:10.34894/HO5GE3) |
| WEAR | 2023-04-11 | ~19 h outdoor sports | Activity + IMU | [Paper](https://arxiv.org/abs/2304.05088) | [Site](https://mariusbock.github.io/wear/) |
| N-EPIC-KITCHENS | 2022-06 | Event + RGB subset | Action, neuromorphic | [Paper](https://openaccess.thecvf.com/content/CVPR2022/html/Plizzari_E2GOMOTION_Motion_Augmented_Event_Stream_for_Egocentric_Action_Recognition_CVPR_2022_paper.html) | [GitHub](https://github.com/EgocentricVision/N-EPIC-Kitchens) |
| Ego-Deliver | 2021-10-17 | 5,360 videos / 45 attributes | Delivery activity detection | [Paper](https://doi.org/10.1145/3474085.3475336) · [Author listing](https://panhe.org/publications.html#egod-list) | [Site](https://egodeliver.github.io/EgoDeliver_Dataset/) |
| HOMAGE | 2021-06 | 30 h / compositional | Home activities | [Paper](https://openaccess.thecvf.com/content/CVPR2021/html/Rai_Home_Action_Genome_Cooperative_Compositional_Action_Understanding_CVPR_2021_paper.html) | [Site](https://homeactiongenome.org/) |
| LEMMA | 2020-07-31 | Multi-view activities | Multi-agent tasks | [Paper](https://arxiv.org/abs/2007.15781) | [Site](https://sites.google.com/view/lemma-activity) |
| EGTEA Gaze+ | 2018-09 | 28 h cooking | Gaze + action recognition | [Paper](https://openaccess.thecvf.com/content_ECCV_2018/html/Yin_Li_In_the_Eye_ECCV_2018_paper.html) | [Site](https://cbs.ic.gatech.edu/fpv/) |
| FPHA | 2018-06 | 1.2K seq. hand action | Hand pose + action | [Paper](https://openaccess.thecvf.com/content_cvpr_2018/html/Garcia-Hernando_First-Person_Hand_Action_CVPR_2018_paper.html) | [Site](https://guiggh.github.io/publications/first-person-hands/) |
| Charades-Ego | 2018-04-25 | Paired ego / exo | Alignment, actions | [Paper](https://arxiv.org/abs/1804.09626) | [Site](https://prior.allenai.org/projects/charades-ego) |
| DR(eye)VE | 2018 | ~6 h driving, 555K frames | Gaze prediction, driving ego video | [Paper](https://arxiv.org/abs/1705.03854) | [Site](http://aimagelab.ing.unimore.it/dreyeve) |
| THU-READ | 2017-09 | 1,920 clips (8 subjects × 40 actions × 3 reps × 2 modalities), RGB-D from helmet-mounted sensor | RGB-D action recognition | [Paper](https://doi.org/10.1109/ICIP.2017.8296915) | [Site](https://ivg.au.tsinghua.edu.cn/dataset/THU_READ.php) |
| OST | 2017-07 | 57 sequences, 55 subjects, ~15 min/video, egocentric object search tasks, eye-tracking ground truth | Future gaze prediction during object search | [Paper](https://openaccess.thecvf.com/content_cvpr_2017/html/Zhang_Deep_Future_Gaze_CVPR_2017_paper.html) | [GitHub](https://github.com/Mengmi/deepfuturegaze_gan) |
| Stanford ECM | 2017-07 | 31 hours, augmented with heart rate and accelerometer, 23–24 daily activity categories | Activity recognition and energy expenditure | [Paper](https://openaccess.thecvf.com/content_cvpr_2017/html/Nakamura_Jointly_Learning_Energy_CVPR_2017_paper.html) | N/A |
| EgoGesture | 2017 | 2K+ videos / 24K samples | Gesture recognition | [Paper](https://doi.org/10.1109/TMM.2018.2808769) | [Site](https://nlpr.ia.ac.cn/iva/yfzhang/datasets/egogesture.html) |
| PEV (UTokyo Paired Ego-Video) | 2016-06 | 1,226 pairs of first-person clips, synchronous dyadic conversations, 8 interaction categories, 6 subjects | Dyadic micro-action recognition | [Paper](https://openaccess.thecvf.com/content_cvpr_2016/html/Yonetani_Recognizing_Micro-Actions_and_CVPR_2016_paper.html) | N/A |
| FPPA | 2015-12 | 5 subjects, 5 daily actions, egocentric video with hand and gaze cues | Action recognition with hand and gaze cues | [Paper](https://openaccess.thecvf.com/content_iccv_2015/html/Zhou_Temporal_Perception_and_ICCV_2015_paper.html) | N/A |
| HUJI-EgoSeg | 2014-06 | 29 long egocentric videos (~1–5 h each), pixel-level temporal segmentation annotations | Temporal segmentation by camera-wearer activity | [Paper](https://openaccess.thecvf.com/content_cvpr_2014/html/Poleg_Temporal_Segmentation_of_2014_CVPR_paper.html) | [Site](https://vision.huji.ac.il/egoseg/) |
| JPL-Interaction | 2013-06 | 84 videos, 7 activity types (4 positive, 1 neutral, 2 negative interactions), 320×240@30 fps | First-person interaction recognition | [Paper](https://openaccess.thecvf.com/content_cvpr_2013/html/Ryoo_First-Person_Activity_Recognition_2013_CVPR_paper.html) | [Site](http://michaelryoo.com/jpl-interaction.html) |
| ADL | 2012-06 | ~10 h, 20 participants | ADL recognition, objects | [Paper](https://doi.org/10.1109/CVPR.2012.6248010) | [Site](https://www.csee.umbc.edu/~hpirsiav/papers/ADLdataset/) |
| Social Interactions | 2012-06 | 8 social events, ~60 hours, head-mounted cameras, multiple participants per event | Social interaction recognition | [Paper](https://doi.org/10.1109/CVPR.2012.6247805) | [Site](https://cbs.ic.gatech.edu/fpv/) |
| EgoAction | 2011-06 | First-person sports videos, including skateboarding, skiing, and cycling | First-person sports activity recognition | [Paper](https://doi.org/10.1109/CVPR.2011.5995406) | N/A |
| CMU-MMAC | 2011 | 25 subjects, 5 cooking recipes | Multimodal cooking activity recognition | [Paper](https://publications.ri.cmu.edu/guide-to-the-carnegie-mellon-university-multimodal-activity-cmu-mmac-database) | [Site](http://kitchen.cs.cmu.edu/) |
| GTEA Gaze | 2011 | 17 meal preparation sessions, 7 cooking activities, gaze tracking annotations | Cooking actions and gaze | [Paper](https://doi.org/10.1007/978-3-642-33718-5_23) | [Site](https://ai.stanford.edu/~alireza/GTEA_Gaze_Website/GTEA_Gaze.html) |

### Entries

- [⭐️] **EgoActionBench** (2026-11-02) — Human-refined English annotations locate atomic actions on left-hand, right-hand, and bimanual timelines, with structured verb, object, tool, and motion references. The benchmark evaluates semantic fidelity, timing, and action precision/recall. Videos and JSONL annotations are hosted on Hugging Face; access follows the dataset-page conditions.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.03646-b31b1b.svg)](https://arxiv.org/abs/2611.03646) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egoaction-bench.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/player0718/EgoActionBench) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/play0718/EgoActionBench)

- [⭐️] **Ego-Exo4D** (2024-06)<a name="resource-ego-exo4d"></a> — 1,286+ h of paired first- and third-person skilled activity with multiview geometry and a broad benchmark suite.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/CVPR2024/html/Grauman_Ego-Exo4D_Understanding_Skilled_Human_Activity_from_First-_and_Third-Person_Perspectives_CVPR_2024_paper.html) [![arXiv](https://img.shields.io/badge/arXiv-2311.18259-b31b1b.svg)](https://arxiv.org/abs/2311.18259) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ego-exo4d-data.org/)

- [⭐️] **EPIC-KITCHENS-100** (2021-10-20) — 100 h of unscripted kitchen activity with 90K segments; the canonical egocentric action-recognition and anticipation benchmark.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://link.springer.com/article/10.1007/s11263-021-01531-2) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://epic-kitchens.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/epic-kitchens/epic-kitchens-100-annotations)

- **Ego-Engine** (2026-12-09) — The benchmark covers 300 human activity videos and 102 factory robot recordings. Annotations for the human videos identify the acting hand, action and object. The authors plan to release labels for 100 human videos and all robot recordings, reserving the remaining 200 human videos for a competition with hidden ground truth.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.15254-b31b1b.svg)](https://arxiv.org/abs/2612.15254)

- **YeegooAI Stereo Video & IMU** (2026-12-08) — The [December 12, 2026 manifest](https://huggingface.co/datasets/yeegooai/ego_data/resolve/main/manifest.json) lists 1,228 stereo videos from 729 household sessions. Each video comes with IMU data and timing metadata. Calibration files cover 712 sessions.
  [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/yeegooai/ego_data)

- **EgoHome** (2026-12-04)<a name="resource-egohome"></a> — Four aligned layers cover subtask boundaries, hand boxes, per-hand actions and per-hand captions. The public package includes all 137 clips, 417,912 boxes and 12,233 temporal segments, with evaluation prompts and scoring code.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.08218-b31b1b.svg)](https://arxiv.org/abs/2612.08218) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://www.perceptron.inc/blog/egohome) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/perceptron-ai-inc/egohome_public_release) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/PerceptronAI/EgoHome)

- **EgoPVA** (2026-12-02) — Aria video, gaze, and IMU from scripted tasks and AEA recordings, with mobile EEG in the newly collected portion. Event boundaries and target boxes support attention-necessity classification, task-critical target localization, and EEG interval classification.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.04747-b31b1b.svg)](https://arxiv.org/abs/2612.04747)

- **EgoCARBS** (2026-11-25) — Unscripted cooking pairs ego/exo video with active acoustics from camera glasses and a smartwatch, plus watch audio and IMU. Provides verb–noun action labels to study body-motion cues when hands leave the camera view. Data, collection tools, and models are forthcoming.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.33565-b31b1b.svg)](https://arxiv.org/abs/2611.33565) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://saif-mahmud.github.io/projects/ego-carbs)

- **EgoCaptioner** (2026-11-19)<a name="resource-egocaptioner"></a> — The paper derives training examples from eight egocentric video sources, pairing a scene overview with timed action descriptions. It evaluates caption quality and temporal alignment on existing benchmarks. See also the [captioning tool](#tool-egocaptioner).
  [![arXiv](https://img.shields.io/badge/arXiv-2611.26380-b31b1b.svg)](https://arxiv.org/abs/2611.26380) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/cactusqq/EgoCaptioner)

- **HumanCOIN** (2026-11-19) — Three tiers pair egocentric manipulation with gaze, bilateral sEMG and EEG. Gaze is inferred in the broad capture tiers and measured in the controlled setting. The paper reports 12,500 h. The [December 11, 2026 catalogue](https://flagopen.github.io/HumanCOIN-DataManager/data/catalog.json) lists 13,859 episodes and 602.24 h across records with reported counts or durations.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.26434-b31b1b.svg)](https://arxiv.org/abs/2611.26434) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://flagopen.github.io/HumanCOIN/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/FlagOpen/HumanCOIN) [Data](https://flagopen.github.io/HumanCOIN-DataManager)

- **BiScopeCap-100K** (2026-11-11) — Captions describe the overall action, each hand’s role and the objects it manipulates. The released JSON files include spatial annotations and split the captions into 92,868 training and 9,879 held-out examples. Obtain the source videos under their original licenses.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.16056-b31b1b.svg)](https://arxiv.org/abs/2611.16056) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://andrewjohngilbert.github.io/BiScopeNet/) [Repository](https://github.com/SadeghRahmaniB/biscopenet) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/SadeghRahmaniB/BiScopeCap)

- **MotorSense** (2026-10-30) — Unscripted manipulation with synchronized egocentric video, bimanual EMG/IMU, and audio. The current package reports 370 recordings, 70.4 h, 5,209 action segments, and 4,700 contact intervals; code provides loaders and representation-learning recipes.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.41127-b31b1b.svg)](https://arxiv.org/abs/2610.41127) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://www.cs.umd.edu/~edessale/motorsense/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/edess442/MotorSense) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/edessa/motorsense)

- **Egocentric Tennis (Tennis Vision)** (2026-10-27) — Synchronized tennis views with estimated global positions, contact times, and stroke labels support player/ball localization, future trajectories, stroke anticipation, and contact-time/position prediction. The project presents the study; an independent data download was not verified.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.37619-b31b1b.svg)](https://arxiv.org/abs/2610.37619) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://tennis-vision.csail.mit.edu/)

- **SOMA** (2026-10-26) — Egocentric questions cover body configuration, motion dynamics, and temporal reasoning, with Nymeria and Ego-Exo4D source access documented by the project. A companion video/motion/language training resource is announced. Benchmark access is scheduled for paper acceptance.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.36384-b31b1b.svg)](https://arxiv.org/abs/2610.36384) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://cnai.epfl.ch/soma) [Repository](https://github.com/amathislab/soma)

- **FPV-CRASH** (2026-10-14) — Drone onboard video with single-frame crash references and four generated captions per clip, supporting impact localization and auxiliary text-to-video retrieval. The paper describes source identifiers, clip metadata, split lists, and preprocessing resources; original footage is reconstructed from its sources.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.19785-b31b1b.svg)](https://arxiv.org/abs/2610.19785)

- **NextMe-800 / NextAct** (2026-10-01) — Months-long first-person record with 1 Hz images, gaze, audio, and five levels of activity captions. NextAct combines NextMe-800 with multi-person EgoLife at 1,500 evaluation points for open-vocabulary future action-sequence prediction. Dataset access requires accepting the Hugging Face access conditions.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.01461-b31b1b.svg)](https://arxiv.org/abs/2610.01461) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://kkkkawayi.github.io/nextme-800/) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/mmm8383/NextMe-800)

- **Online TTM Dataset** (2026-09-12) — Frame-level extension of the Ego4D social-interaction benchmark with talk-to-me, talking-to-others, self-talking, and background labels for online audio-visual interaction recognition.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.14118-b31b1b.svg)](https://arxiv.org/abs/2609.14118)

- **Eidon Tracker POV** (2026-09-11) — Egocentric video and corresponding 24 Hz seven-position wearable IMU streams, distributed in separate video and sensor repositories and joined by recording ID. Sensor availability varies by recording; the separate video-only bucket is additional material.
  [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/eidon-ai/tracker-pov) [IMU](https://huggingface.co/datasets/eidon-ai/tracker-pov-imu)

- **RevalExo** (2026-09-08) — Daily mobility benchmark with 10.1 h of annotations across 11 locomotion modes. All 27 participants have IMU data; 13 have paired egocentric video. Covers older adults, stroke survivors, and probable sarcopenia cohorts, with recognition, population-transfer, and vision-to-IMU tasks.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.08090-b31b1b.svg)](https://arxiv.org/abs/2609.08090) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://revalexo.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/revalexo/revalexo) [Data](https://rdr.kuleuven.be/dataset.xhtml?persistentId=doi:10.48804/OWJOID)

- **HUI360** (2026-08-11) — 71 h of in-the-wild 360° robot-egocentric capture (11 h retained for the benchmark) with more than 1M curated pose, face-keypoint, mask, tracking, and interaction annotations for human-robot interaction anticipation.
  [![arXiv](https://img.shields.io/badge/arXiv-2608.11051-b31b1b.svg)](https://arxiv.org/abs/2608.11051) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://hucebot.github.io/hui360/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/hucebot/HUI360-Baselines) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/rlorlou/HUI360)

- **EventKitchen** (2026-08-05) — 5.5 h of unscripted cooking from 10 participants in 13 kitchens, captured with stereo event cameras plus synchronized RGB, depth, and IMU and annotated with 10,762 action segments and 13,482 object boxes.
  [![arXiv](https://img.shields.io/badge/arXiv-2608.04865-b31b1b.svg)](https://arxiv.org/abs/2608.04865) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://chengmingf.github.io/EventKitchen.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/ChengmingF/EventKitchen_toolkit)

- **Humyn Labs APAC Egocentric Monocular (Labeled)** (2026-08-02) — 12 one-minute clips of real work in industrial, hospitality, logistics, and retail settings (APAC), released as hand- and head-tracking renders rather than raw camera video, with 252 three-second segments labeled with verb, object, attributes, and a two-sentence caption (87 verbs); no train/test split (CC BY 4.0).
  [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://humynlabs.ai/curated-ego) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/humyn-labs/APAC-Egocentric-Monocular-Labeled)

- **Humyn Labs APAC Egocentric Residential Voiceover** (2026-08-02) — 10 first-person household and retail task recordings (up to 4K) with spoken narration and timed WebVTT/ASS captions (308 narration and 122 sound-event cues); no speaker labels, word-level timings, or action segments (CC BY 4.0).
  [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://humynlabs.ai/curated-ego) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/humyn-labs/APAC-Egocentric-Residential-Voiceover)

- **Humyn Labs APAC Egocentric Stereo (Labeled)** (2026-08-02) — 12 one-minute head-mounted clips of real work across industrial, hospitality, logistics, and retail settings (APAC), with rectified side-by-side stereo RGB (1920×1080 per eye, 30 fps), depth-map videos, hand/head tracking renders, and 248 three-second action segments labeled with verb, object, attributes, and a caption (78 verbs); no audio, IMU, or camera calibration (CC BY 4.0).
  [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://humynlabs.ai/curated-ego) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/humyn-labs/APAC-Egocentric-Stereo-Labeled)

- **Humyn Labs LATAM Egocentric Residential (IMU)** (2026-08-02) — 20 head-mounted clips of household chores (folding clothes, cleaning, gardening, dishes) from Brazil, Argentina, Venezuela, and Peru with ~100 Hz accelerometer and gyroscope; clip-level task and setting metadata only, and IMU is clip-accurate for 13 of 20 samples (CC BY 4.0).
  [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://humynlabs.ai/curated-ego) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/humyn-labs/LATAM-Egocentric-Residential-IMU)

- **CoMind** (2026-07-07) — Collaborative cooking captured from two synchronized head-mounted cameras and two exocentric views, with audio, gaze, hand/object interactions, social cues, and aligned scans across 55 environments.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.06691-b31b1b.svg)](https://arxiv.org/abs/2607.06691) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://comind.ethz.ch/)

- **EgoPolice** (2026-07-07) — 180+ h of real police body-worn camera footage with second-by-second annotations for nine high-stakes police/civilian action classes, classification folds, and multiple-choice VideoQA.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.06468-b31b1b.svg)](https://arxiv.org/abs/2607.06468) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/princetonvisualai/egopolice)

- **Ego-METAS** (2026-05-29) — 100+ h of untrimmed multimodal egocentric video (RGB, audio, gaze, IMU, monochrome) curated from Ego-Exo4D, CMU-MMAC, and CaptainCook4D with unified splits, pre-extracted features, and baseline sensor-routing policies for online energy-efficient temporal action segmentation.
  [![arXiv](https://img.shields.io/badge/arXiv-2606.02246-b31b1b.svg)](https://arxiv.org/abs/2606.02246) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://maria-sanvil.github.io/Ego-METAS-website/) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Ego-METAS/Ego-METAS)

- **CogDrive (EyeCue)** (2026-05-08) — Augmented multi-scenario driving dataset paired with the EyeCue gaze-empowered ego-video framework for driver cognitive-distraction detection (reported 74.38% accuracy).
  [![arXiv](https://img.shields.io/badge/arXiv-2605.07859-b31b1b.svg)](https://arxiv.org/abs/2605.07859) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/langzhang2000/EyeCue)

- **EgoMAGIC** (2026-04-23) — 3,355 egocentric field-medicine videos covering 50 medical tasks, with released medical training data and an action-detection challenge.
  [![arXiv](https://img.shields.io/badge/arXiv-2604.22036-b31b1b.svg)](https://arxiv.org/abs/2604.22036) [![Site](https://img.shields.io/badge/Zenodo-DOI-blue.svg)](https://doi.org/10.5281/zenodo.19239154)

- **ChildLens** (2026-04-13) — 108.58 h of child-worn egocentric video and audio from 62 children for activity analysis in everyday home behavior.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://link.springer.com/article/10.3758/s13428-026-02982-6) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://www.eva.mpg.de/comparative-cultural-psychology/technical-development/childlens/) [![Data](https://img.shields.io/badge/Data-DOI-blue.svg)](https://doi.org/10.17617/4.fe)

- **EgoCampus** (2025-12-08) — ~32 h / campus paths (paper); Gaze, pedestrian ego.
  [![arXiv](https://img.shields.io/badge/arXiv-2512.07668-b31b1b.svg)](https://arxiv.org/abs/2512.07668) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/ComputerVisionRutgers/EgoCampus)

- **InterVLA** (2025-08-06) — 11.4 h interactions; Instruction, ego–exo mocap.
  [![arXiv](https://img.shields.io/badge/arXiv-2508.04681-b31b1b.svg)](https://arxiv.org/abs/2508.04681) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://liangxuy.github.io/InterVLA/)

- **EgoYC2 / Exo2EgoDVC** (2025-02) — ~43 h cooking; Dense captioning, procedural.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/WACV2025/html/Ohkawa_Exo2EgoDVC_Dense_Video_Captioning_of_Egocentric_Procedural_Activities_using_Web_WACV_2025_paper.html) [![arXiv](https://img.shields.io/badge/arXiv-2311.16444-b31b1b.svg)](https://arxiv.org/abs/2311.16444) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/ut-vision/Exo2EgoDVC)

- **Nymeria** (2024-06-14)<a name="resource-nymeria"></a> — Synchronized wearable sensors and an observer view pair full-body ground-truth motion with language descriptions at several time scales, from atomic actions to activity summaries. The paper also benchmarks motion tracking and synthesis.
  [![arXiv](https://img.shields.io/badge/arXiv-2406.09905-b31b1b.svg)](https://arxiv.org/abs/2406.09905) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://www.projectaria.com/datasets/nymeria/)

- **EgoExo-Fitness** (2024-06-13) — 32 h of synchronized egocentric and exocentric fitness video with temporal boundaries, sub-step annotations, action comments, and quality scores for full-body action understanding.
  [![arXiv](https://img.shields.io/badge/arXiv-2406.08877-b31b1b.svg)](https://arxiv.org/abs/2406.08877) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/iSEE-Laboratory/EgoExo-Fitness) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Lymann/EgoExo-Fitness)

- **EGOFALLS** (2023-09-08) — Fall samples / AV; Fall detection.
  [![arXiv](https://img.shields.io/badge/arXiv-2309.04579-b31b1b.svg)](https://arxiv.org/abs/2309.04579) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://dataverse.nl/dataset.xhtml?persistentId=doi:10.34894/HO5GE3)

- **WEAR** (2023-04-11) — ~19 h outdoor sports; Activity + IMU.
  [![arXiv](https://img.shields.io/badge/arXiv-2304.05088-b31b1b.svg)](https://arxiv.org/abs/2304.05088) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://mariusbock.github.io/wear/)

- **N-EPIC-KITCHENS** (2022-06) — Event + RGB subset; Action, neuromorphic.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/CVPR2022/html/Plizzari_E2GOMOTION_Motion_Augmented_Event_Stream_for_Egocentric_Action_Recognition_CVPR_2022_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://openaccess.thecvf.com/content/CVPR2022/html/Plizzari_E2GOMOTION_Motion_Augmented_Event_Stream_for_Egocentric_Action_Recognition_CVPR_2022_paper.html) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/EgocentricVision/N-EPIC-Kitchens)

- **Ego-Deliver** (2021-10-17) — Takeaway delivery riders recorded 5,360 first-person videos with over 139,000 multi-track annotations. The [ACM Multimedia 2021 paper](https://panhe.org/publications.html#egod-list) evaluates temporal action detection throughout a delivery. The project provides a demo.
  [![Paper](https://img.shields.io/badge/Paper-DOI-b31b1b.svg)](https://doi.org/10.1145/3474085.3475336) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egodeliver.github.io/EgoDeliver_Dataset/)

- **HOMAGE** (2021-06) — 30 h / compositional; Home activities.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/CVPR2021/html/Rai_Home_Action_Genome_Cooperative_Compositional_Action_Understanding_CVPR_2021_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://homeactiongenome.org/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/nishantrai18/homage)

- **LEMMA** (2020-07-31) — Multi-view activities; Multi-agent tasks.
  [![arXiv](https://img.shields.io/badge/arXiv-2007.15781-b31b1b.svg)](https://arxiv.org/abs/2007.15781) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://sites.google.com/view/lemma-activity) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Buzz-Beater/LEMMA)

- **EGTEA Gaze+** (2018-09) — 28 h cooking; Gaze + action recognition.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content_ECCV_2018/html/Yin_Li_In_the_Eye_ECCV_2018_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://cbs.ic.gatech.edu/fpv/)

- **FPHA** (2018-06) — 1,175 RGB-D sequences with 3D hand pose and action labels; a foundational first-person hand-action benchmark.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content_cvpr_2018/html/Garcia-Hernando_First-Person_Hand_Action_CVPR_2018_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://openaccess.thecvf.com/content_cvpr_2018/html/Garcia-Hernando_First-Person_Hand_Action_CVPR_2018_paper.html) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/guiggh/hand_pose_action)

- **Charades-Ego** (2018-04-25) — Paired ego / exo; Alignment, actions.
  [![arXiv](https://img.shields.io/badge/arXiv-1804.09626-b31b1b.svg)](https://arxiv.org/abs/1804.09626) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://prior.allenai.org/projects/charades-ego)

- **DR(eye)VE** (2018) — ~6 h driving, 555K frames; Gaze prediction, driving ego video.
  [![arXiv](https://img.shields.io/badge/arXiv-1705.03854-b31b1b.svg)](https://arxiv.org/abs/1705.03854) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](http://aimagelab.ing.unimore.it/dreyeve) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/ndrplz/dreyeve)

- **THU-READ** (2017-09) — 1,920 clips (8 subjects × 40 actions × 3 reps × 2 modalities), RGB-D from helmet-mounted sensor. RGB-D action recognition.
  [![Paper](https://img.shields.io/badge/Paper-DOI-b31b1b.svg)](https://doi.org/10.1109/ICIP.2017.8296915) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ivg.au.tsinghua.edu.cn/dataset/THU_READ.php)

- **OST** (2017-07) — 57 sequences, 55 subjects, ~15 min/video, egocentric object search tasks, eye-tracking ground truth. Future gaze prediction during object search.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content_cvpr_2017/html/Zhang_Deep_Future_Gaze_CVPR_2017_paper.html) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Mengmi/deepfuturegaze_gan)

- **Stanford ECM** (2017-07) — 31 hours, augmented with heart rate and accelerometer, 23–24 daily activity categories. Activity recognition and energy expenditure.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content_cvpr_2017/html/Nakamura_Jointly_Learning_Energy_CVPR_2017_paper.html)

- **EgoGesture** (2017) — 2K+ videos / 24K samples; Gesture recognition.
  [![Paper](https://img.shields.io/badge/Paper-DOI-b31b1b.svg)](https://doi.org/10.1109/TMM.2018.2808769) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://nlpr.ia.ac.cn/iva/yfzhang/datasets/egogesture.html)

- **PEV (UTokyo Paired Ego-Video)** (2016-06) — 1,226 pairs of first-person clips, synchronous dyadic conversations, 8 interaction categories, 6 subjects. Dyadic micro-action recognition.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content_cvpr_2016/html/Yonetani_Recognizing_Micro-Actions_and_CVPR_2016_paper.html)

- **FPPA** (2015-12) — 5 subjects, 5 daily actions, egocentric video with hand and gaze cues. Action recognition with hand and gaze cues.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content_iccv_2015/html/Zhou_Temporal_Perception_and_ICCV_2015_paper.html)

- **HUJI-EgoSeg** (2014-06) — 29 long egocentric videos (~1–5 h each), pixel-level temporal segmentation annotations. Temporal segmentation by camera-wearer activity.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content_cvpr_2014/html/Poleg_Temporal_Segmentation_of_2014_CVPR_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://vision.huji.ac.il/egoseg/)

- **JPL-Interaction** (2013-06) — 84 videos, 7 activity types (4 positive, 1 neutral, 2 negative interactions), 320×240@30 fps. First-person interaction recognition.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content_cvpr_2013/html/Ryoo_First-Person_Activity_Recognition_2013_CVPR_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](http://michaelryoo.com/jpl-interaction.html)

- **ADL** (2012-06) — ~10 h, 20 participants; ADL recognition, objects.
  [![Paper](https://img.shields.io/badge/Paper-DOI-b31b1b.svg)](https://doi.org/10.1109/CVPR.2012.6248010) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://www.csee.umbc.edu/~hpirsiav/papers/ADLdataset/)

- **Social Interactions** (2012-06) — 8 social events, ~60 hours, head-mounted cameras, multiple participants per event. Social interaction recognition.
  [![Paper](https://img.shields.io/badge/Paper-DOI-b31b1b.svg)](https://doi.org/10.1109/CVPR.2012.6247805) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://cbs.ic.gatech.edu/fpv/)

- **EgoAction** (2011-06) — First-person sports videos of skateboarding, skiing, and cycling. First-person sports activity recognition.
  [![Paper](https://img.shields.io/badge/Paper-DOI-b31b1b.svg)](https://doi.org/10.1109/CVPR.2011.5995406)

- **CMU-MMAC** (2011) — 25 subjects, 5 cooking recipes. Multimodal cooking activity recognition.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://publications.ri.cmu.edu/guide-to-the-carnegie-mellon-university-multimodal-activity-cmu-mmac-database) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](http://kitchen.cs.cmu.edu/)

- **GTEA Gaze** (2011) — 17 meal preparation sessions, 7 cooking activities, gaze tracking annotations. Cooking actions and gaze.
  [![Paper](https://img.shields.io/badge/Paper-DOI-b31b1b.svg)](https://doi.org/10.1007/978-3-642-33718-5_23) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ai.stanford.edu/~alireza/GTEA_Gaze_Website/GTEA_Gaze.html)

*See also* · [EgoExoLearn](#resource-egoexolearn) (asynchronous procedural activities) · [Ego4D](#resource-ego4d) (activity forecasting) · [TempCloze](#resource-tempcloze) (temporal cloze reasoning) · [Kairos-Data](#resource-kairos-data) (hierarchical action captions)

*Related reading* · [Ego–exo collaborative vision](#survey-ego-exo-vision)

### Benchmarks built on these datasets

| Benchmark | Capability | Primary data | Official link | Notes |
| --- | --- | --- | --- | --- |
| ⭐ EgoActionBench (2026-11-02) | Atomic action captioning and temporal localization | EgoActionBench | [Paper](https://arxiv.org/abs/2611.03646) · [Site](https://egoaction-bench.github.io/) · [Code](https://github.com/player0718/EgoActionBench) · [HF](https://huggingface.co/datasets/play0718/EgoActionBench) | Separate timelines for left-hand, right-hand, and bimanual actions |
| ⭐ Ego-Exo4D (2024-06) | Ego–exo skill understanding, many tasks | Ego-Exo4D | [Site](https://ego-exo4d-data.org/) | Suite |
| ⭐ EPIC-KITCHENS-100 (2021-10-20) | Action recognition, detection, anticipation, … | EPIC-KITCHENS-100 | [Site](https://epic-kitchens.github.io/) | Suite |
| Ego-Engine (2026-12-09) | Temporal action detection and event description | Ego-Engine | [Paper](https://arxiv.org/abs/2612.15254) | The paper evaluates 100 human videos and 102 robot recordings. A further 200 human videos have hidden competition labels. |
| EgoHome (2026-12-04) | Dense temporal and per-hand annotation | EgoHome | [Paper](https://arxiv.org/abs/2612.08218) · [Site](https://www.perceptron.inc/blog/egohome) · [Code](https://github.com/perceptron-ai-inc/egohome_public_release) · [HF](https://huggingface.co/datasets/PerceptronAI/EgoHome) | 137 clips with synchronized subtask, bounding box, action and caption labels. |
| EgoPVA (2026-12-02) | Precise visual-attention event understanding | EgoPVA | [Paper](https://arxiv.org/abs/2612.04747) | New capture + AEA annotations; download not verified |
| AnnealBench (2026-11-26) | Per-hand temporal segmentation and captioning of manipulation subtasks | 24 egocentric HomER clips from WGO-Bench, about 40 min across 18 task types | [DexGEM report](https://dex-gem.ai/blog/introducing-anneal/#subtask-segmentation) · [WGO-Bench source data](https://huggingface.co/datasets/macrodata/WGO-Bench) | A vision-language model scores boundaries, granularity, content, and specificity. DexGEM plans to open-source the benchmark. |
| EgoCARBS (2026-11-25) | Kitchen action recognition, detection, anticipation | EgoCARBS | [Paper](https://arxiv.org/abs/2611.33565) · [Site](https://saif-mahmud.github.io/projects/ego-carbs) | Multimodal kitchen benchmark; release pending |
| PhysCapBench (2026-11-12) | Physically grounded caption accuracy and coverage | 1,500 human-verified video sequences | [Paper](https://arxiv.org/abs/2611.16424) · [Site](https://hfwang2001.github.io/physcapbench-site/) | Mixed third-person, egocentric manipulation, and handheld-gripper footage |
| BiScopeCap-100K (2026-11-11) | Hand-role-aware sub-action understanding | BiScopeCap-100K | [Paper](https://arxiv.org/abs/2611.16056) · [Site](https://andrewjohngilbert.github.io/BiScopeNet/) · [Repository](https://github.com/SadeghRahmaniB/biscopenet) · [HF](https://huggingface.co/datasets/SadeghRahmaniB/BiScopeCap) | Caption and spatial annotation files are available. Source videos require separate access. |
| Egocentric Tennis (Tennis Vision) (2026-10-27) | Dynamic sports perception and anticipation | Egocentric Tennis (Tennis Vision) | [Paper](https://arxiv.org/abs/2610.37619) · [Site](https://tennis-vision.csail.mit.edu/) | Paired ego/exo sports recordings; paper-described dataset |
| SOMA (2026-10-26) | Fine-grained body-motion understanding | SOMA | [Paper](https://arxiv.org/abs/2610.36384) · [Site](https://cnai.epfl.ch/soma) · [Repository](https://github.com/amathislab/soma) | Questions/training resource announced; source videos separate |
| FPV-CRASH (2026-10-14) | Offline crash-moment localization | FPV-CRASH | [Paper](https://arxiv.org/abs/2610.19785) | Drone-view extension; clip-level split is not source-disjoint |
| NextMe-800 / NextAct (2026-10-01) | Personalized long-horizon action anticipation | NextMe-800 / NextAct | [Official](https://kkkkawayi.github.io/nextme-800/) | Dataset+benchmark |
| CE⁴L (2026-09-20) | Continual skill assessment, action segmentation, cross-view association, anticipation/planning | Ego, exo, and paired ego–exo task streams | [Official](https://arxiv.org/abs/2609.23492) · [Code](https://github.com/AnAppleCore/CE4L) | Benchmark code/annotations released; obtain EgoExoLearn videos/features separately |
| Online TTM Dataset (2026-09-12) | Frame-level talk-to-me and speaking-state recognition | Ego4D social-interaction extension | [Paper](https://arxiv.org/abs/2609.14118) | 406 clips / ~900K labeled frames |
| RevalExo (2026-09-08) | Locomotion modes, cross-population transfer | RevalExo | [Official](https://arxiv.org/abs/2609.08090) · [Site](https://revalexo.github.io/) · [Code](https://github.com/revalexo/revalexo) · [Data](https://rdr.kuleuven.be/dataset.xhtml?persistentId=doi:10.48804/OWJOID) | Dataset+benchmark |
| HUI360 (2026-08-11) | In-the-wild human-robot interaction anticipation and cross-dataset transfer | HUI360 / SSUP-HRI | [Site](https://hucebot.github.io/hui360/) · [Code](https://github.com/hucebot/HUI360-Baselines) · [HF](https://huggingface.co/datasets/rlorlou/HUI360) | Dataset+benchmark |
| EventKitchen (2026-08-05) | Event-based action recognition, object detection, and stereo depth | EventKitchen | [Site](https://chengmingf.github.io/EventKitchen.github.io/) · [Code](https://github.com/ChengmingF/EventKitchen_toolkit) | Dataset+benchmark |
| CoMind (2026-07-07) | Joint attention, socially conditioned interaction anticipation, collaborative handover | CoMind | [Site](https://comind.ethz.ch/) | Dataset+benchmark |
| EgoPolice (2026-07-07) | High-stakes action classification and body-camera VideoQA | EgoPolice | [GitHub](https://github.com/princetonvisualai/egopolice) | Dataset+benchmark |
| Ego-METAS (2026-05-29) | Online energy-efficient temporal action segmentation | Ego-Exo4D / CMU-MMAC / CaptainCook4D | [HF](https://huggingface.co/datasets/Ego-METAS/Ego-METAS) | Standalone |
| EgoMAGIC (2026-04-23) | Field-medicine action detection | EgoMAGIC | [Zenodo](https://doi.org/10.5281/zenodo.19239154) | Dataset+benchmark |
| InterVLA (2025-08-06) | Instruction following, interaction understanding | InterVLA | [Site](https://liangxuy.github.io/InterVLA/) | Dataset+benchmark |
| Nymeria (2024-06-14) | Action recognition, egocentric body tracking, and motion synthesis | Nymeria | [Paper](https://arxiv.org/abs/2406.09905) · [Site](https://www.projectaria.com/datasets/nymeria/) | Scene-aligned full-body motion and motion-language annotations |
| EgoExo-Fitness (2024-06-13) | Action localization, cross-view verification, skill determination | EgoExo-Fitness | [GitHub](https://github.com/iSEE-Laboratory/EgoExo-Fitness) | Dataset+benchmark |
| EGOFALLS (2023-09-08) | Fall detection (visual + audio) | EGOFALLS | [Dataverse](https://dataverse.nl/dataset.xhtml?persistentId=doi:10.34894/HO5GE3) | Standalone |
| FPHA (2018-06) | Hand action + 3D hand pose | FPHA | [Site](https://guiggh.github.io/publications/first-person-hands/) | Standalone |
| EgoGesture (2017) | Egocentric hand gesture recognition | EgoGesture | [Site](https://nlpr.ia.ac.cn/iva/yfzhang/datasets/egogesture.html) | Standalone |

<a name="hand-object-interaction-contact-affordances"></a>

## ✋ Hand-Object Interaction, Contact & Affordances

> Hand and object localization and pose, contact points, manipulable parts, grasps, interaction forces, and tactile sensing.

### Datasets at a glance

| Name | Date | Scale | Key tasks | Paper | Link |
| --- | --- | --- | --- | --- | --- |
| ⭐ HOI4D | 2022-06 | 2.4M frames / 4K seq. | 4D HOI | [Paper](https://openaccess.thecvf.com/content/CVPR2022/html/Liu_HOI4D_A_4D_Egocentric_Dataset_for_Category-Level_Human-Object_Interaction_CVPR_2022_paper.html) | [Site](https://hoi4d.github.io/) |
| BrainCo CoMaR RevoHuman | 2026-12-10 | 4,956 MCAP files / ~100 h planned | Bimanual visuotactile manipulation | N/A | [HF](https://huggingface.co/datasets/BrainCoTech/BrainCo-CoMaR-RevoHuman) |
| MT-HOI | 2026-12-04 | ~100 h / 1,800 episodes / 454 tasks | Multimodal contact and manipulation-failure analysis | [Paper](https://arxiv.org/abs/2612.07365) | [Site](https://gdwang08.github.io/mt-hoi/) |
| DexHLM | 2026-11-26 | Multimodal whole-body loco-manipulation | Tactile-grounded human–object interaction | [Paper](https://arxiv.org/abs/2611.35954) | [Site](https://dexhlm.github.io/) |
| Rizlytics Lab Vial Filling & Capping Sample | 2026-11-26 | 2 episodes / 7 min 47 s | Lab manipulation: vial filling and capping | N/A | [Data card](https://huggingface.co/datasets/Rizlytics/lab-vial-filling-capping-sample) |
| Akuma London Car Service (Stereo) | 2026-11-16 | 33.3 min sample (4 eps), larger set licensed | Manipulation, stereo ego + IMU | N/A | [Data card](https://huggingface.co/datasets/akumalondon/egocentric-car-service-stereo-sample) |
| Talos Electrician Tactile Glove Sample | 2026-11-05 | 5 min / 3 episodes, gloves on both hands | Hand pose, contact force, trade manipulation | N/A | [Site](https://talosdataworks.com/datasets) · [Data card](https://huggingface.co/datasets/talosdataworks/electrician-conduit-subpanel-two-hand-tactile-glove-sample) |
| EgoContact | 2026-10-29 | 22.5K verified interaction events | Intent-conditioned future contact prediction | [Paper](https://arxiv.org/abs/2610.39167) | [Site](https://egocontact.github.io/) |
| TrueTrace Factory Stereo Egocentric | 2026-10-22 | 581 episodes / 10.06 h, 11 factory tasks | Stereo 3D hands, factory hand-work | N/A | [Data card](https://huggingface.co/datasets/truetracedata/factory-stereo-egocentric) · [Site](https://truetracedata.com/datasets/factory-stereo-egocentric/) |
| EgoAIM / Gaze2HOI | 2026-10-20 | 4 interaction phases / 11 public demo examples | Gaze-conditioned intention and interaction forecasting | [Paper](https://arxiv.org/abs/2610.27877) | [Site](https://gaze2hoi.github.io/) · [Code](https://github.com/gaze2hoi/Gaze2HOI) · [HF](https://huggingface.co/datasets/gaze2hoi/EgoAIM-Demo) |
| TouchScale | 2026-10-07 | 500 h corpus / 100 h currently released | Visual–tactile learning, contact-rich manipulation | [Paper](https://arxiv.org/abs/2610.10288) | [Site](https://touch-scale.github.io/) · [Code](https://github.com/phai-lab/touchscale) · [HF](https://huggingface.co/datasets/2077AIDataFoundation/TouchScale) |
| TwinTouch-20H | 2026-09-17 | 20 h paired visual data | Dense hand contact-force prediction | [Paper](https://arxiv.org/abs/2609.20414) | N/A |
| EEH-R / N-HOT3D extension | 2026-09-15 | EEH-R: 85 seq. / 2.36 h / ~1M frames | Event-based bimanual mesh reconstruction | [Paper](https://arxiv.org/abs/2609.17189) | [Site](https://ryhara.github.io/EventEgoHandsV2/) |
| MINT / EgoPipeline annotations | 2026-09-04 | 1,021.5 h / 560,649 episodes | Camera and hand trajectory supervision | [Paper](https://arxiv.org/abs/2609.04958) | [HF](https://huggingface.co/datasets/ZZJAsher/wuji_ego_mint) |
| Humanola Egocentric Hand-Pose | 2026-09-02 | 38 episodes / 335,936 frames / ~3.2 h | Hand pose and manipulation | N/A | [Data card](https://huggingface.co/datasets/humanola-inc/egocentric_labeled) |
| EMPIRE-651K | 2026-08-23 | 650,910 windows / 111 tasks | Bimanual hand-motion forecasting | [Paper](https://arxiv.org/abs/2608.22449) | [GitHub](https://github.com/wangwen-banban/EMPIRE) · [HF](https://huggingface.co/datasets/LBanBan/EMPIRE-651K) |
| EgoPHI force data | 2026-08-13 | 8 participants / 2 instrumented objects | 3D contact and force estimation | [Paper](https://arxiv.org/abs/2608.13014) | [Site](https://siplab.org/projects/EgoPHI) |
| EgoAffordance | 2026-08-05 | 204K episodes / 17.2M affordances | Visual, grasp, trajectory affordances | [Paper](https://arxiv.org/abs/2608.05215) | [Site](https://ojh6404.github.io/vlaff/) |
| Humyn Labs Egocentric 3-Camera Array | 2026-08-02 | 3 tasks / ~61 min / 3 independently clocked views | Bimanual manipulation, video + IMU fusion | N/A | [Data card](https://huggingface.co/datasets/humyn-labs/Egocentric-3-Camera-Array) |
| ACE-Data-0 | 2026-07-30 | 150 h / 75K episodes / 200 tasks | Multimodal embodied pretraining | [Paper](https://arxiv.org/abs/2607.28625) | [Site](https://ace-data-engine.github.io/ACE-Data-0/) |
| EPIC-Contact | 2026-06-29 | 2.3K clips / 62.3K frames | In-the-wild 3D hand-object contact | [Paper](https://arxiv.org/abs/2606.30598) | [Site](https://sid2697.github.io/epic-contact/) |
| HT-Bench | 2026-06-17 | 10M RGB / 7.8M tactile frames | Full-hand tactile representation | [Paper](https://arxiv.org/abs/2606.19161) | N/A |
| EventEgoHands | 2026-06-09 | 48 clips / 129.6K frames | RGB+event hand detection | [Paper](https://arxiv.org/abs/2606.10790) | [GitHub](https://github.com/SynthSyntax/EventEgoHands) |
| EgoTactile | 2026-06-08 | ~6 h / 768 clips / 63 objects | Grasp pressure from ego video | [Paper](https://arxiv.org/abs/2606.09243) | [Site](https://egotactile.github.io/) · [Code](https://github.com/Russell-Zeng/EgoTactile) · [HF](https://huggingface.co/datasets/HustleHard/EgoTactile) |
| DexGloveHOI | 2026-05-20 | 3.5 h / 100K+ samples | Vision-IMU 3D hand tracking | [Paper](https://arxiv.org/abs/2605.21714) | N/A |
| EgoTouch | 2026-05-13 | 1,891 episodes / 208 tasks | Tactile HOI, vision-to-touch | [Paper](https://arxiv.org/abs/2605.13083) | [HF](https://huggingface.co/datasets/zhenyuxie-zhzh/EgoTouch_hdf5) |
| EgoEVHands | 2026-05-12 | 5,419 annotated seq. | Stereo event 3D hand pose, gesture | [Paper](https://arxiv.org/abs/2605.12297) | [GitHub](https://github.com/ZJUWang01/EgoEV-HandPose) |
| EgoEMG | 2026-05-07 | 41 participants / 10+ h | EMG + vision hand pose | [Paper](https://arxiv.org/abs/2605.05712) | [GitHub](https://github.com/zhenqis123/EgoEMG) |
| HRDexDB | 2026-04-16 | 1.4K grasping trials | Dexterous grasping, tactile, ego streams | [Paper](https://arxiv.org/abs/2604.14944) | [HF](https://huggingface.co/datasets/hahahataeyun/hrdexdb) |
| TouchMoment | 2026-04-14 | 4,021 videos / 8,456 touch moments | Contact moment detection | [Paper](https://arxiv.org/abs/2604.12343) | [Code](https://github.com/bbvisual/hice) |
| SHOW3D | 2026-03-30 | In-the-wild ego-exo HOI | 3D hand-object annotations | [Paper](https://arxiv.org/abs/2603.28760) | [Site](https://show3d-dataset.github.io) · [HF](https://huggingface.co/datasets/facebook/show3d-dataset) |
| FEEL | 2026-03-16 | Force-sync kitchen ego video | Physical action understanding | [Paper](https://arxiv.org/abs/2603.15847) | [Site](https://www.cs.umd.edu/~edessale/feel) |
| Autelica Tabletop 3D Hands Sample | 2026 | 5 clips / ~78 s / 4 synced cameras | Metric 3D hand pose, ego + fixed views | N/A | [Site](https://autelica.com/sample/) · [Data](https://media.autelica.com/sample/hands/autelica_hands_sample.zip) |
| HA-Ego-1K | 2026 | ~24 h / 484 multi-view clips | Manipulation, 6-cam ego + IMU | N/A | [Data card](https://huggingface.co/datasets/humanarchive/HA-Ego-1K) |
| HOT3D | 2025-06 | 833 min / 19 subjects / 33 rigid objects | 3D hand tracking and 6-DoF object pose | [Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Banerjee_HOT3D_Hand_and_Object_Tracking_in_3D_from_Egocentric_Multi-View_CVPR_2025_paper.html) | [Site](https://facebookresearch.github.io/hot3d/) · [Code](https://github.com/facebookresearch/hot3d) |
| EgoSurgery-HTS | 2025-03-24 | 14 tool categories | Hand, tool, and hand–tool segmentation | [Paper](https://arxiv.org/abs/2503.18755) | [Code](https://github.com/Fujiry0/EgoSurgery) |
| EgoSurgery-Tool | 2024-06-05 | 49K+ tool boxes / 46K+ hand boxes | Surgical tool and hand detection | [Paper](https://arxiv.org/abs/2406.03095) | [Code](https://github.com/Fujiry0/EgoSurgery) |
| EgoObjects | 2023-10 | 9.2K+ videos | Detection, instance seg | [Paper](https://openaccess.thecvf.com/content/ICCV2023/html/Zhu_EgoObjects_A_Large-Scale_Egocentric_Dataset_for_Fine-Grained_Object_Understanding_ICCV_2023_paper.html) | [GitHub](https://github.com/facebookresearch/EgoObjects) |
| ENIGMA-51 | 2023-09-26 | 22 h industrial | Fine-grained behavior | [Paper](https://arxiv.org/abs/2309.14809) | [Site](https://fpv-iplab.github.io/ENIGMA-51/) |
| POV-Surgery | 2023-07-19 | ~88K frames, 53 seq. (synth.) | Surgical hand–tool pose, segmentation | [Paper](https://arxiv.org/abs/2307.10387) | [Site](https://batfacewayne.github.io/POV_Surgery_io/) |
| ARCTIC | 2023-06 | 2.1M video frames | Bimanual hand–object reconstruction and contact | [Paper](https://openaccess.thecvf.com/content/CVPR2023/html/Fan_ARCTIC_A_Dataset_for_Dexterous_Bimanual_Hand-Object_Manipulation_CVPR_2023_paper.html) | [Site](https://arctic.is.tue.mpg.de/) · [Code](https://github.com/zc-alexfan/arctic) |
| AssemblyHands | 2023-06 | 3M images / hands | 3D hand pose, assembly | [Paper](https://openaccess.thecvf.com/content/CVPR2023/html/Ohkawa_AssemblyHands_Towards_Egocentric_Activity_Understanding_via_3D_Hand_Pose_Estimation_CVPR_2023_paper.html) | [Site](https://assemblyhands.github.io/) |
| VOST | 2023-06 | 713 videos | VOS, transforming objects | [Paper](https://openaccess.thecvf.com/content/CVPR2023/html/Tokmakov_Breaking_the_Object_in_Video_Object_Segmentation_CVPR_2023_paper.html) · [arXiv](https://arxiv.org/abs/2212.06200) | [Site](https://www.vostdataset.org/) · [Code](https://github.com/TRI-ML/VOST) |
| Touch and Go | 2022-11-22 | 12K+ vis–tactile frames | Vision + touch | [Paper](https://arxiv.org/abs/2211.12498) | [Site](https://touch-and-go.github.io/) |
| VISOR | 2022-09-26 | EPIC + masks / relations | Segmentation, HOI | [Paper](https://arxiv.org/abs/2209.13064) | [Site](https://epic-kitchens.github.io/VISOR) |
| EgoHOS | 2022-08-07 | 11K+ images | Hand–object segmentation | [Paper](https://arxiv.org/abs/2208.03826) | [GitHub](https://github.com/owenzlz/EgoHOS) |
| H2O | 2021-10 | 100K+ frames | Two-hand interaction | [Paper](https://openaccess.thecvf.com/content/ICCV2021/html/Kwon_H2O_Two_Hands_Manipulating_Objects_for_First_Person_Interaction_Recognition_ICCV_2021_paper.html) | [Site](https://h2odataset.ethz.ch/) |
| TREK-150 | 2021-08-31 | 150 EPIC seq. | Object tracking | [Paper](https://arxiv.org/abs/2108.13665) | [Site](http://machinelearning.uniud.it/datasets/trek150/) |
| MECCANO | 2021-01 | ~55 h industrial | HOI, ego | [Paper](https://openaccess.thecvf.com/content/WACV2021/html/Ragusa_The_MECCANO_Dataset_Understanding_Human-Object_Interactions_From_Egocentric_Videos_in_WACV_2021_paper.html) | [Site](https://iplab.dmi.unict.it/MECCANO/) |
| EgoDexter | 2017-04-07 | ~3.2K frames, 4 seq. | Hand tracking under occlusion | [Paper](https://arxiv.org/abs/1704.02201) | [Site](https://handtracker.mpi-inf.mpg.de/projects/OccludedHands/EgoDexter.htm) |
| EgoHands | 2015-12 | 4.8K labeled frames | Hand detection / boxes | [Paper](https://openaccess.thecvf.com/content_iccv_2015/html/Bambach_Lending_A_Hand_ICCV_2015_paper.html) | [Site](http://vision.soic.indiana.edu/projects/egohands/) |
| BEOID | 2014 | 58 videos, 6 environments, 34 object interaction classes, ~30 fps | Object interactions in daily tasks | [Paper](https://doi.org/10.5244/C.28.30) | [Data](https://data.bris.ac.uk/data/dataset/o4hx7jnmfqt01lyzf2n4rchg6) |
| EDSH | 2013-06 | 2 videos (~5 min each), pixel-level hand segmentation, egocentric daily activities | Pixel-level hand segmentation | [Paper](https://openaccess.thecvf.com/content_cvpr_2013/html/Li_Pixel-Level_Hand_Detection_2013_CVPR_paper.html) | [Site](http://www.cs.cmu.edu/~kkitani/datasets/) |
| Handled Objects | 2009-06 | 11 object categories, multiple grasp sequences, RGB + depth from wearable camera | Grasped object recognition | [Paper](https://doi.org/10.1109/CVPRW.2009.5204360) | N/A |

### Entries

- [⭐️] **HOI4D** (2022-06) — 2.4M RGB-D frames with object poses, hand poses, interaction regions, and motion segmentation for category-level 4D HOI.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/CVPR2022/html/Liu_HOI4D_A_4D_Egocentric_Dataset_for_Category-Level_Human-Object_Interaction_CVPR_2022_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://hoi4d.github.io/)

- **BrainCo CoMaR RevoHuman** (2026-12-10)<a name="resource-revohuman"></a> — A head-mounted stereo camera and two wrist cameras record bimanual tasks in sync with tactile gloves and motion trackers. Each episode pairs an MCAP recording with semantic annotations. The December 12, 2026 release contains 4,956 recordings toward a target of about 100 h.
  [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/BrainCoTech/BrainCo-CoMaR-RevoHuman)

- **MT-HOI** (2026-12-04) — Time-aligned egocentric vision, bimanual tactile sensing, and optical motion capture across 219 objects. Human annotators combine modalities for frame-level hand–object contact labels and event semantics, covering successful manipulation and simulated failures. Public artifact downloads were not verified.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.07365-b31b1b.svg)](https://arxiv.org/abs/2612.07365) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://gdwang08.github.io/mt-hoi/)

- **DexHLM** (2026-11-26) — Synchronized egocentric RGB-D, tactile measurements, body and hand motion, and object trajectories support long-horizon manipulation and contact prediction. The project lists the dataset as forthcoming.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.35954-b31b1b.svg)](https://arxiv.org/abs/2611.35954) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://dexhlm.github.io/)

- **Rizlytics Lab Vial Filling & Capping Sample** (2026-11-26) — Egocentric lab manipulation (vial filling and capping) in 4K at 59.94 fps with synchronized IMU, hand landmarks (image x, y plus relative depth) and head pose, in LeRobot v3.0 format. Gated sample under an evaluation-only license.
  [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Rizlytics/lab-vial-filling-capping-sample)

- **Akuma London Car Service (Stereo)** (2026-11-16) — Head-mounted global-shutter stereo fisheye video (2×1920×1080 @ 30 fps) of professional mechanics doing real car-service work, with per-headset calibration. The IMU samples at ~474 Hz on the headset. The released LeRobot sample averages accelerometer and gyroscope readings per video frame (30 Hz). The sample includes one dental-hygiene pilot episode and uses CC BY-NC 4.0. The full collection has a separate commercial licence.
  [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://akumalondon.com) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/akumalondon/egocentric-car-service-stereo-sample)

- **Talos Electrician Tactile Glove Sample** (2026-11-05) — Free 5-minute sample of an electrician running conduit and wiring a subpanel on a real job. A head-mounted color camera, grayscale stereo pair, derived depth and head IMU accompany sensor gloves on both hands (12 IMUs and 10 force pads per glove at 200 Hz). The release includes 21-joint 3D hand poses in MANO joint order, wrist positions where forearm AprilTags are tracked, and estimated pad forces in newtons. LeRobot v2.1, CC BY-NC 4.0. The full dataset has a separate commercial licence.
  [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://talosdataworks.com/datasets) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/talosdataworks/electrician-conduit-subpanel-two-hand-tactile-glove-sample)

- **EgoContact** (2026-10-29) — Pre-contact egocentric observations paired with semantic intent and pixel-precise contact locations evaluate manipulation priors and affordance transfer across in-the-wild scenes. The project marks code and data as coming soon.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.39167-b31b1b.svg)](https://arxiv.org/abs/2610.39167) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egocontact.github.io/)

- **TrueTrace Factory Stereo Egocentric** (2026-10-22) — Head-mounted stereo (fisheye pair, 1920×1080) egocentric recordings of real factory hand-work across 11 tasks at 9 anonymized sites, with synchronized IMU, per-episode calibration and stereo-triangulated 21-keypoint 3D hands (model output). 581 episodes, 10.06 hours, in LeRobot v3.0 plus a full-resolution raw format. Gated with automatic approval, CC BY-NC 4.0.
  [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://truetracedata.com/datasets/factory-stereo-egocentric/) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/truetracedata/factory-stereo-egocentric)

- **EgoAIM / Gaze2HOI** (2026-10-20) — Phase-aware hand–object interaction benchmark covering contact establishment, movement, manipulation, and placement, with intention labels. Public examples include RGB, gaze, observed hand/object states, and reference futures; the full dataset is announced for paper acceptance.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.27877-b31b1b.svg)](https://arxiv.org/abs/2610.27877) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://gaze2hoi.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/gaze2hoi/Gaze2HOI) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/gaze2hoi/EgoAIM-Demo)

- **TouchScale** (2026-10-07) — Unified capture of egocentric RGB-D, wrist RGB, and dense bimanual tactile measurements across roughly 2K task descriptions in the full corpus. The current gated release contains 100 h, 15,324 episodes, and 929 tasks under CC BY-NC 4.0 and includes 193 textured object meshes. The public card still lists this 100 h package as of December 7, 2026; the complete 500 h release was not verified.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.10288-b31b1b.svg)](https://arxiv.org/abs/2610.10288) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://touch-scale.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/phai-lab/touchscale) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/2077AIDataFoundation/TouchScale)

- **TwinTouch-20H** (2026-09-17) — TouchSight pairs pressure-glove recordings with generated bare-hand appearances and new backgrounds while retaining measured tactile labels. This 20 h augmentation set is distinct from the 500 h glove-supervision pool used by the method.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.20414-b31b1b.svg)](https://arxiv.org/abs/2609.20414)

- **EEH-R / N-HOT3D extension** (2026-09-15) — EventEgoHands++ introduces real head-mounted event recordings from eight subjects, including low light, with MANO supervision and partial hand masks/boxes. Its companion N-HOT3D extension adds masks/boxes to 136 synthetic sequences (4.4 h / 480K frames).
  [![arXiv](https://img.shields.io/badge/arXiv-2609.17189-b31b1b.svg)](https://arxiv.org/abs/2609.17189) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ryhara.github.io/EventEgoHandsV2/) [![Code](https://img.shields.io/badge/Code-Link-black.svg)](https://github.com/ryhara/EventEgoHandsV2)

- **MINT / EgoPipeline annotations** (2026-09-04) — Pipeline-generated camera, FoV, hand-presence, and MANO labels for Ego4D, EgoDex, and EPIC-KITCHENS, distributed as annotations in LeRobot v3 format. Source videos require separate access. The dataset card limits camera translations to pretraining because of known scale inflation.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.04958-b31b1b.svg)](https://arxiv.org/abs/2609.04958) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/ZZJAsher/wuji_ego_mint)

- **Humanola Egocentric Hand-Pose** (2026-09-02) — Egocentric manipulation recordings with world-frame hand keypoints, finger angles, grip scalars, head/wrist poses, and approximately 201 Hz head-camera IMU, packaged in LeRobot v2.1 format.
  [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/humanola-inc/egocentric_labeled)

- **EMPIRE-651K** (2026-08-23) — 650,910 training-window identifiers, per-hand captions, and video-derived reference plans from 314,839 EgoDex episodes are released with local fitting code. RGB, motion arrays, camera trajectories, and MANO assets are obtained or reconstructed separately; the package contains training annotations rather than validation/test media.
  [![arXiv](https://img.shields.io/badge/arXiv-2608.22449-b31b1b.svg)](https://arxiv.org/abs/2608.22449) [![Code](https://img.shields.io/badge/Code-Link-black.svg)](https://github.com/wangwen-banban/EMPIRE) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/LBanBan/EMPIRE-651K)

- **EgoPHI force data** (2026-08-13) — Real-world hand–object interaction recordings with dense object contact and force-magnitude reference measurements, plus released simulated per-vertex force annotations for ARCTIC and H2O. Supports sim-to-real evaluation of egocentric force estimation.
  [![arXiv](https://img.shields.io/badge/arXiv-2608.13014-b31b1b.svg)](https://arxiv.org/abs/2608.13014) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://siplab.org/projects/EgoPHI) [![Code](https://img.shields.io/badge/Code-Link-black.svg)](https://github.com/eth-siplab/EgoPHI) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/eth-siplab/EgoPHI)

- **EgoAffordance** (2026-08-05) — 204K egocentric manipulation episodes with 5.6M visual affordances and 11.6M grasp and trajectory affordances, automatically extracted in a shared 3D actionable representation for VLAff and robot transfer.
  [![arXiv](https://img.shields.io/badge/arXiv-2608.05215-b31b1b.svg)](https://arxiv.org/abs/2608.05215) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ojh6404.github.io/vlaff/)

- **Humyn Labs Egocentric 3-Camera Array** (2026-08-02) — Three ~20-minute household and warehouse tasks (sort & repack, cooking, packing T-shirts) recorded simultaneously from head, left-wrist, and right-wrist cameras (1440×1080, 29.97 fps; 182.6 min of video), each with per-frame timestamps, ~1.6 kHz gyroscope, and ~200 Hz accelerometer. The cameras use independent clocks. Assuming a common start, their end-of-recording drift spans 19–33 ms. The release provides raw sensor data without action labels or camera calibration (CC BY 4.0).
  [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://humynlabs.ai/curated-ego) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/humyn-labs/Egocentric-3-Camera-Array)

- **ACE-Data-0** (2026-07-30) — 150 h and 75K interaction episodes across 200 household task categories, synchronizing ego/exo video, full-body and hand motion, object state, audio, and tactile signals at table and room scale.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.28625-b31b1b.svg)](https://arxiv.org/abs/2607.28625) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ace-data-engine.github.io/ACE-Data-0/) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/ACERobotics/ACE-Data-0)

- **EPIC-Contact** (2026-06-29) — 2.3K in-the-wild EPIC-KITCHENS stable-grasp clips (62.3K frames) with dense bijective 3D hand-object contact correspondences and posed hand/object meshes for unconstrained 3D HOI pose estimation.
  [![arXiv](https://img.shields.io/badge/arXiv-2606.30598-b31b1b.svg)](https://arxiv.org/abs/2606.30598) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://sid2697.github.io/epic-contact/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Sid2697/HOPformer) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Sid2697/epic-contact)

- **HT-Bench** (2026-06-17) — Large-scale benchmark pairing egocentric vision with full-hand tactile sensing, comprising 10M RGB frames and 7.8M tactile frames across 226 tasks for tactile retrieval, inpainting, vision-to-touch synthesis, and multimodal prediction.
  [![arXiv](https://img.shields.io/badge/arXiv-2606.19161-b31b1b.svg)](https://arxiv.org/abs/2606.19161)

- **EventEgoHands** (2026-06-09) — 48 egocentric clips (~1.2 h, 129.6K frames) pairing RGB with synthetic event streams (synthesized from EgoHands via v2e) and 393K hand bounding boxes for RGB-event hand detection under motion blur and low light.
  [![arXiv](https://img.shields.io/badge/arXiv-2606.10790-b31b1b.svg)](https://arxiv.org/abs/2606.10790) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/SynthSyntax/EventEgoHands)

- **EgoTactile** (2026-06-08) — ~6 h (768 clips, 319K frames) of head- and neck-mounted egocentric video of 12 participants grasping 63 everyday objects with synchronized 162-taxel pressure-glove supervision and a bare-hand transfer subset for full-hand grasp pressure estimation; the dataset currently sits under an anonymous ICML-submission account.
  [![arXiv](https://img.shields.io/badge/arXiv-2606.09243-b31b1b.svg)](https://arxiv.org/abs/2606.09243) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egotactile.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Russell-Zeng/EgoTactile) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/icml-2026-submission/EgoTactile) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/HustleHard/EgoTactile)

- **DexGloveHOI** (2026-05-20) — 3.5 h / 100K+ synchronized egocentric vision-IMU samples with MoCap 3D hand-pose ground truth for dexterous hand-object interaction tracking; no official public data page was found.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.21714-b31b1b.svg)](https://arxiv.org/abs/2605.21714)

- **EgoTouch** (2026-05-13) — 1,891 bimanual hand-object interaction episodes across 208 manipulation tasks with synchronized egocentric and wrist RGB video, 3D hand pose, and dense tactile pressure maps.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.13083-b31b1b.svg)](https://arxiv.org/abs/2605.13083) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://jianyi2004.github.io/TouchAnything-Website/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Jianyi2004/TouchAnything) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/zhenyuxie-zhzh/EgoTouch_hdf5)

- **EgoEVHands** (2026-05-12) — 5,419 real-world stereo event-camera egocentric sequences with dense 2D/3D hand keypoints across 38 gesture classes; the official repository currently says code, models, and dataset links are to be uploaded.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.12297-b31b1b.svg)](https://arxiv.org/abs/2605.12297) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/ZJUWang01/EgoEV-HandPose)

- **EgoEMG** (2026-05-07) — 10+ h of synchronized bilateral EMG, IMU, egocentric RGB, external RGB-D, and mocap-derived hand pose across 41 participants and 60 gesture classes.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.05712-b31b1b.svg)](https://arxiv.org/abs/2605.05712) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/zhenqis123/EgoEMG)

- **HRDexDB** (2026-04-16) — 1.4K dexterous human and robotic hand grasping trials with synchronized multi-view video, egocentric video streams, tactile signals, and 3D motion.
  [![arXiv](https://img.shields.io/badge/arXiv-2604.14944-b31b1b.svg)](https://arxiv.org/abs/2604.14944) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/hahahataeyun/hrdexdb)

- **TouchMoment** (2026-04-14) — 4,021 egocentric videos with 8,456 annotated hand-object contact moments for frame-precise touch detection.
  [![arXiv](https://img.shields.io/badge/arXiv-2604.12343-b31b1b.svg)](https://arxiv.org/abs/2604.12343) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/bbvisual/hice)

- **SHOW3D** (2026-03-30) — In-the-wild ego-exo capture of hands interacting with objects, with 3D hand-object annotations from a marker-less multi-camera system.
  [![arXiv](https://img.shields.io/badge/arXiv-2603.28760-b31b1b.svg)](https://arxiv.org/abs/2603.28760) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://show3d-dataset.github.io) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/facebook/show3d-dataset)

- **FEEL** (2026-03-16) — Force-sync kitchen ego video; Physical action understanding.
  [![arXiv](https://img.shields.io/badge/arXiv-2603.15847-b31b1b.svg)](https://arxiv.org/abs/2603.15847)

- **Autelica Tabletop 3D Hands Sample** (2026) — Five desk tasks (box stacking, a laptop, plugging in a USB-C cable, a thumbscrew mount, drone battery packs), each about 15 s, filmed by a head camera and three fixed cameras, so it is not ego-only. Both hands are given as 21 joints each in one metric world frame, with a validity flag for each head-camera pose (98–100% of frames valid per clip) and a held-out-camera error per clip. Public sample under an evaluation licence, not an open licence; no paper.
  [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://autelica.com/sample/) [![Data](https://img.shields.io/badge/Data-Download-green.svg)](https://media.autelica.com/sample/hands/autelica_hands_sample.zip)

- **HA-Ego-1K** (2026) — ~24 h of privacy-redacted six-camera + IMU egocentric video (484 multi-view clips across 22 real-world work scenarios such as workshops, construction, and factories) captured with the head-worn Human Archive GSI Cap for dexterous-manipulation and long-horizon task research; gated access (CC BY-NC 4.0), no paper yet.
  [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://humanarchive.ai) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/humanarchive/HA-Ego-1K)

- **HOT3D** (2025-06) — Synchronized Project Aria and Quest 3 camera streams capture hands manipulating rigid objects. Motion-capture ground truth and scanned meshes support 3D hand tracking, model-based object pose, and lifting unknown in-hand objects into 3D.
  [![arXiv](https://img.shields.io/badge/arXiv-2411.19167-b31b1b.svg)](https://arxiv.org/abs/2411.19167) [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/CVPR2025/html/Banerjee_HOT3D_Hand_and_Object_Tracking_in_3D_from_Egocentric_Multi-View_CVPR_2025_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://facebookresearch.github.io/hot3d/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/facebookresearch/hot3d)

- **EgoSurgery-HTS** (2025-03-24)<a name="resource-egosurgery-hts"></a> — Pixel-level annotations identify individual hands, instrument instances, and which tools each hand manipulates in egocentric open-surgery video.
  [![arXiv](https://img.shields.io/badge/arXiv-2503.18755-b31b1b.svg)](https://arxiv.org/abs/2503.18755) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Fujiry0/EgoSurgery)

- **EgoSurgery-Tool** (2024-06-05)<a name="resource-egosurgery-tool"></a> — An extension of [EgoSurgery-Phase](#resource-egosurgery-phase) with bounding boxes for hands and 15 surgical tool categories in crowded, occluded scenes.
  [![arXiv](https://img.shields.io/badge/arXiv-2406.03095-b31b1b.svg)](https://arxiv.org/abs/2406.03095) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Fujiry0/EgoSurgery)

- **EgoObjects** (2023-10) — 9.2K+ videos; Detection, instance seg.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/ICCV2023/html/Zhu_EgoObjects_A_Large-Scale_Egocentric_Dataset_for_Fine-Grained_Object_Understanding_ICCV_2023_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://openaccess.thecvf.com/content/ICCV2023/html/Zhu_EgoObjects_A_Large-Scale_Egocentric_Dataset_for_Fine-Grained_Object_Understanding_ICCV_2023_paper.html) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/facebookresearch/EgoObjects)

- **ENIGMA-51** (2023-09-26) — 22 h industrial; Fine-grained behavior.
  [![arXiv](https://img.shields.io/badge/arXiv-2309.14809-b31b1b.svg)](https://arxiv.org/abs/2309.14809) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://fpv-iplab.github.io/ENIGMA-51/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/fpv-iplab/ENIGMA-51)

- **POV-Surgery** (2023-07-19) — ~88K frames, 53 seq. (synth.); Surgical hand–tool pose, segmentation.
  [![arXiv](https://img.shields.io/badge/arXiv-2307.10387-b31b1b.svg)](https://arxiv.org/abs/2307.10387) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://batfacewayne.github.io/POV_Surgery_io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/BatFaceWayne/POV_Surgery)

- **ARCTIC** (2023-06) — Egocentric and external views capture two hands manipulating articulated objects. Synchronized 3D meshes and dynamic contact annotations support consistent motion reconstruction and dense hand–object distance estimation.
  [![arXiv](https://img.shields.io/badge/arXiv-2204.13662-b31b1b.svg)](https://arxiv.org/abs/2204.13662) [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/CVPR2023/html/Fan_ARCTIC_A_Dataset_for_Dexterous_Bimanual_Hand-Object_Manipulation_CVPR_2023_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://arctic.is.tue.mpg.de/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/zc-alexfan/arctic)

- **AssemblyHands** (2023-06) — 3M egocentric hand images on top of Assembly101 for detailed 3D hand pose estimation during assembly.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/CVPR2023/html/Ohkawa_AssemblyHands_Towards_Egocentric_Activity_Understanding_via_3D_Hand_Pose_Estimation_CVPR_2023_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://openaccess.thecvf.com/content/CVPR2023/html/Ohkawa_AssemblyHands_Towards_Egocentric_Activity_Understanding_via_3D_Hand_Pose_Estimation_CVPR_2023_paper.html) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/facebookresearch/assemblyhands-toolkit)

- **VOST** (2023-06) — 713 videos; VOS, transforming objects.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/CVPR2023/html/Tokmakov_Breaking_the_Object_in_Video_Object_Segmentation_CVPR_2023_paper.html) [![arXiv](https://img.shields.io/badge/arXiv-2212.06200-b31b1b.svg)](https://arxiv.org/abs/2212.06200) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://www.vostdataset.org/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/TRI-ML/VOST)

- **Touch and Go** (2022-11-22) — 12K+ vis–tactile frames; Vision + touch.
  [![arXiv](https://img.shields.io/badge/arXiv-2211.12498-b31b1b.svg)](https://arxiv.org/abs/2211.12498) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://touch-and-go.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/fredfyyang/Touch-and-Go)

- **VISOR** (2022-09-26) — EPIC + masks / relations; Segmentation, HOI.
  [![arXiv](https://img.shields.io/badge/arXiv-2209.13064-b31b1b.svg)](https://arxiv.org/abs/2209.13064) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://epic-kitchens.github.io/VISOR) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/epic-kitchens/VISOR)

- **EgoHOS** (2022-08-07) — 11K+ images; Hand–object segmentation.
  [![arXiv](https://img.shields.io/badge/arXiv-2208.03826-b31b1b.svg)](https://arxiv.org/abs/2208.03826) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/owenzlz/EgoHOS)

- **H2O** (2021-10) — 100K+ frames; Two-hand interaction.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/ICCV2021/html/Kwon_H2O_Two_Hands_Manipulating_Objects_for_First_Person_Interaction_Recognition_ICCV_2021_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://openaccess.thecvf.com/content/ICCV2021/html/Kwon_H2O_Two_Hands_Manipulating_Objects_for_First_Person_Interaction_Recognition_ICCV_2021_paper.html) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/taeinkwon/h2odataset)

- **TREK-150** (2021-08-31) — 150 EPIC seq; Object tracking.
  [![arXiv](https://img.shields.io/badge/arXiv-2108.13665-b31b1b.svg)](https://arxiv.org/abs/2108.13665) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](http://machinelearning.uniud.it/datasets/trek150/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/matteo-dunnhofer/fpv-tracking-toolkit)

- **MECCANO** (2021-01) — ~55 h industrial; HOI, ego.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/WACV2021/html/Ragusa_The_MECCANO_Dataset_Understanding_Human-Object_Interactions_From_Egocentric_Videos_in_WACV_2021_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://iplab.dmi.unict.it/MECCANO/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/fpv-iplab/MECCANO)

- **EgoDexter** (2017-04-07) — ~3.2K frames, 4 seq; Hand tracking under occlusion.
  [![arXiv](https://img.shields.io/badge/arXiv-1704.02201-b31b1b.svg)](https://arxiv.org/abs/1704.02201) [![Project](https://img.shields.io/badge/Project-Link-blue.svg)](https://handtracker.mpi-inf.mpg.de/projects/OccludedHands/EgoDexter.htm)

- **EgoHands** (2015-12) — 4.8K labeled frames; Hand detection / boxes.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content_iccv_2015/html/Bambach_Lending_A_Hand_ICCV_2015_paper.html) [![Project](https://img.shields.io/badge/Project-Link-blue.svg)](http://vision.soic.indiana.edu/projects/egohands/)

- **BEOID** (2014) — 58 videos, 6 environments, 34 object interaction classes, ~30 fps. Object interactions in daily tasks.
  [![Paper](https://img.shields.io/badge/Paper-DOI-b31b1b.svg)](https://doi.org/10.5244/C.28.30) [![Data](https://img.shields.io/badge/Data-Link-blue.svg)](https://data.bris.ac.uk/data/dataset/o4hx7jnmfqt01lyzf2n4rchg6)

- **EDSH** (2013-06) — 2 videos (~5 min each), pixel-level hand segmentation, egocentric daily activities. Pixel-level hand segmentation.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content_cvpr_2013/html/Li_Pixel-Level_Hand_Detection_2013_CVPR_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](http://www.cs.cmu.edu/~kkitani/datasets/)

- **Handled Objects** (2009-06) — 11 object categories, multiple grasp sequences, RGB + depth from wearable camera. Grasped object recognition.
  [![Paper](https://img.shields.io/badge/Paper-DOI-b31b1b.svg)](https://doi.org/10.1109/CVPRW.2009.5204360)

*See also* · [Ego-Exo4D-HM](#resource-ego-exo4d-hm) (scene-aligned human mesh recovery) · [EgoHome](#resource-egohome) (per-hand actions and boxes)

### Benchmarks built on these datasets

| Benchmark | Capability | Primary data | Official link | Notes |
| --- | --- | --- | --- | --- |
| MT-HOI (2026-12-04) | Multimodal contact and manipulation-failure analysis | MT-HOI | [Paper](https://arxiv.org/abs/2612.07365) · [Site](https://gdwang08.github.io/mt-hoi/) | Motion–tactile interaction benchmark; paper/project entry |
| DexHLM (2026-11-26) | Tactile-grounded human–object interaction | DexHLM | [Paper](https://arxiv.org/abs/2611.35954) · [Site](https://dexhlm.github.io/) | The project describes synchronized motion, vision and touch. Data are forthcoming. |
| EgoContact (2026-10-29) | Intent-conditioned future contact prediction | EgoContact | [Paper](https://arxiv.org/abs/2610.39167) · [Site](https://egocontact.github.io/) | Physical contact prediction; code/data pending |
| EgoAIM / Gaze2HOI (2026-10-20) | Gaze-conditioned intention and interaction forecasting | EgoAIM / Gaze2HOI | [Paper](https://arxiv.org/abs/2610.27877) · [Site](https://gaze2hoi.github.io/) · [Code](https://github.com/gaze2hoi/Gaze2HOI) · [HF](https://huggingface.co/datasets/gaze2hoi/EgoAIM-Demo) | 11 demo examples available; full benchmark pending |
| TouchScale (2026-10-07) | Visual–tactile learning, contact-rich manipulation | TouchScale | [Paper](https://arxiv.org/abs/2610.10288) · [Site](https://touch-scale.github.io/) · [Code](https://github.com/phai-lab/touchscale) · [HF](https://huggingface.co/datasets/2077AIDataFoundation/TouchScale) | 100 h gated release; full 500 h release still unverified (Dec 7) |
| EEH-R / N-HOT3D extension (2026-09-15) | Event-based bimanual mesh reconstruction | EEH-R / N-HOT3D extension | [Official](https://ryhara.github.io/EventEgoHandsV2/) | Dataset+benchmark |
| EgoAffordance / VLAff (2026-08-05) | Visual, grasp, and trajectory affordance prediction | EgoAffordance | [Site](https://ojh6404.github.io/vlaff/) | Dataset+benchmark |
| ACE-Data-0 (2026-07-30) | Hierarchical signals-to-scenes-to-interactions evaluation | ACE-Data-0 | [Site](https://ace-data-engine.github.io/ACE-Data-0/) | Dataset+benchmark |
| EPIC-Contact / HOPformer (2026-06-29) | In-the-wild egocentric 3D hand-object pose and contact estimation | EPIC-Contact | [Site](https://sid2697.github.io/epic-contact/) | Dataset+benchmark |
| HT-Bench (2026-06-17) | Full-hand tactile representation learning with egocentric vision | HT-Bench | [Paper](https://arxiv.org/abs/2606.19161) | Dataset+benchmark |
| EventEgoHands (2026-06-09) | Multimodal RGB-event egocentric hand detection | EventEgoHands (from EgoHands) | [GitHub](https://github.com/SynthSyntax/EventEgoHands) | Dataset+benchmark |
| EgoTactile (2026-06-08) | Full-hand grasp pressure estimation from ego video | EgoTactile | [Site](https://egotactile.github.io/) · [Code](https://github.com/Russell-Zeng/EgoTactile) · [HF](https://huggingface.co/datasets/HustleHard/EgoTactile) | Dataset+benchmark |
| DexGloveHOI (2026-05-20) | Vision-IMU 3D hand tracking under HOI occlusion | DexGloveHOI | [Paper](https://arxiv.org/abs/2605.21714) | Dataset+benchmark |
| EgoTouch / TouchAnything (2026-05-13) | Vision-to-touch prediction for bimanual HOI | EgoTouch | [HF](https://huggingface.co/datasets/zhenyuxie-zhzh/EgoTouch_hdf5) | Dataset+benchmark |
| EgoEVHands (2026-05-12) | Stereo event 3D hand pose and gesture recognition | EgoEVHands | [GitHub](https://github.com/ZJUWang01/EgoEV-HandPose) | Dataset+benchmark |
| EggHand (2026-05-08) | Egocentric 3D hand pose forecasting | EgoExo4D | [Paper](https://arxiv.org/abs/2605.07642) | Method benchmark |
| EgoEMG (2026-05-07) | EMG-to-pose, vision-to-pose, and EMG+vision fusion | EgoEMG | [GitHub](https://github.com/zhenqis123/EgoEMG) | Dataset+benchmark |
| TouchMoment (2026-04-14) | Frame-precise hand-object contact moment detection | TouchMoment | [Paper](https://arxiv.org/abs/2604.12343) · [Code](https://github.com/bbvisual/hice) | Standalone |
| HOT3D (2025-06) | 3D hand tracking, 6-DoF object pose, and 3D lifting of in-hand objects | HOT3D | [Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Banerjee_HOT3D_Hand_and_Object_Tracking_in_3D_from_Egocentric_Multi-View_CVPR_2025_paper.html) · [Site](https://facebookresearch.github.io/hot3d/) · [Code](https://github.com/facebookresearch/hot3d) | Multi-view egocentric tracking evaluation |
| ARCTIC (2023-06) | Consistent hand–object motion reconstruction and interaction-field estimation | ARCTIC | [Paper](https://openaccess.thecvf.com/content/CVPR2023/html/Fan_ARCTIC_A_Dataset_for_Dexterous_Bimanual_Hand-Object_Manipulation_CVPR_2023_paper.html) · [Site](https://arctic.is.tue.mpg.de/) · [Code](https://github.com/zc-alexfan/arctic) | Egocentric and allocentric evaluation settings |
| AssemblyHands (2023-06) | Egocentric 3D hand pose | Assembly101 | [Site](https://assemblyhands.github.io/) | Standalone |
| VISOR (2022-09-26) | Video object segmentation, hand–object relations | EPIC-KITCHENS | [Site](https://epic-kitchens.github.io/VISOR) | Standalone |
| TREK-150 (2021-08-31) | Egocentric single-object tracking | EPIC-KITCHENS | [Site](http://machinelearning.uniud.it/datasets/trek150/) | Standalone |

<a name="spatial-understanding-physical-reasoning"></a>

## 🗺️ Spatial Understanding & Physical Reasoning

> Depth and 3D geometry, spatial relations, scene graphs, navigation constraints, reachability, and the physical consequences of actions.

### Datasets at a glance

| Name | Date | Scale | Key tasks | Paper | Link |
| --- | --- | --- | --- | --- | --- |
| ⭐ Ropedia Xperience 2 | 2026-11-12 | 1,500+ scenes / 131 h collection; 404 scenes released | Scene-aligned human activity and real-to-sim | [Paper](https://arxiv.org/abs/2611.17060) | [Site](https://ropedia.com/xperience/2-research) · [HF](https://huggingface.co/datasets/ropedia-ai/Ropedia-Xperience-2) |
| ⭐ ADT (Aria Digital Twin) | 2023-10 | 200 seq., 2 scenes | Egocentric 3D perception | [Paper](https://openaccess.thecvf.com/content/ICCV2023/html/Pan_Aria_Digital_Twin_A_New_Benchmark_Dataset_for_Egocentric_3D_ICCV_2023_paper.html) | [Site](https://www.projectaria.com/datasets/adt/) |
| Journey Dataset | 2026-12-08 | 103 h / 37K panoramas / 430 km | Long-range SLAM and geolocalization | [Paper](https://arxiv.org/abs/2612.12714) | [Site](https://journey.insait.ai/) |
| EgoLayout-Bench | 2026-12-05 | 1,584 scenes / 7,240 objects | 3D layout and object orientation | [Paper](https://arxiv.org/abs/2612.08858) | [Site](https://egolayout.github.io/) · [Code](https://github.com/egolayout/EgoLayout) · [HF](https://huggingface.co/datasets/yuew334/EgoLayout-Bench) |
| EIW / EgoNavFlow | 2026-12-04 | 16.5 h / 12 wayfinding task types | Multimodal human navigation forecasting | [Paper](https://arxiv.org/abs/2612.07645) | [Site](https://lin102.github.io/egonavflow/) |
| T4D-Bench / T4D training data | 2026-12-04 | 3,250 benchmark QA / ~600K training QA | Dynamic 4D spatial reasoning | [Paper](https://arxiv.org/abs/2612.07012) | [Site](https://allenyidan.github.io/T4D/) · [Repository](https://github.com/allenyidan/T4D) |
| MURIS-Bench / MURIS-Instruct | 2026-11-30 | 186,646 synthetic/scan-derived training examples | Visual-map localization, grounding, and planning | [Paper](https://arxiv.org/abs/2611.41423) | N/A |
| Retrace | 2026-11-30 | 153 ScanNet++ walkthroughs / 8,458 MCQs | Trajectory-level spatial reasoning | [Paper](https://arxiv.org/abs/2611.40471) | N/A |
| LAPSE | 2026-11-26 | 5 indoor scenes / paired illumination traversals | Continual indoor place recognition | [Paper](https://arxiv.org/abs/2611.35750) | N/A |
| FindEgo-1M / EgoRay | 2026-11-25 | 1.16M paired images / 12 wearer types | Cross-view wearer identification and localization | [Paper](https://arxiv.org/abs/2611.34489) | [Site](https://travor278.github.io/EgoRay/) · [Code](https://github.com/Travor278/EgoRay) · [HF](https://huggingface.co/datasets/Travor278/FindEgo-1M) |
| Clinical3D-Bench / Clinical3D-45K | 2026-11-24 | 373 layouts / 3,368 eval QA / 44,750 train QA | Clinical spatial reasoning | [Paper](https://arxiv.org/abs/2611.32094) | [Site](https://clinicalspace.github.io/clinical3d-bench/) · [HF](https://huggingface.co/datasets/clinicalspace/Clinical3D-Bench) |
| EgoDepth-Bench | 2026-11-23 | 941,233 timestamps / 1,155 recordings / 37 sites | Metric depth in egocentric manipulation | [Paper](https://arxiv.org/abs/2611.30734) | [Site](https://egodepth-bench.github.io/) · [Code](https://github.com/Chris004869/EgoDepth-Bench) · [HF](https://huggingface.co/datasets/genrobot2025/EgoDepth-Bench) |
| EgoPass-Bench | 2026-11-18 | 284 smart-glasses clips / 2,201 questions | Wearer-relative passage constraints | [Paper](https://arxiv.org/abs/2611.24995) | N/A |
| Spatial Foundry | 2026-11-12 | 5,280 furnished 3D scene configurations | Multiview geometry and persistent scene state | [Paper](https://arxiv.org/abs/2611.17318) | [Site](https://ranolabs.com/Blog/spatial-foundry) |
| TopoEgo Benchmark | 2026-11-11 | 24 clips / 4 change types | Object reconstruction through topology changes | [Paper](https://arxiv.org/abs/2611.16012) | [Site](https://topoego.github.io/) · [HF](https://huggingface.co/datasets/LeonardoVanni/TopoEgo-Benchmark) |
| HOLIWORLD-Data / HOLIWORLD-Bench | 2026-10-19 | ~100 captured scenes / ~80K training QA | World-grounded spatial and temporal understanding | [Paper](https://arxiv.org/abs/2610.26549) | [Site](https://ropedia.github.io/holi-world/) · [Repository](https://github.com/Ropedia/holi-world) |
| MuSTMM | 2026-10-15 | 31 simulated scenes / 24.91K train + 5.20K test episodes | Sound-triggered mobile manipulation | [Paper](https://arxiv.org/abs/2610.21429) | N/A |
| SAVED-Bench / FloorSAV | 2026-10-08 | 1,988 QA / 55 recordings / 9 tasks | Spatial audio-visual reasoning with dynamic agents | [Paper](https://arxiv.org/abs/2610.11310) | [Site](https://byulharang.github.io/FloorSAV/) · [Code](https://github.com/byulharang/FloorSAV) |
| EgoExo-Next | 2026-10-03 | 2,503 four-choice questions / 6 sources | Visual next-state and cross-view reasoning | [Paper](https://arxiv.org/abs/2610.04506) | [HF](https://huggingface.co/datasets/yutongli2024/EgoExo-Next) |
| SpatialMind-30K / SpatialMind-2K | 2026-10-02 | 30K training set / 2K benchmark | Metric spatial reasoning and future prediction | [Paper](https://arxiv.org/abs/2610.04139) | [Site](https://brack-wang.github.io/spatialmind/) |
| EgoGears | 2026-09-29 | 126 recordings / 39 routes / 2,054 questions | Cross-recording spatial and route reasoning | [Paper](https://arxiv.org/abs/2609.37938) | [HF](https://huggingface.co/datasets/lei-qi-233/EgoGears) |
| Ego-Exo4D-HM | 2026-09-24 | 4D human meshes over Ego-Exo4D captures | Dense human motion reconstruction | [Paper](https://arxiv.org/abs/2609.30187) | [Site](https://abhiram824.github.io/egoexo4d_human_meshes/) |
| BinoGen | 2026-09-17 | 20M+ annotated images in stereo videos | Synthetic binocular perception | [Paper](https://arxiv.org/abs/2609.19881) | N/A |
| SlugTrails | 2026-09-17 | 3 buildings / 6 floors / 22,089 m² | Floor-plan localization | [Paper](https://arxiv.org/abs/2609.19876) | [GitHub](https://github.com/Head-inthe-Cloud/SlugTrails) · [HF](https://huggingface.co/datasets/Head-inthe-Cloud/SlugTrails) |
| Bottle (HAP) | 2026-09-16 | Target-directed RGB-D manipulation | 6-DoF head-motion prediction | [Paper](https://arxiv.org/abs/2609.18548) | [Site](https://HAP-ego.github.io/HAP) · [Code](https://github.com/HAP-ego/HAP) |
| Coherent4D | 2026-09-08 | ~233K samples / 3 domains | Continuous 4D interaction forecasting | [Paper](https://arxiv.org/abs/2609.08636) | [Site](https://corrineqiu.github.io/from-where-to-how/) · [Code](https://github.com/CorrineQiu/from-where-to-how) |
| EE4D-JSM | 2026-09-01 | Aligned Ego-Exo4D subset | Joint scene and full-body reconstruction | [Paper](https://arxiv.org/abs/2609.01276) | [Site](https://ka1guan.github.io/RESELF/) · [Code](https://github.com/Ka1Guan/RESELF) |
| Ego-OSCAR-550h | 2026-08-08 | ~550 h/camera / 1,462 stereo sessions | Stereo-inertial ego pretraining, capture | [Paper](https://arxiv.org/abs/2608.08285) | [Code](https://github.com/fpv-labs/ego-oscar) · [HF](https://huggingface.co/datasets/fpvlabs/stereo-550) |
| GST-Bench / GST-Train | 2026-08-06 | 6,790 min synthetic video | Global spatial awareness from ego video | [Paper](https://arxiv.org/abs/2608.05747) | [Site](https://qwerirwq.github.io/GST-Bench/) · [Repository](https://github.com/qwerirwq/GST-Bench) · [HF](https://huggingface.co/datasets/qwerirwq/GST-Bench) |
| FloAff-Kitchen | 2026-07-27 | Cross-scene, multi-view kitchen benchmark | Navigation-to-manipulation affordance | [Paper](https://arxiv.org/abs/2607.24207) | [Site](https://csu-hero-lab.github.io/FloAff-Kitchen_Web/) · [Code](https://github.com/CSU-HERO-Lab/FloAff-Kitchen) · [HF](https://huggingface.co/datasets/Tttt91/FloAff-Kitchen) |
| EgoHTR | 2026-07-15 | 55 seq. / 150K+ frames / 7 scenes | 4D human-terrain reconstruction | [Paper](https://arxiv.org/abs/2607.13472) | [Site](https://egohtr.github.io/) · [HF](https://huggingface.co/datasets/leggedrobotics/egohtr) |
| SG-Ego | 2026-07-02 | 3.8M graphs / 7.3K Ego4D videos | Spatio-temporal scene graphs | [Paper](https://arxiv.org/abs/2607.02425) | [HF](https://huggingface.co/datasets/francescapistilli/sg-ego) · [Site](https://francescapistilli.github.io/GLEN) · [Code](https://github.com/francescapistilli/sg-ego) |
| Furhat Egocentric Dataset | 2026-06-02 | 20 seq. / ~25 min | Robot-ego face/body tracking, re-ID | [Paper](https://arxiv.org/abs/2606.03694) | N/A |
| OVO-S-Bench | 2026-06-02 | 348 videos / 1,680 Q / 30 task types | Streaming spatial intelligence QA | [Paper](https://arxiv.org/abs/2606.03890) | [Site](https://internlm.github.io/OVO-S-Bench/) · [Data](https://modelscope.cn/datasets/JoeLeelyf/OVO-S-Bench/) |
| AIST-Living | 2026-05-20 | Egocentric video + GT motion in scanned env. | Global pose, localization | [Paper](https://arxiv.org/abs/2605.20889) | [Site](https://deguchihiroyuki.github.io/Map-Mono-Ego-Project/) |
| EgoTraj | 2026-05-18 | 10.7 h / 1.15M frames | Egocentric trajectory prediction | [Paper](https://arxiv.org/abs/2605.19004) | [GitHub](https://github.com/yehiahmad/EgoTraj) · [Data](https://utexas.box.com/s/kszvh58csvk8duu3qywqxp05a9fhsvph) |
| EgoFun3D | 2026-04-13 | 271 egocentric videos | Interactive 3D objects, function templates | [Paper](https://arxiv.org/abs/2604.11038) | [Site](https://3dlg-hcvc.github.io/EgoFun3D/) · [Code](https://github.com/3dlg-hcvc/EgoFun3D) · [HF](https://huggingface.co/datasets/3dlg-hcvc/EgoFun3D) |
| PRISM | 2026-03-31 | 270K samples / 11.8M frames | Retail embodied VLM, spatial reasoning | [Paper](https://arxiv.org/abs/2603.29281) | [HF](https://huggingface.co/datasets/DreamVu/PRISM-100K) |
| Ego-1K | 2026-03-14 | ~1,000 videos / 12 synchronized cameras | Neural 3D/4D synthesis | [Paper](https://arxiv.org/abs/2603.13741) | [Hugging Face](https://huggingface.co/datasets/facebook/ego-1k) |
| EgoPoints | 2025-02 | Point tracks + synthetic | Tracking in ego video | [Paper](https://openaccess.thecvf.com/content/WACV2025/html/Darkhalil_EgoPoints_Advancing_Point_Tracking_for_Egocentric_Videos_WACV_2025_paper.html) · [arXiv](https://arxiv.org/abs/2412.04592) | [GitHub](https://github.com/AhmadDarKhalil/EgoPoints) |
| AEA | 2024-02-20 | 143 seq. / ~7.3 h | Everyday activities, Aria | [Paper](https://arxiv.org/abs/2402.13349) | [Site](https://www.projectaria.com/datasets/aea/) |
| Epic-Sounding-Object | 2023-06 | 3.2K short clips | Audio-visual localization | [Paper](https://openaccess.thecvf.com/content/CVPR2023/html/Huang_Egocentric_Audio-Visual_Object_Localization_CVPR_2023_paper.html) | [GitHub](https://github.com/WikiChao/Ego-AV-Loc) |
| PVSG | 2023-06 | 400 vids, ~150K frames | Panoptic video scene graph (ego + third-person) | [Paper](https://openaccess.thecvf.com/content/CVPR2023/html/Yang_Panoptic_Video_Scene_Graph_Generation_CVPR_2023_paper.html) | [Site](https://jingkang50.github.io/PVSG/) |
| EgoPAT3D | 2022-06 | 1M+ frames RGB-D | 3D action target prediction | [Paper](https://openaccess.thecvf.com/content/CVPR2022/html/Li_Egocentric_Prediction_of_Action_Target_in_3D_CVPR_2022_paper.html) | [Site](https://ai4ce.github.io/EgoPAT3D/) |
| EgoBody | 2022 | 125 seq. / multi-view | Body pose, interaction | [Paper](https://arxiv.org/abs/2112.07642) | [Site](https://egobody.ethz.ch/) |
| You2Me | 2020-06 | 14 seq., chest-mounted GoPro | Body pose via ego–exo interaction | [Paper](https://openaccess.thecvf.com/content_CVPR_2020/html/Ng_You2Me_Inferring_Body_Pose_in_Egocentric_Video_via_First_and_CVPR_2020_paper.html) | [GitHub](https://github.com/facebookresearch/you2me) |
| EGO-CH | 2020-02-03 | 27+ h / 70 participants / 26 environments | Visitor behavior and points of interest | [Paper](https://arxiv.org/abs/2002.00899) | [Site](https://iplab.dmi.unict.it/legacy/EGO-CH/) |
| IU ShareView | 2018-09 | 9 paired ego video sets | Person seg / ID across synchronized wearers | [Paper](https://openaccess.thecvf.com/content_ECCV_2018/html/Mingze_Xu_Joint_Person_Segmentation_ECCV_2018_paper.html) | [Site](http://vision.soic.indiana.edu/firstthird-eccv2018/) |
| EgoCart | 2018 | Retail RGB-D, 9 videos | Indoor / cart localization | [Paper](https://doi.org/10.1109/TCSVT.2019.2941040) | [Site](https://iplab.dmi.unict.it/EgocentricShoppingCartLocalization/) |

### Entries

- [⭐️] **Ropedia Xperience 2** (2026-11-12) — Scans align 3D environments with egocentric motion capture and semantic annotations. The current expanded repository indexes 404 scenes, 419 mapping captures, and 1,033 motion-capture recordings, distinct from the paper’s 1,500+ scenes and 4,000+ recordings.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.17060-b31b1b.svg)](https://arxiv.org/abs/2611.17060) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ropedia.com/xperience/2-research) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/ropedia-ai/Ropedia-Xperience-2)

- [⭐️] **ADT (Aria Digital Twin)** (2023-10)<a name="resource-adt"></a> — 200 seq., 2 scenes; Egocentric 3D perception.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/ICCV2023/html/Pan_Aria_Digital_Twin_A_New_Benchmark_Dataset_for_Egocentric_3D_ICCV_2023_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://www.projectaria.com/datasets/adt/) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/projectaria/aria-digital-twin)

- **Journey Dataset** (2026-12-08)<a name="resource-journey"></a> — A single walk through urban and natural terrain pairs first-person video with synchronized 360° panoramas and a GPS track. The route supports localization, mapping and video generation along unseen paths. The project lists anonymized data and code as forthcoming.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.12714-b31b1b.svg)](https://arxiv.org/abs/2612.12714) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://journey.insait.ai/)

- **EgoLayout-Bench** (2026-12-05)<a name="resource-egolayout-bench"></a> — Models recover object positions and headings in a shared coordinate frame from two or three egocentric RGB images per scene. The image and annotation package requires approval. The authors provide tools for annotation, benchmark construction and evaluation.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.08858-b31b1b.svg)](https://arxiv.org/abs/2612.08858) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egolayout.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/egolayout/EgoLayout) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/yuew334/EgoLayout-Bench)

- **EIW / EgoNavFlow** (2026-12-04) — Egocentric Indoor Wayfinding pairs video, gaze and head motion during familiar routes and self-directed searches for rooms or objects. EgoNavFlow forecasts possible future paths from these observations. The project lists code and data as forthcoming.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.07645-b31b1b.svg)](https://arxiv.org/abs/2612.07645) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://lin102.github.io/egonavflow/)

- **T4D-Bench / T4D training data** (2026-12-04) — Ten tasks span six dimensions of temporal spatial reasoning, including moving objects, observers, and paired ego/allocentric transformations. Native geometry grounds answers across outdoor and egocentric sources. The public repository currently documents the benchmark; the dataset link remains marked TBD.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.07012-b31b1b.svg)](https://arxiv.org/abs/2612.07012) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://allenyidan.github.io/T4D/) [Repository](https://github.com/allenyidan/T4D)

- **MURIS-Bench / MURIS-Instruct** (2026-11-30) — Continuous-coordinate tasks assess ego-to-map localization, spatial language grounding, and route planning. Geometrically verified map supervision combines synthetic and scanned indoor environments for metric spatial reasoning; public downloads were not verified.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.41423-b31b1b.svg)](https://arxiv.org/abs/2611.41423)

- **Retrace** (2026-11-30) — Human-reviewed place identities, visit order, and observed transitions form a shared reference trace across seven tasks. Evaluates intermediate place/routing/revisit predictions alongside final answers, with a scene-disjoint test split.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.40471-b31b1b.svg)](https://arxiv.org/abs/2611.40471)

- **LAPSE** (2026-11-26) — Quadruped egocentric recordings include light/dark traversals in four scenes and a light-only corridor. Poses are relocalized to prior LiDAR maps, supporting scene/illumination generalization and continual place recognition. Dataset and evaluation code are announced for release.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.35750-b31b1b.svg)](https://arxiv.org/abs/2611.35750)

- **FindEgo-1M / EgoRay** (2026-11-25) — Real and simulated synchronized ego/exo pairs cover humans, robots, vehicles, animals, and drones across 17 domains and 111 test settings. Supports wearer segmentation, absence prediction, and mutual camera localization. Author code and a gated dataset repository are available.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.34489-b31b1b.svg)](https://arxiv.org/abs/2611.34489) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://travor278.github.io/EgoRay/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Travor278/EgoRay) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Travor278/FindEgo-1M)

- **Clinical3D-Bench / Clinical3D-45K** (2026-11-24) — Synthetic hospital-room walkthroughs test equipment identity, patient-relative frames, routing, and clearances across eight question types. The released evaluation package contains 569 short videos with scene-derived answers; paired states probe response to changed geometry.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.32094-b31b1b.svg)](https://arxiv.org/abs/2611.32094) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://clinicalspace.github.io/clinical3d-bench/) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/clinicalspace/Clinical3D-Bench)

- **EgoDepth-Bench** (2026-11-23) — Six calibrated head-mounted RGB views paired with fisheye reference depth and validity masks support environment-held-out metric-depth evaluation. Public shards, a starter archive, evaluator, baseline runners, and training recipe are provided.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.30734-b31b1b.svg)](https://arxiv.org/abs/2611.30734) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egodepth-bench.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Chris004869/EgoDepth-Bench) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/genrobot2025/EgoDepth-Bench)

- **EgoPass-Bench** (2026-11-18) — Ray-Ban Meta Gen 2 recordings support five tasks spanning object motion, interaction judgments, and discovery of entities that affect passage without a supplied target. Evaluates the link between perceived motion and action-relevant spatial constraints.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.24995-b31b1b.svg)](https://arxiv.org/abs/2611.24995)

- **Spatial Foundry** (2026-11-12) — Editable residential scenes align floor plans, perspective/panoramic RGB, metric depth, point clouds, meshes, 3D boxes, and camera trajectories with video. Supports controlled viewpoint and object-state changes; the project offers video and point-cloud previews. Synthetic, multiview resource rather than ego-only recordings.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.17318-b31b1b.svg)](https://arxiv.org/abs/2611.17318) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ranolabs.com/Blog/spatial-foundry)

- **TopoEgo Benchmark** (2026-11-11) — The benchmark tracks objects as they split, merge, open or close. Each change type has three clips from EPIC-KITCHENS-100 and three from Ego4D. The release includes annotations and a script that rebuilds frames from the original licensed videos.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.16012-b31b1b.svg)](https://arxiv.org/abs/2611.16012) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://topoego.github.io/) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/LeonardoVanni/TopoEgo-Benchmark)

- **HOLIWORLD-Data / HOLIWORLD-Bench** (2026-10-19) — Automatically constructed world records connect scene structure, object states, interaction histories, and supporting observations. Independent human annotations on held-out recordings evaluate spatial/temporal understanding. Dataset and model release remain pending; the current repository is informational.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.26549-b31b1b.svg)](https://arxiv.org/abs/2610.26549) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ropedia.github.io/holi-world/) [Repository](https://github.com/Ropedia/holi-world)

- **MuSTMM** (2026-10-15) — HSSD-derived interactive scenes with 14.36M precomputed binaural room impulse responses, supporting single- and multi-event sound-triggered tasks across varied layouts. Training and test episodes span 23 and eight held-out scenes; code and data are promised upon acceptance.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.21429-b31b1b.svg)](https://arxiv.org/abs/2610.21429)

- **SAVED-Bench / FloorSAV** (2026-10-08) — AEA-derived benchmark covering cross-agent viewpoint transformations, semantic regions, and path reasoning, introduced with FloorSAV. Questions, answers, task generators, and reported results are public; source data are obtained separately and the remaining framework/inference code is forthcoming.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.11310-b31b1b.svg)](https://arxiv.org/abs/2610.11310) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://byulharang.github.io/FloorSAV/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/byulharang/FloorSAV)

- **EgoExo-Next** (2026-10-03) — Human-curated questions derived from ego and ego–exo video sources, with released observation frames, image options, and answer annotations. Four subtasks cover ego/exo next-state prediction, bidirectional view matching, and composed ego-to-exo future-state reasoning.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.04506-b31b1b.svg)](https://arxiv.org/abs/2610.04506) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/yutongli2024/EgoExo-Next)

- **SpatialMind-30K / SpatialMind-2K** (2026-10-02) — Geometry-grounded QA and state supervision from driving and everyday egocentric scenes. Eight tasks span current spatial state, observed dynamics, and future distances, directions, and relations. The project page marks code and data as coming soon.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.04139-b31b1b.svg)](https://arxiv.org/abs/2610.04139) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://brack-wang.github.io/spatialmind/)

- **EgoGears** (2026-09-29) — Repeated outdoor traversals under varied speed and lighting support 567 single-video and 1,487 multi-video questions, including 531 requiring alignment across independent recordings. Tests observation identity, evidence correspondence, and ordered route relationships.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.37938-b31b1b.svg)](https://arxiv.org/abs/2609.37938) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/lei-qi-233/EgoGears) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/lei-qi-233/EgoGears)

- **Ego-Exo4D-HM** (2026-09-24)<a name="resource-ego-exo4d-hm"></a> — Dense 4D human-motion reconstructions derived from synchronized ego/exo captures in Ego-Exo4D, accompanied by a reconstruction pipeline. Precomputed per-take reconstructions are available on Hugging Face, with installation, download, data-format, and rendering documentation.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.30187-b31b1b.svg)](https://arxiv.org/abs/2609.30187) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://abhiram824.github.io/egoexo4d_human_meshes/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Abhiram824/egoexo4d_human_meshes) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Ego-Exo4D-HM/npz-datasets)

- **BinoGen** (2026-09-17) — Procedurally generated, synchronized egocentric binocular videos with depth, flow, normals, semantic labels, object coordinates, and camera poses. Configurable human- and mouse-inspired observers support embodiment-controlled perception studies.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.19881-b31b1b.svg)](https://arxiv.org/abs/2609.19881)

- **SlugTrails** (2026-09-17) — 30 Hz Aria recordings aligned to semantic CAD floor plans using laser-surveyed anchors. Protocols cover walking single frames, stationary multi-view sweeps, and walking streams with odometry. Version 1.0 is released on Hugging Face with anonymized RGB, Aria MPS trajectories, floor-plan-aligned ground truth, CAD maps, and official evaluation/finetuning splits; the repository provides supporting tools.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.19876-b31b1b.svg)](https://arxiv.org/abs/2609.19876) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Head-inthe-Cloud/SlugTrails) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Head-inthe-Cloud/SlugTrails)

- **Bottle (HAP)** (2026-09-16) — Egocentric object-manipulation sequences with coordinated head and hand motion and changing target visibility, introduced by HAP to evaluate intention- and occlusion-aware head-motion forecasting.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.18548-b31b1b.svg)](https://arxiv.org/abs/2609.18548) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://HAP-ego.github.io/HAP) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/HAP-ego/HAP)

- **Coherent4D** (2026-09-08) — Time-aligned sequences of future 3D interaction locations and full-body poses in a shared coordinate system, with continuous-space evaluation for joint interaction-location and motion forecasting. The released 233,828 samples contain annotations; source videos are obtained separately.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.08636-b31b1b.svg)](https://arxiv.org/abs/2609.08636) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://corrineqiu.github.io/from-where-to-how/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/CorrineQiu/from-where-to-how) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Qiu0710/Coherent4D)

- **EE4D-JSM** (2026-09-01) — RESELF aligns egocentric video, sparse metric scene geometry, camera trajectories, and full-body motion annotations from Ego-Exo4D for joint reconstruction in a shared coordinate frame. The paper announces code, models, and dataset release.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.01276-b31b1b.svg)](https://arxiv.org/abs/2609.01276) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ka1guan.github.io/RESELF/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Ka1Guan/RESELF)

- **Ego-OSCAR-550h** (2026-08-08) — ~550 h per camera (1,462 stereo sessions) of calibrated everyday egocentric video with synchronized IMU, dense action captions, and 3D hand reconstructions. Capture firmware/software is public; dataset access requires accepting the Hugging Face conditions.
  [![arXiv](https://img.shields.io/badge/arXiv-2608.08285-b31b1b.svg)](https://arxiv.org/abs/2608.08285) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/fpv-labs/ego-oscar) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/fpvlabs/stereo-550)

- **GST-Bench / GST-Train** (2026-08-06) — Human-verified global-spatial-temporal questions derived from 6,790 minutes of synthetic first-person exploration, requiring novel-view inference and mapping ego observations onto global top-down scenes, plus a companion training set. The evaluation dataset is released with 12 task JSON files, images, and videos, and the repository includes inference/evaluation tooling. The separate GST-Train release was not verified.
  [![arXiv](https://img.shields.io/badge/arXiv-2608.05747-b31b1b.svg)](https://arxiv.org/abs/2608.05747) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://qwerirwq.github.io/GST-Bench/) [Repository](https://github.com/qwerirwq/GST-Bench) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/qwerirwq/GST-Bench)

- **FloAff-Kitchen** (2026-07-27) — Cross-scene, multi-view benchmark for predicting where a mobile robot should stand to execute downstream manipulation, spanning varied skills, layouts, furniture styles, and egocentric viewpoints.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.24207-b31b1b.svg)](https://arxiv.org/abs/2607.24207) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://csu-hero-lab.github.io/FloAff-Kitchen_Web/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/CSU-HERO-Lab/FloAff-Kitchen) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Tttt91/FloAff-Kitchen)

- **EgoHTR** (2026-07-15) — 55 scene-aligned 4D human-terrain traversal sequences (150K+ frames across seven challenging scenes) with ego/exo Aria video, SLAM, IMU, 3D scans, and parametrized human motion for analysis, synthesis, and humanoid locomotion transfer.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.13472-b31b1b.svg)](https://arxiv.org/abs/2607.13472) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egohtr.github.io/) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/leggedrobotics/egohtr)

- **SG-Ego** (2026-07-02) — Large-scale spatio-temporal scene-graph annotations extending Ego4D: SG-Ego-Align provides ~3.8M graphs from 7,297 videos, while SG-Ego-Edit adds action-conditioned graph-edit forecasting samples for A-GEF.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.02425-b31b1b.svg)](https://arxiv.org/abs/2607.02425) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://francescapistilli.github.io/GLEN/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/francescapistilli/glen) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/francescapistilli/sg-ego) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/francescapistilli/sg-ego)

- **Furhat Egocentric Dataset** (2026-06-02) — 20 sequences (~25 min) of close-range multi-party interactions captured from a Furhat social robot's egocentric camera with amodal face/body boxes and consistent identities for multi-person tracking and re-identification in HRI; available on request under a Data Usage Agreement.
  [![arXiv](https://img.shields.io/badge/arXiv-2606.03694-b31b1b.svg)](https://arxiv.org/abs/2606.03694)

- **OVO-S-Bench** (2026-06-02) — 1,680 fully human-annotated questions over 348 continuous egocentric streams (indoor walkthroughs, daily activities, outdoor tours, and driving from nine sources) spanning 30 task types across four hierarchical levels, from instantaneous perception to allocentric mapping, for streaming spatial intelligence in multimodal LLMs. The official ModelScope release provides the annotations parquet and source videos.
  [![arXiv](https://img.shields.io/badge/arXiv-2606.03890-b31b1b.svg)](https://arxiv.org/abs/2606.03890) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://internlm.github.io/OVO-S-Bench/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/InternLM/OVO-S-Bench) [Data](https://modelscope.cn/datasets/JoeLeelyf/OVO-S-Bench/)

- **AIST-Living** (2026-05-20) — Dataset introduced with Map-Mono-Ego that pairs monocular egocentric video with ground-truth human motion in a pre-scanned 3D environment for globally consistent pose estimation.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.20889-b31b1b.svg)](https://arxiv.org/abs/2605.20889) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://deguchihiroyuki.github.io/Map-Mono-Ego-Project/)

- **EgoTraj** (2026-05-18) — 10.7 h / 1.15M frames of Meta Quest Pro egocentric urban navigation with synchronized RGB, 6DoF head pose, gaze, and scene annotations. The official UT Box download provides data in five video archives, and the repository includes the EgoViz inspection tool.
  [![arXiv](https://img.shields.io/badge/arXiv-2605.19004-b31b1b.svg)](https://arxiv.org/abs/2605.19004) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/yehiahmad/EgoTraj) [Data](https://utexas.box.com/s/kszvh58csvk8duu3qywqxp05a9fhsvph)

- **EgoFun3D** (2026-04-13) — 271 egocentric interaction videos with paired 3D geometry, 2D/3D segmentation, articulation labels, and function-template annotations.
  [![arXiv](https://img.shields.io/badge/arXiv-2604.11038-b31b1b.svg)](https://arxiv.org/abs/2604.11038) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://3dlg-hcvc.github.io/EgoFun3D/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/3dlg-hcvc/EgoFun3D) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/3dlg-hcvc/EgoFun3D)

- **PRISM** (2026-03-31) — 270K-sample multi-view retail video SFT corpus with egocentric, exocentric, and 360-degree views for embodied VLM spatial, physical, and action reasoning.
  [![arXiv](https://img.shields.io/badge/arXiv-2603.29281-b31b1b.svg)](https://arxiv.org/abs/2603.29281) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://dreamvu.ai/prism/) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/DreamVu/PRISM-100K)

- **Ego-1K** (2026-03-14)<a name="resource-ego-1k"></a> — Nearly 1,000 short egocentric videos captured by 12 synchronized cameras around a wearable VR headset, emphasizing hand motions and hand–object interactions for dynamic scene reconstruction and 3D/4D novel-view synthesis.
  [![arXiv](https://img.shields.io/badge/arXiv-2603.13741-b31b1b.svg)](https://arxiv.org/abs/2603.13741) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/facebook/ego-1k)

- **EgoPoints** (2025-02) — Point tracks + synthetic; Tracking in ego video.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/WACV2025/html/Darkhalil_EgoPoints_Advancing_Point_Tracking_for_Egocentric_Videos_WACV_2025_paper.html) [![arXiv](https://img.shields.io/badge/arXiv-2412.04592-b31b1b.svg)](https://arxiv.org/abs/2412.04592) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/AhmadDarKhalil/EgoPoints)

- **AEA** (2024-02-20) — 143 seq. / ~7.3 h; Everyday activities, Aria.
  [![arXiv](https://img.shields.io/badge/arXiv-2402.13349-b31b1b.svg)](https://arxiv.org/abs/2402.13349) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://www.projectaria.com/datasets/aea/) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/projectaria/aria-everyday-activities)

- **Epic-Sounding-Object** (2023-06) — 3.2K short clips; Audio-visual localization.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/CVPR2023/html/Huang_Egocentric_Audio-Visual_Object_Localization_CVPR_2023_paper.html) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/WikiChao/Ego-AV-Loc)

- **PVSG** (2023-06) — 400 vids, ~150K frames; Panoptic video scene graph (ego + third-person).
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/CVPR2023/html/Yang_Panoptic_Video_Scene_Graph_Generation_CVPR_2023_paper.html) [![arXiv](https://img.shields.io/badge/arXiv-2311.17058-b31b1b.svg)](https://arxiv.org/abs/2311.17058) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://jingkang50.github.io/PVSG/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/LilyDaytoy/OpenPVSG)

- **EgoPAT3D** (2022-06) — 1M+ frames RGB-D; 3D action target prediction.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content/CVPR2022/html/Li_Egocentric_Prediction_of_Action_Target_in_3D_CVPR_2022_paper.html) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://openaccess.thecvf.com/content/CVPR2022/html/Li_Egocentric_Prediction_of_Action_Target_in_3D_CVPR_2022_paper.html) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/ai4ce/EgoPAT3D)

- **EgoBody** (2022) — 125 seq. / multi-view; Body pose, interaction.
  [![arXiv](https://img.shields.io/badge/arXiv-2112.07642-b31b1b.svg)](https://arxiv.org/abs/2112.07642) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egobody.ethz.ch/)

- **You2Me** (2020-06) — 14 seq., chest-mounted GoPro; Body pose via ego–exo interaction.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content_CVPR_2020/html/Ng_You2Me_Inferring_Body_Pose_in_Egocentric_Video_via_First_and_CVPR_2020_paper.html) [![arXiv](https://img.shields.io/badge/arXiv-1904.09882-b31b1b.svg)](https://arxiv.org/abs/1904.09882) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/facebookresearch/you2me)

- **EGO-CH** (2020-02-03) — Temporal labels track each visitor’s location and what they look at across 26 environments. Bounding boxes cover over 200 points of interest at cultural sites. The project links the videos, annotations and baselines.
  [![arXiv](https://img.shields.io/badge/arXiv-2002.00899-b31b1b.svg)](https://arxiv.org/abs/2002.00899) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://iplab.dmi.unict.it/legacy/EGO-CH/)

- **IU ShareView** (2018-09) — 9 paired ego video sets; Person seg / ID across synchronized wearers.
  [![Paper](https://img.shields.io/badge/Paper-Link-b31b1b.svg)](https://openaccess.thecvf.com/content_ECCV_2018/html/Mingze_Xu_Joint_Person_Segmentation_ECCV_2018_paper.html) [![arXiv](https://img.shields.io/badge/arXiv-1803.11217-b31b1b.svg)](https://arxiv.org/abs/1803.11217) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](http://vision.soic.indiana.edu/firstthird-eccv2018/)

- **EgoCart** (2018) — Retail RGB-D, 9 videos; Indoor / cart localization.
  [![Paper](https://img.shields.io/badge/Paper-DOI-b31b1b.svg)](https://doi.org/10.1109/TCSVT.2019.2941040) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://iplab.dmi.unict.it/EgocentricShoppingCartLocalization/)

*See also* · [Ego-SpaCR / SpaC-MEM](#resource-ego-spacr) (spatial memory) · [Beyond3D](#resource-beyond3d) (out-of-sight object states) · [Nymeria](#resource-nymeria) (scene-aligned full-body motion) · [Ego-Exo4D](#resource-ego-exo4d) (multiview capture) · [CoWorld](#resource-coworld) (synchronized multi-agent views)

*Related reading* · [Ego–exo collaborative vision](#survey-ego-exo-vision)

### Benchmarks built on these datasets

| Benchmark | Capability | Primary data | Official link | Notes |
| --- | --- | --- | --- | --- |
| ⭐ ADT (Aria Digital Twin) (2023-10) | Egocentric 3D machine perception | ADT | [Aria](https://www.projectaria.com/datasets/adt/) | Dataset+benchmark |
| EgoLayout-Bench (2026-12-05) | Object position and heading from sparse views | EgoLayout-Bench | [Paper](https://arxiv.org/abs/2612.08858) · [Site](https://egolayout.github.io/) · [Code](https://github.com/egolayout/EgoLayout) · [HF](https://huggingface.co/datasets/yuew334/EgoLayout-Bench) | Two or three egocentric images per scene. Evaluation code is public and data require approval. |
| EgoConseq-Bench (2026-12-04) | Collision, direction, distance, and future-view prediction | 4,999 seen / 2,000 unseen questions | [Official](https://huggingface.co/datasets/syp115/EgoConseq-Bench) | Eight tasks from an initial ego observation and specified motion |
| EIW / EgoNavFlow (2026-12-04) | Multimodal human navigation forecasting | EIW / EgoNavFlow | [Paper](https://arxiv.org/abs/2612.07645) · [Site](https://lin102.github.io/egonavflow/) | The project describes 12 task types. Code and data are forthcoming. |
| T4D-Bench / T4D training data (2026-12-04) | Dynamic 4D spatial reasoning | T4D-Bench / T4D training data | [Paper](https://arxiv.org/abs/2612.07012) · [Site](https://allenyidan.github.io/T4D/) · [Repository](https://github.com/allenyidan/T4D) | Mixed outdoor/ego sources; benchmark download pending |
| MEANDER-bench / MEANDER-data (2026-12-01) | Cross-view 3D trajectory understanding | 12K QA / 120K labeled videos | [Paper](https://arxiv.org/abs/2612.02737) | Synthetic + real Ego-Exo4D; code/data announced |
| MURIS-Bench / MURIS-Instruct (2026-11-30) | Visual-map localization, grounding, and planning | MURIS-Bench / MURIS-Instruct | [Paper](https://arxiv.org/abs/2611.41423) | Map-centric mixed-source resource; paper entry |
| Retrace (2026-11-30) | Trajectory-level spatial reasoning | Retrace | [Paper](https://arxiv.org/abs/2611.40471) | ScanNet++-derived walkthrough benchmark |
| RPX (Robot Perception X) (2026-11-27) | Perception robustness across scene phases | 100 scenes / 6 tasks / ego + RGB-D views | [Paper](https://arxiv.org/abs/2611.38184) · [Site](https://irvlutd.github.io/RPX) · [Code](https://github.com/IRVLUTD/RPX) · [HF](https://huggingface.co/datasets/IRVLUTD/RPX) | Before/during/after manipulation; dataset and toolkit public |
| SpatialToM (2026-11-27) | Perspective, belief, and collaborative action reasoning | 1,172 questions / 14 task types in VirtualHome | [Paper](https://arxiv.org/abs/2611.36849) · [Site](https://spatialtom-bench.github.io/) | Synthetic multi-agent benchmark; code/data pending |
| LAPSE (2026-11-26) | Continual indoor place recognition | LAPSE | [Paper](https://arxiv.org/abs/2611.35750) | Robot-egocentric dataset; release announced |
| FindEgo-1M / EgoRay (2026-11-25) | Cross-view wearer identification and localization | FindEgo-1M / EgoRay | [Paper](https://arxiv.org/abs/2611.34489) · [Site](https://travor278.github.io/EgoRay/) · [Code](https://github.com/Travor278/EgoRay) · [HF](https://huggingface.co/datasets/Travor278/FindEgo-1M) | Paired-image ego/exo extension; gated data |
| QK-Bench (2026-11-25) | Quantitative kinematic reasoning | 379 videos / 2,341 QA / 17 tasks | [Paper](https://arxiv.org/abs/2611.33991) | Object, camera-motion, and multi-object relations; mixed-video extension |
| Clinical3D-Bench / Clinical3D-45K (2026-11-24) | Clinical spatial reasoning | Clinical3D-Bench / Clinical3D-45K | [Paper](https://arxiv.org/abs/2611.32094) · [Site](https://clinicalspace.github.io/clinical3d-bench/) · [HF](https://huggingface.co/datasets/clinicalspace/Clinical3D-Bench) | Synthetic hospital walkthrough evaluation released |
| EgoDepth-Bench (2026-11-23) | Metric depth in egocentric manipulation | EgoDepth-Bench | [Paper](https://arxiv.org/abs/2611.30734) · [Site](https://egodepth-bench.github.io/) · [Code](https://github.com/Chris004869/EgoDepth-Bench) · [HF](https://huggingface.co/datasets/genrobot2025/EgoDepth-Bench) | Calibrated multiview RGB/depth release |
| EgoPass-Bench (2026-11-18) | Wearer-relative passage constraints | EgoPass-Bench | [Paper](https://arxiv.org/abs/2611.24995) | Paper-described real-world passage benchmark |
| TopoEgo Benchmark (2026-11-11) | 4D reconstruction under topology changes | EPIC-KITCHENS-100 and Ego4D | [Paper](https://arxiv.org/abs/2611.16012) · [Site](https://topoego.github.io/) · [HF](https://huggingface.co/datasets/LeonardoVanni/TopoEgo-Benchmark) | 24 clips covering splits, merges, opening and closing. Rebuild frames from the source videos. |
| HabitatGS-LN / ScaleNav (2026-10-19) | Language-conditioned local navigation | 157 episodes / 45 held-out InteriorGS scenes | [Paper](https://arxiv.org/abs/2610.25690) · [Site](https://zju3dv.github.io/ScaleNav/) · [Code](https://github.com/MachEmbodied/ScaleNav) | Photorealistic simulation benchmark |
| HOLIWORLD-Data / HOLIWORLD-Bench (2026-10-19) | World-grounded spatial and temporal understanding | HOLIWORLD-Data / HOLIWORLD-Bench | [Paper](https://arxiv.org/abs/2610.26549) · [Site](https://ropedia.github.io/holi-world/) · [Repository](https://github.com/Ropedia/holi-world) | Dataset/model announced; informational repository |
| EgoShift (2026-10-17) | Spatial updating under known camera turns | 12,786 held-out items across 3 tasks | [Site](https://utsa-virlab.github.io/EgoShift/) · [Code](https://github.com/UTSA-VIRLab/EgoShift) · [HF](https://huggingface.co/datasets/utsavirlab/EgoShift) | Simulated image/view pairs with an action-only shortcut ceiling |
| HLR-AVSceneQA (2026-10-15) | Hear–localize–reason spatial audio-visual understanding | 175,061 train / 21,808 test QA over 145/36 scenes | [Paper](https://arxiv.org/abs/2610.21588) · [Site](https://hlrllm.github.io/) | Synthetic egocentric RGB observations + binaural audio; image/audio benchmark |
| MuSTMM (2026-10-15) | Sound-triggered mobile manipulation | MuSTMM | [Paper](https://arxiv.org/abs/2610.21429) | Synthetic robot-egocentric resource; release pending |
| NavAble (2026-10-14) | Accessibility-critical object recognition and segmentation | 41K curated + 8K captured images / 452K synthetic frames | [Paper](https://arxiv.org/abs/2610.19330) · [HF](https://huggingface.co/datasets/NavAble/NeurIPS_2026_BLV) | 11 classes; mixed-view image dataset evaluated on assistive robot views |
| SAVED-Bench / FloorSAV (2026-10-08) | Spatial audio-visual reasoning with dynamic agents | Aria Everyday Activities (AEA) | [Paper](https://arxiv.org/abs/2610.11310) · [Site](https://byulharang.github.io/FloorSAV/) · [Code](https://github.com/byulharang/FloorSAV) | QA and task generators released; full inference framework pending |
| EgoExo-Next (2026-10-03) | Visual next-state and cross-view reasoning | EgoExo-Next | [Official](https://huggingface.co/datasets/yutongli2024/EgoExo-Next) | Video-derived frame/visual-option benchmark |
| SpatialMind-30K / SpatialMind-2K (2026-10-02) | Metric spatial reasoning and future prediction | SpatialMind-30K / SpatialMind-2K | [Official](https://brack-wang.github.io/spatialmind/) | Mixed driving/ego scenes; code and data coming soon |
| EgoGears (2026-09-29) | Cross-recording spatial and route reasoning | EgoGears | [Official](https://huggingface.co/datasets/lei-qi-233/EgoGears) | Dataset+benchmark |
| SlugTrails (2026-09-17) | Single-frame, multi-view, and sequential floor-plan localization | SlugTrails | [GitHub](https://github.com/Head-inthe-Cloud/SlugTrails) · [HF](https://huggingface.co/datasets/Head-inthe-Cloud/SlugTrails) | Version 1.0 data and supporting tools released; CC BY 4.0 |
| EgoPathBench (2026-09-15) | Five-task waypoint feasibility and route selection | 31,852 train / 1,345 val / 1,111 benchmark questions | [Official](https://arxiv.org/abs/2609.16610) · [HF](https://huggingface.co/datasets/runder1/EgoPathBench) | Image-based navigation; public question/asset snapshot |
| EgoMaize (2026-09-11) | Plant-instance masks and ownership-consistent stem/tassel cues | Close-range first-person maize images | [Paper](https://arxiv.org/abs/2609.12350) · [Repository](https://github.com/JaaaaaaaD/EgoMaize) | 301-image data-only release; first-person agricultural images |
| Coherent4D (2026-09-08) | Joint continuous 3D interaction-location and full-body pose forecasting | Coherent4D | [Site](https://corrineqiu.github.io/from-where-to-how/) · [Code](https://github.com/CorrineQiu/from-where-to-how) | ~233K time-aligned samples |
| NavArena (2026-09-04) | Closed-loop goal-oriented navigation | 2,000+ reconstructed scenes / 22.2M expert trajectories | [Official](https://arxiv.org/abs/2609.04602) | 3DGS-rendered ego RGB-D; assets and tools announced |
| Dyn-3D (2026-09-01) | Ego-motion disambiguation and metric spatial reasoning | Counterfactual 3D renderings | [Official](https://arxiv.org/abs/2609.01059) · [Code](https://github.com/InkMind-AI/Dyn-3D) | Separates visual change from physical camera motion |
| EE4D-JSM (2026-09-01) | Joint scene and full-body reconstruction | EE4D-JSM | [Official](https://ka1guan.github.io/RESELF/) · [Code](https://github.com/Ka1Guan/RESELF) | Dataset+benchmark |
| CometData / CometBench (2026-08-31)<a name="benchmark-cometbench"></a> | Embodiment-aligned physical VQA | Robot-action-aligned physical questions in CometVLA | [Official](https://arxiv.org/abs/2608.30289) | Mixed robot/egocentric setting; paper-described corpus and benchmark |
| GST-Bench (2026-08-06) | Global spatial-temporal VQA and allocentric mapping from ego streams | GST-Bench | [Site](https://qwerirwq.github.io/GST-Bench/) · [Repository](https://github.com/qwerirwq/GST-Bench) · [HF](https://huggingface.co/datasets/qwerirwq/GST-Bench) | Evaluation data and tooling released; GST-Train access unverified |
| FloAff-Kitchen (2026-07-27) | Target-conditioned floor-affordance prediction for mobile manipulation | FloAff-Kitchen | [Site](https://csu-hero-lab.github.io/FloAff-Kitchen_Web/) · [Code](https://github.com/CSU-HERO-Lab/FloAff-Kitchen) · [HF](https://huggingface.co/datasets/Tttt91/FloAff-Kitchen) | Dataset+benchmark |
| EgoHTR (2026-07-15) | Scene-aligned 4D human motion reconstruction and terrain traversal | EgoHTR | [Site](https://egohtr.github.io/) · [HF](https://huggingface.co/datasets/leggedrobotics/egohtr) | Dataset+benchmark |
| A-GEF / SG-Ego (2026-07-02) | Action-conditioned scene-graph edit forecasting and graph-text reasoning | SG-Ego | [Site](https://francescapistilli.github.io/GLEN/) | Dataset+benchmark |
| OVO-S-Bench (2026-06-02) | Streaming spatial intelligence over continuous ego video | Nine egocentric video sources | [Site](https://internlm.github.io/OVO-S-Bench/) · [Data](https://modelscope.cn/datasets/JoeLeelyf/OVO-S-Bench/) | Standalone |
| EgoProx (2026-05-23) | Egocentric 3D proximity reasoning VQA | ADT / EgoExo4D | [Paper](https://arxiv.org/abs/2605.24456) · [Site](https://lijinzhao30.github.io/Egoprox/) | Standalone |
| Map-Mono-Ego (2026-05-20) | Map-grounded global human pose estimation | AIST-Living | [Site](https://deguchihiroyuki.github.io/Map-Mono-Ego-Project/) | Dataset+benchmark |
| EgoTraj (2026-05-18) | Egocentric multimodal trajectory forecasting | EgoTraj | [GitHub](https://github.com/yehiahmad/EgoTraj) · [Data](https://utexas.box.com/s/kszvh58csvk8duu3qywqxp05a9fhsvph) | Dataset+benchmark |
| EgoFun3D (2026-04-13) | Interactive 3D object modeling and function-template inference | EgoFun3D | [Site](https://3dlg-hcvc.github.io/EgoFun3D/) · [Code](https://github.com/3dlg-hcvc/EgoFun3D) · [HF](https://huggingface.co/datasets/3dlg-hcvc/EgoFun3D) | Dataset+benchmark |
| VSI-Bench (2024-12-18) | Spatial measurement, relative direction, route planning, and appearance order | 288 indoor scan videos from ScanNet, ScanNet++, and ARKitScenes | [Paper](https://arxiv.org/abs/2412.14171) · [Code](https://github.com/vision-x-nyu/thinking-in-space) · [HF](https://huggingface.co/datasets/nyu-visionx/VSI-Bench) | 5,130 questions with reference answers and downloadable videos |

<a name="video-generation-world-models"></a>

## 🎬 Video Generation & World Models

> Future video prediction, action-conditioned generation, controllable interactions, state evolution, and evaluation of generated video.

### Datasets at a glance

| Name | Date | Scale | Key tasks | Paper | Link |
| --- | --- | --- | --- | --- | --- |
| ⭐ RekaDaily-10k | 2026-08-06 | 10,865 h raw / 10,200 h captioned | Household video and world-model pretraining | N/A | [Site](https://reka.ai/news/rekadaily-10k-egocentric-household-manipulation-data) |
| CoWorld | 2026-12-07 | 415 view-hours / 80 real-world view-hours | Multi-agent video generation | [Paper](https://arxiv.org/abs/2612.11927) | [Site](https://sjtuplayer.github.io/projects/CoWorld/) · [HF](https://huggingface.co/datasets/Chandler-Shen/CoWorld) · [Repository](https://github.com/sjtuplayer/coworld) |
| CounterStrike-25K / CounterStrike-10K | 2026-12-01 | ~25K player-view h paper / 9,823.97 h 10K package | Synchronized multi-agent gameplay | [Paper](https://arxiv.org/abs/2612.01376) | [Site](https://anirudhhramesh.github.io/counterstrike/) · [Code](https://github.com/AnirudhhRamesh/CounterStrike-Dataset) · [HF](https://huggingface.co/datasets/ArnieRamesh/CounterStrike-Dataset) |
| HandiVid | 2026-11-22 | 200K annotated ego interaction clips (paper) | Hand-controlled interactive video generation | [Paper](https://arxiv.org/abs/2611.29693) | [Code](https://github.com/LynnReal-AI/LynnReal) · [HF](https://huggingface.co/datasets/shaohao011/handivid) |
| GameVerse | 2026-10-27 | 69.7K clips / 1,655 h | Long-horizon interactive world modeling | [Paper](https://arxiv.org/abs/2610.37257) | [HF](https://huggingface.co/datasets/Kangverse/GameVerse) |
| Xp-Data / Xp-Teleop | 2026-10-19 | 10K h human + 3K h robot training mixture | Cross-embodiment loco-manipulation world models | [Paper](https://arxiv.org/abs/2610.26855) | [Site](https://ropedia.github.io/ropedia-w0/) · [Code](https://github.com/Ropedia/ropedia-w0) · [HF](https://huggingface.co/datasets/ropedia-ai/Xp-Teleop) |
| Map2Vid | 2026-10-18 | 100K+ navigation sequences / 61 indoor scenes | BEV-map-conditioned navigation video generation | [Paper](https://arxiv.org/abs/2610.25223) | N/A |
| Ego2Act | 2026-10-01 | 2,640 videos / 110 tasks | Goal-directed manipulation video generation | [Paper](https://arxiv.org/abs/2610.01092) | [Site](https://ego2act.github.io/) |
| EgoLab | 2026-09-23 | 275 h laboratory recordings | Scientific manipulation, world models | [Paper](https://arxiv.org/abs/2609.27656) | [Site](https://internrobotics.github.io/internw0) |
| PWM-Bench | 2026-09-06 | 150 paired tasks / 300 videos / 33,750 frames | Scene-specific first-person video modeling | [Paper](https://arxiv.org/abs/2610.04920) | [Site](https://aigeeksgroup.github.io/PWM/) · [Code](https://github.com/AIGeeksGroup/PWM) · [Data card](https://huggingface.co/datasets/AIGeeksGroup/PWM-Bench) |
| WorldRover-10M | 2026-08-16 | 6,003 seq. / 21.9M frames / 202.7 h | First-person world models, 3D exploration | [Paper](https://arxiv.org/abs/2608.15659) | [Site](https://alayalab.github.io/WorldRover/) · [Code](https://github.com/AlayaLab/WorldRover) · [HF](https://huggingface.co/collections/AlayaLab/worldrover-6ab4ee625ea9252fbae26a66) |
| H2R-Bench | 2026-08-13 | 6 manipulation families / 2 robot embodiments | Human-to-robot video generation | [Paper](https://arxiv.org/abs/2608.13049) | [Site](https://rongdingyi.github.io/H2R-Bench/) · [Repository](https://github.com/Rongdingyi/H2R-Bench) |
| EgoPlay | 2026-07-27 | 106K event-triggered clip-prompt pairs | Event-triggered ego video editing | [Paper](https://arxiv.org/abs/2607.24560) | [Site](https://egoplay2026.github.io/egoplay) |
| EgoVid-Pro | 2026-07-02 | 103K clips / ~12M frames | Hand-controlled ego video generation | [Paper](https://arxiv.org/abs/2607.02075) | [Site](https://shad0wta9.github.io/handsonworld-page/) |
| RetailSMV | 2026-07-01 | 32,105 clips / 16.1K ego + 16.0K exo | Retail world-model adaptation | [Paper](https://arxiv.org/abs/2607.00310) | [Site](https://dreamvu.ai/retailsmv/) |
| EgoCS-400K | 2026-06-16 | 400K+ videos / 10K h gameplay | Action-conditioned world models | [Paper](https://arxiv.org/abs/2606.18180) | [Site](https://EgoCS-400K.github.io) · [Repository](https://github.com/EgoCS-400K/Dataset) |
| DreamDojo-HV | 2026-02-06 | 44K h human egocentric video | World models, pretraining | [Paper](https://arxiv.org/abs/2602.06949) | [Site](https://dreamdojo-world.github.io/) · [Code](https://github.com/NVIDIA/DreamDojo) |
| In-lab | 2026-02-06 | Lab tabletop trajectories | Robot skills and world models (DreamDojo) | [Paper](https://arxiv.org/abs/2602.06949) | N/A |
| EgoEdit | 2025-12-05 | 100K editing pairs | Egocentric video editing | [Paper](https://arxiv.org/abs/2512.06065) | [Site](https://snap-research.github.io/EgoEdit) |
| EgoVid-5M | 2024-11-13 | 5M clips | Video generation, motion+text | [Paper](https://arxiv.org/abs/2411.08380) | [Site](https://egovid.github.io/) |

### Entries

- [⭐️] **RekaDaily-10k** (2026-08-06)<a name="resource-rekadaily-10k"></a> — Unscripted household recordings with raw and processed tiers; the September 16 release completes both tiers and supplies 6,373,064 captioned clips. About 3,000 raw hours include IMU. The tiers derive from the same footage; Apache 2.0, ungated.
  [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://reka.ai/news/rekadaily-10k-egocentric-household-manipulation-data) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/RekaAI/RekaDaily-10k-raw) [Processed tier](https://huggingface.co/datasets/RekaAI/RekaDaily-10k-processed)

- **CoWorld** (2026-12-07)<a name="resource-coworld"></a> — CoWorld aligns participant actions, shared events and camera motion across views. The paper covers 80 view-hours from pairs of camera wearers and 335 from games. The gated data card lists four games. Real-world recordings await privacy review, and the code is forthcoming.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.11927-b31b1b.svg)](https://arxiv.org/abs/2612.11927) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://sjtuplayer.github.io/projects/CoWorld/) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Chandler-Shen/CoWorld) [Repository](https://github.com/sjtuplayer/coworld)

- **CounterStrike-25K / CounterStrike-10K** (2026-12-01) — Professional CS2 replay-based first-person streams with audio, controls, game state, events, and visual annotations. The public 10K package covers Dust II; smaller 0.1K/1K releases cover eight maps. Upload of the full 25K package awaits storage capacity, with source URLs and rendering tools supplied. Player-view hours count simultaneous views separately.
  [![arXiv](https://img.shields.io/badge/arXiv-2612.01376-b31b1b.svg)](https://arxiv.org/abs/2612.01376) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://anirudhhramesh.github.io/counterstrike/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/AnirudhhRamesh/CounterStrike-Dataset) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/ArnieRamesh/CounterStrike-Dataset)

- **HandiVid** (2026-11-22) — Curated public, web, and synthetic interaction clips with hand-motion, camera, and language supervision. The linked v1 release supplies H3-encoded video/hand-motion latents and conditioning features; additional Wan encodings are planned. The encoded package has a distinct scope from raw source video.
  [![arXiv](https://img.shields.io/badge/arXiv-2611.29693-b31b1b.svg)](https://arxiv.org/abs/2611.29693) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/LynnReal-AI/LynnReal) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/shaohao011/handivid)

- **GameVerse** (2026-10-27) — First- and third-person gameplay clips pair continuous camera trajectories with event-aligned captions. Two-minute sequences account for 1,358 h. The release provides source URLs, timestamps, camera poses and captions. Videos must be obtained from the original sources.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.37257-b31b1b.svg)](https://arxiv.org/abs/2610.37257) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/Kangverse/GameVerse)

- **Xp-Data / Xp-Teleop** (2026-10-19) — Ropedia W0 curates human egocentric and robot data with unified motion annotations, and introduces Xp-Teleop for long-horizon humanoid loco-manipulation. Public Xp-Teleop data and 5B inference assets are available; the full training mixture, benchmark evaluation assets, and post-training code have separate release scopes.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.26855-b31b1b.svg)](https://arxiv.org/abs/2610.26855) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ropedia.github.io/ropedia-w0/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/Ropedia/ropedia-w0) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/ropedia-ai/Xp-Teleop)

- **Map2Vid** (2026-10-18) — Paired egocentric videos, bird’s-eye-view maps, camera trajectories, and language instructions for navigation video synthesis. Evaluates control from intended map routes under full conditioning and map-only input; a separate public download was not verified.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.25223-b31b1b.svg)](https://arxiv.org/abs/2610.25223)

- **Ego2Act** (2026-10-01) — Real-world egocentric manipulation benchmark conditioned on an initial scene and a high-level goal, spanning object clutter and multi-step task complexity. Ego2ActJudge evaluates task completion and physical plausibility without reference videos.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.01092-b31b1b.svg)](https://arxiv.org/abs/2610.01092) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://ego2act.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/ego2act/ego2act) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/ego2act/ego2act-bench)

- **EgoLab** (2026-09-23) — Egocentric recordings from real laboratory work, introduced with InternW0 for science-oriented world-model pretraining. The 275 h EgoLab subset is part of a larger 7,200 h mixture of human and robot data.
  [![arXiv](https://img.shields.io/badge/arXiv-2609.27656-b31b1b.svg)](https://arxiv.org/abs/2609.27656) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://internrobotics.github.io/internw0)

- **PWM-Bench** (2026-09-06) — Each task pairs a training clip and a held-out continuation in the same indoor, outdoor or Minecraft scene. The videos include captions and movement tokens. The simulator supplies camera poses for gaming clips. The authors released the dataset on September 6, 2026 and submitted the preprint on October 4.
  [![arXiv](https://img.shields.io/badge/arXiv-2610.04920-b31b1b.svg)](https://arxiv.org/abs/2610.04920) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://aigeeksgroup.github.io/PWM/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/AIGeeksGroup/PWM) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/datasets/AIGeeksGroup/PWM-Bench)

- **WorldRover-10M** (2026-08-16) — 6,003 synthetic exploration sequences from 32 environments (21.9M frames / 202.7 h, including 10.8M first-person frames) with first-person, third-person, and 360° views aligned to metric depth, trajectories, geometry, and action signals. Public packages include WorldRover-6scenes, WorldRover-styles, and a preview subset; the collection distinguishes their downloadable scope from the full paper corpus.
  [![arXiv](https://img.shields.io/badge/arXiv-2608.15659-b31b1b.svg)](https://arxiv.org/abs/2608.15659) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://alayalab.github.io/WorldRover/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/AlayaLab/WorldRover) [![🤗](https://img.shields.io/badge/%F0%9F%A4%97-Dataset-yellow.svg)](https://huggingface.co/collections/AlayaLab/worldrover-6ab4ee625ea9252fbae26a66)

- **H2R-Bench** (2026-08-13) — Cross-embodiment benchmark for transforming egocentric human demonstrations into robot manipulation videos, evaluated across six manipulation families, two target embodiments, and five dimensions covering execution, contact, embodiment, and visual quality. The project repository currently contains documentation; evaluation code and benchmark annotations are pending.
  [![arXiv](https://img.shields.io/badge/arXiv-2608.13049-b31b1b.svg)](https://arxiv.org/abs/2608.13049) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://rongdingyi.github.io/H2R-Bench/) [Repository](https://github.com/Rongdingyi/H2R-Bench)

- **EgoPlay** (2026-07-27) — 106K event-triggered egocentric clip-prompt pairs, primarily derived from Ego4D, covering positive, fabricated-negative, and multi-event triggers for temporally restrained video editing and streaming evaluation.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.24560-b31b1b.svg)](https://arxiv.org/abs/2607.24560) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egoplay2026.github.io/egoplay)

- **EgoVid-Pro** (2026-07-02) — 103K in-the-wild egocentric clips (~12M frames) with clean protagonist-only 3D hand trajectories, curated for HandsOnWorld and Plucker Hand Map conditioning in hand-controlled first-person video generation.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.02075-b31b1b.svg)](https://arxiv.org/abs/2607.02075) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://shad0wta9.github.io/handsonworld-page/)

- **RetailSMV** (2026-07-01) — 32,105 captioned retail clips from five supermarkets with synchronized staff-view egocentric and exocentric capture, predefined train/val/test splits, and a held-out protocol for video-world-model adaptation.
  [![arXiv](https://img.shields.io/badge/arXiv-2607.00310-b31b1b.svg)](https://arxiv.org/abs/2607.00310) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://dreamvu.ai/retailsmv/)

- **EgoCS-400K** (2026-06-16) — 400K+ replay-grounded first-person Counter-Strike videos (10K h) aligned with player states, view directions, movements, keyboard/button inputs, events, and round context for action-conditioned rollout, captioning, and world-model training.
  [![arXiv](https://img.shields.io/badge/arXiv-2606.18180-b31b1b.svg)](https://arxiv.org/abs/2606.18180) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://EgoCS-400K.github.io) [Repository](https://github.com/EgoCS-400K/Dataset)

- **DreamDojo-HV** (2026-02-06)<a name="resource-dreamdojo-hv"></a> — 44K h of human egocentric video used for latent-action world-model pretraining and subsequent adaptation to robot embodiments. The paper also describes the [In-lab](#resource-in-lab) tabletop data.
  [![arXiv](https://img.shields.io/badge/arXiv-2602.06949-b31b1b.svg)](https://arxiv.org/abs/2602.06949) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://dreamdojo-world.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/NVIDIA/DreamDojo)

- **In-lab** (2026-02-06)<a name="resource-in-lab"></a> — Lab tabletop trajectories from the same DreamDojo paper as [DreamDojo-HV](#resource-dreamdojo-hv), which provides the human video pretraining data.
  [![arXiv](https://img.shields.io/badge/arXiv-2602.06949-b31b1b.svg)](https://arxiv.org/abs/2602.06949) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://dreamdojo-world.github.io/)

- **EgoEdit** (2025-12-05) — 100K editing pairs; Egocentric video editing.
  [![arXiv](https://img.shields.io/badge/arXiv-2512.06065-b31b1b.svg)](https://arxiv.org/abs/2512.06065) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://snap-research.github.io/EgoEdit)

- **EgoVid-5M** (2024-11-13) — 5M first-person clips curated for text-and-motion-conditioned video generation from wearable footage.
  [![arXiv](https://img.shields.io/badge/arXiv-2411.08380-b31b1b.svg)](https://arxiv.org/abs/2411.08380) [![Site](https://img.shields.io/badge/Site-Link-blue.svg)](https://egovid.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-black.svg)](https://github.com/JeffWang987/EgoVid)

*See also* · [Ego-1K](#resource-ego-1k) (novel-view synthesis) · [Journey Dataset](#resource-journey) (video generation along real routes)

### Benchmarks built on these datasets

| Benchmark | Capability | Primary data | Official link | Notes |
| --- | --- | --- | --- | --- |
| ⭐ WBench-Long (2026-12-03) | Minute-to-hour control and spatial memory | 840 first-person sessions / 120 environments | [Paper](https://arxiv.org/abs/2612.05396) · [Site](https://meituan-longcat.github.io/WBench/long/) · [Code](https://github.com/meituan-longcat/WBench) · [HF](https://huggingface.co/datasets/meituan-longcat/WBench-Long) | Benchmark data and evaluation toolkit released |
| CoWorld (2026-12-07) | Multi-agent view consistency and motion fidelity | CoWorld | [Paper](https://arxiv.org/abs/2612.11927) · [Site](https://sjtuplayer.github.io/projects/CoWorld/) · [HF](https://huggingface.co/datasets/Chandler-Shen/CoWorld) | The paper evaluates four games and paired real-world views. The gated data card covers the games. |
| Manner-conditioned generation (2026-12-03) | Preserving demonstrated action manner | HD-EPIC: 610 discovered manners / 50 actions; 10-action evaluation | [Paper](https://arxiv.org/abs/2612.05906) · [Site](https://prajwalgatti.github.io/manners/) | Three contrasting manners per evaluation action; code/data planned for Jan 2027 |
| CounterStrike-25K / CounterStrike-10K (2026-12-01) | Synchronized multi-agent gameplay | CounterStrike-25K / CounterStrike-10K | [Paper](https://arxiv.org/abs/2612.01376) · [Site](https://anirudhhramesh.github.io/counterstrike/) · [Code](https://github.com/AnirudhhRamesh/CounterStrike-Dataset) · [HF](https://huggingface.co/datasets/ArnieRamesh/CounterStrike-Dataset) | Staged gameplay release; full 25K upload pending |
| HandiVid (2026-11-22) | Hand-controlled interactive video generation | HandiVid | [Paper](https://arxiv.org/abs/2611.29693) · [Code](https://github.com/LynnReal-AI/LynnReal) · [HF](https://huggingface.co/datasets/shaohao011/handivid) | Generation dataset; H3-encoded v1 available |
| HandWorldBench (2026-11-18) | Hand-centric video/world-model generation | 500 evaluation clips from a 20,500-clip corpus | [Paper](https://arxiv.org/abs/2611.24731) · [Site](https://embodiedcity.github.io/HandWorldBench/) · [HF](https://huggingface.co/datasets/EmbodiedCity/HandWorldBench) | Human, simulated, and real robot hands; generation evaluation |
| WanderBench (2026-11-09) | Video-conditioned exploration and revisit consistency | 745 real and AI-generated source videos | [Paper](https://arxiv.org/abs/2611.12557) | Mixed-view generation benchmark; 6 dimensions / 24 sub-metrics |
| WorldProbe (2026-10-29) | Adaptive long-horizon spatial exploration | 164 cases / 4 probing families | [Paper](https://arxiv.org/abs/2610.39721) | Camera actions adapted online; rollouts up to 180 s |
| EgoActionBench / EgoACT (2026-10-20) | Action preservation, video quality, and hand–object plausibility | Egocentric manipulation action-transfer cases | [Paper](https://arxiv.org/abs/2610.27946) · [Site](https://ego-act.github.io/) · [Code](https://github.com/mayuelala/EgoACT) | Generation evaluation benchmark |
| Xp-Data / Xp-Teleop (2026-10-19) | Cross-embodiment loco-manipulation world models | Xp-Data / Xp-Teleop | [Paper](https://arxiv.org/abs/2610.26855) · [Site](https://ropedia.github.io/ropedia-w0/) · [Code](https://github.com/Ropedia/ropedia-w0) · [HF](https://huggingface.co/datasets/ropedia-ai/Xp-Teleop) | Mixed human/robot sources; Xp-Teleop data released |
| Map2Vid (2026-10-18) | BEV-map-conditioned navigation video generation | Map2Vid | [Paper](https://arxiv.org/abs/2610.25223) | Paper-described dataset and generation benchmark |
| ME-World (2026-10-08) | Shared-world environment, state-update, identity, and action consistency across generated ego streams | CoMind + synthetic multi-agent interactions from Inter-X / InterHuman | [Paper](https://arxiv.org/abs/2610.12299) · [Site](https://cvlab-kaist.github.io/ME-World/) · [Repository](https://github.com/cvlab-kaist/ME-World) | Real + synthetic benchmark; inference/training code and weights pending |
| Ego2Act (2026-10-01) | Goal-directed manipulation video generation | Ego2Act | [Official](https://ego2act.github.io/) | Dataset+benchmark |
| EgoGenEval (2026-09-10) | Camera-motion grounding and scene-state preservation | 1,400 geometry-grounded cases / 2,360 target views; companion EgoGen-Train | [Paper](https://arxiv.org/abs/2609.11172) · [Code](https://github.com/InternRobotics/EgoGenEval) | Benchmark and evaluation code released |
| PWM-Bench (2026-09-06) | Scene-specific video continuation | PWM-Bench | [Paper](https://arxiv.org/abs/2610.04920) · [Site](https://aigeeksgroup.github.io/PWM/) · [Code](https://github.com/AIGeeksGroup/PWM) · [Data card](https://huggingface.co/datasets/AIGeeksGroup/PWM-Bench) | 150 tasks with paired training and evaluation clips in indoor, outdoor and gaming scenes. |
| H2R-Bench (2026-08-13) | Cross-embodiment human-to-robot manipulation video generation | H2R-Bench | [Paper](https://arxiv.org/abs/2608.13049) · [Site](https://rongdingyi.github.io/H2R-Bench/) · [Repository](https://github.com/Rongdingyi/H2R-Bench) | Standalone |
| EgoPlay (2026-07-27) | Event-triggered editing, pre-trigger preservation, false-trigger robustness | EgoPlay / Ego4D | [Paper](https://arxiv.org/abs/2607.24560) · [Site](https://egoplay2026.github.io/egoplay) | Dataset+benchmark |
| HandsOnWorld / EgoVid-Pro (2026-07-02) | Camera-disentangled hand-controlled egocentric video generation | EgoVid-Pro | [Paper](https://arxiv.org/abs/2607.02075) | Dataset+benchmark |
| RetailSMV (2026-07-01) | Retail video-world-model adaptation and ego/exo viewpoint ablations | RetailSMV | [Site](https://dreamvu.ai/retailsmv/) | Dataset+benchmark |
| EgoCS-400K (2026-06-16) | Action-conditioned future prediction, state/event-aware rollout, replay-grounded captioning | EgoCS-400K | [Paper](https://arxiv.org/abs/2606.18180) · [Site](https://EgoCS-400K.github.io) · [Repository](https://github.com/EgoCS-400K/Dataset) | Dataset+benchmark |
| EgoEdit (2025-12-05) | Egocentric video editing | EgoEdit / EgoEditData | [Project](https://snap-research.github.io/EgoEdit) | Dataset+benchmark |

<a name="3d-motion-generation-benchmark"></a>

### Related 3D motion generation benchmark

| Benchmark | Capability | Primary data | Official link | Notes |
| --- | --- | --- | --- | --- |
| InterPet4D (2026-07-11) | 3D pet-motion generation during human–dog interaction | 6.8M synchronized multiview and egocentric frames from 13 dogs of 11 breeds interacting with 23 people | [Paper](https://arxiv.org/abs/2607.10287) · [Site](https://interactive-intelligence-lab.github.io/InterPet4D-Homepage/) · [HF](https://huggingface.co/datasets/ohicarip/interpet4d) | Audio, segmentation, 2D/3D keypoints, and human, hand, and pet meshes |

<a name="tools-and-libraries"></a>

## 🛠️ Tools & Libraries

| Name | Description | Link |
|------|-------------|------|
| [EgoCaptioner](#resource-egocaptioner)<a name="tool-egocaptioner"></a> | Generates scene overviews and timestamped fine-grained narration from egocentric video; inference code and model available. | [Paper](https://arxiv.org/abs/2611.26380) · [Code](https://github.com/cactusqq/EgoCaptioner) |
| CapEgo | Prototype for continuous capture, local annotation, dataset curation, and WAM exports; wearable hardware remains under development. | [GitHub](https://github.com/Auromix/capego) |
| Pico Ego Collector | Pico video/body/hand import, episode annotation, G1 retargeting, and LeRobot v3 export. | [GitHub](https://github.com/WB-WaM/Pico-Ego-Collector) |
| Ego2LeRobot | Transforms egocentric manipulation video into estimated world-frame bimanual 14-DoF trajectories and LeRobot datasets. | [GitHub](https://github.com/alexantaluo0/Ego2LeRobot) |
| Vernier | Human-referenced audit tooling for hand-visibility and manipulation-quality claims in Egocentric-10K/100K. | [GitHub](https://github.com/caiotheodoro/vernier) |
| Ego4D CLI | Official downloader and tooling for accessing Ego4D releases. | [GitHub](https://github.com/facebookresearch/Ego4d) |
| HOMIE-toolkit | Toolkit released with Ropedia Xperience-10M for large-scale multimodal ego data. | [GitHub](https://github.com/Ropedia/HOMIE-toolkit) |
| Open-AoE Toolchain | Smartphone capture, reconstruction, visualization, retargeting, and model-ready conversion for Open-AoE. | [GitHub](https://github.com/ant-research/Open-AoE) |
| Ego-OSCAR | Open-hardware stereo-inertial capture device and recording stack with a sub-$200 bill of materials. | [Paper](https://arxiv.org/abs/2608.08285) |
| ego-stereo-cn-v1-tools | Loading + timing verification for the ego-stereo-cn-v1 LeRobot v3 stereo+IMU sample (hardware-synced). | [GitHub](https://github.com/TateZhouSiu/ego-stereo-cn-v1-tools) |
| AssemblyHands Toolkit | Official toolkit for the AssemblyHands benchmark. | [GitHub](https://github.com/facebookresearch/assemblyhands-toolkit) |
| TREK-150 Toolkit | Toolkit for the TREK-150 egocentric tracking benchmark. | [GitHub](https://github.com/matteo-dunnhofer/fpv-tracking-toolkit) |

## 🔗 Related Awesome Lists

- [Awesome-Egocentric](https://github.com/EgoAlpha/Awesome-Egocentric)
- [awesome-egocentric-vision](https://github.com/Sid2697/awesome-egocentric-vision)
- [Awesome-Egocentric-and-Exocentric-Vision](https://github.com/ayiyayi/Awesome-Egocentric-and-Exocentric-Vision)
- [Awesome Embodied AI](https://github.com/fendouai/awesome-embodied-ai) — broader robotics guide with links to egocentric and ego-exo datasets.
- [Awesome VLA](https://github.com/yueen-ma/Awesome-VLA) — companion reading list for the survey on vision-language-action models for embodied AI.
- [Awesome VLA for Robotics](https://github.com/Jiaaqiliu/Awesome-VLA-Robotics) — robotics VLA papers, datasets and benchmarks, including EgoVLA and EgoScale.

## 🤝 Contributing

1. Add or update the dataset, benchmark, or survey directly in the matching section of `README.md`.
2. Give each resource one primary topic and cross-link related tasks.
3. List starred entries first in each dataset, benchmark, or survey list and sort both groups newest first.
4. Follow the detailed checklist in [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR.

<a name="contact"></a>

## ❤️ Contact

If you have suggestions, dataset updates, or find this project useful, feel free to contact Shen Yujiao at [shenyujiao18@gmail.com](mailto:shenyujiao18@gmail.com).

## License

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). See [LICENSE](LICENSE).
