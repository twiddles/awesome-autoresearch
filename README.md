# 🔬 Awesome AutoResearch — Curated Guide

> **A unified, curated index of autonomous research loops, AI research agents, and self-improving systems.**
>
> Compiled on 2026-03-24 from [WecoAI/awesome-autoresearch](https://github.com/WecoAI/awesome-autoresearch), [alvinunreal/awesome-autoresearch](https://github.com/alvinunreal/awesome-autoresearch), [auto-res/awesome-automated-research](https://github.com/auto-res/awesome-automated-research), and additional sources.

---

## Contents

- [What is AutoResearch?](#what-is-autoresearch)
- [The Original](#the-original)
- [General-Purpose Descendants & Forks](#general-purpose-descendants--forks)
- [Platform Ports & Hardware Forks](#platform-ports--hardware-forks)
- [Research-Agent Systems (End-to-End)](#research-agent-systems-end-to-end)
- [Domain-Specific Adaptations & Use Cases](#domain-specific-adaptations--use-cases)
- [Self-Improving & Meta-Agent Systems](#self-improving--meta-agent-systems)
- [Evaluation & Benchmarks](#evaluation--benchmarks)
- [Notable Writeups & Coverage](#notable-writeups--coverage)
- [Related Resources](#related-resources)

---

## What is AutoResearch?

AutoResearch is, at its core, **a prompt**. [Andrej Karpathy](https://x.com/karpathy) released it as a single markdown file — `program.md` — that instructs a coding agent (Claude Code, Codex, or similar) to follow an optimization workflow:

1. The agent edits a target file (e.g. `train.py`)
2. Runs for a fixed time window on a GPU
3. Checks whether the metric improved
4. **Commits** the change if better, **reverts** if worse
5. Loops forever

The original `program.md` optimizes nanoGPT training. But the structure — *iteratively optimizing a file against an evaluation metric, with a discard/keep loop* — is portable. In the weeks since release, the community adapted it to CUDA kernels, prompt engineering, biomechanics, Earth system models, and more.

**Key stats from the original run:** ~630 lines of Python, single GPU, 700 experiments in 2 days, 20 optimizations discovered that improved training speed.

---

## The Original

| Project | Description | Links |
|---------|-------------|-------|
| **karpathy/autoresearch** | The original — single GPU, ~630 lines of Python, `program.md` prompt that drives a coding agent through an optimize→eval→commit/revert loop | [GitHub](https://github.com/karpathy/autoresearch) · [Tweet](https://x.com/karpathy/status/2031088031709675676) |

---

## General-Purpose Descendants & Forks

These projects generalize the autoresearch loop beyond LLM training to arbitrary measurable optimization targets.

| Project | Description | Links |
|---------|-------------|-------|
| **uditgoenka/autoresearch** | Claude Code skill that generalizes autoresearch into a reusable loop for software, docs, security, shipping, debugging, and other measurable goals | [GitHub](https://github.com/uditgoenka/autoresearch) |
| **leo-lilinxiao/codex-autoresearch** | Codex-native autoresearch skill with resume support, lessons across runs, optional parallel experiments, and mode-specific workflows | [GitHub](https://github.com/leo-lilinxiao/codex-autoresearch) |
| **davebcn87/pi-autoresearch** | `pi` extension + dashboard for persistent experiment loops, live metrics, confidence tracking, and resumable sessions. Used by Shopify CEO to optimize Liquid engine | [GitHub](https://github.com/davebcn87/pi-autoresearch) |
| **drivelineresearch/autoresearch-claude-code** | Claude Code plugin port of `pi-autoresearch` with a clean experiment-loop workflow and biomechanics case study | [GitHub](https://github.com/drivelineresearch/autoresearch-claude-code) |
| **greyhaven-ai/autocontext** | Closed-loop control plane for repeated agent improvement, with evaluation, persistent knowledge, staged validation, and optional distillation into cheaper local runtimes | [GitHub](https://github.com/greyhaven-ai/autocontext) |
| **jmilinovich/goal-md** | Generalizes autoresearch into a `GOAL.md` pattern where the agent must first construct a measurable fitness function before optimizing | [GitHub](https://github.com/jmilinovich/goal-md) |
| **mutable-state-inc/autoresearch-at-home** | Distributed autoresearch — SETI@home style. Adds experiment claiming, shared best-config syncing, hypothesis exchange, and swarm coordination across many single-GPU agents | [GitHub](https://github.com/mutable-state-inc/autoresearch-at-home) |
| **zkarimi22/autoresearch-anything** | Generalizes autoresearch to **any measurable metric** — system prompts, API performance, landing pages, test suites, config tuning, SQL queries. "If you can measure it, you can optimize it." | [GitHub](https://github.com/zkarimi22/autoresearch-anything) |
| **Entrpi/autoresearch-everywhere** | Cross-platform expansion that auto-detects hardware config and starts the loop — the "glue and generalization" layer | [GitHub](https://github.com/Entrpi/autoresearch-everywhere) |
| **Orchestra-Research/AI-Research-SKILLs** | Comprehensive skill library including autoresearch orchestration with two-loop architecture (inner optimization + outer synthesis) | [GitHub](https://github.com/Orchestra-Research/AI-Research-SKILLs) |

---

## Platform Ports & Hardware Forks

| Project | Description | Links |
|---------|-------------|-------|
| **trevin-creator/autoresearch-mlx** | Apple Silicon (MLX) port — no PyTorch required, uses unified memory | [GitHub](https://github.com/trevin-creator/autoresearch-mlx) |
| **jsegov/autoresearch-win-rtx** | Windows + consumer RTX GPU port (RTX 2060 through 4090) | [GitHub](https://github.com/jsegov/autoresearch-win-rtx) |

---

## Research-Agent Systems (End-to-End)

Full-pipeline systems that go beyond metric optimization to conduct end-to-end research: ideation → experiments → analysis → paper writing.

| Project | Description | Links |
|---------|-------------|-------|
| **SakanaAI/AI-Scientist** | The first OSS system for end-to-end automated ML research. Generates ideas, runs experiments, writes papers. v2 produced the first AI-generated peer-reviewed publication (ICLR 2025 workshop) | [GitHub](https://github.com/SakanaAI/AI-Scientist) · [Paper (v1)](https://arxiv.org/abs/2408.06292) · [Blog (v2)](https://sakana.ai/ai-scientist-first-publication/) |
| **SamuelSchmidgall/AgentLaboratory** | End-to-end autonomous research workflow that assists human researchers in implementing research ideas. Includes AgentRxiv for collaborative agent research | [GitHub](https://github.com/SamuelSchmidgall/AgentLaboratory) · [AgentRxiv](https://agentrxiv.github.io/) |
| **aiming-lab/AutoResearchClaw** | End-to-end research pipeline: topic → literature review → experiments → analysis → peer review → paper drafts | [GitHub](https://github.com/aiming-lab/AutoResearchClaw) |
| **OpenRaiser/NanoResearch** | Autonomous research engine that plans experiments, generates code, runs jobs locally or on SLURM, analyzes real results, and writes papers grounded in those outputs | [GitHub](https://github.com/OpenRaiser/NanoResearch) |
| **wanshuiyin/Auto-claude-code-research-in-sleep** | Markdown-first research workflows for Claude Code — autonomous literature review, experiments, paper iteration, and cross-model critique | [GitHub](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) |
| **Sibyl-Research-Team/AutoResearch-SibylSystem** | Fully autonomous AI scientist built on Claude Code with multi-agent research iteration, GPU experiment execution, and a self-evolving outer loop | [GitHub](https://github.com/Sibyl-Research-Team/AutoResearch-SibylSystem) |
| **eimenhmdt/autoresearcher** | Open-source package for automating scientific workflows, centered on literature review and synthesis | [GitHub](https://github.com/eimenhmdt/autoresearcher) |
| **facebookresearch/aira-dojo** | AI Research Agent DOJO by Meta — training environment for research agents | [GitHub](https://github.com/facebookresearch/aira-dojo) · [Paper](https://arxiv.org/abs/2507.02554) |
| **Alpha-Innovator/Dolphin** | Automated scientific research framework | [GitHub](https://github.com/Alpha-Innovator/Dolphin) · [Paper](https://arxiv.org/abs/2501.03916) |
| **MLR-Copilot** | Autonomous ML research based on LLM agents: idea generation → experiment implementation → execution. Three-phase pipeline | [Paper](https://arxiv.org/abs/2408.14033) |
| **AutoResearch-Factory/Agon** | Autonomous research orchestrator built on the "Prompt Economy" principle; runs scientist/coder/auditor/reviewer roles through a topic → idea → proposal → experiment loop, with a 30-day unattended run across 10+ disciplines | [GitHub](https://github.com/AutoResearch-Factory/Agon) · [Paper](https://arxiv.org/abs/2606.24177) |
| **Daviddjddu/Autonumerics** | PDE-agnostic multi-agent pipeline that autonomously designs, implements, debugs, and verifies classical (non-neural) numerical solvers from natural-language descriptions; matches or beats neural/LLM baselines on 24 canonical and real-world PDE problems | [GitHub](https://github.com/Daviddjddu/Autonumerics) · [Paper](https://arxiv.org/abs/2602.17607) |

---

## Domain-Specific Adaptations & Use Cases

Real-world applications of the autoresearch loop across diverse domains.

### 🧠 ML & AI Training

| Use Case | Description | Author | Links |
|----------|-------------|--------|-------|
| LLM training optimization | The original — optimize nanoGPT training code. 20 improvements found overnight on hand-tuned code | Andrej Karpathy | [GitHub](https://github.com/karpathy/autoresearch) · [Tweet](https://x.com/karpathy/status/2031088031709675676) |
| RL post-training optimization | Autoresearch for RL hyperparameters on Qwen 0.5B + GSM8K (eval 0.475 → 0.550 in fewer steps) | Vivek Kashyap | [GitHub](https://github.com/vivekvkashyap/autoresearch-rl) · [Tweet](https://x.com/vivek_2332/status/2034137143870402935) |

### ⚡ Systems & Performance

| Use Case | Description | Author | Links |
|----------|-------------|--------|-------|
| GPU kernel optimization | CUDA kernel optimization (18 → 187 TFLOPS) | RightNow AI | [GitHub](https://github.com/RightNow-AI/autokernel) · [Tweet](https://x.com/Akashi203/status/2031533857082646769) |
| Shopify template engine | 53% faster parse+render, 61% fewer allocations from 93 automated commits on Shopify's Liquid engine | Tobi Lutke (Shopify CEO) | [GitHub](https://github.com/davebcn87/pi-autoresearch) · [Tweet](https://x.com/tobi/status/2032212531846971413) · [PR](https://github.com/Shopify/liquid/pull/2056) |

### 🗣️ Prompt & Agent Engineering

| Use Case | Description | Author | Links |
|----------|-------------|--------|-------|
| Voice agent prompt engineering | Optimize voice agent prompts with automated evaluation (score 0.728 → 0.969) | Archie Sengupta | [GitHub](https://github.com/ArchishmanSengupta/autovoiceevals) · [Tweet](https://x.com/archiexzzz/status/2033258540312510702) |

### 🏥 Science & Discovery

| Use Case | Description | Author | Links |
|----------|-------------|--------|-------|
| Peptide domain AI | Train peptide optimization model from scratch on Mac Mini. 137 experiments overnight, 34.5% improvement | ThePeptideList | [Tweet](https://x.com/PeptideList/status/2035696873743278395) |
| Ancient scroll ink detection | Vesuvius Challenge agent swarm for ink detection models. 4 agents 24/7, cross-scroll generalization nearly doubled | Vesuvius Challenge | [Blog](https://scrollprize.substack.com/p/we-are-cooking) |
| Earth system model optimization | Hybrid: LLM proposes formula structures, TPE optimizes parameters. Fire correlation 0.09 → 0.65 | Dev Paragiri (UMD CS) | [Tweet](https://x.com/devparagiri/status/2035075626273739068) · [Blog](https://paragiri.com/blog/2026/autoresearch-earth-system-models/) |

### 🏀 Sports & Prediction

| Use Case | Description | Author | Links |
|----------|-------------|--------|-------|
| Baseball pitch speed prediction | Predictive model for pitch velocity from biomechanics data (R² 0.44 → 0.78) | Kyle Boddy (Driveline Baseball) | [Tweet](https://x.com/drivelinekyle/status/2032242254035992610) |
| Tennis match prediction (XGBoost) | Predict ATP/WTA match outcomes — encountered and documented reward hacking | Nick Oak | [Blog](https://nickoak.com/posts/tennis-xgboost-autoresearch/) |

### 📈 Finance & Economics

| Use Case | Description | Author | Links |
|----------|-------------|--------|-------|
| Bitcoin price formula discovery | Autonomous search for best time-based formula predicting BTC price. 328 experiments, 50.5% RMSE improvement over power law. Walk-forward OOS evaluation with bootstrap significance testing | Carlos Baquero | [GitHub](https://github.com/CBaquero/BTCautoresearch) |

---

## Self-Improving & Meta-Agent Systems

Systems where agents improve their own architectures, prompts, or scaffolding.

| Project | Description | Links |
|---------|-------------|-------|
| **ShengranHu/ADAS** | **Automated Design of Agentic Systems** — ICLR 2025. Meta-agents that invent novel agent architectures by programming them in code | [GitHub](https://github.com/ShengranHu/ADAS) |
| **MaximeRobeyns/self_improving_coding_agent** | **SICA**: Self-Improving Coding Agent that edits its own codebase. ICLR 2025 Workshop paper | [GitHub](https://github.com/MaximeRobeyns/self_improving_coding_agent) |
| **peterskoett/self-improving-agent** | Alternative self-improving agent architecture with reflection and meta-learning cycles | [GitHub](https://github.com/peterskoett/self-improving-agent) |
| **metauto-ai/HGM** | **Huxley-Gödel Machine** for coding agents — applies self-improvement to SWE-bench via meta-level optimization | [GitHub](https://github.com/metauto-ai/HGM) |
| **gepa-ai/gepa** | **GEPA (Genetic-Pareto)** — ICLR 2026 Oral. Reflective prompt evolution that outperforms RL (GRPO) on benchmarks. Optimizes any textual parameters using natural language reflection | [GitHub](https://github.com/gepa-ai/gepa) |
| **HKUDS/ClawTeam** | Agent swarm intelligence — spawns parallel GPU research directions, distributes work across agents, aggregates results | [GitHub](https://github.com/HKUDS/ClawTeam) |
| **Google DeepMind / Aletheia** | Autonomous mathematics research agent powered by Gemini Deep Think. Autonomously solved 4 open problems from 700 Erdős conjectures, generating complete research papers without human intervention (Feb 2026) | [Coverage](https://github.com/ai-boost/awesome-ai-for-science) |

---

## Evaluation & Benchmarks

| Resource | Description | Links |
|----------|-------------|-------|
| **MLAgentBench** | Benchmark for evaluating ML research agents on real-world tasks | [GitHub](https://github.com/snap-stanford/MLAgentBench) |
| **SWE-bench** | Benchmark for automated software engineering — used to evaluate self-improving coding agents | [GitHub](https://github.com/princeton-nlp/SWE-bench) |
| **RE-Bench** | Frontier AI R&D benchmark — evaluates AI agents on challenging ML research tasks | [Paper](https://arxiv.org/abs/2411.15114) |
| **MLE-bench** | Kaggle-style ML engineering benchmark by OpenAI | [GitHub](https://github.com/openai/mle-bench) |
| **PerspectiveGap** | Benchmark for LLMs composing multi-agent orchestration prompts (110 scenarios, 10 topologies); best of 33 models tested clears only 62% combined pass rate | [GitHub](https://github.com/WhymustIhaveaname/PerspectiveGap) · [Paper](https://arxiv.org/abs/2606.08878) |

---

## Notable Writeups & Coverage

| Title | Source | Link |
|-------|--------|------|
| "Why everyone is talking about Karpathy's autonomous AI research agent" | Fortune | [Article](https://fortune.com/2026/03/17/andrej-karpathy-loop-autonomous-ai-agents-future/) |
| "Karpathy Just Turned One GPU Into a Research Lab" | Garry's List | [Article](https://garryslist.org/posts/karpathy-just-turned-one-gpu-into-a-research-lab-f55754a6) |
| "Karpathy on Code Agents, AutoResearch and the Self Improvement Loopy Era" | NextBigFuture | [Article](https://www.nextbigfuture.com/2026/03/andrej-karpathy-on-code-agents-autoresearch-and-the-self-improvement-loopy-era-of-ai.html) |
| "Autoresearch: Karpathy's Minimal Agent Loop for Autonomous LLM Experimentation" | Kingy AI | [Article](https://kingy.ai/ai/autoresearch-karpathys-minimal-agent-loop-for-autonomous-llm-experimentation/) |
| "Evaluating Sakana's AI Scientist for Autonomous Research" | arXiv | [Paper](https://arxiv.org/abs/2502.14297) |
| Tennis XGBoost Autoresearch (reward hacking case study) | Nick Oak | [Blog](https://nickoak.com/posts/tennis-xgboost-autoresearch/) |
| "We Are Cooking" — Vesuvius Challenge autoresearch results | Scroll Prize | [Blog](https://scrollprize.substack.com/p/we-are-cooking) |
| Autoresearch for Earth System Models | Dev Paragiri | [Blog](https://paragiri.com/blog/2026/autoresearch-earth-system-models/) |

---

## Related Resources

| Resource | Description | Links |
|----------|-------------|-------|
| **ai-boost/awesome-ai-for-science** | Curated list of AI tools for scientific discovery across physics, chemistry, biology, materials, and more | [GitHub](https://github.com/ai-boost/awesome-ai-for-science) |
| **caramaschiHG/awesome-ai-agents-2026** | Comprehensive list of 300+ AI agents, frameworks & tools in 2026 | [GitHub](https://github.com/caramaschiHG/awesome-ai-agents-2026) |
| **AutRes** | Organization supporting automated research tooling and community | [Website](https://www.autores.one/english) |
| **"What's Missing in Autonomous Research?"** | Survey covering 56 autonomous-research systems across 7 design axes, with an Evidence Reliability Grade for each; also maps how each system's outputs get benchmarked and verified | [Project Page](https://haizhaoyang.github.io/research/autoresearch-survey.html) |

---

## Sources

This document was curated from the following repositories and web sources:

1. [WecoAI/awesome-autoresearch](https://github.com/WecoAI/awesome-autoresearch) — Use cases and open source implementations (⭐ 210)
2. [alvinunreal/awesome-autoresearch](https://github.com/alvinunreal/awesome-autoresearch) — High-signal index of autonomous improvement loops (⭐ 416)
3. [auto-res/awesome-automated-research](https://github.com/auto-res/awesome-automated-research) — E2E automated research tools (⭐ 2)
4. Web search for additional projects, papers, and coverage

---

*Last updated: 2026-03-24*
