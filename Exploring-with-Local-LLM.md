# Exploring with Local LLM

The VexGen Agent JSON provides a simple agent capable of processing SBOM files and performing initial analysis, including identifying potential security issues and, in future iterations, mapping vulnerabilities (e.g., CVEs) to components.

As this project is currently a Proof of Concept (PoC), one of the primary objectives is to **replace reliance on commercial LLM providers with locally hosted models**.

<img width="1398" height="675" alt="Screenshot 2026-05-03 at 23 23 24" src="https://github.com/user-attachments/assets/79c8017f-85a6-42fd-9278-a984f0e4bc5c" />

---

## Motivation

Using a local LLM provides several advantages:
<img alt="Screenshot 2026-05-03 at 23 13 18" src="https://github.com/user-attachments/assets/e97df928-2ae5-4a06-b08e-06ed8a903aa3" />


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
 "model": "deepseek-r1:8b",
 "base_url": "http://localhost:11434/v1",
  "api_key": "local",
   "model_info": {
   "vision": false,
   "function_calling": false,
    "json_output": false,
     "structured_output": false,
     "family": "unknown"
     },
              "temperature": 0.1,
              "max_tokens": 300