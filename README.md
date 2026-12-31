# Aditya Inamdar

**AI/ML Systems Engineer | Open-Source Researcher | Full-Stack AI Builder**

I build reproducible deep learning implementations, hardware-level inference benchmarks (NVIDIA CUDA & Apple Silicon), agent evaluation infrastructure, and production full-stack AI applications. My work spans vision-language models, speech/ASR systems, quantization, retrieval-augmented generation (RAG), reinforcement learning, and reliable agentic systems.

[![Personal Website](https://img.shields.io/badge/Website-adityainamdar.com-000?style=flat&logo=vercel&logoColor=white)](https://adityainamdar.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/adityainamdar1)
[![Medium](https://img.shields.io/badge/Medium-12100E?style=flat&logo=medium&logoColor=white)](https://medium.com/@inamdaraditya)
[![Substack](https://img.shields.io/badge/Substack-FF6719?style=flat&logo=substack&logoColor=white)](https://adityainamdar.substack.com)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtube.com/@CyberSocratic)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/AdityaInamdar334)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat&logo=leetcode&logoColor=black)](https://leetcode.com/u/AdityaInamdar334/)

[![Research Labs](https://img.shields.io/badge/Research%20Labs-154-238636.svg)](https://github.com/AdityaInamdar334/Deep-Learning-Implementations)
[![GPU Benchmark Runs](https://img.shields.io/badge/Measured%20RTX%203060%20Runs-7%2C652%2B-76B900.svg)](https://github.com/AdityaInamdar334/Deep-Learning-Implementations)
[![Open Source PR](https://img.shields.io/badge/HF%20Accelerate%20PR-%234711-FFD21E.svg?logo=huggingface&logoColor=black)](https://github.com/huggingface/accelerate/pull/4711)

---

## Research & Engineering at a Glance

| Track | Scope & Verified Scale | Key Highlight |
| :--- | :--- | :--- |
| **[Deep Learning & AI Research Labs](https://github.com/AdityaInamdar334/Deep-Learning-Implementations)** | **154** self-contained labs (PyTorch, NumPy, C11, Lean 4) | First-principles implementations, controlled ablations, and reproducible hardware studies |
| **[RTX 3060 6 GB OCR / Document Parsing Series](https://github.com/AdityaInamdar334/Deep-Learning-Implementations/tree/main/dots_ocr_lab)** | **21** labs · **26** models · **4,772** measured runs | Standardized parity + hard-suite leaderboard; caught & fixed upstream KV-cache, SigLIP2 `uint8`, and ViT RoPE bugs |
| **[RTX 3060 6 GB ASR & Audio Leaderboard](https://github.com/AdityaInamdar334/Deep-Learning-Implementations/tree/main/asr_benchmark_lab)** | **30** open-weight models · **11** architectures · **2,880** runs | 6-failure-mode real-speech benchmark (`27.1M → 4.7B`: Audio-LLMs, FastConformer, Whisper, SeamlessM4T, CTC) |
| **[Production AI & Evaluation Systems](#featured-projects)** | Full-stack RAG, Voice, Agent Eval, Medical AI | End-to-end systems with hybrid retrieval, SymPy/LLM-judge verification, and CI/CD regression gates |
| **[Open-Source Contributions](#open-source-contributions)** | `huggingface/accelerate`, `peft`, `trl`, `pydantic-ai`, `vllm`, `huggingface_hub` | Open PR, verified bug reports, minimal reproducers, and tested fixes |

---

## Open-Source Contributions

| Repository | PR / Issue | Status | Branch |
| :--- | :--- | :--- | :--- |
| **[huggingface/accelerate](https://github.com/huggingface/accelerate)** | **[PR #4711](https://github.com/huggingface/accelerate/pull/4711)** — Detach weight before `.cpu().numpy()` in `offload_weight()` to prevent `RuntimeError` on tensors with `requires_grad=True` | **Open PR** · under review | [offload-weight-detach](https://github.com/AdityaInamdar334/accelerate/tree/offload-weight-detach) |
| **[huggingface/peft](https://github.com/huggingface/peft)** | **[#4410](https://github.com/huggingface/peft/issues/4410)** — `Linear.get_delta_weight()` ignores `lora_variant`, returning zeros for Bayesian-LoRA and dropping `lora_diag` for KASA | Open · independently confirmed · awaiting `/peft-triage approved` | [fix/lora-variant-get-delta-weight](https://github.com/AdityaInamdar334/peft/tree/fix/lora-variant-get-delta-weight) |
| **[huggingface/trl](https://github.com/huggingface/trl)** | **[#9336](https://github.com/huggingface/trl/issues/9336)** — `_Grader.grade` stalls for full 30s `GRADE_TIMEOUT` when the `math-verify` subprocess crashes mid-call | Open · awaiting maintainer triage | [fix/accuracy-reward-grader-eof](https://github.com/AdityaInamdar334/trl/tree/fix/accuracy-reward-grader-eof) |
| **[pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai)** | **[#20925](https://github.com/pydantic/pydantic-ai/issues/20925#issuecomment-8243356826)** — Reproduced `allowed_domains=[]` and flagged matching `blocked_domains=[]` filter-drop bug in OpenAI Responses & Groq | Confirmed `p:2-high` by triage bot | [fix/web-search-empty-domain-filters](https://github.com/AdityaInamdar334/pydantic-ai/tree/fix/web-search-empty-domain-filters) |

Also actively forked and exploring **[vllm-project/vllm](https://github.com/AdityaInamdar334/vllm)** and **[huggingface/huggingface_hub](https://github.com/AdityaInamdar334/huggingface_hub)** (inference serving, multimodal pipelines, and shared blob caching).

---

## Featured Projects

### [Deep Learning & AI Research Labs (154 Labs)](https://github.com/AdityaInamdar334/Deep-Learning-Implementations)

**Technologies:** PyTorch, CUDA, Triton, Hugging Face Transformers, bitsandbytes, llama.cpp, MLX, ONNX Runtime, NumPy, C11, Lean 4

Centralized open-source research monorepo pairing executable implementations and controlled experiments with long-form technical writing across model architectures, local LLM/VLM serving, agent safety, probabilistic modeling, and hardware benchmarking.

* **21-Lab / 26-Model / 4,772-Run OCR & Document-Parsing Leaderboard (RTX 3060 6 GB):** Benchmarked `Qwen3-VL-4B/2B`, `Qwen2.5-VL-3B`, `dots.ocr`, `Dolphin v1/v2`, `Nemotron-3.5-Parse`, `Granite-Docling-V2`, `InternVL3.5-2B`, `LFM2.5-VL-3B`, `HunyuanOCR-1.5`, `FireRed-OCR`, `MinerU2.5-Pro`, `DeepSeek-OCR-2`, `LightOnOCR-3`, `GLM-OCR`, `PaddleOCR-VL`, `SmolVLM2`, `GOT-OCR-2.0`, `RapidOCR`, and `EasyOCR` under identical memory/latency instrumentation—diagnosing and fixing upstream bugs (`Nemotron-3.5-Parse` >50× KV-cache regression, `LFM2.5-VL-3B` SigLIP2 `nn.Linear` `uint8` blinding, `dots.ocr` `transformers 5.x` non-persistent `inv_freq` corruption).
* **30-Model / 2,880-Run ASR Leaderboard (RTX 3060 6 GB):** Evaluated 11 speech architectures (`Qwen3-ASR`, `Granite-Speech`, `Fun-ASR-Nano`, `Voxtral-Mini` offline & 12.5 Hz streaming, 5-way NVIDIA `FastConformer` `Canary`/`Parakeet`, 9-model `Whisper`/`Faster-Whisper` scaling, `SeamlessM4T-v2`, `MMS-1B`, `Wav2Vec2`, `Moonshine-Tiny`) across 6 real-speech failure modes.
* **Cross-Platform Inference & Architecture Labs:** Apple M5 Pro vs. RTX 3060 27B ternary benchmarking (`bonsai-ternary-lab`), causal vs. bidirectional ViTs, speculative decoding, MoE SSD expert streaming, depth pruning, and a pure-Python 3.10+ starter track (`byte_pair_tokenizer_lab`, `gradient_accumulation_lab`, `conformal_prediction_lab`).

---

### [AthenaPrep — AI CAT Question Generation & 5-Layer Validation](https://github.com/AdityaInamdar334/AthenaPrep)

**Technologies:** Python, Hybrid RAG (Okapi BM25 + FAISS/LSA + RRF + MMR), Pydantic v2, SymPy, OpenAI, Google Gemini

End-to-end prototype for retrieving syllabus grounding, generating structured CAT exam items across Quantitative Aptitude (QA), VARC, and DILR, and verifying mathematical and textual validity through a deterministic 5-layer validation pipeline with repair loops.

* **Hybrid Retrieval Engine:** Combines CAT-aware Okapi BM25 with TF-IDF/TruncatedSVD dense vectors (`FAISS IndexFlatIP`), Reciprocal Rank Fusion (`RRF`), and Maximal Marginal Relevance (`MMR`), reaching **`1.000` MRR / `1.000` Recall@3 / `0.992` NDCG@3** on RRF ablation.
* **5-Layer Verification Engine:** Enforces structural option integrity, independent **SymPy** symbolic answer-key checking, ambiguity/domain detection, n-gram/TF-IDF deduplication, and cognitive-load difficulty calibration.
* **Verified Benchmarks:** **`100%` (24/24)** automated validation & independent answer-key verification rate, **`4.94 / 5.00`** mean 5-dimension rubric score, and **`F1 = 1.00`** on a 12-case adversarial fault benchmark.

---

### [Agent Evaluation Harness](https://github.com/AdityaInamdar334/Agent-Evaluation-Harness)

**Technologies:** Python 3.11, FastAPI, React 18, TypeScript, Recharts, OpenAI, Docker, CLI / CI/CD

Open-source enterprise evaluation framework for AI agents designed to quantify multi-step output quality, catch performance regressions, monitor p50/p90 latency and token costs, and enforce automated pull-request quality gates.

* **Multi-Modal Judge Pipeline:** Pairs structured LLM-as-Judge rubrics (Correctness, Hallucination, Tool Precision, Conciseness) with deterministic zero-dependency heuristic and tool-argument evaluators.
* **Regression Engine & CI/CD Gates:** Side-by-side baseline vs. candidate comparison with configurable pass-rate drop thresholds (`eval-harness run` exits non-zero on regression).
* **Interactive Analytics Dashboard:** Versioned Golden Dataset manager, itemized run explorer, latency/cost telemetry, and visual regression diffs.

---

### [Nexus Graph RAG](https://github.com/AdityaInamdar334/Nexus-Graph-RAG)

**Technologies:** Next.js 15, FastAPI, LangChain, ChromaDB, NVIDIA NIM, Llama 3.1, React Flow

Full-stack AI research assistant combining vector retrieval with LLM-driven entity/relationship extraction and interactive force-directed knowledge graph visualization over uploaded PDFs.

* PDF ingestion, semantic vector search with ChromaDB, and citation-grounded Q&A
* Automated knowledge graph extraction and interactive node/edge exploration
* Deployed across Vercel and Render

**Live Demo:** [nexus-graph-prz0b82qs-adityainamdar334s-projects.vercel.app](https://nexus-graph-prz0b82qs-adityainamdar334s-projects.vercel.app/)

---

### [Bistro AI Voice Agent](https://github.com/AdityaInamdar334/bistro-ai-voice)

**Technologies:** Python, FastAPI, WebSockets, Faster-Whisper, Silero VAD, Edge-TTS, NVIDIA LLM APIs, HTML5 Web Audio API

Production-oriented, low-latency streaming voice agent supporting full-duplex real-time conversations with user interruption (barge-in) handling.

* Asynchronous WebSocket audio streaming with decoupled VAD, STT, LLM, and TTS stages
* Browser microphone capture and streamed audio playback via the HTML5 Web Audio API
* Modular provider interfaces for swapping speech recognition, language model, or TTS backends independently

---

### [LLaMA Alignment Pipeline (SFT + DPO) on Apple Silicon](https://github.com/AdityaInamdar334/llama-mlx-alignment)

**Technologies:** Python, MLX, MLX-LM, LoRA, DPO, Hugging Face, GGUF

End-to-end alignment workflow for fine-tuning LLaMA models on Apple Silicon using Supervised Fine-Tuning (SFT) and Direct Preference Optimization (DPO), including adapter merging, interactive chat, and Hugging Face / OpenAI-compatible / GGUF export.

---

### [RSSM World Model (Dreamer-Style RL)](https://github.com/AdityaInamdar334/cheetah-rssm-world-model)

**Technologies:** PyTorch, NumPy, Apple Silicon MPS, Matplotlib, HTML/CSS/JavaScript

Dreamer-inspired 5M-parameter Recurrent State Space Model (RSSM) trained on pixel observations from the DeepMind Control Suite (`cheetah-run`), achieving **`27.4×` training acceleration** on Apple Silicon MPS with long-horizon open-loop latent rollouts and an interactive evaluation dashboard.

**Live Demo:** [adityainamdar334.github.io/cheetah-rssm-world-model](https://adityainamdar334.github.io/cheetah-rssm-world-model/)

---

### [AI-Powered Medical Image Analysis Assistant](https://github.com/AdityaInamdar334/NIH-dataset-image-ml-model)

**Technologies:** PyTorch, FastAPI, Streamlit, Docker, LangChain, Grad-CAM, Weights & Biases, OpenAI

End-to-end medical AI platform for multi-label chest X-ray classification across 14 thoracic pathologies (NIH ChestX-ray14 ResNet50), pairing Grad-CAM visual explanations with LangChain radiology reporting, W&B tracking, and Dockerized deployment.

**Live Demo:** [nih-dataset-image-ml-model.streamlit.app](https://nih-dataset-image-ml-model-ajsudumesy56vbikf5vwsc.streamlit.app/)

---

## Selected Standalone Research Labs

| Repository | Focus |
| :--- | :--- |
| **[sleep-framework-lab](https://github.com/AdityaInamdar334/sleep-framework-lab)** | Continual learning with replay, frozen-backbone expansion, and distillation |
| **[vit_patch_lab](https://github.com/AdityaInamdar334/vit_patch_lab)** | Vision Transformers, patch projection, positional embeddings, and CNN spatial bias |
| **[gmlp_spatial_gating_lab](https://github.com/AdityaInamdar334/gmlp_spatial_gating_lab)** | Attention-free gMLP spatial gating units and static token mixing |
| **[llm_steering_interpretability_lab](https://github.com/AdityaInamdar334/llm_steering_interpretability_lab)** | Activation steering and neuron-level interpretability in PyTorch |
| **[timesfm3_forecasting_lab](https://github.com/AdityaInamdar334/timesfm3_forecasting_lab)** | Multivariate rolling-origin forecasting, strong baselines, and distribution shift |
| **[dt_mem_working_memory_lab](https://github.com/AdityaInamdar334/dt_mem_working_memory_lab)** | Content-addressable working memory for Decision Transformers |
| **[frontier_monitor_lab](https://github.com/AdityaInamdar334/frontier_monitor_lab)** | Layered safety monitoring and oversight probes for AI agents |
| **[agent-cost-optimization-lab](https://github.com/AdityaInamdar334/agent-cost-optimization-lab)** | Offline prompt-caching audits and agent inference cost modeling |
| **[gpt-from-scratch](https://github.com/AdityaInamdar334/gpt-from-scratch)** & **[transformer-from-scratch](https://github.com/AdityaInamdar334/transformer-from-scratch)** | First-principles GPT autoregressive LM and encoder-decoder Transformer implementations |

---

## Technical Skills

| Domain | Technologies |
| :--- | :--- |
| **Languages** | Python, TypeScript, JavaScript, C/C++, Java, SQL, Lean 4 |
| **ML, LLMs & Inference** | PyTorch, Hugging Face (Transformers, Accelerate, PEFT, TRL, Hub), vLLM, MLX, bitsandbytes (NF4/INT8), CUDA, Triton, llama.cpp, ONNX Runtime, Faster-Whisper, Silero VAD, LoRA, DPO, RL, SymPy |
| **RAG, Agents & Evaluation** | Pydantic AI, LangChain, FAISS, ChromaDB, Okapi BM25, Pydantic v2, Weights & Biases, NVIDIA NIM, OpenAI / Gemini APIs |
| **Backend & Infrastructure** | FastAPI, Docker, PostgreSQL, Redis, WebSockets, AWS, GCP, Linux, GitHub Actions, Vercel, Render |
| **Frontend** | React, Next.js, React Native, Tailwind CSS, React Flow, Recharts, Streamlit |

---

## Writing, Interviews & Media

* **Technical Blog (Medium):** Deep dives into LLM systems, hardware benchmarking, RAG evaluation, and deep learning from scratch — [medium.com/@inamdaraditya](https://medium.com/@inamdaraditya)
* **Newsletter (Substack):** Research breakdowns, reproducible lab walkthroughs, and local AI infrastructure notes — [adityainamdar.substack.com](https://adityainamdar.substack.com)
* **YouTube — Cyber Socratic:** Conversations with AI leaders (including PyTorch co-founder Jeff Smith) and engineering deep dives — [youtube.com/@CyberSocratic](https://youtube.com/@CyberSocratic)

---

## GitHub Statistics

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=AdityaInamdar334&show_icons=true&theme=radical)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=AdityaInamdar334&layout=compact&theme=radical)

---

## Contact

Open to collaborations and roles in **machine learning engineering, AI infrastructure, multimodal/speech/OCR systems, agentic evaluation, and forward-deployed AI engineering**.

**Email:** [adityainamdar74@gmail.com](mailto:adityainamdar74@gmail.com)  
**Portfolio:** [adityainamdar.com](https://adityainamdar.com)  
**LinkedIn:** [linkedin.com/in/adityainamdar1](https://linkedin.com/in/adityainamdar1)  
**GitHub:** [github.com/AdityaInamdar334](https://github.com/AdityaInamdar334)
