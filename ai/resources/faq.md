---
layout: default
title: ICDS AI Services FAQ
description: Answers to common questions about ICDS-hosted AI services, including the LLM Lab, AI API Access, and the AI Code Assistant — which models are available, why, and how to give feedback.
nav_order: 5
---

<!--
  Style note for contributors (not shown on the published page):
  - Use "you" for anything the reader does (installing, configuring, running commands).
  - Use "ICDS" (third person) for statements about ICDS's plans, policies, or reasoning
    (e.g., "ICDS aims to...", "ICDS is still seeking permission...").
  - Reserve "we"/"us" for ICDS speaking directly to the reader to request or acknowledge
    contact — feedback requests, invitations, thanks (e.g., "email us", "let us know").
    Don't use "we" for routine explanatory statements; use "ICDS" instead.
-->

# ICDS AI Services FAQ

This page answers common questions about the AI services that the Institute for Computational and Data Sciences (ICDS) hosts on Roar. It applies to all four services:

- [LLM Lab](user-guide.md): a private, chat-style workspace for large language models (LLMs), built on AnythingLLM and Ollama.
- [AI API Access](api-user-guide.md): an application programming interface (API) service for coding agents and your own scripts.
- [ICDS AI Code Assistant](code-assistant-user-guide.md): an Open OnDemand app that starts a coding agent already connected to the ICDS-hosted models.
- [ICDS Jupyter AI](jupyter-ai-user-guide.md): an Open OnDemand app that starts JupyterLab with an AI chat panel, already connected to the ICDS-hosted models.

Help with a specific LLM Lab session, such as a session that stopped or a slow first response, is in the [Troubleshooting section of the LLM Lab guide](user-guide.md#troubleshooting).

## Contents

- [Choosing models](#choosing-models)
- [LLM Lab GPUs and costs](#llm-lab-gpus-and-costs)
- [Privacy and security](#privacy-and-security)
- [Purpose of ICDS AI-as-a-Service](#purpose-of-icds-ai-as-a-service)
- [Feedback](#feedback)

## Choosing models

### Which API models are good for what?

These models are available through [AI API Access](api-user-guide.md), the [AI Code Assistant](code-assistant-user-guide.md), and [Jupyter AI](jupyter-ai-user-guide.md):

| Model | Maximum Context Window | Inputs | Notes |
|:------|-----------------------:|:-------|:------|
| [Laguna-XS-2.1](https://huggingface.co/poolside/Laguna-XS-2.1) | 262,144 | Text only | Default model. Made by Poolside for software engineering and agentic coding. |
| [gpt-oss-20b](https://huggingface.co/openai/gpt-oss-20b) | 131,072 | Text only | OpenAI open-weight reasoning model with support for tool use. |

### Which LLM Lab models are good for what?

These models are available in the [LLM Lab](user-guide.md):

| Model | Maximum Context Window | Inputs | Notes |
|:------| -----------------------| ------ | ----- |
|[muse-glimmer:30b](https://huggingface.co/meta-models/Muse-Glimmer-30B) (Q4_K)         | 131,072 | Text/images      | For reasoning | 
|[llama3.1:8b Instruct](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) (Q4_K) | 131,072 | Text only        | Good for summarizing text | 
|[gemma-4-31B-it-qat-GGUF](https://huggingface.co/unsloth/gemma-4-31B-it-qat-GGUF) (Q4_K_XL)|262,144|Text/image|Strongest performance at slower inference|
|[gemma-4-26B-A4B-it-qat-GGUF](https://huggingface.co/unsloth/gemma-4-26B-A4B-it-qat-GGUF) (Q4_K_XL)|262,144|Text/image|Best speed / quality tradeoff for GPUs with tensor cores|
|[gemma-4-12B-it-qat-GGUF](https://huggingface.co/unsloth/gemma-4-12B-it-qat-GGUF) (Q4_K_XL)|262,144|Text/image/audio|Medium model for local multimodal use|
|[gemma-4-E4B-it-qat-GGUF](https://huggingface.co/unsloth/gemma-4-E4B-it-qat-GGUF) (Q4_K_XL)|128,000|Text/image/audio|Small, fast model, can be deployed on edge devices|
|[Retrieval-augmented generation (RAG) embedding only](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)    |   256   | Text only        | Currently CPU-only  |

Using a context window larger than ~16K will require explicitly setting the maximum context window length.  
See [Managing Models](user-guide.md#managing-models) in the LLM Lab guide for instructions.
Using a larger context window can result in slower outputs.  

### Why aren't bigger models available now?

ICDS aims to order a new graphics processing unit (GPU) cluster optimized for AI workflows soon. The new cluster will include more GPUs with more video memory (VRAM) and allow ICDS to serve larger local open-weight models to many more users. In the meantime, ICDS aims to help users develop experience working with small to medium-size open-weight models and welcomes feedback to inform future purchasing decisions.

### Why aren't Qwen models available?

ICDS is still seeking permission to make Qwen models available to the ICDS community.

### How can I request a specific model?

Please let us know through [the feedback options below](#how-can-i-provide-feedback) which models you would like and your intended use case. If you have a specific quantization in mind, feel free to include that information. Please also let us know whether you need low latency or intend for this model to be used primarily for batch processing where a higher latency would be acceptable.

## LLM Lab GPUs and costs

In the LLM Lab, you choose the graphics processing unit (GPU) when you start a session. These answers help you pick one.

### Which models run well on which GPUs?

| Model                                                                                 | A100 40GB | A40 48GB             | V100 32GB         | P100 16GB | CPUs |
|:------------------------------------------------------------------------------------- | --------- | -------------------- | ----------------- | --------- | --------- |
|[muse-glimmer:30b](https://huggingface.co/meta-models/Muse-Glimmer-30B) (Q4_K)         | ✅ Good   | ⚠️ Limited (~2.7T/s)     | ⚠️ Limited (~3.8T/s)  | 🔴 No           | 🔴 No | 
|[llama3.1:8b Instruct](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) (Q4_K) | ✅ Good   | ✅ Good (~2.8T/s)     | ✅ Good (~4.9T/s)  | ⚠️ Limited           | 🔴 No | 
|[gemma-4-31B-it-qat-GGUF](https://huggingface.co/unsloth/gemma-4-31B-it-qat-GGUF) (Q4_K_XL)|✅ Good|✅ Good|✅ Good|🔴 No|🔴 No|
|[gemma-4-26B-A4B-it-qat-GGUF](https://huggingface.co/unsloth/gemma-4-26B-A4B-it-qat-GGUF) (Q4_K_XL)|✅ Good|✅ Good|✅ Good|🔴 No|🔴 No|
|[gemma-4-12B-it-qat-GGUF](https://huggingface.co/unsloth/gemma-4-12B-it-qat-GGUF) (Q4_K_XL)|✅ Good|✅ Good|✅ Good|✅ Good|🔴 No|
|[gemma-4-E4B-it-qat-GGUF](https://huggingface.co/unsloth/gemma-4-E4B-it-qat-GGUF) (Q4_K_XL)|✅ Good|✅ Good|✅ Good|✅ Good|🔴 No|
|[RAG embedding only](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)    | -    | -                | -              | -            | ✅ Good |

Key Status Legend:
- ✅ Good (green check mark): The model fits in the GPU's VRAM with room to spare for the stated context window.
- ⚠️ Limited (yellow warning sign): The model fits in the GPU's VRAM, but the context window is bottlenecked strictly by the remaining VRAM footprint or the performance is slow for interactive use.
- 🔴 No (red circle): The GPU has insufficient VRAM to load the model weights, resulting in heavy system RAM offloading and slow responses.  Not recommended.

Benchmarks (tokens per second) list above are based on a single initial test and will likely be improved before long.

### Where can I find current cost of GPU nodes?

See [Roar rates](https://icds.psu.edu/services/roar/details-rates/) page for current rates.

## Privacy and security

### How do I stop my coding agent from searching the web?

This applies to [AI API Access](api-user-guide.md). Both supported coding agents can be configured to block their web search and web fetch tools entirely, so they cannot send any data off of Roar, even by accident.

**Claude Code:** add a `permissions` block to `~/.claude/settings.json` (see [Step 2: Configure Claude Code for ICDS](api-user-guide.md#step-2-configure-claude-code-for-icds)):

```json
{
  "permissions": {
    "deny": ["WebSearch", "WebFetch"]
  }
}
```

**OpenCode:** add a `tools` and `permission` block to `~/.config/opencode/opencode.json` (see [Step 2: Configure OpenCode for ICDS](api-user-guide.md#step-2-configure-opencode-for-icds)):

```json
{
  "tools": {
    "websearch": false
  },
  "permission": {
    "websearch": "deny"
  }
}
```

In both cases, merge these keys into your existing configuration file rather than replacing the whole file, so you keep the ICDS provider and model settings from the setup steps in the [AI API Access guide](api-user-guide.md#setting-up-a-coding-agent).

## Purpose of ICDS AI-as-a-Service

### Why is ICDS serving small to medium-size open-weight models when Penn State already has AI Studio providing access to frontier-class models?

Open-weight models have many advantages. Using open-weight models gives users more control. For example, users can:

- Select from specific models trained for specific purposes.
- Fine-tune an open-weight model on their own datasets for a specific purpose.
- Be confident that they'll be able to reprocess data consistently years later (even if commercial offerings change).
- Keep data on Penn State controlled systems for greater data privacy.

Additionally, local open-weight models have the potential to:

- Have lower latency than commercial cloud services, and
- Meet many needs more economically and more efficiently.

Through this pilot, users can begin to explore these potential benefits, and ICDS can gain experience that will inform more robust open-weight AI-as-a-service offerings in the future.

### Should I expect open-weight models to replace commercial AI models?

No. It seems likely that open-weight models will continue to trail the capabilities of the latest commercial, frontier models. As the gap between open and frontier models narrows, open-weight models may become more attractive, and ICDS anticipates that many users will want to use a combination of open-weight and frontier models.

## Feedback

### How can I provide feedback?

Send email to [icds@psu.edu](mailto:icds@psu.edu) or complete [the ICDS AI feedback form](https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=RY30fNs9iUOpwcEVUm61Lr6d8HgUHz5EltDgI6iOfatURFJVS0xKREdWMlQ1MzJTTTFCTU44N1JBTy4u).

### Why should I provide feedback?

The primary purpose of the pilot is to help ICDS better understand which use cases are likely to be common. Let us know which models and features are most useful to you, and which new models you would like to see added.
