# Demo Output — 任务管理应用生成示例

> **⚠️ 状态：设计示意。** 以下内容是**设想中的运行效果**，用于说明目标交互形态，并非真实系统的输出——仓库当前不存在任何可运行的 Agent 实现。

以下为一个完整的 Agent 协作生成过程示例。

## 输入需求

```
用户: "我要一个带用户认证的任务管理应用，支持 JWT 登录、
任务增删改查、任务状态流转（待办→进行中→已完成），
前端用 React + TypeScript，后端用 Node.js + Express，
数据库用 PostgreSQL。"
```

## Agent 协作生成过程

### Step 1 — 需求分析 Agent 输出 (DeepSeek-V4)

```yaml
PRD:
  project: TaskFlow
  features:
    - 用户注册/登录 (JWT + bcrypt)
    - 任务 CRUD (创建/查看/编辑/删除)
    - 任务状态流转 (todo → in_progress → done)
    - 任务列表筛选与搜索
  roles:
    - 普通用户: 管理自己的任务
  data_model:
    - User: { id, email, password_hash, created_at }
    - Task: { id, user_id, title, description, status, priority, created_at, updated_at }
```

### Step 2 — 架构设计 Agent 输出 (XiaoMi MiMo-V2.5)

```yaml
Architecture:
  pattern: Monolithic API (适合当前规模)
  api_routes:
    POST   /api/auth/register  → 注册
    POST   /api/auth/login     → 登录
    GET    /api/tasks          → 任务列表
    POST   /api/tasks          → 创建任务
    PUT    /api/tasks/:id      → 更新任务
    DELETE /api/tasks/:id      → 删除任务
  frontend_routes:
    /login       → 登录页
    /register    → 注册页
    /dashboard   → 任务看板
  database:
    index: tasks(user_id, status) → 加速按用户+状态查询
```

### Step 3 — 任务拆解 Agent DAG 输出 (DeepSeek-V4)

```
优先级依赖 DAG:
  Level 0: [users migration] [tasks migration]
  Level 1: [auth middleware] [user routes] [task routes] [error handler]
  Level 2: [LoginPage] [RegisterPage] [TaskBoard] [TaskCard] [TaskForm] [apiClient]
  Level 3: [auth tests] [task API tests] [E2E: register→login→create→complete]
  Level 4: [Dockerfile] [docker-compose] [CI config]
```

### Step 4 — 并行代码生成

**后端生成 Agent (DeepSeek-V4) 产出关键代码：**

```typescript
// src/routes/tasks.ts
router.get('/', authenticate, async (req: AuthRequest, res) => {
  const { status, search } = req.query;
  const userId = req.user!.id;

  let query = db('tasks').where({ user_id: userId });
  if (status) query = query.where({ status });
  if (search) query = query.whereILike('title', `%${search}%`);

  const tasks = await query.orderBy('created_at', 'desc');
  res.json({ data: tasks });
});
```

**前端生成 Agent (GLM-4) 产出关键组件：**

```tsx
// src/components/TaskBoard.tsx
export const TaskBoard: React.FC = () => {
  const { data, isLoading } = useQuery(['tasks', filter], fetchTasks);

  const columns: Record<TaskStatus, Task[]> = {
    todo: data?.filter(t => t.status === 'todo') ?? [],
    in_progress: data?.filter(t => t.status === 'in_progress') ?? [],
    done: data?.filter(t => t.status === 'done') ?? [],
  };

  return (
    <div className="grid grid-cols-3 gap-4">
      {Object.entries(columns).map(([status, tasks]) => (
        <TaskColumn key={status} status={status} tasks={tasks} />
      ))}
    </div>
  );
};
```

### Step 6 — 代码审查 Agent (XiaoMi MiMo-V2.5) 发现问题

```
审查报告:
  ⚠️ tasks.ts:12 → SQL 注入风险: search 参数需验证，建议使用参数化查询 ✅ 已使用 knex 参数化，风险低
  ⚠️ TaskBoard.tsx:4 → 缺少 loading 状态处理 → 已自动添加 <Spinner />
  ⚠️ TaskBoard.tsx:4 → 缺少 error 状态处理 → 已自动添加 <ErrorBanner />
  ✅ auth middleware: JWT 过期时间设置合理 (24h)
  ✅ bcrypt 盐轮数: 12 (安全)
  ✅ CORS 配置正确
```

### Step 7 — 测试生成 Agent (GLM-4) 与执行

```typescript
// __tests__/tasks.test.ts
describe('POST /api/tasks', () => {
  it('should create task with valid data', async () => {
    const res = await request(app)
      .post('/api/tasks')
      .set('Authorization', `Bearer ${token}`)
      .send({ title: '测试任务', priority: 'high' });

    expect(res.status).toBe(201);
    expect(res.body.data.title).toBe('测试任务');
    expect(res.body.data.status).toBe('todo'); // 默认状态
  });

  it('should reject unauthorized request', async () => {
    const res = await request(app).post('/api/tasks').send({ title: 'test' });
    expect(res.status).toBe(401);
  });
});

// 测试执行结果: 8/8 通过 ✅
```

### Step 8 — DevOps 部署输出

```yaml
# docker-compose.yml
services:
  api:
    build: ./backend
    ports: ["3000:3000"]
    environment:
      - DATABASE_URL=postgres://user:pass@db:5432/taskflow
      - JWT_SECRET=${JWT_SECRET}
  frontend:
    build: ./frontend
    ports: ["5173:5173"]
  db:
    image: postgres:16
    volumes: ["pgdata:/var/lib/postgresql/data"]
```

---

## 生成统计

| 指标 | 数值 |
|------|------|
| 总生成文件数 | 23 |
| 总代码行数 | 1,847 |
| 测试用例数 | 24 |
| 审查发现问题 | 3 (2 已自动修复, 1 低风险) |
| Token 消耗 | 118 万 |
| 总耗时 | 4 分 32 秒 |

---

*此示例展示 CodeFusion AI 从自然语言需求到可部署应用的完整生成链路。*
