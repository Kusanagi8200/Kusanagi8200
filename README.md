# **`THE KUZ NETWORK - LOCAL AI ECOSYSTEM`**

[![GITHUB](https://img.shields.io/badge/GITHUB-THE%20KUZ%20NETWORK-555555?style=flat-square&logo=github&logoColor=white)](https://github.com/Kusanagi8200/Kusanagi8200) [![WEBSITE](https://img.shields.io/badge/WEBSITE-KUZAI.ORG-FFFFFF?style=flat-square&labelColor=555555)](https://kuzai.org/) ![LOCAL AI](https://img.shields.io/badge/LOCAL%20AI-555555?style=flat-square) ![LINUX](https://img.shields.io/badge/LINUX-555555?style=flat-square) ![CUDA](https://img.shields.io/badge/CUDA-555555?style=flat-square)

**`BUILD LOCAL. KEEP CONTROL. OWN THE STACK.`**

<br>

![THE KUZ NETWORK](KUZAI-LLM3.png)

<br>

---

THE KUZ NETWORK is an independent, modular AI ecosystem covering Linux infrastructure, local inference, web applications, search, speech synthesis, repository retrieval, agent orchestration, telemetry and controlled language-model research.

[Official website](https://kuzai.org/) | [Public frontend demonstration](https://kuzai.org/demo/)

---

### **`PROJECT NAVIGATION`**

Explore the three project families below. The badges provide direct repository access; expand each project for technical context and documentation. Private repositories require GitHub authorization.

---

### **`KUZAI ECOSYSTEM`**

[![KUZAI.ORG-VS2](https://img.shields.io/badge/WEBSITE-KUZAI.ORG--VS2-79B8FF?style=flat-square&labelColor=555555)](https://github.com/Kusanagi8200/KUZAI.ORG-VS2) [![KUZAI-CHAT](https://img.shields.io/badge/APPLICATION-KUZAI--CHAT-79B8FF?style=flat-square&labelColor=555555)](https://github.com/Kusanagi8200/KUZAI-CHAT) [![KUZ-TENSA](https://img.shields.io/badge/INFERENCE-KUZ--TENSA-79B8FF?style=flat-square&labelColor=555555)](https://github.com/Kusanagi8200/KUZ-TENSA) [![KUZAI-AGENTS](https://img.shields.io/badge/AGENTS-KUZAI--AGENTS-79B8FF?style=flat-square&labelColor=555555)](https://github.com/Kusanagi8200/KUZAI-AGENTS) [![KUZAI-MONITOR](https://img.shields.io/badge/TELEMETRY-KUZAI--MONITOR-79B8FF?style=flat-square&labelColor=555555)](https://github.com/Kusanagi8200/KUZAI-MONITOR)

The operational AI stack brings together the public website, private conversational interface, shared inference engine, supervised agents and live monitoring. Each component has a distinct responsibility and can evolve independently while retaining local operator control.

<details>
<summary><strong><code>KUZAI.ORG - PUBLIC WEBSITE AND DEMONSTRATION</code></strong></summary>

<br>

<p align="center">
  <img src="https://raw.githubusercontent.com/Kusanagi8200/KUZAI.ORG-VS2/main/KUZAI-AI-SITE%20.png" alt="KUZAI.ORG - public website interface" width="100%">
</p>

<br>

The website is the public entry point for the network. Its Apache/PHP application presents the portfolio and provides a browser-based demonstration of the chat interface without exposing the private inference service.

**`KEY FEATURES`**

- Project presentation and technical documentation
- HTML/CSS/JavaScript and PHP frontend
- isolated public demonstration

**`PROJECT CONTEXT`**

Public project presentation, technical documentation and isolated frontend demonstration. The public demo does not connect to the private inference engine.

[Website](https://kuzai.org/)

**`GITHUB REPOSITORY`**

https://github.com/Kusanagi8200/KUZAI.ORG-VS2

</details>

---

<details>
<summary><strong><code>KUZAI-CHAT - LOCAL AI APPLICATION</code></strong></summary>

<br>

<p align="center">
  <img src="https://raw.githubusercontent.com/Kusanagi8200/KUZAI-CHAT/main/%20KUZAI-CHAT.png" alt="KUZAI-CHAT - local AI application interface" width="100%">
</p>

<br>

KUZAI-CHAT is the user-facing interface of the local AI environment. It combines conversational inference with optional search, speech and document workflows, keeping the model service separate from the web application.

**`KEY FEATURES`**

- Configurable assistant profiles and system prompts
- streamed chat responses
- document upload and analysis
- SearXNG search
- Piper text-to-speech
- repository retrieval workflows

**`PROJECT CONTEXT`**

Private local chat, file analysis, SearXNG web search, Piper voice synthesis, configurable assistant profiles and Git-RAG workflows. The application uses the shared Extensa inference backend and exposes observed generation throughput. Git-RAG embedding compatibility remains a separate qualification scope.
[Public frontend demo](https://kuzai.org/demo/)

**`GITHUB REPOSITORY`**

https://github.com/Kusanagi8200/KUZAI-CHAT

</details>

---

<details>
<summary><strong><code>KUZ-TENSA - LOCAL INFERENCE ENGINE</code></strong></summary>

<br>

<p align="center">
  <img src="https://raw.githubusercontent.com/Kusanagi8200/KUZ-TENSA/main/KUZ-TENSA.jpeg" alt="KUZ-TENSA - Extensa v0.8.2 and Qwen4-35B-A3B local inference" width="100%">
</p>

<br>

KUZ-TENSA evaluates and operates a shared GPU-accelerated inference backend for the ecosystem. Its architecture targets efficient execution of a mixture-of-experts model on constrained local hardware, with documented runtime qualification and benchmark protocols.

**`KEY FEATURES`**

- Extensa engine
- NVFP4 model execution
- DFlash2 speculative decoding
- INT8 KV cache
- OpenAI-compatible API and streaming
- reproducible performance qualification

**`PROJECT CONTEXT`**

Shared local inference service using Extensa v0.8.2 and Qwen4-35B-A3B NVFP4 MoE, DFlash2 speculative decoding and INT8 KV cache. OpenAI-compatible REST, SSE and tool calling are qualified. The deployed context is 16,384 tokens; 131,072 tokens were experimentally qualified, not enabled in production.

**`GITHUB REPOSITORY`**

https://github.com/Kusanagi8200/KUZ-TENSA

</details>

---

<details>
<summary><strong><code>KUZAI-AGENTS - LOCAL AGENT ORCHESTRATION</code></strong></summary>

<br>

<p align="center">
  <img src="https://raw.githubusercontent.com/Kusanagi8200/KUZAI-AGENTS/main/KUZ-AGENTS.png" alt="KUZAI-AGENTS - local agent orchestration architecture" width="100%">
</p>

<br>

The agent framework separates model-generated proposals from authorized technical actions. It provides supervised workflows for repository and operational tasks while retaining explicit boundaries around execution and research decisions.

**`KEY FEATURES`**

- Python orchestration
- bounded tools
- SQLite event telemetry
- traceable execution
- operator-controlled authorization

**`PROJECT CONTEXT`**

Python framework for supervised local agents, bounded tool execution, SQLite telemetry and traceable technical workflows. Uses the shared Extensa backend; scientific decisions and training remain under explicit operator control.

**`GITHUB REPOSITORY`**

https://github.com/Kusanagi8200/KUZAI-AGENTS

</details>

---

<details>
<summary><strong><code>KUZAI-MONITOR - LIVE TELEMETRY</code></strong></summary>

<br>

The monitoring application provides an independent view of the local runtime and host resources. Its purpose is to make inference behavior and resource consumption observable without treating aggregate processed-token counters as isolated decode benchmarks.

**`KEY FEATURES`**

- PHP dashboard
- GPU and CUDA health
- inference counters
- expert and KV cache telemetry
- agent and training status

**`PROJECT CONTEXT`**

Independent PHP dashboard for native Extensa counters, observed processed-token throughput, CUDA health, expert cache, DFlash2, KV cache, GPU and Linux resources, agent and training telemetry. Observed throughput is not isolated decode speed.

<br>

![KUZAI-MONITOR](https://github.com/Kusanagi8200/KUZAI-MONITOR/blob/main/KUZ-MONITOR2.png?raw=true)

<br>

**`GITHUB REPOSITORY`**

https://github.com/Kusanagi8200/KUZAI-MONITOR

</details>

---

### **`LLM RESEARCH & DEVELOPMENT`**

[![Mini-Kuzai](https://img.shields.io/badge/RESEARCH-MINI--KUZAI-CB9BFF?style=flat-square&labelColor=555555)](https://github.com/Kusanagi8200/Mini-Kuzai) [![KUZAI-TRAIN](https://img.shields.io/badge/TRAINING-KUZAI--TRAIN-CB9BFF?style=flat-square&labelColor=555555)](https://github.com/Kusanagi8200/KUZAI-TRAIN)

This research branch explores language-model construction from first principles, with controlled datasets, reproducible evaluation and dedicated training infrastructure. It is distinct from the operational Qwen inference stack: external models can assist research but do not replace scientific validation.

<details>
<summary><strong><code>MINI-KUZAI - LLM FROM SCRATCH</code></strong></summary>

<br>

Mini-Kuzai investigates the complete language-model development lifecycle, from architecture and data preparation to training and independent evaluation. Versioned experiments and explicit gates distinguish research evidence from operational claims.

**`KEY FEATURES`**

- Transformer architecture
- Python and PyTorch
- controlled dataset partitions
- experimental checkpoints
- reproducible evaluation and versioned research documentation

**`PROJECT CONTEXT`**

Independent research into Transformer architecture, controlled datasets, reproducible evaluation and language-model development from scratch. Phase 03 includes an experimental checkpoint of approximately 1.18 million parameters. V86 is closed; V87 has not started. Extensa is an external assistant, not a replacement for the Mini-Kuzai research model.
[Project presentation](https://kuzai.org/index.php?page=mini-kuzai)

<br>

![Mini-Kuzai project](https://raw.githubusercontent.com/Kusanagi8200/Mini-Kuzai/main/Mini-Kuzai-Project.png)

<br>

**`GITHUB REPOSITORY`**

https://github.com/Kusanagi8200/Mini-Kuzai

</details>

---

<details>
<summary><strong><code>KUZAI-TRAIN - TRAINING RESEARCH INFRASTRUCTURE</code></strong></summary>

<br>

This project provides the engineering layer around Mini-Kuzai experiments. It qualifies the local compute environment and exposes training-related status while leaving scientific decisions and execution authorization with Mini-Kuzai.

**`KEY FEATURES`**

- CUDA and PyTorch runtime qualification
- controlled training preflight
- status interfaces and read-only telemetry
- explicit execution guards

**`PROJECT CONTEXT`**

Technical support for controlled Mini-Kuzai training, runtime qualification and read-only telemetry. Mini-Kuzai retains scientific authority; no new training is authorized.

**`GITHUB REPOSITORY`**

https://github.com/Kusanagi8200/KUZAI-TRAIN

</details>

---

### **`CONNECTED SERVICES & EXPERIMENTAL LABS`**

[![Mini-Kuzai_YOUTUBE](https://img.shields.io/badge/MEDIA-MINI--KUZAI_YOUTUBE-64D8E8?style=flat-square&labelColor=555555)](https://github.com/Kusanagi8200/Mini-Kuzai_YOUTUBE) [![KUZ-DIN](https://img.shields.io/badge/LINKEDIN-KUZ--DIN-64D8E8?style=flat-square&labelColor=555555)](https://github.com/Kusanagi8200/KUZ-DIN) [![KUZ-TERMUX-RESULTS](https://img.shields.io/badge/ANDROID-KUZ--TERMUX--RESULTS-64D8E8?style=flat-square&labelColor=555555)](https://github.com/Kusanagi8200/KUZ-TERMUX-RESULTS) [![KUZCOIN](https://img.shields.io/badge/CRYPTO%20LAB-KUZCOIN-64D8E8?style=flat-square&labelColor=555555)](https://github.com/Kusanagi8200/KUZCOIN)

Complementary projects extend the ecosystem into media production, controlled external publication, mobile experimentation and blockchain research. These are separate functional domains rather than mandatory dependencies of the local AI runtime.

<details>
<summary><strong><code>MINI-KUZAI_YOUTUBE - MEDIA AUTOMATION</code></strong></summary>

<br>

The media pipeline converts validated development reports into branded vertical videos. It separates content preparation, rendering and publication so that technical progress can be communicated without bypassing publication controls.

**`KEY FEATURES`**

- Script and narration preparation
- Piper speech synthesis
- vertical video rendering
- consistent branding
- controlled YouTube publication

**`PROJECT CONTEXT`**

Automated short-form video production from validated Mini-Kuzai development information, with Piper narration, background music and controlled publication.

**`GITHUB REPOSITORY`**

https://github.com/Kusanagi8200/Mini-Kuzai_YOUTUBE

</details>

---

<details>
<summary><strong><code>KUZ-DIN - LINKEDIN INTEGRATION</code></strong></summary>

<br>

KUZ-DIN is a dedicated integration node for controlled LinkedIn data exchange and publication workflows. It bridges selected network content and external communication while keeping credentials and private data outside the public profile.

**`KEY FEATURES`**

- Data integration
- controlled exports and publication
- Python service architecture
- restricted repository access

**`PROJECT CONTEXT`**

Private component for controlled LinkedIn data exchange and publication. Repository access is restricted.

**`GITHUB REPOSITORY`**

https://github.com/Kusanagi8200/KUZ-DIN

</details>

---

<details>
<summary><strong><code>KUZ-TERMUX-RESULTS - MOBILE LAB</code></strong></summary>

<br>

<p align="center">
  <img src="https://github.com/Kusanagi8200/KUZ-TERMUX-RESULTS/blob/main/KUZ-RESULTS.png?raw=true" alt="KUZ-TERMUX-RESULTS - mobile diagnostics and controlled archival" width="100%">
</p>

<br>

*Illustration hosted in the private project repository; authorized access may be required.*

This mobile laboratory provides a traceable channel for collecting command outputs from Android devices using Termux. It supports technical diagnostics and archival workflows without making raw device information public.

**`KEY FEATURES`**

- Android and Termux
- Bash command-result capture
- controlled GitHub archival
- restricted repository access

**`PROJECT CONTEXT`**

Private Android and Termux component for controlled capture and archival of command results. Repository access is restricted.

**`GITHUB REPOSITORY`**

https://github.com/Kusanagi8200/KUZ-TERMUX-RESULTS

</details>

---

<details>
<summary><strong><code>KUZCOIN - CRYPTO LAB</code></strong></summary>

<br>

KUZCOIN is a separate blockchain experimentation project. It explores the lifecycle of an ERC-20 test token and the interaction between EVM-compatible wallets and a test network, independently of the AI inference stack.

**`KEY FEATURES`**

- ERC-20 test token
- Base Sepolia testnet
- wallet interaction and token transfers
- experimental documentation

**`PROJECT CONTEXT`**

Experimental ERC-20 test token laboratory on Base Sepolia, focused on blockchain and wallet experimentation.

**`GITHUB REPOSITORY`**

https://github.com/Kusanagi8200/KUZCOIN

</details>

---

### **`INFRASTRUCTURE & ARCHITECTURE`**

![LINUX](https://img.shields.io/badge/LINUX-555555?style=flat-square) ![SYSTEMD](https://img.shields.io/badge/SYSTEMD-555555?style=flat-square) ![APACHE2](https://img.shields.io/badge/APACHE2-555555?style=flat-square) ![PHP](https://img.shields.io/badge/PHP-555555?style=flat-square) ![PYTHON](https://img.shields.io/badge/PYTHON-555555?style=flat-square) ![CUDA](https://img.shields.io/badge/CUDA-555555?style=flat-square) ![EXTENSA](https://img.shields.io/badge/EXTENSA-555555?style=flat-square) ![GIT](https://img.shields.io/badge/GIT-555555?style=flat-square)

The infrastructure combines a locally hosted inference and research environment with a public web presence. The following sections document the technology stack, reference hardware, application flows and maintenance practices. Historical diagrams may reflect earlier architecture revisions.

<details>
<summary><strong><code>LOCAL AI STACK</code></strong></summary>

<br>

| Layer | Technology |
| --- | --- |
| Host and supervision | Linux, systemd |
| Web application | Apache2, PHP, JavaScript, CSS |
| Inference | Extensa v0.8.2, Qwen4-35B-A3B NVFP4 |
| Acceleration | CUDA, DFlash2, INT8 KV cache |
| Search and speech | SearXNG, Piper TTS |
| Retrieval | Git-RAG |
| Orchestration | Python, KUZAI-AGENTS, SQLite |
| Observability | KUZAI-MONITOR |
| Research | Mini-Kuzai, KUZAI-TRAIN, PyTorch |
| Technical workflows | GitHub Actions, GOGIT |

</details>

---

<details>
<summary><strong><code>REFERENCE HARDWARE</code></strong></summary>

<br>

Intel Core i9-13900H, 32 GB RAM, NVIDIA RTX 5060 Laptop GPU with 8 GB VRAM. The shared inference service is hosted locally on FHC2.

</details>

---

<details>
<summary><strong><code>THE KUZ NETWORK LAB</code></strong></summary>

<br>

The laboratory is the physical environment supporting local inference, application services, experiments and technical supervision.

<br>

<picture>
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Kusanagi8200/Kusanagi8200/blob/main/1782812943291.png">
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/Kusanagi8200/Kusanagi8200/blob/main/1782812943291.png">
 <img alt="THE KUZ NETWORK illustration" src="https://github.com/Kusanagi8200/Kusanagi8200/blob/main/1782812943291.png">
</picture>

<br>

</details>

---

<details>
<summary><strong><code>KUZAI - CORE CHAT-WEB</code></strong></summary>

<br>

This diagram documents the relationship between the browser interface, application layer and supporting AI services.

<br>

<picture>
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Kusanagi8200/KUZAI-CHAT/blob/main/02-KUZAI-CHAT-SYNOPTIC.png">
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/Kusanagi8200/KUZAI-CHAT/blob/main/02-KUZAI-CHAT-SYNOPTIC.png">
 <img alt="THE KUZ NETWORK illustration" src="https://github.com/Kusanagi8200/KUZAI-CHAT/blob/main/02-KUZAI-CHAT-SYNOPTIC.png">
</picture>

<br>

</details>

---

<details>
<summary><strong><code>KUZAI - VOICE SYNTHESIS</code></strong></summary>

<br>

The speech synthesis workflow converts assistant text into audio using local Piper TTS.

<br>

<picture>
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Kusanagi8200/KUZAI-CHAT/blob/main/KUZAI-SYNOPTIC2.png">
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/Kusanagi8200/KUZAI-CHAT/blob/main/KUZAI-SYNOPTIC2.png">
 <img alt="THE KUZ NETWORK illustration" src="https://github.com/Kusanagi8200/KUZAI-CHAT/blob/main/KUZAI-SYNOPTIC2.png">
</picture>

<br>

</details>

---

<details>
<summary><strong><code>KUZAI - GIT-RAG SYNOPTIC</code></strong></summary>

<br>

Repository retrieval supplies relevant technical context to the assistant. Embedding compatibility with the current inference backend remains a separate qualification scope.

<br>

<picture>
 <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Kusanagi8200/KUZAI-CHAT/blob/main/01-KUZAI-SYNOPTIC-GIT-RAG.png">
 <source media="(prefers-color-scheme: light)" srcset="https://github.com/Kusanagi8200/KUZAI-CHAT/blob/main/01-KUZAI-SYNOPTIC-GIT-RAG.png">
 <img alt="THE KUZ NETWORK illustration" src="https://github.com/Kusanagi8200/KUZAI-CHAT/blob/main/01-KUZAI-SYNOPTIC-GIT-RAG.png">
</picture>

<br>

</details>

---

<details>
<summary><strong><code>MINI-KUZAI - RESEARCH SYNOPTIC</code></strong></summary>

<br>

The longer-term objective is to become a possible additional model in the KUZAI environment, subject to successful training, independent evaluation and runtime integration.

<br>

![Mini-Kuzai research synoptic](MINI-KUZAI%20Project%20Synoptic%20Dashboard.png)

<br>

</details>

---

<details>
<summary><strong><code>TECHNICAL MAINTENANCE</code></strong></summary>

<br>

[MAJ-THEKUZNETWORK](MAJ-THEKUZNETWORK.md) documents technical maintenance.

</details>

---

##### **`THE KUZ NETWORK - KUSANAGI8200 - @2026`**
