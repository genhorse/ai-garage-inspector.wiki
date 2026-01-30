``` markdown
sequenceDiagram
    participant D as Developer
    participant J as Jenkins
    participant S as SonarQube
    participant AI as Ollama (DeepSeek)

    D->>J: Push Code (main.py)
    Note over J: Build #1 Started
    J->>S: Run Scan
    S-->>J: Findings: 2 Bugs (Identical Expressions)
    J->>AI: Trigger ai_fixer.py
    AI-->>J: Return Fixed Code
    Note over J: Patch main.py
    J->>J: Schedule Build #2 (Verification)
    Note over J: Build #1 Failed (Remediation Required)
    J->>S: Run Scan (Build #2)
    S-->>J: Status: SUCCESS
    Note over J: Build #2 Green
```
