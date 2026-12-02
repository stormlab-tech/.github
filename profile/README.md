<div align="center">

# ⚡ StormLab Technologies

### *Severe Convective Analytics Engine & Platform*

**A proprietary platform for high-precision analysis of severe convective weather.**

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-REST%20API-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/features/actions)
![Private Core](https://img.shields.io/badge/Core-Proprietary-6e40c9?style=for-the-badge&logo=shield&logoColor=white)

</div>

---

**StormLab** is a closed-source analytics platform built for professional storm chasers and meteorologists. It combines fundamental atmospheric physics with modern AI to turn raw soundings and model data into decisive severe-weather intelligence — in seconds, not hours.

The platform is engineered around one hardened compute core: SPC-standard severe indices, Effective Inflow Layer calculations, and publication-quality diagnostics, delivered through secure, documented interfaces.

---

## 🚀 Platform Features

- 🌪 **High-Precision Core** — A proprietary engine computing STP, SCP, CAPE, SRH and related indices to SPC standards, including the Effective Inflow Layer.
- 📊 **Advanced Rendering** — Skew-T log-P diagrams, hodographs, and 48-hour Severe Meteograms with clearly marked Peak Threat Windows.
- 🧠 **AI Analysis** — A built-in analyst (Groq, Gemini, with local fallback) that explains the physics behind the numbers — grounded in the computed data, not speculation.
- 🔌 **Multi-Platform Access** — Secure REST API access to all computations, with official clients for Telegram and Discord, and a web frontend on the roadmap.

---

## 🏗 Architecture

StormLab follows a **thick core — thin clients** design. Clients are lightweight presentation layers; every meteorological computation, rendering step, and AI interpretation happens inside a single auditable, proprietary engine behind the API.

```mermaid
graph TD
    User[User / Storm Chaser] --> TG[Telegram Client]
    User --> DS[Discord Client]
    User --> Web["Web Frontend (Coming Soon)"]

    TG --> API[StormLab REST API]
    DS --> API
    Web --> API

    API --> Core[Proprietary Core Engine: MetPy & SPC Math]
    Core --> Clients[External Data: Open-Meteo, RainViewer]

    classDef edge fill:#0b3d91,stroke:#4aa3ff,stroke-width:2px,color:#fff;
    classDef core fill:#1b1b1f,stroke:#ff7a00,stroke-width:2px,color:#fff;
    class User,TG,DS,Web edge;
    class API,Core,Clients core;
```

- **Single source of truth** — indices, diagrams, and AI reasoning are implemented once in the core and served consistently to every client.
- **Stateless clients** — Telegram, Discord, and future frontends hold no meteorological logic and can scale independently.
- **Controlled data pipeline** — upstream model and radar feeds (Open-Meteo, RainViewer) are normalized behind one stable internal interface.

---

## 📚 Repositories & Documentation

| Resource | Description |
|---|---|
| **[stormlab-docs](https://github.com/stormlab-tech/stormlab-docs)** | The official documentation portal — API reference, architecture overview, and integration guides. |

> **Note:** The source code of the core engine (backend) and the Telegram/Discord clients is the intellectual property of StormLab Technologies and is not distributed publicly. Access to the API and platform is provided under commercial terms.

---

## 🧰 Tech Stack

- **Backend Core** — Python 3.12, FastAPI, Uvicorn
- **Meteorology & Rendering** — MetPy, NumPy, Pandas, Matplotlib
- **AI Orchestration** — Groq API, Google Gemini, OpenAI-compatible LLMs
- **Infrastructure** — Docker, Docker Compose, GitHub Actions, uv

---

## 🤝 Get Involved

📖 **Documentation:** [stormlab-tech.github.io/stormlab-docs](https://stormlab-tech.github.io/stormlab-docs/)

We collaborate with **Frontend and Backend developers** as well as **meteorologists**. Whether you are interested in API access, joining the team, or discussing a partnership — we would like to hear from you.

---

<div align="center">

**StormLab Technologies** — *Precision meteorology, engineered for the storm.*

</div>
