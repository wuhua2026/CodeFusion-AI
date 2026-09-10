# CodeFusion AI — 架构设计文档

> **⚠️ 状态：Design Draft。** 本文档描述的是**目标架构**，仓库当前不含任何实现代码，文中所有模块与指标均为设计构想。

## 1. 系统概览

CodeFusion AI 采用**事件驱动的多 Agent 协作架构**，核心思想是将软件开发生命周期的每个环节建模为独立的专业化 Agent，通过共享上下文总线和 DAG 调度器实现松耦合协作。

### 架构分层

```
┌─────────────────────────────────────────────────┐
│                  用户交互层                       │
│     Web Dashboard  │  VSCode Plugin  │  CLI      │
└──────────────────────┬──────────────────────────┘
                       │ WebSocket / REST
┌──────────────────────▼──────────────────────────┐
│                编排引擎层                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│  │DAG调度器  │  │Context   │  │辩论仲裁引擎   │  │
│  │(任务编排) │  │Bus(共享) │  │(决策择优)     │  │
│  └──────────┘  └──────────┘  └──────────────┘  │
└──────────────────────┬──────────────────────────┘
                       │ Event Bus
┌──────────────────────▼──────────────────────────┐
│                  Agent 集群层                     │
│                                                  │
│  需求分析 ←→ 架构设计 ←→ 任务拆解                 │
│       ↓                    ↓                     │
│  前端生成 ←→ Context Bus ←→ 后端生成              │
│       ↓                    ↓                     │
│  代码审查 ←→ 测试生成 ←→ DevOps                   │
│                                                  │
└──────────────────────┬──────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────┐
│                  基础设施层                       │
│  ChromaDB  │  Docker Sandbox  │  Git  │  Cache   │
│  DeepSeek API │ MiMo API │ GLM API               │
└─────────────────────────────────────────────────┘
```

---

## 2. DAG 调度器设计

### 核心数据结构

```typescript
interface AtomicTask {
  id: string;
  type: 'schema' | 'api' | 'component' | 'middleware' | 'test' | 'config';
  agent: AgentType;
  dependencies: string[];     // 依赖的 task id 列表
  status: 'pending' | 'running' | 'completed' | 'failed';
  input: TaskInput;
  output?: TaskOutput;
  retryCount: number;
  maxRetries: number;
}

interface DAG {
  tasks: Map<string, AtomicTask>;
  edges: Array<{ from: string; to: string }>;
}
```

### 调度算法

```
1. 解析架构方案 → 提取所有原子任务
2. 构建依赖图 → 拓扑排序验证无环
3. 按层级调度:
   Level 0 (无依赖):  数据库 Migration
   Level 1:           后端认证中间件、基础组件
   Level 2:           业务 API、页面组件
   Level 3:           集成测试、E2E 测试
4. 同层任务并行执行，层间串行等待
5. 失败任务按依赖关系向上回溯修复
```

### 调度示例

```
Level 0  ── [users 表] [tasks 表] ──→ 并行完成
              │           │
Level 1  ── [auth中间件] [task CRUD] [user API] ──→ 并行完成
              │           │           │
Level 2  ── [登录页] [注册页] [任务看板] [任务表单] ──→ 并行完成
              │           │           │
Level 3  ── [auth测试] [task测试] [E2E:注册→登录→创建任务] ──→ 并行完成
```

---

## 3. Context Bus 设计

Context Bus 是多 Agent 间实时共享信息的核心通道。

### 事件类型

```typescript
enum ContextEventType {
  // 接口契约事件
  API_CONTRACT_PUBLISHED = 'api:contract:published',
  API_CONTRACT_CONSUMED   = 'api:contract:consumed',
  API_CONTRACT_MISMATCH   = 'api:contract:mismatch',

  // 组件事件
  COMPONENT_REGISTERED   = 'component:registered',
  COMPONENT_DEPENDS_ON   = 'component:depends_on',

  // 数据模型事件
  SCHEMA_CHANGED         = 'schema:changed',

  // 审查事件
  REVIEW_ISSUE_FOUND     = 'review:issue:found',
  REVIEW_FIX_APPLIED     = 'review:fix:applied',
  REVIEW_PASSED          = 'review:passed',
}
```

### 接口契约同步流程

```
后端 Agent 生成 API       前端 Agent 生成组件
      │                          │
      ├─ publish: GET /api/tasks │
      │  response: Task[]        ├─ subscribe: API contracts
      │                          │
      │                          ├─ 发现需要 GET /api/tasks
      │                          │  consume contract →
      │                          │  期望返回 Task[]
      │                          │
      ├── 契约校验 ──────────────┤
      │  后端 Task {id,title}    │
      │  前端期望 {id,title}     │
      │  校验通过 ✅              │
```

---

## 4. 向量记忆系统

### 存储策略

| 数据类型 | Embedding 模型 | 存储分区 |
|---------|---------------|---------|
| PRD 文档 | text-embedding-3-small | `prd` |
| 数据库 Schema | text-embedding-3-small | `schema` |
| API 定义 | text-embedding-3-small | `api_spec` |
| 组件接口 | text-embedding-3-small | `component` |
| 审查记录 | text-embedding-3-small | `review_log` |

### 检索流程

```
Agent 请求上下文
      │
      ▼
生成查询向量 (Embedding)
      │
      ▼
ChromaDB 相似度检索 (top_k=5, threshold=0.7)
      │
      ▼
返回相关上下文片段
      │
      ▼
注入 Agent 的 System Prompt
```

---

## 5. 辩论仲裁引擎

### 触发条件

当两个 Agent 的输出在关键决策上存在冲突时自动触发：
- 架构设计：微服务边界划分不一致
- 数据库设计：范式化 vs 反范式化
- API 设计：RESTful vs GraphQL
- 组件拆分粒度争议

### 协议流程

```
1. 提案阶段 — 双方各提交方案 + 论据（每个 Agent 最多 3 轮）
2. 质询阶段 — 双方对对方方案提出质疑
3. 裁决阶段 — 需求分析 Agent 综合评判:
   - 方案与原始需求的匹配度（权重 40%）
   - 技术可行性（权重 30%）
   - 可维护性（权重 20%）
   - 性能影响（权重 10%）
4. 输出 — 最优方案 + 裁决理由
```

### 辩论示例

```
架构 Agent: 建议用户模块独立为微服务
审查 Agent: 反对 — 当前项目规模下微服务增加运维复杂度
需求 Agent: 综合评估原始需求（"我要一个个人任务管理工具"）
           → 判定审查 Agent 获胜（单体架构更匹配需求规模）
```

---

## 6. 安全设计

### 代码沙箱

- 所有生成代码在独立 Docker 容器中执行验证
- 容器网络隔离，仅允许访问指定测试数据库
- 文件系统只读挂载，输出写入 Volume
- 每个 Agent Session 独立容器，Session 结束自动销毁

### API Key 管理

- 所有模型 API Key 通过环境变量注入，不写入代码
- Agent 间通信使用内部 JWT Token，短期有效
- 用户代码中自动检测硬编码密钥并告警

---

## 7. 性能优化

| 策略 | 实现 | 效果 |
|------|------|------|
| 并行 Agent 执行 | DAG 同层任务并发调度 | 整体耗时降低 40-60% |
| 上下文缓存 | ChromaDB + LRU 内存缓存 | 重复查询响应 <10ms |
| 断点续传 | 中间产物持久化到磁盘 | Token 效率提升 65% |
| 流式响应 | SSE 推送生成进度 | 用户感知延迟降低 |
| 模型路由 | 按任务复杂度选择模型 | 简单任务用小模型，节省 Token |

---

## 8. 错误处理

```typescript
interface ErrorRecoveryStrategy {
  // Agent 执行失败
  onAgentError(task: AtomicTask, error: Error): RecoveryAction;
  // 模型 API 超时
  onAPITimeout(task: AtomicTask): RecoveryAction;
  // 生成代码测试失败
  onTestFailure(task: AtomicTask, failures: TestResult[]): RecoveryAction;
}

enum RecoveryAction {
  RETRY_IMMEDIATE,   // 立即重试
  RETRY_WITH_CONTEXT,// 补充上下文后重试
  ROLLBACK,          // 回滚到上一个检查点
  ESCALATE,          // 升级到更高级 Agent 处理
  SKIP,              // 跳过后手动处理
}
```

---

*本文档持续更新中，最新版本请参考 GitHub 仓库。*
