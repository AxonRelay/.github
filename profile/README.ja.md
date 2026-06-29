<img src="https://img.shields.io/badge/status-early__stage-yellow" alt="Status: Early Stage" />
<img src="https://img.shields.io/badge/interface-MCP-22c55e" alt="MCP" />
<img src="https://img.shields.io/badge/runtime-LangGraph_Platform-a855f7" alt="LangGraph Platform" />

日本語 | **[English](README.md)**

# AxonRelay

### 人 × AI の協働に、説明責任のレイヤーを。

AI エージェントが実務をこなすほど、その結果に責任を持つ「誰か」が必要になります。
**AxonRelay は、誰が — 人か AI か — どのバージョンに対して何をし、誰が承認したかを
記録するガバナンス台帳です。** MCP サーバとして IDE に直結するので、承認は普段の作業の場で
行われ、すべての判断が改ざん耐性のある監査証跡として残ります。

---

## なぜ今か

2026 年中盤、agentic スタックは **MCP**（ツール）、**A2A**（エージェント間）、
**AG-UI**（エージェント↔UI）といったオープン標準へ収束しつつあり、「人間に確認を求めて
止まる」ことは MCP のネイティブ機能になりました。**承認のための一時停止は一般化しつつある**
段階です。*AxonRelay は現状 MCP と LangGraph Platform を土台にしており、A2A / AG-UI は
注視しているエコシステム標準です。*

どの層も与えてくれないのが「**説明責任の永続的な記録**」——誰が・いつ・どのドラフトを
承認したか。この必要性は強まる一方で、EU AI Act の高リスク義務も同じ方向を指しています
——たとえば、改ざん耐性のログ／人間の承認ゲート／責任ある identity への帰属、といった論点
です。AxonRelay はその記録となるために、そして人間を**第一級の参加者**として扱うために
作られています（エージェントグラフの端に後付けされた例外、ではなく）。

---

## できること

- **🧩 ワークフローにネイティブ** — AxonRelay は MCP サーバ。タスク作成・実行・承認/差戻しを
  Claude Code をはじめとする MCP クライアントから、普段使うツールの中で直接。
- **✅ その場で承認** — MCP `elicitation` のネイティブプロンプトが判断の前にドラフトを
  インラインで提示し、決定を記録します。
- **🔒 設計段階から改ざん耐性** — 各承認は task ごとの SHA-256 hash chain で連結。
  事後の改ざんは 1 コールで検知できます。
- **👥 人と AI を同列に** — executor / reviewer / approver / observer のロールを持つ単一の
  `Actor` モデルが、人もエージェントも同じ型で扱います。
- **📊 完全な監査証跡** — 読み取り専用ダッシュボードでタスク一覧・ドラフト履歴・承認 timeline・
  task ごとの整合性バッジを俯瞰。

---

## アーキテクチャ

```mermaid
flowchart TB
    subgraph IDE["🧑‍💻 あなたの IDE (MCP クライアント)"]
        Claude[Claude Code / Cursor / Zed]
    end

    subgraph Core["⚡ AxonRelay"]
        MCP[MCP サーバ: tools + resources]
        Ledger[(ガバナンス台帳<br/>Actor · Draft · Approval)]
    end

    subgraph Platform["🤖 LangGraph Platform"]
        Graph[writer → reviewer → human approval → finalize]
    end

    Dashboard[📊 読み取り専用ダッシュボード]

    Claude <-->|"MCP: 作成 / 実行 / 承認 / 検証"| MCP
    MCP <-->|"run state を射影"| Ledger
    MCP <-->|"thread の実行 / resume"| Graph
    Graph -->|"LLM"| LLM[Claude / GPT]
    Dashboard -->|"読み取り"| Ledger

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

## 承認フロー

```mermaid
sequenceDiagram
    actor User as ユーザー
    participant IDE as IDE (MCP)
    participant AR as AxonRelay
    participant P as LangGraph Platform

    User->>IDE: タスク作成 / 実行
    IDE->>AR: MCP tool 呼び出し
    AR->>P: thread 実行 (writer → reviewer)
    P-->>AR: ドラフト + フィードバック (承認待ちで停止)
    AR-->>IDE: elicitation プロンプト
    IDE-->>User: ドラフト + フィードバック表示

    alt 承認（任意で編集）
        User->>IDE: 承認 (+ コメント / 編集)
        IDE->>AR: 承認を記録 (hash chain) → resume
        AR->>P: resume → finalize
    else 差戻し
        User->>IDE: 差戻し (+ コメント)
        IDE->>AR: 差戻しを記録 → resume (改稿ループ)
    end

    AR-->>IDE: 更新済みタスク + 台帳エントリ
```

---

## 原則

| 原則 | 意味 |
|------|------|
| **人間が最終権限** | AI は提案し、人間が決める。最終権限は常に人間にある。 |
| **改ざん耐性の台帳** | 承認は task ごとの SHA-256 hash chain。記録への改変は見逃されない。 |
| **標準ネイティブ** | MCP（interface）+ LangGraph Platform（runtime）を土台に、薄い読み取り専用ダッシュボードを併設。A2A / AG-UI はロードマップ上のエコシステム標準。AxonRelay が持つのは台帳であって、配管ではない。 |
| **説明責任** | すべての行動が責任ある identity（人 *または* AI）に、時刻とコメント付きで帰属する。 |

---

<sub>AxonRelay は個人の概念実証（PoC）であり、初期段階・オープン開発中 — 公開しながら素早く進化させています。フィードバック歓迎。</sub>
