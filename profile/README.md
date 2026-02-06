<img src="https://img.shields.io/badge/status-early__stage-yellow" alt="Status: Early Stage" />

**[日本語](README.ja.md)** | English

# AxonRelay

**AI Agent Orchestration with Human-in-the-Loop**

AxonRelay is an orchestration platform where multiple AI agents operate autonomously in coordination, while humans can seamlessly intervene and make corrections at critical moments.

---

## What You Can Do

- **Delegate complex tasks to AI with the ability to course-correct**
  - Review and edit AI-generated outputs, then approve before proceeding to the next step
  - Roll back to any checkpoint and re-execute if issues arise

- **Agents collaborate with low latency**
  - AI agents with different roles (planning, execution, verification, etc.) coordinate in real-time
  - Humans monitor overall progress from a "cockpit" view

- **Automatic escalation to humans when anomalies occur**
  - When AI decisions have uncertainty, automatic escalation triggers
  - Human responses are reflected in AI context, enabling adaptive processing to resume

---

## Architecture Overview

```mermaid
flowchart TB
    subgraph Human["🧑‍💻 Human Cockpit"]
        Dashboard[Dashboard UI]
    end

    subgraph Core["⚡ AxonRelay Core"]
        Orchestrator[Orchestrator]
        State[Stateful Memory]

        subgraph Agents["AI Agents"]
            A1[Agent A]
            A2[Agent B]
            A3[Agent N...]
        end
    end

    Dashboard <-->|"Monitor / Intervene"| Orchestrator
    Orchestrator <-->|"Coordinate"| A1
    Orchestrator <-->|"Coordinate"| A2
    Orchestrator <-->|"Coordinate"| A3
    Orchestrator <-->|"Checkpoint / Resume"| State

    style Human fill:#1e293b,stroke:#3b82f6,color:#e2e8f0
    style Core fill:#0f172a,stroke:#22c55e,color:#e2e8f0
    style Agents fill:#1e293b,stroke:#a855f7,color:#e2e8f0
    style Dashboard fill:#1e3a5f,stroke:#3b82f6,color:#e2e8f0
    style Orchestrator fill:#14532d,stroke:#22c55e,color:#e2e8f0
    style State fill:#1c1917,stroke:#f59e0b,color:#e2e8f0
    style A1 fill:#2e1065,stroke:#a855f7,color:#e2e8f0
    style A2 fill:#2e1065,stroke:#a855f7,color:#e2e8f0
    style A3 fill:#2e1065,stroke:#a855f7,color:#e2e8f0
```

---

## Human-in-the-Loop Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as Dashboard
    participant O as Orchestrator
    participant AI as AI Agent

    User->>UI: Submit task
    UI->>O: Start processing
    O->>AI: Delegate task execution
    AI-->>O: Return draft output
    O-->>O: Save state (checkpoint)
    O-->>UI: Request approval
    UI-->>User: Display draft

    alt Modifications needed
        User->>UI: Edit content
        UI->>O: Update state with modifications
    end

    User->>UI: Approve
    UI->>O: Resume processing
    O->>AI: Continue with updated state
    AI-->>O: Final output
    O-->>UI: Completion notification
    UI-->>User: Display results
```

---

## Key Principles

| Principle | Description |
|-----------|-------------|
| **Human Authority** | AI proposes, humans decide. Final authority always rests with humans |
| **Stateful Resilience** | All processing states are persisted, enabling recovery from any failure |
| **Low-Latency Coordination** | Inter-agent communication runs with minimal delay via async messaging |
| **Observable** | AI's thought process and decision rationale are always visible from the dashboard |

---

<sub>AxonRelay is in early development. Stay tuned.</sub>
