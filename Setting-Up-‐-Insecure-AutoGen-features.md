## Welcome to the SBOM-VEX-Taint-Analysis wiki!

This project explores agent-based analysis of Software Bill of Materials (SBOM), generation of Vulnerability Exploitability eXchange (VEX), and security/taint analysis using LLM-driven workflows.

---

## AutoGen Overview

AutoGen enables:

- Agent orchestration
- Tool execution (e.g., SBOM parsing, validation)
- Integration with LLM APIs
- Rapid prototyping of security pipelines

<img width="1461" height="669" alt="Screenshot 2026-05-03 at 22 14 07" src="https://github.com/user-attachments/assets/4657935a-ec37-4ec8-a2aa-ed1355d4b55a" />

---

## Security Observations

### API Key Handling

- API keys are sensitive credentials
- Must **never** be embedded in JSON configs
- Prefer environment variables or secret managers

**Risk:**
- Credential leakage
- Unauthorized API usage

**Recommendation:**
- Use environment variables (`OPENAI_API_KEY`)
- Use secret managers (Vault, AWS Secrets Manager)
- Rotate keys regularly

---

### Local Execution Model

AutoGen Studio runs locally:

```bash
autogenstudio ui --port 8081

