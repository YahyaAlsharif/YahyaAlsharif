# Yahya Alsharif

**AI Engineer @ MawHub** · **Cohort Team Lead** · **Software Engineering @ Umm Al-Qura University '27** · **WorldSkills Shanghai 2026 — Software Testing**

I build software and applied AI systems with an emphasis on **reliable implementation, evaluation, testing, and deployment**. My work has ranged from privacy-preserving NLP on Raspberry Pi hardware to full-stack software engineering and international software-testing competition.

Currently, I work as an **AI Engineer at [MawHub](https://mawhub.io/)** and lead the team behind **[Cohort](https://cohort.mawhub.io/)**. My MawHub work lives on my professional account, **[@YahyaSAlsharif](https://github.com/YahyaSAlsharif)**; this account holds my personal and academic projects.

---

## Highlights

- **MawHub — Cohort Team Lead:** lead development of a platform that helps companies discover and evaluate Saudi interns through evidence of their work.
- **WorldSkills Shanghai 2026 — Software Testing:** represented Saudi Arabia after approximately four months of focused preparation across web, mobile, API, performance, and white-box testing.
- **Makkah Municipality — Software Engineering Intern:** built the initial prototype of a bilingual digital user-acceptance-testing platform and helped stabilise Version 1 for stakeholder review.
- **KAUST Academy AI:** selected among the **top 100 students from 14,000+ applicants** and completed the AI Specialisation and eight-week summer internship.
- **OnKith:** developed the privacy-model track from early sequence-tagging baselines to an INT8 DeBERTa deployment evaluated on IID, OOD, hard-negative, and Raspberry Pi benchmarks.
- **Software engineering:** coordinated a six-person graduation project and worked across requirements, backend/frontend implementation, testing, documentation, and repository governance.

---

## Selected work

<picture><img src="assets/cohort-mawhub.svg" alt="" width="40" align="right"></picture>

### [Cohort](https://cohort.mawhub.io/) · MawHub product, team lead

Cohort helps companies discover and evaluate Saudi interns through evidence of their work, skills, and progress. As **Team Lead**, I guide the platform's development, implement approved designs from our product designers, and build tools that turn evidence of interns' work into AI-assisted summaries for review.

`Technical leadership` `Applied AI` `Product development`

<picture><img src="assets/onkith.svg" alt="" width="40" align="right"></picture>

### [OnKith](https://github.com/YahyaAlsharif/OnKith) · privacy-preserving edge AI
[Website](https://onkith.online/) · [LinkedIn](https://www.linkedin.com/company/onkith/)

OnKith is a privacy-first local voice-processing system designed to remove personally identifying information before sensitive text leaves the device. I focused on the **privacy-model, data, evaluation, and deployment track**.

I helped evolve the privacy model from **BiLSTM → TinyBERT → DeBERTa-v3-xsmall**, built stronger leakage-aware data and evaluation protocols, and productionised the final model through **ONNX and INT8 quantisation**.

- **284,619** English rows and **2,088,335** labelled spans across **31 entity types**
- Frozen OOD typed F1 improved from **0.4649 → 0.6244**
- Private-character recall improved from **0.3209 → 0.8390**
- Hard-negative false-positive rate reduced from **0.6528 → 0.2361**
- Raspberry Pi 5 text benchmark: **0.9448 typed F1** at **62.4 ms median masking latency**

`PyTorch` `Transformers` `DeBERTa` `ONNX Runtime` `INT8` `Token Classification` `Raspberry Pi`

<picture><img src="assets/esas.svg" alt="" width="40" align="right"></picture>

### ESAS · graduation project (private repository)

**Experience Saudi As a Saudi** is a backend-first tourism marketplace prototype for locally curated Saudi experiences. I coordinated the **six-person team**, owned the repository and major project documentation, reviewed contributions, and contributed to implementation across the system.

The prototype uses **Java 21, Spring Boot, PostgreSQL, Flyway, Flutter, JWT-based security, REST APIs, and Docker**, with role-aware flows for **travelers, providers, and administrators**. Implemented areas include catalog browsing, authentication, cart and simulated checkout, booking flows, wishlist, provider onboarding/submission, and admin approval/moderation.

`Java` `Spring Boot` `PostgreSQL` `Flutter` `REST APIs` `Docker` `Software Engineering`

#### ESAS in Rust

Development continued beyond the original graduation prototype. We're rebuilding ESAS with **[Laravel for Rust](https://laravel.com/rust/docs)**, bringing the backend and frontend together through **Inertia** while revisiting the architecture and engineering decisions behind the original application.

`Rust` `Laravel for Rust` `Inertia` `React` `TypeScript` `PostgreSQL`

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/al-rukh-dark.svg"><img src="assets/al-rukh-light.svg" alt="" width="40" align="right"></picture>

### AL-RUKH · personal chess studio (private repository)

The opening has always been one of the weakest parts of my chess. I built AL-RUKH to give myself a better way to study, practise, and understand it.

- Designed as a fast, **offline-first desktop application** for studying chess openings
- Combines book study, interactive drills, and an analysis board for exploring variations and evaluating moves with **Stockfish**

`Rust` `Tauri` `TypeScript` `SQLite` `Stockfish`

### [kaust-cell-instance-segmentation](https://github.com/YahyaAlsharif/kaust-cell-instance-segmentation) · computer vision

Placed **3rd of 24 teams** in a KAUST Academy cell-instance segmentation challenge. My final single model used a **ConvNeXt-Tiny U-Net**, continuous per-instance distance prediction, object-centric sampling, and marker-controlled watershed.

Team private score, from my earlier two-model blend: **0.5472** · final single model: **0.5463** private, **0.8144** grouped-validation F1

`PyTorch` `ConvNeXt` `U-Net` `OpenCV` `Watershed`

### [Kaggle_inpainting_comp](https://github.com/YahyaAlsharif/Kaggle_inpainting_comp) · image inpainting

Built an MI-GAN reconstruction pipeline with test-matched dynamic masks, YuNet face filtering, fixed evaluation masks, and gated checkpoint selection.

Reconstructed all **8,000** test images and finished **3rd** with a private-leaderboard **FID of 12**.

`PyTorch` `MI-GAN` `OpenCV` `YuNet` `Clean-FID`

### [flappy_bird_challenge](https://github.com/YahyaAlsharif/flappy_bird_challenge) · reinforcement learning

Built a CPU-trained **Dueling Double DQN** with prioritised experience replay. Diagnosed a major training collapse from its evaluation history, then rebuilt it with Polyak-averaged target updates and stability-focused checkpoint selection.

First model, best episode: **5,120 pipes** · rebuilt model, unseen five-seed holdout mean: **400**

`PyTorch` `Gymnasium` `NumPy`

---

## Testing

Competition preparation and hands-on work with:

`Selenium` `Appium` `Postman` `Newman` `JMeter` `pytest`

Across:

**Web testing · Mobile testing · API testing · Performance testing · Automated testing**

---

## Tech

**Languages:** Python · Java · TypeScript · Rust · HTML/CSS  
**AI / ML:** PyTorch · Hugging Face Transformers · ONNX Runtime · TensorFlow Lite · OpenCV · NumPy  
**Software:** React · Vite · Tailwind CSS · REST APIs · Tauri · PostgreSQL · SQLite · Docker · Git · GitHub  
**Testing:** Selenium · Appium · Postman · Newman · JMeter · pytest

---

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/yahya-alsharif-204103304) · [MawHub GitHub](https://github.com/YahyaSAlsharif) · [Portfolio](https://yahyaalsharif.github.io/personal-dashboard/) · [Kaggle](https://www.kaggle.com/ghostylicious) · **yahya.alsharif567@gmail.com**
