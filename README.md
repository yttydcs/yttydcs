<div align="center">

# yttydcs

**I build infrastructure that lets AI coding agents run, sync and collaborate across real machines, reliably.**<br/>
为 AI 编码 Agent 打造可靠的跨机器运行、同步与协作基础设施。

Go distributed runtimes · Native agent protocols · PostgreSQL + Elasticsearch · React workspaces · CI/CD

[![Email](https://img.shields.io/badge/email-yttydcs%40gmail.com-0A66C2?style=flat-square&logo=gmail&logoColor=white)](mailto:yttydcs@gmail.com)
[![AI Builder](https://img.shields.io/badge/building-AI%20Builder-111111?style=flat-square&logo=github)](https://github.com/yttydcs/ai-builder-controller)
[![License: AGPL-3.0](https://img.shields.io/badge/AI%20Builder-AGPL--3.0-blue?style=flat-square)](https://github.com/yttydcs/ai-builder-controller/blob/main/LICENSE)
[![Open to work](https://img.shields.io/badge/open%20to-Senior%20Full--Stack%20%C2%B7%20Agent%20Infra%20%C2%B7%20Distributed%20Systems-2EA043?style=flat-square)](#-lets-talk)

</div>

---

## 🛰️ Now building: AI Builder

> **One control plane. Every coding agent. Every machine.**<br/>
> 一个控制面，统一调度你所有机器上的所有编码 Agent。

Codex on your laptop, Claude Code on a Linux box, Antigravity on a workstation — each with its own history, config, Skills, and MCP servers, and none of them reachable from your phone.
**AI Builder** (open-source under **GNU AGPL-3.0**, commercial dual-licensing available) enrolls every machine as a Node, drives each agent through its **documented native protocol** (no screen-scraping, no desktop injection), and puts every live session into one shared, dockable workspace.

```mermaid
flowchart LR
    subgraph Clients["Clients"]
        U["Browser / Mobile<br/>React Docking Workspace"]
        CLI["aib CLI"]
    end

    subgraph Control["Controller · Go"]
        API["Control Plane API<br/>Accounts · Projects · RBAC · Presence"]
        DATA["Data Tables<br/>PostgreSQL 16 + Elasticsearch 7.17"]
        VFS["Storage VFS & Sync<br/>WebDAV · os.Root · AES-GCM Skills/MCP"]
        API --> DATA
        API --> VFS
    end

    subgraph Nodes["Execution Nodes · Go"]
        N1["Windows Node<br/>Codex · Antigravity · Copilot CLI"]
        N2["Linux Node<br/>Claude ACP · OpenCode · Qwen Code"]
        N3["K8s Agent Worker<br/>Pi · Custom ACP Profiles"]
    end

    U <-->|"HTTPS + WebSocket"| API
    CLI -->|"HTTPS"| API
    API <-->|"Durable Outbox"| N1
    API <-->|"Durable Outbox"| N2
    API <-->|"Durable Outbox"| N3
```

| Repo | What it is | Stack |
|---|---|---|
| [**ai-builder-controller**](https://github.com/yttydcs/ai-builder-controller) | Multi-machine control plane: accounts, projects, session routing, data tables, storage VFS, encrypted config sync | Go 1.25 · PostgreSQL · Elasticsearch |
| [**ai-builder-node**](https://github.com/yttydcs/ai-builder-node) | Windows/Linux execution node, K8s agent worker and `aib` CLI that unify 7+ coding-agent harnesses | Go 1.26 · ACP v1 · Codex App Server · Pi RPC |
| [**ai-builder-dashboard**](https://github.com/yttydcs/ai-builder-dashboard) | Conversation-first multi-pane docking workspace with live presence, data grid, storage explorer, script runner and mobile rail | React 19 · TypeScript · Vite 8 |

**Engineering highlights:**

| Area | What was built |
|---|---|
| 📊 Data at scale | Data Tables engine on PostgreSQL + Elasticsearch, measured at **30,000,200 rows** and **37,562,291 cross-table relation edges** with durable writes ([benchmark notes](https://github.com/yttydcs/ai-builder-controller/blob/main/docs/benchmarks/data-tables.md)) |
| 🔌 Protocol integration | One runtime that speaks **ACP v1**, **Codex App Server**, and **Pi RPC** over stdio to drive Codex, Antigravity CLI, Claude (ACP), OpenCode, Copilot CLI, Qwen Code, and Pi |
| 🛡️ Process safety | Durable outbox for at-least-once event delivery. OS process-tree lifecycle ownership, so no orphaned agent processes on Windows or Linux |
| 🔐 Security | PBKDF2-HMAC-SHA256 (600k iterations) accounts, hashed opaque sessions, `__Host-` cookies, AES-GCM encrypted cloud Skills/MCP sync, `os.Root`-confined WebDAV/Mirror storage (path-traversal safe) |
| 🧩 Product UX | Docking canvas with drag-to-split, tab reorder, and pop-out windows, plus full keyboard/menu parity, live presence, and mobile-responsive navigation |
| 🚚 Delivery | Dual-track `dev`/`stable` multi-arch Docker CI (GHCR + Aliyun ACR), zero-downtime Compose rollout, ChatOps release bot with `/healthz`-gated auto-rollback |

---

## 🧪 Selected projects

| Project | What it does | Why it's interesting | Stack |
|---|---|---|---|
| [**MyFlowHub**](https://github.com/yttydcs/myflowhub) | Self-hosted hub that connects my own devices: metrics, clipboard sync, multi-device nodes | Custom protocol designed from scratch, split into `proto` / `core` / `server` / `sdk`, with native Windows and Android clients | Go · Vue · Kotlin |
| [**AetherSwap**](https://github.com/yttydcs/AetherSwap) | Unattended quantitative trading assistant for the Steam Community Market | Long-running automation with pricing/balancing logic and a visual web console for supervision | Python |
| [**lf-design-library**](https://github.com/yttydcs/lf-design-library) | Reusable design-system component library on shadcn/ui | Component API design and consistency across apps | TypeScript · React |
| [**HamsterHub**](https://github.com/yttydcs/HamsterHub-API) | Full-stack web application ([API](https://github.com/yttydcs/HamsterHub-API) · [Front](https://github.com/yttydcs/HamsterHub-Front)) | End-to-end delivery from REST backend to SPA | Java · Vue |

---

## 🧠 Engineering focus

| Domain | Depth |
|---|---|
| **Distributed systems** | Control-plane / node architecture, durable outboxes, WebSocket fan-out, idempotent delivery, single-writer state with file locks and atomic replace |
| **AI agent infrastructure** | ACP v1, Codex App Server, Pi RPC, MCP; multi-harness session lifecycle; native model/mode negotiation; Skills/MCP distribution with preview, backup, and rollback |
| **Data & storage** | PostgreSQL (`pgx`), Elasticsearch, relation graphs at 10⁷ scale, WebDAV / mirror VFS |
| **Security** | Password hashing & session design, envelope encryption (AES-GCM), filesystem confinement (`os.Root`), strict CORS/origin policy, no secrets in URLs or logs |
| **Frontend** | React 19, TypeScript, Vite, docking layouts, real-time presence, accessibility (keyboard parity, 44px touch targets, reduced motion) |
| **Delivery** | GitHub Actions, multi-arch Docker, GHCR / ACR, Compose rollouts, health-gated rollback, ChatOps |
| **Languages** | Go · TypeScript · Python · Kotlin · Java · Vue |

**How I work:**
- **Documented protocols over hacks.** I integrate tools through their public interfaces and never scrape private databases or inject into desktop apps.
- **Fail loudly, never silently.** Explicit errors and visible degraded states beat hidden fallbacks.
- **Durability is a feature.** Atomic writes, crash-safe ownership, and never overwriting newer state with older state.
- **Ship with evidence.** Unit tests, real-process fixtures, and real browser checks before saying "done".

---

## 📫 Let's talk

I'm open to **Senior Full-Stack**, **AI Agent Infrastructure**, and **Distributed Systems** roles, remote or on-site.<br/>
正在寻找 **高级全栈 / AI Agent 基础设施 / 分布式系统** 方向的机会，欢迎交流。

- ✉️ **yttydcs@gmail.com** (also for AI Builder commercial licensing inquiries)
- ⭐ If AI Builder solves a problem you have, a star or an issue helps more than you'd think.

<sub>Everything on this page links to public code. No fake stats, no skill bars.</sub>
