<p align="center">
  <img src="./assets/profile-hero-v3.svg" alt="Rishii Kumar Singh, AI/ML researcher and full-stack builder. Co-Head and Research Intern at AIMS-DTU, formerly AI/ML Intern at WESEE." width="100%" />
</p>

<p align="center">
  <a href="https://portfolio-rishii.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-101B33?style=for-the-badge&logo=firefox&logoColor=2DE2E6" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/rishiikumarsingh/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://scholar.google.com/citations?user=DzJRqTcAAAAJ"><img src="https://img.shields.io/badge/Google%20Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white" alt="Google Scholar" /></a>
  <a href="mailto:rishiikumarsingh2201@gmail.com"><img src="https://img.shields.io/badge/Email-B4235A?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://huggingface.co/LogicPalette"><img src="https://img.shields.io/badge/Hugging%20Face-FF9D00?style=for-the-badge&logo=huggingface&logoColor=111111" alt="Hugging Face" /></a>
  <a href="https://x.com/RishiiSingh2201"><img src="https://img.shields.io/badge/X-111827?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
</p>


## About

B.Tech Environmental Engineering at **Delhi Technological University** (2025 to 2029). Research Intern and Co-Head at **AIMS-DTU**, the university's AI/ML research community. Previously AI/ML Intern at **WESEE, Ministry of Defence**.

Most of my work sits on one problem: a model that sounds right is not the same as a model that is right. So I build retrieval systems that carry citations, evaluation harnesses that survive a second look, and vision pipelines that run on the machine in front of you instead of someone else's API.

**Currently:**

- First paper published: the WVAQ Workshop at WACV 2027, released as [TrustUIQA](https://github.com/TrustUIQA/TrustUIQA) ([paper](https://openaccess.thecvf.com/content/WACV2027W/WVAQ/html/Singh_Do_Underwater_Image_Quality_Metrics_Agree_with_Human_Perception_A_WACVW_2027_paper.html)).
- Preprint: [Single-Database Rewards Are Hackable](https://arxiv.org/abs/2611.34363) (second author), counterfactual execution for text-to-SQL RL.
- Under review: two papers at CVPR 2027 (first author on one).
- Researcher at the [Vision and Interpretability Lab (VAIL)](https://www.vai-lab.org/), working on computer vision research.
- Research Collaborator at UMTRI with Dr. Arpan Kusari: material segmentation and sim-to-real transfer (computer vision).


## Featured work

| Project | What it is | Notable |
| --- | --- | --- |
| **[Counterfactual SQL Rewards](https://github.com/RishiiGamer2201/counterfactual-sql-rewards)** | Pays an RL text-to-SQL agent only if its query is also right on hidden counterfactual copies of the database. Lexsi Labs hackathon (top 10% of 369), three-person team, then written up as an [arXiv preprint](https://arxiv.org/abs/2611.34363). | Paid reward hacks fell from 54.1% to 1.9% and paid buggy queries from 29.5% to 16.8%, with 0 of 2,847 correct queries rejected. 8.1% to 14.9% of passes from 8 published Spider systems fail a test-suite database. [Paper](https://arxiv.org/abs/2611.34363), [models and data](https://huggingface.co/counterfactual-sql), [demo](https://huggingface.co/spaces/counterfactual-sql/counterfactual-sql-demo). |
| **[Sherpa](https://github.com/RishiiGamer2201/sherpa)** | Terminal assistant that explains command output and errors using a local GGUF model. | Published to PyPI as [`sherpa-dev`](https://pypi.org/project/sherpa-dev/). No API key, no network after model download. `pip install sherpa-dev` |
| **[Nyaya Navigator](https://github.com/RishiiGamer2201/Gemma_Hack)** | Offline English/Hindi/Hinglish legal-information navigator. | 6,845 chunks from 30 official law PDFs. BM25 + EmbeddingGemma fused by reciprocal rank, with citation gates and refusal on unsupported claims. |
| **[PolyAgent CI](https://github.com/RishiiGamer2201/polyagent-ci)** | Orchestrates four coding agents across isolated Git worktrees. | Dependency-aware DAG with cycle detection, topological scheduling, contract review and test-gated merges. |
| **[Apna Saathi](https://github.com/RishiiGamer2201/apna-saathi)** | Offline Hindi household-assistance assistant for a constrained Jetson board, built on the Suno Sutra retrieval base. One of the four winning projects in the BHASHINI VYOMA Challenge. | SQLite FTS5 lexical retrieval with a local Qwen model over Ollama. Measured on the target board: 2.70 s median, 3.64 s at p90. |
| **[Jarvis](https://github.com/RishiiGamer2201/gesture-desktop-control)** | Gesture and voice desktop control for cursor, click, scroll and volume. | MediaPipe hand landmarks into a KNN classifier, with a Flask/Socket.IO dashboard. [Demo](https://www.youtube.com/watch?v=thcPBI7ImGQ) |

The rest, including hackathon work and smaller tools, is on [my portfolio](https://portfolio-rishii.vercel.app/#projects).


## Open source

I spend most of my open-source time in other people's repositories, which is where the review is real.

**[42 merged pull requests](https://github.com/search?q=author%3ARishiiGamer2201+is%3Apr+is%3Amerged&type=pullrequests), 27 of them in repositories I do not own.**

| Project | Contribution |
| --- | --- |
| [AgentTune](https://github.com/Lexsi-Labs/AgentTune/issues/11) | Reported that the built-in SQL reward paid a `WHERE 1 = 1` exploit as much as honest SQL. Fixed upstream in [PR #12](https://github.com/Lexsi-Labs/AgentTune/pull/12). |
| [scikit-bio](https://github.com/scikit-bio/scikit-bio/pull/2556) | Replaced deprecated NumPy `assert_warns` across the test suite. |
| [scikit-verify](https://github.com/aadya940/scikit-verify/pull/32) | Differential coverage tests for binary ufuncs. |
| [Heliox-OS](https://github.com/VyomKulshrestha/Heliox-OS/pulls?q=is%3Apr+author%3ARishiiGamer2201) | 10 merged PRs: WebSocket token streaming, action parallelization with dependency analysis, agent capability auto-discovery, rolling context compression for ReAct loops, daemon auto-restart. |
| [AegisAI](https://github.com/SdSarthak/AegisAI/pulls?q=is%3Apr+author%3ARishiiGamer2201) | Bulk CSV import for AI system records, plus unit tests for the LLM client. |
| [SahiDawa](https://github.com/RatLoopz/sahidawa-india/pull/88) | Winston structured logging for the API. |

In **GSSoC 2026** I placed **1,662 of 47,951** (top 3.5%), with 2,507 points and 13 merged PRs across three projects.


## Research

Details of unpublished work stay private until it is published. This is where I work and what I do.

- **Knowledge graphs and LLMs** at AIMS-DTU, under Prof. Dinesh K. Vishwakarma. Knowledge-graph completion and LLM-built knowledge graphs, starting from reproduced TransE and RotatE baselines on FB15k-237 and WN18RR.
- **Material segmentation and sim-to-real transfer** at UMTRI with Dr. Arpan Kusari (remote research collaborator).
- **Physical reasoning in vision** at VAIL. Led the real-world data collection for a physics-judge benchmark paper, now under review at CVPR 2027.
- **Open-vocabulary object detection** at VAIL. First author of a paper under review at CVPR 2027.
- **Underwater image quality.** First author of a published paper at the WVAQ Workshop at WACV 2027, with Prof. Dinesh K. Vishwakarma. We tested whether 73 no-reference quality metrics agree with human judgments, and released everything as TrustUIQA: [paper](https://openaccess.thecvf.com/content/WACV2027W/WVAQ/html/Singh_Do_Underwater_Image_Quality_Metrics_Agree_with_Human_Perception_A_WACVW_2027_paper.html), [code](https://github.com/TrustUIQA/TrustUIQA) and [data](https://huggingface.co/datasets/TrustUIQA/TrustUIQA).
- **Underwater restoration on the edge.** Restoration lead and Jetson pipeline owner for the five-person AIMS-DTU team, mentored by Prof. Dinesh K. Vishwakarma, that placed **first overall** of 9 ranked teams in the MaCVi 2027 EURS challenge (WACV 2027 workshop): first in the embedded Jetson AGX Orin track and second in the unconstrained track. Our embedded model does restoration and segmentation in 0.74M parameters and 11.4 GFLOPs at 32 FPS. Code: [Track 1](https://github.com/RishiiGamer2201/eurs-macvi2027-aimslabs-track1), [Track 2](https://github.com/RishiiGamer2201/eurs-macvi2027-aimslabs-track2). Co-author of the challenge overview paper, accepted at the WACV 2027 Workshops.
- **Learn2Design 2026** (NeurIPS 2026 Competition Track), solo. Gravitational-wave detector design optimization in a differentiable JAX simulator. Ranked 64 of 110, with a mean score better than the strongest organizer baseline. Also reported a starter-code inconsistency in [issue #25](https://github.com/artificial-scientist-lab/Learn2Design-2026/issues/25), acknowledged by the maintainers.
- **Gemma 4 Developer Agent Competition** (Kaggle, 7,142 teams), solo. Coding agents on Gemma 4 and Google ADK that fix real GitHub issues. Top 30%. Built a calibrated grader (127 of 129 reference fixes reproduced) and an evaluation pipeline, then ran 12+ controlled agent experiments; none beat the measured noise floor, which is the finding. [Writeup](https://kaggle.com/competitions/gemma-4-developer-agent-paper/writeups/where-the-minutes-go-measurement-before-tuning-fo), [data](https://kaggle.com/datasets/rishiikumarsingh/gemma4-agent-measurement).

**Publication:** R. K. Singh, A. Rajput, D. K. Vishwakarma. "Do Underwater Image Quality Metrics Agree with Human Perception? A Benchmark with Human Choices, Simple Edits and Generative Drift." In WACV 2027 Workshops (WVAQ). [CVF Open Access](https://openaccess.thecvf.com/content/WACV2027W/WVAQ/html/Singh_Do_Underwater_Image_Quality_Metrics_Agree_with_Human_Perception_A_WACVW_2027_paper.html), [arXiv:2611.18429](https://arxiv.org/abs/2611.18429)


## Stack

**Languages:** Python, C++, TypeScript, JavaScript, SQL

**ML:** PyTorch, TensorFlow, scikit-learn, Hugging Face Transformers, OpenCV, MediaPipe, ONNX

**Retrieval and local inference:** FAISS, ChromaDB, BM25, SQLite FTS5, llama.cpp, GGUF, Ollama

**Services and data:** FastAPI, Flask, React, PostgreSQL, SQLite, Docker, pandas, QGIS


## Selected achievements

- **First place overall, MaCVi 2027 EURS challenge** (WACV 2027 workshop), October 2026. First in the embedded track, second in the unconstrained track. Five-person AIMS-DTU team; I led restoration and the Jetson track.
- **Winner, BHASHINI VYOMA Challenge 2026.** Apna Saathi was named one of the four winning projects.
- **First place, Green Tag track at BITS APOGEE 2026.** Five-person team.
- **Third place, BITCAMP (AIMS-DTU x TinyFish), October 2026.** Built FormSaathi in a two-person team: a voice assistant that fills real online forms in 12 Indian languages, confirms every answer with the user, and stops at payments, logins, OTPs and captchas.
- **GSSoC 2026**, top 3.5% of 47,951 contributors.
- **Deep Learning Specialization** and **Machine Learning Specialization**, DeepLearning.AI. [[1]](https://coursera.org/verify/specialization/WQ6EOXR8U51L) [[2]](https://www.coursera.org/account/accomplishments/specialization/8JFNCYJQ96M7)
- **Data Science and AI**, IIT Madras. [[Certificate]](https://drive.google.com/file/d/1VwFnCool9CxFYaS2EHMN1GT0KXpJ7vlO/view)


<p align="center"><em>Build things that matter. Ship things that work.</em></p>
