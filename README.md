<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1200&color=58A6FF&center=true&vCenter=true&width=720&lines=Hi%2C+I'm+Aditya+Rallapalli+%F0%9F%91%8B;I+build+LLM+systems+and+the+infra+under+them;Inference+serving+%C2%B7+Multi-agent+pipelines+%C2%B7+AI+safety;I+write+the+prediction+down+first." alt="Typing intro" />

**AI/ML Engineer · LLM Inference & Distributed Systems · MS Data Science @ Arizona State University (Dec 2026)**

<a href="https://adityarallapalli.com"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
<a href="https://linkedin.com/in/aditya-rallapalli"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:aditya.rallapalli0902@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://x.com/Raditya_1309"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/></a>

</div>

---

### 👋 About

I build production AI systems and measure them honestly. Every experiment I run follows the same loop: **write the prediction down, run it on real hardware against a measured noise floor, then explain the result down to the kernel or scheduler decision behind it.** Predictions that fail get reported as failed.

- 🔭 **Working on:** LLM inference serving (vLLM, KV cache, tensor parallelism), multi-agent systems, and AI safety guardrails
- 🧠 **Ask me about:** why your vLLM config is slower than it should be, prompt-injection defense, RAG evals, LSM trees
- 💼 **Open to:** AI/ML Engineer, LLM Infrastructure, and Backend roles starting 2027
- ♟️ **Off the clock:** tennis, and watching 6-hour live chess streams without regret

---

### ⭐ Flagship Work

<table>
<tr>
<td width="50%" valign="top">

#### ⚡ [llm-serving-perf](https://github.com/Raditya0902/llm-serving-perf)
Measuring and explaining LLM serving performance on 7 NVIDIA GPU types (A40 → H100 SXM5) with vLLM.

- Found a hidden **6.8x attention penalty** in mixed prefill/decode batches, confirmed with Nsight Compute DRAM counters; a one-flag backend switch gave **+60% throughput**
- Showed TP=2 is a **1.65x win on NVLink but 0.70x on PCIe**
- 49-run capacity study with **pre-registered predictions** and a 0.8% A/A noise floor

`vLLM` `CUDA` `NCCL` `Nsight` `PyTorch`

</td>
<td width="50%" valign="top">

#### 🔐 [SentinelMesh](https://github.com/Raditya0902/sentinelmesh)
Policy-enforced multi-agent orchestration with a custom **Go Deep Prompt Inspection proxy** sitting between agents and tools.

- Blocks prompt injection, PII leakage, and RBAC violations in real time
- Policy enforcement lives outside the LLM, so a jailbroken agent still can't act out of bounds

`LangGraph` `Go` `ChromaDB` `FastAPI` `Docker`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🚨 [Incident Response System](https://github.com/Raditya0902/multi-agent-production-incident-response-system)
Autonomous incident pipeline: diagnoses production errors, generates and tests a patch, drafts the customer reply, and opens a GitHub PR, with a **human-in-the-loop approval gate** before anything ships.

`LangGraph` `Groq` `ChromaDB` `GitHub API` `Streamlit`

</td>
<td width="50%" valign="top">

#### 🗃️ [lsmdb](https://github.com/Raditya0902/lsmdb)
LevelDB-style LSM-tree key-value store **built from scratch in Go**: WAL, per-SSTable Bloom filters, size-tiered compaction. Benchmarked head-to-head against SQLite across 10 workloads.

`Go` `Storage Engines` `Benchmarking`

</td>
</tr>
</table>

---

### 🧩 More Projects

**LLM Inference & Systems**
| Project | What it shows |
|---|---|
| [vLLM Benchmarking Harness](https://github.com/Raditya0902/vLLM-inference-benchmarking-harness) | Throughput, latency percentiles, GPU memory and $/1M tokens for vLLM (fp16/AWQ/GPTQ) vs. HF baseline. Found and fixed a kernel-config bug behind a **4.2x regression** (recovered to 2187.9 tok/s @ c=32) |
| [Mini Feature Store](https://github.com/Raditya0902/mini-feature-store) | Point-in-time correct feature store (Parquet offline, Redis online, YAML registry) that prevents training-time leakage in historical joins |

**Agents**
| Project | What it shows |
|---|---|
| [Computer-Use Automation Agent](https://github.com/Raditya0902/interface-ai-computer-use-agent) | LLM discovers a UI workflow **once**, records it as a typed, versioned artifact, then replays it deterministically with no model in the loop. Human escalation hands over the same live browser session. 564 tests |
| [Clinic Voice Agent](https://github.com/Raditya0902/clinic-voice-agent) | Real-time phone agent on raw Twilio Media Streams: STT → LangGraph → TTS, no hosted voice platform |

**RAG & Evals**
| Project | What it shows |
|---|---|
| [RAG RBAC Chatbot](https://github.com/Raditya0902/rag-rbac-chatbot) | Namespace-scoped retrieval, JWT auth, hybrid BM25 + vector search, PII redaction, Llama Guard. **RAGAS faithfulness 0.91** |
| [Chess Fundamentals RAG Tutor](https://github.com/Raditya0902/chess-fundamentals-rag-tutor) | Multi-modal RAG retrieving by text **and** board position (FEN). 91.7% FEN extraction, 0.875 hit rate; faithfulness missed target (0.65 vs 0.75) and the root cause is documented |

**ML Research**
| Project | What it shows |
|---|---|
| [PEFT Reasoning Comparison](https://github.com/Raditya0902/peft-reasoning-comparison) | LoRA vs DoRA vs IA3 vs zero/few-shot on GSM8K under a fixed compute budget |
| [Diffusion Code Refactoring](https://github.com/Raditya0902/diffuse-refactor) | Discrete diffusion decoding (LLaDA 1.5 + Path-Guided Unmasking) vs. autoregressive baselines on code refactoring |

**Data Science**
| Project | What it shows |
|---|---|
| [ShopSphere DS Portfolio](https://github.com/Raditya0902/shopsphere-ds-portfolio) | Three case studies on one shared synthetic business: A/B testing with CUPED (**+6.9% conversion, p=0.036**), hierarchical forecasting (**78–90% lower inventory cost**), and a churn model served via MLflow + FastAPI with drift monitoring (**AUC 0.74 vs 0.57**) |

---

### 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,go,ts,java,cpp,pytorch,fastapi,docker,kubernetes,kafka,redis,aws,postgres,mongodb,grafana,prometheus,git,linux&perline=9" alt="Tech stack" />
</p>

<p align="center">
  <b>AI / LLM:</b> vLLM · PyTorch · HF Transformers · PEFT · LangGraph · LangChain · ChromaDB<br/>
  <b>Safety & Evals:</b> Llama Guard · Prompt-injection defense · PII redaction · RAGAS · LangSmith<br/>
  <b>Profiling & Infra:</b> Nsight Systems / Compute · NCCL · Prometheus · Grafana · Spark · Neo4j
</p>

---

### 📈 Activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Raditya0902&theme=tokyonight&hide_border=true" alt="GitHub streak" width="60%" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Raditya0902/Raditya0902/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Raditya0902/Raditya0902/output/github-snake.svg" />
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/Raditya0902/Raditya0902/output/github-snake.svg" />
  </picture>
</p>

---

<div align="center">

**Let's talk LLM infra, agents, or chess openings.** 📫 [aditya.rallapalli0902@gmail.com](mailto:aditya.rallapalli0902@gmail.com)

</div>
