<div align="center">
  <img src="assets/banner-v2.svg" alt="Xiaotong Mi — I build robots that hold steady and models that explain themselves." width="100%">

  <br>

  [![GitHub](https://img.shields.io/badge/GitHub-139167-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/139167)
  [![Followers](https://img.shields.io/github/followers/139167?style=for-the-badge&logo=github&label=Followers)](https://github.com/139167?tab=followers)
</div>

## About

I'm **Xiaotong Mi** (MMiter), a high-school researcher in Shanghai. My work sits at the intersection of reinforcement learning, robotics, and interpretable machine learning — with a preference for systems that leave the lab.

**Two threads, five years and counting:**

- 🔧 **Hardware** — Arduino sensors (2021) → STM32 + PID + mecanum-wheel formation control (2023) → MOS digital circuits (2024) → ROS 2 + PPO + MuJoCo for disturbance-resistant manipulation (2025–present).
- 🤖 **AI** — Chinese text statistics (2022) → GPT-2 and knowledge-graph retrieval (2023) → edge computer vision on a Jetson Nano (2023) → interpretable LSTM + LLM forecasting (2025) → MediaPipe + DTW action scoring (2026).

## Flagship projects

| Project | Problem → what I built |
| --- | --- |
| **[DSC-PPO](https://github.com/139167/DSC-PPO)** | At 1× disturbance, clean-trained PPO reached 99.6% under the first-arrival metric, but only 24.9% when the target had to be held for 0.4 s. I reshaped the reward — terminal damping, an anti-rebound penalty, soft joint-limit margins — and raised simulated steady-hold success to 100% at 1× and 99.2% at 2×. Sole-authored technical report, MuJoCo benchmark, and ROS 2 reference code included. |
| **[MathModeling-StockPrediction](https://github.com/139167/MathModeling-StockPrediction)** | Price-only models ignore market text; text-only models ignore price. An interpretable LSTM combines market variables with LLM-scored forum sentiment to forecast the SSE 50 Index, with SHAP analysis exposing feature contributions. Poster, IEEE ICDM 2026 Teen Track. |
| **[NatureView](https://github.com/139167/NatureView)** | What does a game engine actually do? An in-progress, deterministic real-time nature runtime built from scratch in C++20 — procedural terrain and rivers, unified weather and lighting, a macOS Metal host, a Windows DX12 device probe, and a synchronized soundscape. No Unreal Engine, no Unity. |
| **[SportsEvaluation](https://github.com/139167/SportsEvaluation)** | Assessing a movement by eye is subjective and hard to scale. MediaPipe Pose extracts six joint-angle time series; DTW aligns the performer's sequence with a reference performance; a weighted 0–100 score makes the result reproducible. |
| **[jetson-fruit-scale](https://github.com/139167/jetson-fruit-scale)** | A self-service fruit scale that both identifies and weighs produce: ResNet-18 classification and an HX711 load cell on a Jetson Nano, with a full-screen PyQt5 checkout UI. My first edge-AI build (2023). |
| **[WaterPurifier](https://github.com/139167/WaterPurifier)** | At remote grazing sites, safe water is hard to guarantee. This ESP8266 controller sequences the pump, drain, and de-aeration cycles, reads TDS and flow, drives a 20×4 LCD, and reports telemetry over MQTT. Co-inventor on a filed CNIPA patent application; Conrad Challenge China finalist with the Energy & Environment Silver Award. |

<details>
<summary><b>More projects</b> — systems, AI applications, math modeling &amp; hardware</summary>

**Systems &amp; low-level**

- **[LocalChat](https://github.com/139167/LocalChat)** — C++ / Qt 6 LAN messenger: UDP discovery, TCP sessions, AES-256-GCM encrypted chat, and chunked file transfer.
- **[GeneralWebServer](https://github.com/139167/GeneralWebServer)** — static HTTP/1.1 server in C: POSIX sockets, MIME detection, custom 404, and path-traversal protection.
- **[TsunPlayer](https://github.com/139167/TsunPlayer)** — terminal music player in Rust: ratatui TUI, rodio playback, playlists, shuffle, and repeat.
- **[blockchain](https://github.com/139167/blockchain)** — minimal blockchain in Rust: PoW, transaction pool, libp2p P2P broadcast, JSON persistence, and an interactive REPL.
- **[ecc-and-sm2](https://github.com/139167/ecc-and-sm2)** — elliptic-curve cryptography: SM2 with BouncyCastle alongside a hand-written ECC implementation built from finite-field arithmetic up.

**AI &amp; decision-making**

- **[skyweave](https://github.com/139167/skyweave)** — interpretable multi-task air-combat simulation and multi-agent decision-making platform.
- **[tetris-auto](https://github.com/139167/tetris-auto)** — Spin Lab: a Tetris rule engine, lookahead planner, and experiment workbench, plus a userscript that reads the board from a web client.
- **[nlp-document-retrieval](https://github.com/139167/nlp-document-retrieval)** — five document-retrieval experiments, from TF-IDF to GPT-2 and knowledge-graph expansion, including the paths that failed.
- **[yolo-detection-demo](https://github.com/139167/yolo-detection-demo)** — YOLOv8 real-time webcam demos for object detection and human pose estimation.
- **[Career-Testing-Platform](https://github.com/139167/Career-Testing-Platform)** — career and psychological assessment platform: five instruments, 263 questions, automated reports, counselor review, and audit logs.
- **[sdg6_cup_client](https://github.com/139167/sdg6_cup_client)** — AquaPulse smart water-testing cup: BLE sensing, a Nuxt 3 client, and a FastAPI + random-forest backend (team project).

**Math modeling &amp; data**

- **[can-cutting-optimization](https://github.com/139167/can-cutting-optimization)** — cutting-stock planning as a mixed-integer program.
- **[cpi-clustering-regression](https://github.com/139167/cpi-clustering-regression)** — Chinese city income and CPI analysis with K-Means clustering and linear regression.
- **[water-quality-index](https://github.com/139167/water-quality-index)** — water quality index (WQI) calculation from three microbial indicators.
- **[shanghai-travel-route-dijkstra](https://github.com/139167/shanghai-travel-route-dijkstra)** — Shanghai sightseeing route planning with Dijkstra and MST pruning.

**Hardware &amp; desktop**

- **[MathAssistant](https://github.com/139167/MathAssistant)** — Android math learning assistant built with Kotlin and Jetpack Compose, with Dify-powered Q&amp;A and photo grading.
- **[Sudoku](https://github.com/139167/Sudoku)** — desktop Sudoku in C++ and OpenGL, with unique-solution puzzle generation and a live timer.

</details>

## Toolbox

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)

**AI, robotics &amp; vision**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![MuJoCo](https://img.shields.io/badge/MuJoCo-1F6FEB?style=flat-square)
![Stable-Baselines3](https://img.shields.io/badge/Stable--Baselines3-2EA44F?style=flat-square)
![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

**Web, desktop &amp; graphics**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Nuxt](https://img.shields.io/badge/Nuxt-00DC82?style=flat-square&logo=nuxt&logoColor=white)
![Dify](https://img.shields.io/badge/Dify-1C64F2?style=flat-square)
![Qt](https://img.shields.io/badge/Qt-41CD52?style=flat-square&logo=qt&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-5586A4?style=flat-square)
![Metal](https://img.shields.io/badge/Metal-555555?style=flat-square)

**Hardware**

![ESP8266](https://img.shields.io/badge/ESP8266-000000?style=flat-square&logo=espressif&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-000000?style=flat-square&logo=espressif&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![Jetson Nano](https://img.shields.io/badge/Jetson_Nano-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)

---

*Projects from 2021–2026 were developed locally over the years and brought to GitHub in December 2026; commit histories and in-repo docs reflect each project's actual timeline. Team projects are marked as such; everything else is my own work.*

<div align="center">
  <sub>Thanks for stopping by. If a project catches your eye, feel free to open an issue or PR.</sub>
</div>
