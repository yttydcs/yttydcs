<div align="center">

# yttydcs

[English](README.md) · **简体中文**

**为 AI 编码 Agent 打造可靠的跨机器运行、同步与协作基础设施。**

Go 分布式运行时 · 原生 Agent 协议 · PostgreSQL + Elasticsearch · React 协作工作台 · CI/CD

[![Email](https://img.shields.io/badge/email-yttydcs%40gmail.com-0A66C2?style=flat-square&logo=gmail&logoColor=white)](mailto:yttydcs@gmail.com)
[![AI Builder](https://img.shields.io/badge/正在构建-AI%20Builder-111111?style=flat-square&logo=github)](https://github.com/yttydcs/ai-builder-controller/blob/main/README.zh-CN.md)
[![License: AGPL-3.0](https://img.shields.io/badge/AI%20Builder-AGPL--3.0-blue?style=flat-square)](https://github.com/yttydcs/ai-builder-controller/blob/main/LICENSE)
[![求职意向](https://img.shields.io/badge/求职方向-高级全栈%20%C2%B7%20AI%20Agent%20基础设施%20%C2%B7%20分布式系统-2EA043?style=flat-square)](#-联系交流)

</div>

---

## 🛰️ 正在构建：AI Builder

> **一个控制面，统一调度你所有机器上的所有编码 Agent。**

笔记本上跑着 Codex，Linux 服务器上跑着 Claude Code，工作站上跑着 Antigravity——每个工具各自维护历史、配置、Skills 和 MCP，人一离开终端就彻底失联。
**AI Builder**（以 **GNU AGPL-3.0** 开源，支持商业双授权）将每台机器注册为独立执行节点（Node），严格通过各家**公开原生协议**驱动（不抓屏、不注入桌面端、不读私有数据库），把所有实时会话放进同一个可拖拽停靠的多人协作工作台。

```mermaid
flowchart LR
    subgraph Clients["客户端"]
        U["浏览器 / 移动端<br/>React 拖拽停靠工作台"]
        CLI["aib CLI"]
    end

    subgraph Control["Controller · Go 控制面"]
        API["控制面 API<br/>账号 · 项目 · RBAC · 实时在线态"]
        DATA["数据表引擎<br/>PostgreSQL 16 + Elasticsearch 7.17"]
        VFS["统一存储与同步<br/>WebDAV · os.Root · AES-GCM 加密同步"]
        API --> DATA
        API --> VFS
    end

    subgraph Nodes["Execution Nodes · Go 执行节点"]
        N1["Windows 节点<br/>Codex · Antigravity · Copilot CLI"]
        N2["Linux 节点<br/>Claude ACP · OpenCode · Qwen Code"]
        N3["K8s Agent Worker<br/>Pi · 自定义 ACP 配置"]
    end

    U <-->|"HTTPS + WebSocket"| API
    CLI -->|"HTTPS"| API
    API <-->|"持久化 Outbox"| N1
    API <-->|"持久化 Outbox"| N2
    API <-->|"持久化 Outbox"| N3
```

| 仓库 | 核心职责 | 技术栈 |
|---|---|---|
| [**ai-builder-controller**](https://github.com/yttydcs/ai-builder-controller/blob/main/README.zh-CN.md) | 多机控制面：账号与项目 RBAC、会话路由、千万级数据表、统一存储 VFS、加密配置同步 | Go 1.25 · PostgreSQL · Elasticsearch |
| [**ai-builder-node**](https://github.com/yttydcs/ai-builder-node/blob/main/README.zh-CN.md) | Windows/Linux 跨平台执行节点、K8s Agent Worker 与 `aib` CLI，统一驱动 7+ 种编程 Agent | Go 1.26 · ACP v1 · Codex App Server · Pi RPC |
| [**ai-builder-dashboard**](https://github.com/yttydcs/ai-builder-dashboard/blob/main/README.zh-CN.md) | 对话优先的多面板拖拽停靠工作台：实时在线态、数据表格、存储浏览器、脚本控制台与移动端适配 | React 19 · TypeScript · Vite 8 |

**核心工程亮点：**

| 领域 | 实际落地成果 |
|---|---|
| 📊 千万级数据引擎 | 基于 PostgreSQL 16 + Elasticsearch 7.17 的多维数据表，实测验证 **30,000,200 行数据** 与 **37,562,291 条跨表关联边**，全程开启强持久化配置（[压测说明](https://github.com/yttydcs/ai-builder-controller/blob/main/docs/benchmarks/data-tables.md)） |
| 🔌 多协议原生集成 | 一套 Go 运行时同时实现 **ACP v1**、**Codex App Server** 与 **Pi RPC** 三大 stdio 协议，统一接入 Codex、Antigravity CLI、Claude (ACP)、OpenCode、Copilot CLI、Qwen Code、Pi |
| 🛡️ 进程与投递可靠 | 持久化 Outbox 保障至少一次事件投递；Windows Job Object（`KILL_ON_JOB_CLOSE`）与 Linux 进程组托管子进程生命周期，杜绝孤儿 Agent 进程 |
| 🔐 安全纵深设计 | PBKDF2-HMAC-SHA256（60 万次迭代）口令哈希、哈希态不透明会话、`__Host-` Cookie + CSRF + 幂等键、AES-GCM 云端配置加密、`os.Root` 防路径穿越存储隔离 |
| 🧩 产品交互打磨 | 拖拽分屏/停靠/标签重排/独立弹出窗口工作台，完整键盘与菜单一致性、实时在线光标与移动端响应式导航 |
| 🚚 双轨工程交付 | `dev`/`stable` 双轨多架构 Docker CI（GHCR + 阿里云 ACR）、零停机 Compose 灰度切换、带 `/healthz` 自动回滚的 ChatOps 发布机器人 |

---

## 🧠 技术栈与工程方向

| 方向 | 工程深度 |
|---|---|
| **分布式系统** | 控制面/节点架构、持久化 Outbox、WebSocket 实时广播、幂等投递、文件锁与原子替换状态存储 |
| **AI Agent 基础设施** | ACP v1、Codex App Server、Pi RPC、MCP；多 Harness 会话生命周期；原生模型与参数协商；支持预览/备份/回滚的 Skills/MCP 分发 |
| **数据与存储** | PostgreSQL（`pgx`）、Elasticsearch、千万级关联图、WebDAV / 镜像站统一存储 VFS |
| **系统安全** | 口令与会话安全设计、AES-GCM 信封加密、`os.Root` 文件系统边界、严格 Origin/CSRF 校验、零明文凭据外泄 |
| **前端工程** | React 19、TypeScript、Vite、多面板停靠画布、实时协同状态、无障碍与移动端触控适配 |
| **研发与交付** | GitHub Actions、多架构容器构建、GHCR / ACR、Compose 滚动发布、健康探针自动回滚、ChatOps |
| **常用语言** | Go · TypeScript · Python · Kotlin · Java · Vue |

**工程原则：**
- **优先公开协议，拒绝脆弱黑科技**：坚持通过官方公开接口集成，绝不抓取私有数据库或向桌面应用注入代码。
- **显式报错，绝不静默吞错**：清晰的错误边界与降级状态远胜于掩盖问题的隐式回退。
- **持久化即一等公民**：原子写入、崩溃安全的所有权模型，绝不用旧状态覆盖新写入。
- **以真实证据交付**：单测、真实进程集成测试与真实浏览器核验全部通过才算完成。

---

## 📫 联系交流

正在关注 **高级全栈 / AI Agent 基础设施 / 分布式系统** 方向的机会（远程或现场均可），欢迎交流。

- ✉️ **yttydcs@gmail.com**
- ⭐ 如果 AI Builder 刚好解决了你的痛点，欢迎 Star 或提 Issue 交流。
- 📄 AI Builder 基于 **GNU AGPL-3.0** 开源；如需商业授权，请联系 `yttydcs@gmail.com`。
