<div align="center">

# API Hub AI — Python SDK

### The unified Python client for 100+ AI models, one API key.

[![PyPI version](https://img.shields.io/badge/pypi-coming%20soon-blue)](https://pypi.org/project/api-hub-ai/)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Status](https://img.shields.io/badge/status-in%20development-orange)](#status)

[Website](https://api-hub.ai) · [Documentation](https://docs.api-hub.ai) · [API Reference](https://api-hub.ai/docs)

</div>

---

## Overview

**api-hub-ai** is the official Python SDK for [API Hub AI](https://api-hub.ai) — a unified API gateway that gives you access to **100+ AI models** from leading providers through a single, consistent interface.

Stop juggling multiple API keys, SDKs, and provider-specific quirks. Write your integration once and switch between OpenAI, Anthropic, Google, and dozens of other providers with a single line of code.

### Key Capabilities

| Capability | Description |
|---|---|
| **Text Generation** | Chat completions, summarization, and more across all major LLM providers |
| **Image Generation** | Create images using DALL·E, Stable Diffusion, and other models |
| **Speech & Audio** | Text-to-speech, automatic speech recognition, and audio processing |
| **Translation** | Neural machine translation across 100+ languages |
| **Vision & Detection** | Object detection, image classification, and visual understanding |

## Quick Start

```python
from api_hub_ai import ApiHubAI

client = ApiHubAI(api_key="your-api-key")

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Hello, world!"}],
)

print(response.choices[0].message.content)
```

### Switch Providers Instantly

```python
# Same interface, different provider — no code changes required.
response = client.chat.completions.create(
    model="claude-sonnet-4-20250514",
    messages=[{"role": "user", "content": "Hello, world!"}],
)
```

## Features

- **Unified Interface** — One SDK for every AI provider. No more provider-specific boilerplate.
- **Async & Sync** — First-class support for both `asyncio` and synchronous workflows.
- **Fully Typed** — Complete type annotations and Pydantic models for IDE autocompletion and static analysis.
- **Automatic Retries** — Built-in retry logic with configurable backoff strategies.
- **Provider Fallback** — Seamlessly fall back to alternative providers if one is unavailable.
- **Streaming** — Native support for streaming responses.

## Installation

> **Note:** The package is not yet published. Installation will be available upon release.

```bash
pip install api-hub-ai
```

## Status

> **This SDK is under active development and will be released in Q2 2026.**
>
> We are building the Python SDK alongside the [API Hub AI](https://api-hub.ai) platform. Star this repo or join the waitlist at [api-hub.ai](https://api-hub.ai) to get notified when it ships.

## Requirements

- Python 3.10+

## Contributing

Contribution guidelines will be published alongside the initial release. In the meantime, feel free to open an issue to start a discussion.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

<div align="center">
  <strong>Built by the <a href="https://api-hub.ai">API Hub AI</a> team.</strong>
</div>
