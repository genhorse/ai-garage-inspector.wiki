# Technical Architecture & Implementation

## 🤖 AI Remediation Logic
The core of this project is the integration of a local Large Language Model (LLM) into the CI/CD cycle. We use **DeepSeek-Coder-1.3b** because of its excellent performance-to-size ratio, allowing it to run efficiently on consumer-grade hardware.

### Why DeepSeek-Coder?
* **Local Execution:** Powered by Ollama, ensuring code privacy.
* **Specialized Training:** High accuracy in refactoring Python code and resolving static analysis issues.
* **Speed:** Low latency response for real-time patching.

## 🛠 Self-Healing Workflow
1. **Detection:** SonarQube identifies issues such as "Identical Expressions" or PEP8 violations.
2. **Analysis:** The `ai_fixer.py` script queries the SonarQube API to retrieve the exact issues and the source code.
3. **Prompt Engineering:** A specialized prompt is constructed, instructing the AI to fix the bugs while preserving specific business logic (e.g., references to "Tesla" or "64 years old").
4. **Automated Verification:** Jenkins doesn't just trust the AI; it triggers a second build to re-scan the patched code.

## 📊 Infrastructure
The entire stack is containerized using **Docker Compose**, providing a "One-Click" deployment experience. This includes:
* **Jenkins** with JCasC for immutable configuration.
* **SonarQube** for continuous inspection.
* **Ollama** as the local AI inference engine.
