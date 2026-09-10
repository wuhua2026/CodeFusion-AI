# CodeFusion AI

> **⚠️ 状态：Design Draft（设计草案）—— 本文档描述的是目标产品形态，当前仓库不含任何实现代码（0 行代码、无 package.json）。**
>
> 下文中的功能特性、性能指标（如「Token 效率提升 65%」）均为**设计目标**，尚未经过任何实现或验证。
> 请先阅读[根目录 README](../README.md)了解仓库当前的真实状态。

### 基于多层Agent协作的全栈智能开发平台

CodeFusion AI 计划利用 7 个专业化 AI Agent 协同工作，将自然语言需求自动转化为可部署的生产级应用，覆盖需求分析、架构设计、代码生成、审查测试、部署运维的完整软件开发生命周期。

---

## 核心特性

- **7 Agent 协作网络** — 需求分析、架构设计、任务拆解、前端生成、后端生成、代码审查、测试生成
- **长链推理引擎** — 8 步完整推理链路，从需求到部署全流程自动化
- **向量记忆共享** — 基于 ChromaDB 的多 Agent 上下文持久化与检索
- **辩论仲裁机制** — 关键设计决策的对抗性推理与自动择优
- **反思修正闭环** — 审查→修正→再审，确保代码达生产级标准
- **断点续传** — 任意环节失败从中断点恢复，Token 效率提升 65%

---

## Agent 协作架构

```mermaid
graph TD
    A[👤 用户自然语言需求] --> B[需求分析 Agent<br/>DeepSeek-V4]
    B --> C[架构设计 Agent<br/>XiaoMi MiMo-V2.5]
    C --> D[任务拆解 Agent<br/>DeepSeek-V4]
    D --> E[前端生成 Agent<br/>GLM-4]
    D --> F[后端生成 Agent<br/>DeepSeek-V4]
    E --> G[Context Bus<br/>接口契约同步]
    F --> G
    G --> H[接口契约校验]
    H --> I[代码审查 Agent<br/>XiaoMi MiMo-V2.5]
    I -->|发现问题| E
    I -->|发现问题| F
    I -->|通过| J[测试生成 Agent<br/>GLM-4]
    J --> K[测试执行<br/>Docker Sandbox]
    K -->|失败| E
    K -->|通过| L[DevOps 部署输出]
    L --> M[✅ 可部署应用]

    subgraph 共享层
        N[(ChromaDB<br/>向量记忆)]
        O[辩论仲裁器]
    end

    C -.->|设计分歧| O
    I -.->|审查争议| O
    O -.->|仲裁结果| C
    B -.->|PRD 嵌入| N
    C -.->|Schema 嵌入| N
    E -.->|组件定义| N
    F -.->|API 定义| N
    I -.->|检索上下文| N
```

---

## 长链推理流程（8 步）

```
用户需求 → [1]需求分析 → [2]架构设计 → [3]任务拆解(DAG) → [4]前后端并行生成
    → [5]接口契约校验 → [6]代码审查与反思修正 → [7]测试生成与执行 → [8]部署配置输出
```

| 步骤 | 阶段 | 核心动作 | Agent |
|:---:|------|---------|-------|
| 1 | 需求分析 | 多轮对话澄清需求，输出结构化 PRD | 需求分析 Agent |
| 2 | 架构设计 | 五维约束推理（数据流/安全/性能/扩展性/技术栈） | 架构设计 Agent |
| 3 | 任务拆解 | 生成 DAG 调度图，最大化并行度 | 任务拆解 Agent |
| 4 | 并行生成 | 前后端同时编码，Context Bus 同步接口契约 | 前端+后端 Agent |
| 5 | 契约校验 | 自动对比两端接口定义，发现不一致自动修正 | Context Bus |
| 6 | 审查修正 | 安全/性能/规范三层审计，形成修正闭环 | 代码审查 Agent |
| 7 | 测试验证 | 单元/集成/E2E 三层测试，Docker 中执行 | 测试生成 Agent |
| 8 | 部署输出 | Dockerfile + K8s 清单 + CI/CD 配置 | DevOps Agent |

---

## 多 Agent 协作机制

### 共享记忆总线

所有 Agent 通过 ChromaDB 向量数据库共享上下文。产出物（PRD、Schema、API 定义、组件代码）经 Embedding 后存入向量库，后续 Agent 按需检索，确保上下文一致。

### 辩论仲裁机制

架构 Agent 与审查 Agent 对关键设计决策产生分歧时，启动辩论模式 — 双方各自输出论据，需求分析 Agent 作为裁判综合评判，选出最优方案。

### 反思修正闭环

审查 Agent 对代码进行三层审计：

| 层级 | 检查项 |
|------|--------|
| 安全层 | SQL 注入、XSS、认证绕过、敏感信息泄露 |
| 性能层 | N+1 查询、缺失索引、不必要的重渲染 |
| 规范层 | 命名一致性、类型安全、错误处理完整性 |

发现问题 → 反馈生成 Agent 修正 → 重新审查，直至通过。

---

## 技术栈

| 层级 | 技术选型 |
|------|---------|
| Agent 通信 | TypeScript + Event-Driven Architecture |
| 向量数据库 | ChromaDB |
| AI 模型 | DeepSeek-V4 / XiaoMi MiMo-V2.5 / GLM-4 |
| 前端展示 | Next.js + TailwindCSS + Monaco Editor |
| 后端服务 | Node.js + Express + PostgreSQL |
| 代码沙箱 | Docker |
| 容器编排 | Kubernetes |

---

## Token 消耗（设计目标）

以下为设计阶段的**预估口径**，未经过实现验证：

| 指标 | 预估值 |
|------|------|
| 单次完整生成（中等复杂度） | ~120 万 Token |
| 月均预估（20 个模块迭代） | ~2,500 万 Token |
| 断点续传效率提升 | 65%（设计目标） |

---

## 快速开始

> 当前仓库尚无可执行代码，以下为**实现后的预期使用方式**，现在执行会因缺少 `package.json` 而失败：

```bash
# （规划中）克隆仓库
git clone https://github.com/wuhua2026/CodeFusion-AI.git
cd CodeFusion-AI/codefusion-ai

# （规划中）安装依赖
pnpm install

# （规划中）配置 API Keys
cp .env.example .env
# 编辑 .env 填入 DeepSeek、MiMo、GLM 的 API Key

# （规划中）启动开发环境
pnpm dev
```

---

## 项目结构

```
codefusion-ai/
├── agents/              # 7 个 Agent 实现
│   ├── requirement/     # 需求分析 Agent
│   ├── architect/       # 架构设计 Agent
│   ├── orchestrator/    # 任务拆解 Agent
│   ├── frontend-gen/    # 前端生成 Agent
│   ├── backend-gen/     # 后端生成 Agent
│   ├── reviewer/        # 代码审查 Agent
│   └── tester/          # 测试生成 Agent
├── core/                # 核心引擎
│   ├── dag-scheduler/   # DAG 任务调度器
│   ├── context-bus/     # 共享上下文总线
│   ├── debate-engine/   # 辩论仲裁引擎
│   └── memory/          # ChromaDB 向量记忆
├── sandbox/             # Docker 代码沙箱
├── web/                 # Web 管理界面
├── docs/                # 架构文档
└── examples/            # 示例输出
```

---

## License

MIT
