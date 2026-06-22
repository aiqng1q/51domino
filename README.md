# 51domino — Enterprise AI Solutions

> Private LLM deployment, AI agent platforms, and AIGC solutions for enterprises.

## 🚀 Products

| Product | Description | Status |
|---------|-------------|--------|
| [OpenClaw](https://www.51domino.com/products/openclaw) | AI agent collaboration platform — multi-agent orchestration and workflow automation | Production |
| [Hermes](https://www.51domino.com/products/hermes) | Private LLM deployment — one-click DeepSeek, Qwen, Llama on your GPUs | Production |
| [AIGC Platform](https://www.51domino.com/products/aigc) | AI content generation — text, image, video at enterprise scale | Production |
| [API Hub](https://www.51domino.com/products/api-hub) | Unified AI API gateway — multi-model routing, cost optimization | Production |
| [WUMAO 3.0](https://www.51domino.com/products/wumao) | LLM fine-tuning — data annotation, training, evaluation, deployment | Production |

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│                  51domino Platform           │
├─────────┬─────────┬─────────┬───────────────┤
│ OpenClaw│  Hermes │  AIGC   │   API Hub     │
│ Agents  │  LLMs   │ Content │   Gateway     │
├─────────┴─────────┴─────────┴───────────────┤
│              WUMAO Fine-tuning               │
├─────────────────────────────────────────────┤
│         Private Infrastructure               │
│    (GPU Servers / On-premise / Hybrid)       │
└─────────────────────────────────────────────┘
```

## 🔑 Why Private Deployment?

- **Data Security**: All processing stays on your servers — zero data leakage
- **Compliance**: Meet regulatory requirements (GDPR, China Cybersecurity Law)
- **Cost Control**: No per-token API fees — predictable infrastructure costs
- **Customization**: Fine-tune models on your domain data
- **Low Latency**: On-premise inference, no network round-trips

## 📦 Supported Models

- DeepSeek (V3, R1)
- Qwen (2.5, 3)
- Llama (3.1, 3.3, 4)
- Mistral / Mixtral
- GLM-4
- Yi
- Custom models via HuggingFace

## 🛠️ Tech Stack

- **Inference**: vLLM, TensorRT-LLM, llama.cpp
- **Orchestration**: Kubernetes, Docker Compose
- **Monitoring**: Grafana, Prometheus
- **GPU**: NVIDIA (A100, H100, L40S), AMD (MI250X)

## 📖 Blog

Technical articles on AI infrastructure: [51domino.com/blog](https://www.51domino.com/blog)

Key topics:
- [RAG 3.0 Architecture](https://www.51domino.com/blog/2026-rag-3-next-generation-architecture)
- [LLM Inference Optimization](https://www.51domino.com/blog/2026-llm-inference-optimization)
- [Multi-Agent Collaboration](https://www.51domino.com/blog/2026-ai-agent-multi-agent-collaboration)
- [Edge AI Deployment](https://www.51domino.com/blog/2026-edge-ai-on-device-llm-deployment)
- [AI Safety & Alignment](https://www.51domino.com/blog/2026-ai-safety-alignment-scalable-oversight)

## 📬 Contact

- 🌐 Website: [www.51domino.com](https://www.51domino.com)
- 📧 Email: aiqng@163.com
- 💬 WeChat: aiqng001
- 📝 Contact Form: [51domino.com/contact](https://www.51domino.com/contact)

## 📄 License

Proprietary. See [51domino.com](https://www.51domino.com) for details.
