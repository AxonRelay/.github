<img src="https://img.shields.io/badge/status-early__stage-yellow" alt="Status: Early Stage" />

日本語 | **[English](README.md)**

# AxonRelay

**AI Agent Orchestration with Human-in-the-Loop**

AxonRelay は、複数の AI エージェントが自律的に協調動作しながら、必要な瞬間に人間がシームレスに介入・修正できるオーケストレーション基盤です。

---

## What You Can Do

- **AI に複雑なタスクを委任し、途中で軌道修正できる**
  - AI が生成した成果物を人間が確認・編集し、承認してから次のステップへ進行
  - 問題があれば任意の時点まで巻き戻して再実行

- **エージェント同士が低遅延で連携する**
  - 役割の異なる AI エージェント（企画・実行・検証など）がリアルタイムに協調動作
  - 人間は「コックピット」から全体の進行状況を監視

- **異常時に自動で人間にバトンが渡る**
  - AI の判断に不確実性がある場合、自動的にエスカレーション
  - 人間が対応した結果は AI のコンテキストに反映され、学習的に処理を再開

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

    User->>UI: タスクを投入
    UI->>O: 処理開始
    O->>AI: タスク実行を委任
    AI-->>O: 成果物ドラフトを返却
    O-->>O: 状態を保存（チェックポイント）
    O-->>UI: 承認リクエスト
    UI-->>User: ドラフトを表示

    alt 修正が必要
        User->>UI: 内容を編集
        UI->>O: 修正内容で状態を更新
    end

    User->>UI: 承認
    UI->>O: 処理再開
    O->>AI: 更新された状態で続行
    AI-->>O: 最終成果物
    O-->>UI: 完了通知
    UI-->>User: 結果を表示
```

---

## Key Principles

| Principle | Description |
|-----------|-------------|
| **Human Authority** | AI は提案し、人間が決定する。最終権限は常に人間が持つ |
| **Stateful Resilience** | すべての処理状態は永続化され、障害時も途中から復旧可能 |
| **Low-Latency Coordination** | エージェント間通信は非同期メッセージングにより最小遅延で実行 |
| **Observable** | AI の思考過程と判断根拠がダッシュボードから常に可視化される |

---

<sub>AxonRelay is in early development. Stay tuned.</sub>
