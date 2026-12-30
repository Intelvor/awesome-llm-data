# Awesome LLM & Data Infrastructure

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of awesome resources for **LLM**, **data engineering**, **vector databases**, **RAG**, and **inference optimization**.

> Building open intelligent data & LLM infrastructure. Maintained by [Intelvor](https://github.com/Intelvor).

---

## Contents

- [LLM Foundations](#llm-foundations)
- [Open-Source LLMs](#open-source-llms)
- [Prompting & Agents](#prompting--agents)
- [RAG & Vector Databases](#rag--vector-databases)
- [Data Engineering](#data-engineering)
- [Streaming & Real-Time](#streaming--real-time)
- [Storage & Lakes](#storage--lakes)
- [Inference & Serving](#inference--serving)
- [Training & Fine-Tuning](#training--fine-tuning)
- [Evaluation & Observability](#evaluation--observability)
- [Orchestration & MLOps](#orchestration--mlops)
- [Roadmaps & Learning Paths](#roadmaps--learning-paths)
- [Books & Courses](#books--courses)
- [Communities](#communities)

---

## LLM Foundations

Papers, surveys, and theory to build a deep understanding.

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762) - The original Transformer paper.
- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) - Visual walkthrough of attention.
- [The Annotated Transformer](http://nlp.seas.harvard.edu/annotated-transformer/) - Line-by-line implementation.
- [GPT-3: Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165) - Paper that kicked off the scaling era.
- [InstructGPT: Training language models to follow instructions](https://arxiv.org/abs/2203.02155) - RLHF in practice.
- [Chinchilla: Training Compute-Optimal LLMs](https://arxiv.org/abs/2203.05647) - Optimal data/compute scaling ratio.
- [LLM Survey (Zhao et al., 2023)](https://arxiv.org/abs/2303.18223) - Comprehensive survey of LLMs.
- [Andrej Karpathy - Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) - Build GPT from scratch.
- [Hugging Face NLP Course](https://huggingface.co/learn/nlp-course) - Free, hands-on transformers course.

## Open-Source LLMs

- [Llama](https://github.com/meta-llama/llama) - Meta's Llama family.
- [Llama 3](https://github.com/meta-llama/llama3) - Latest open Llama release.
- [Mistral](https://github.com/mistralai/mistral-src) - Mistral 7B reference.
- [Mixtral](https://arxiv.org/abs/2401.04088) - Sparse mixture-of-experts.
- [Qwen](https://github.com/QwenLM/Qwen2) - Alibaba's open models.
- [DeepSeek](https://github.com/deepseek-ai/DeepSeek-V3) - Strong open reasoning models.
- [Hugging Face Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard) - Track the best open models.

## Prompting & Agents

- [Prompt Engineering Guide](https://www.promptingguide.ai/) - Comprehensive open guide.
- [Awesome Prompt Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering) - Curated prompt resources.
- [LangChain](https://github.com/langchain-ai/langchain) - Framework for LLM-powered applications.
- [LlamaIndex](https://github.com/run-llama/llama_index) - Data framework for LLM apps.
- [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) - Autonomous agent experiments.
- [CrewAI](https://github.com/crewAIInc/crewAI) - Role-based multi-agent orchestration.
- [Microsoft AutoGen](https://github.com/microsoft/autogen) - Conversational multi-agent framework.
- [ReAct: Synergizing Reasoning and Acting](https://arxiv.org/abs/2210.03629) - Paper basis for agent loops.

## RAG & Vector Databases

- [LangChain RAG cookbook](https://python.langchain.com/docs/use_cases/question_answering/) - End-to-end RAG.
- [LlamaIndex docs](https://docs.llamaindex.ai/) - RAG-first framework.
- [Pinecone learning center](https://www.pinecone.io/learn/) - Excellent RAG primers.
- [Milvus](https://github.com/milvus-io/milvus) - Open-source vector database.
- [Qdrant](https://github.com/qdrant/qdrant) - Rust-based vector search.
- [Weaviate](https://github.com/weaviate/weaviate) - Vector search with modules.
- [Chroma](https://github.com/chroma-core/chroma) - Lightweight embedded vector DB.
- [pgvector](https://github.com/pgvector/pgvector) - Vector search in PostgreSQL.
- [Faiss](https://github.com/facebookresearch/faiss) - Facebook's similarity search library.
- [Awesome RAG](https://github.com/yhoshino11/awesome-rag) - Curated RAG resources.

## Data Engineering

- [The Data Engineering Cookbook](https://github.com/N-DataEngineering/Data-Engineering-Cookbook) - Recipes and patterns.
- [Awesome Data Engineering](https://github.com/igorbarinov/awesome-data-engineering) - Classic curated list.
- [Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) - Free 12-week course.
- [Apache Spark](https://github.com/apache/spark) - Unified analytics engine.
- [Apache Flink](https://github.com/apache/flink) - Stream and batch processing.
- [Apache Airflow](https://github.com/apache/airflow) - Workflow orchestration.
- [dbt](https://github.com/dbt-labs/dbt-core) - Analytics engineering.
- [Dagster](https://github.com/dagster-io/dagster) - Data orchestration with asset model.
- [Prefect](https://github.com/PrefectHQ/prefect) - Modern workflow orchestration.

## Streaming & Real-Time

- [Apache Kafka](https://github.com/apache/kafka) - Distributed event streaming.
- [Redpanda](https://github.com/redpanda-data/redpanda) - Kafka-compatible, faster.
- [Apache Pulsar](https://github.com/apache/pulsar) - Multi-tenant pub-sub.
- [Kafka: The Definitive Guide](https://www.oreilly.com/library/view/kafka-the-definitive/9781491936153/) - Core concepts.
- [Stream Processing with Apache Flink](https://www.oreilly.com/library/view/stream-processing-with/9781491974285/) - Flink deep dive.

## Storage & Lakes

- [Apache Iceberg](https://github.com/apache/iceberg) - Open table format for huge datasets.
- [Delta Lake](https://github.com/delta-io/delta) - Lakehouse storage format.
- [Apache Hudi](https://github.com/apache/hudi) - Upserts and CDC on lake storage.
- [Apache Parquet](https://github.com/apache/parquet-mr) - Columnar storage format.
- [MinIO](https://github.com/minio/minio) - S3-compatible object storage.
- [Lakehouse paper](https://www.cidrdb.org/cidr2021/papers/cidr2021_p17.pdf) - The original lakehouse proposal.

## Inference & Serving

- [vLLM](https://github.com/vllm-project/vllm) - High-throughput LLM serving with PagedAttention.
- [Text Generation Inference (TGI)](https://github.com/huggingface/text-generation-inference) - HF's production server.
- [TGI paper: Continuous batching](https://arxiv.org/abs/2305.13245) - Batching that boosts throughput.
- [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) - NVIDIA-optimized inference.
- [llama.cpp](https://github.com/ggerganov/llama.cpp) - C++ inference, runs on CPU/Mac.
- [Ollama](https://github.com/ollama/ollama) - Local LLM runtime, friendly UX.
- [MLC-LLM](https://github.com/mlc-ai/mlc-llm) - Universal LLM deployment.
- [Xinference](https://github.com/xorbitsai/inference) - Model serving platform.

## Training & Fine-Tuning

- [Axolotl](https://github.com/axolotl-ai-cloud/axolotl) - Config-driven fine-tuning.
- [Unsloth](https://github.com/unslothai/unsloth) - Fast LoRA/QLoRA training.
- [PEFT](https://github.com/huggingface/peft) - Parameter-efficient fine-tuning library.
- [TRL](https://github.com/huggingface/trl) - RLHF, DPO, and friends.
- [DeepSpeed](https://github.com/microsoft/DeepSpeed) - Massively distributed training.
- [Megatron-LM](https://github.com/NVIDIA/Megatron-LM) - NVIDIA's LLM training framework.
- [LoRA paper](https://arxiv.org/abs/2106.09685) - Low-rank adaptation.
- [QLoRA paper](https://arxiv.org/abs/2305.14314) - Quantized LoRA.

## Evaluation & Observability

- [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) - Standard benchmark runner.
- [NeoMundi n8n connector](https://github.com/neomundi-io/n8n-nodes-neomundi) - Compares recorded observations across agent missions to locate step-level differences in reported token counts.
- [Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard) - Live benchmark results.
- [HELM](https://github.com/stanford-crfm/helm) - Stanford holistic evaluation.
- [Ragas](https://github.com/explodinggradients/ragas) - RAG-specific evaluation.
- [Langfuse](https://github.com/langfuse/langfuse) - Open-source LLM observability.
- [Phoenix (Arize)](https://github.com/Arize-AI/phoenix) - Tracing and eval.
- [Promptfoo](https://github.com/promptfoo/promptfoo) - Prompt testing and eval.

## Orchestration & MLOps

- [Kubeflow](https://github.com/kubeflow/kubeflow) - ML on Kubernetes.
- [MLflow](https://github.com/mlflow/mlflow) - Experiment tracking and registry.
- [Weights & Biases](https://wandb.ai/) - Managed experiment tracking.
- [Determined AI](https://github.com/determined-ai/determined) - Distributed training platform.
- [Ray](https://github.com/ray-project/ray) - Distributed compute for ML.
- [Kubernetes](https://kubernetes.io/) - Container orchestration base.
- [Docker](https://www.docker.com/) - Container runtime base.

## Roadmaps & Learning Paths

- [Data Engineer Roadmap](https://github.com/datastacktv/data-engineer-roadmap) - What to learn in order.
- [ML Roadmap](https://github.com/mrdbourke/machine-learning-roadmap) - Practical ML path.
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course) - Free, structured LLM training.
- [MLOps Zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp) - Free MLOps course.
- [LLM Engineer Roadmap](https://github.com/mlabonne/llm-course) - Comprehensive LLM learning path.

## Books & Courses

- [Designing Data-Heavy Applications](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/) - DDIA, the data engineering bible.
- [Speech and Language Processing (Jurafsky & Martin)](https://web.stanford.edu/~jurafsky/slp3/) - Free NLP textbook.
- [Dive into Deep Learning](https://d2l.ai/) - Free interactive DL book.
- [Full Stack Deep Learning](https://fullstackdeeplearning.com/) - Production ML course.
- [Stanford CS224N](https://web.stanford.edu/class/cs224n/) - NLP with deep learning.
- [Stanford CS25](https://web.stanford.edu/class/cs25/) - Transformers united.

## Communities

- [Hugging Face Discord](https://discord.gg/hugging-face) - LLM and open-source ML chat.
- [MLOps Community](https://mlops.community/) - Slack and events.
- [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/) - Local LLM discussion.
- [DataTalks.Club](https://datatalks.club/) - Data, ML, and MLOps community.
- [Latent Space](https://www.latent.space/) - AI engineering podcast & Discord.

---

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) before submitting a pull request.

## License

[CC0 1.0 Universal (Public Domain Dedication)](LICENSE)
