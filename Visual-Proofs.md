# Visual Proofs of Automation

### 1. Automated Build Recovery
The screenshot below shows the Jenkins pipeline history. Notice **Build #1** failed due to detected bugs, which triggered the AI Remediation. **Build #2** passed successfully after the AI applied the patch.

![Jenkins Pipeline](https://github.com/genhorse/ai-garage-inspector/blob/main/docs/img/jenkins_pipeline.png?raw=true)

### 2. AI Code Refactoring
In this SonarQube view, you can see how the AI refactored the code. It didn't just fix the "Identical Expression" bug; it also added professional comments and followed PEP8 standards.

![SonarQube Code](https://github.com/genhorse/ai-garage-inspector/blob/main/docs/img/sonar_issues.png?raw=true)

### 3. AI Processing (Ollama Logs)

This final proof shows the DeepSeek-Coder model in action. The logs capture the moment when the local AI agent receives the buggy code from Jenkins and generates a valid patch, demonstrating real-time remediation.

![Ollama Logs](https://github.com/genhorse/ai-garage-inspector/raw/main/docs/img/ollama_logs.png?raw=true)
