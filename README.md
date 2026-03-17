# Multi-Model Orchestrator

A lightweight Python library for routing AI tasks to the optimal model based on complexity, cost, and speed requirements. Stop paying Opus prices for simple tasks.

## Why This Exists

Not every task needs the most expensive model:

| Task | Best Model | Cost/1K tokens |
|------|-----------|----------------|
| "Summarize this email" | Haiku | $0.001 |
| "Write a product description" | Sonnet | $0.015 |
| "Design a system architecture" | Opus | $0.075 |
| "Analyze 500 pages of contracts" | Gemini Flash | $0.002 |

Using one model for everything either **wastes money** or **underperforms**. This orchestrator routes each task to the right model automatically.

## How It Works

```python
from orchestrator import Orchestrator

orc = Orchestrator()

# Simple task → routes to fast/cheap model
result = orc.run("What's the capital of France?")
# → Routed to: haiku (0.2s, $0.0001)

# Medium task → routes to balanced model
result = orc.run("Write a professional email declining a meeting")
# → Routed to: sonnet (1.1s, $0.003)

# Complex task → routes to reasoning model
result = orc.run("Design a microservices architecture for a fintech app handling 10K TPS")
# → Routed to: opus (8.2s, $0.04)

# Large context → routes to large-context model
result = orc.run("Summarize these 200 pages", context=large_document)
# → Routed to: gemini-flash (3.1s, $0.005)
```

## Architecture

```
┌─────────────────────────────────────────────┐
│              Task Classifier                │
│    (Analyzes complexity, length, type)      │
├─────────┬──────────┬───────────┬────────────┤
│  SIMPLE │  MEDIUM  │  COMPLEX  │  LARGE CTX │
│         │          │           │            │
│  Haiku  │  Sonnet  │   Opus    │  Gemini    │
│  GPT-4m │  GPT-4   │  GPT-4   │  Flash     │
│         │          │   o1      │            │
├─────────┴──────────┴───────────┴────────────┤
│           Response Validator                 │
│    (Quality check, retry if needed)         │
├─────────────────────────────────────────────┤
│          Cost & Latency Tracker             │
│     (Logs every call for optimization)      │
└─────────────────────────────────────────────┘
```

## Features

- **Auto-Routing** — Classifies task complexity and picks the best model
- **Fallback Chain** — If primary model fails, automatically retries with backup
- **Cost Tracking** — Real-time cost monitoring per task, per model, per day
- **Latency Optimization** — Parallel execution for independent sub-tasks
- **Caching** — Identical prompts served from cache (Redis/in-memory)
- **Rate Limiting** — Respects API rate limits with intelligent queuing
- **Streaming** — Stream responses from any model with unified API

## Installation

```bash
pip install multi-model-orchestrator
```

## Configuration

```python
from orchestrator import Orchestrator, ModelConfig

orc = Orchestrator(
    models={
        "simple": ModelConfig(
            provider="anthropic",
            model="claude-haiku-4-5-20251001",
            max_tokens=1024,
            cost_per_1k=0.001
        ),
        "medium": ModelConfig(
            provider="anthropic",
            model="claude-sonnet-4-6",
            max_tokens=4096,
            cost_per_1k=0.015
        ),
        "complex": ModelConfig(
            provider="anthropic",
            model="claude-opus-4-6",
            max_tokens=8192,
            cost_per_1k=0.075
        ),
        "large_context": ModelConfig(
            provider="google",
            model="gemini-2.0-flash",
            max_tokens=8192,
            cost_per_1k=0.002
        ),
    },
    cache="redis://localhost:6379",
    log_costs=True
)
```

## Advanced Usage

### Parallel Execution
```python
# Run multiple tasks in parallel across different models
results = await orc.parallel([
    "Summarize this article",           # → haiku
    "Write a blog post about AI",       # → sonnet
    "Design a database schema for...",  # → opus
])
```

### Force Specific Model
```python
# Override auto-routing when you know what you need
result = orc.run("Quick question", model="opus")  # Force opus
```

### Cost Report
```python
report = orc.cost_report(period="today")
# {
#   "total_cost": "$2.34",
#   "total_calls": 847,
#   "by_model": {
#     "haiku": {"calls": 612, "cost": "$0.41"},
#     "sonnet": {"calls": 198, "cost": "$1.12"},
#     "opus": {"calls": 37, "cost": "$0.81"}
#   },
#   "savings_vs_opus_only": "$18.42 (88.7%)"
# }
```

## Savings Calculator

For a typical AI application making 1,000 calls/day:

| Strategy | Daily Cost | Monthly Cost |
|----------|-----------|-------------|
| All Opus | $75.00 | $2,250 |
| All Sonnet | $15.00 | $450 |
| **Smart Routing** | **$8.50** | **$255** |
| Savings | **$66.50/day** | **$1,995/mo** |

## Supported Models

| Provider | Models |
|----------|--------|
| Anthropic | Claude Opus 4.6, Sonnet 4.6, Haiku 4.5 |
| OpenAI | GPT-4o, GPT-4o-mini, o1, o3 |
| Google | Gemini 2.0 Pro, Flash, Flash-Lite |
| Local | Ollama, llama.cpp (any GGUF model) |

## Author

**Dimitrios Giannopoulos** — AI Automation Engineer at [TodsAi](https://todsai.com)

## License

MIT
