<img src="https://img.shields.io/badge/status-early__stage-yellow" alt="Status: Early Stage" />
<img src="https://img.shields.io/badge/interface-MCP-22c55e" alt="MCP" />
<img src="https://img.shields.io/badge/runtime-LangGraph_Platform-a855f7" alt="LangGraph Platform" />

**[日本語](README.ja.md)** | English

# AxonRelay

### The accountability layer for human + AI teamwork.

When AI agents do real work, someone has to own the outcome. **AxonRelay is the
governance ledger that records who — human or AI — did what, on which version,
and who approved it.** It plugs into your IDE as an MCP server, so the approval
happens where you already work, and every decision lands in a tamper-evident
audit trail.

---

## Why now

By mid-2026 the agentic stack is converging on open layers like **MCP** (tools),
**A2A** (agent-to-agent), and **AG-UI** (agent↔UI), and "pause to ask a human"
has become a built-in MCP primitive. Pausing for approval is increasingly common.
*AxonRelay builds on MCP and LangGraph Platform today; A2A and AG-UI are
ecosystem standards it tracks.*

What no layer gives you is **a durable record of accountability**: who approved
what, when, and on which draft. That need is only growing — the EU AI Act's
high-risk obligations point the same way, with themes such as immutable logs, a
human approval gate, and attribution to a responsible identity. AxonRelay is
built to be that record, and to treat the human as a **first-class participant**,
not an exception bolted onto the edge of an agent graph.

---

## What you get

- **🧩 Native to your workflow** — AxonRelay is an MCP server. Create tasks, run
  them, and approve or reject straight from Claude Code and other MCP clients —
  in the tools you already use.
- **✅ In-context approval** — a native MCP `elicitation` prompt surfaces the
  draft inline before you decide, then records the decision.
- **🔒 Tamper-evident by design** — every approval is chained with a per-task
  SHA-256 hash; any after-the-fact edit to the ledger is detectable in one call.
- **👥 Humans and AI as equals** — one `Actor` model with roles (executor /
  reviewer / approver / observer) covers people and agents alike.
- **📊 Full audit trail** — a read-only dashboard surfaces the task list, draft
  history, approval timeline, and each task's integrity badge.

---

## Architecture

```mermaid
flowchart TB
    subgraph IDE["🧑‍💻 Your IDE (MCP client)"]
        Claude[Claude Code / Cursor / Zed]
    end

    subgraph Core["⚡ AxonRelay"]
        MCP[MCP server: tools + resources]
        Ledger[(Governance ledger<br/>Actor · Draft · Approval)]
    end

    subgraph Platform["🤖 LangGraph Platform"]
        Graph[writer → reviewer → human approval → finalize]
    end

    Dashboard[📊 Read-only dashboard]

    Claude <-->|"MCP: create / run / approve / verify"| MCP
    MCP <-->|"project run state"| Ledger
    MCP <-->|"run / resume thread"| Graph
    Graph -->|"LLM"| LLM[Claude / GPT]
    Dashboard -->|"read"| Ledger

    style IDE fill:#1e293b,stroke:#3b82f6,color:#e2e8f0
    style Core fill:#0f172a,stroke:#22c55e,color:#e2e8f0
    style Platform fill:#1e293b,stroke:#a855f7,color:#e2e8f0
    style MCP fill:#14532d,stroke:#22c55e,color:#e2e8f0
    style Ledger fill:#1c1917,stroke:#f59e0b,color:#e2e8f0
    style Graph fill:#2e1065,stroke:#a855f7,color:#e2e8f0
    style Claude fill:#1e3a5f,stroke:#3b82f6,color:#e2e8f0
    style Dashboard fill:#1e3a5f,stroke:#3b82f6,color:#e2e8f0
```

---

## How approval flows

```mermaid
sequenceDiagram
    actor User
    participant IDE as IDE (MCP)
    participant AR as AxonRelay
    participant P as LangGraph Platform

    User->>IDE: create / run task
    IDE->>AR: MCP tool call
    AR->>P: run thread (writer → reviewer)
    P-->>AR: draft + feedback (pauses for approval)
    AR-->>IDE: elicitation prompt
    IDE-->>User: Show draft + feedback

    alt Approve (optionally edited)
        User->>IDE: approve (+ comment / edit)
        IDE->>AR: record approval (hash-chained) → resume
        AR->>P: resume → finalize
    else Reject
        User->>IDE: reject (+ comment)
        IDE->>AR: record rejection → resume (revision loop)
    end

    AR-->>IDE: updated task + ledger entry
```

---

## Principles

| Principle | What it means |
|-----------|---------------|
| **Human authority** | AI proposes, the human decides. Final authority always rests with a human. |
| **Tamper-evident ledger** | Approvals form a per-task SHA-256 hash chain; edits to the record don't go unnoticed. |
| **Standards-native** | Built on MCP (interface) + LangGraph Platform (runtime), with a thin read-only dashboard. A2A / AG-UI are ecosystem standards on the roadmap. AxonRelay owns the ledger, not the plumbing. |
| **Accountability** | Every action is attributable to a responsible identity — human *or* AI — with timestamps and comments. |

---

<sub>AxonRelay is a personal proof-of-concept in early, open development — built in the open and evolving fast. Feedback and ideas welcome.</sub>
