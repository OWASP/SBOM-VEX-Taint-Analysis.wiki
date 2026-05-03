# Exploring with Local LLM

The VexGen Agent JSON provides a simple agent capable of processing SBOM files and performing initial analysis, including identifying potential security issues and, in future iterations, mapping vulnerabilities (e.g., CVEs) to components.

As this project is currently a Proof of Concept (PoC), one of the primary objectives is to **replace reliance on commercial LLM providers with locally hosted models**.

---

## Motivation

Using a local LLM provides several advantages:
<img width="2463" height="1221" alt="Screenshot 2026-05-03 at 23 13 18" src="https://github.com/user-attachments/assets/e97df928-2ae5-4a06-b08e-06ed8a903aa3" />


- **Data sovereignty**: SBOM data remains local and is not sent to external APIs
- **Security**: Reduces risk of exposing sensitive supply chain information
- **Cost control**: Eliminates per-request API costs
- **Offline capability**: Enables analysis in restricted or air-gapped environments

---

## Local LLM Integration

AutoGen can be configured to use a local model by connecting to an **OpenAI-compatible API endpoint**, such as:

- Ollama
- LM Studio
- vLLM

Example configuration:

```json
"model_client": {
  "provider": "autogen_ext.models.openai.OpenAIChatCompletionClient",
  "config": {
    "model": "llama3",
    "base_url": "http://localhost:11434/v1",
    "api_key": "local"
  }
}