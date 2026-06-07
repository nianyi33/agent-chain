---
name: agent-chain
version: 1.0.0
description: 声明式多Agent工作流编排 — 用YAML/JSON定义Agent协作链，支持串行/并行、上下文传递、错误处理
author: AI赋能引擎团队
tags: [workflow, multi-agent, orchestration, yaml, pipeline]
triggers:
  - /agent-chain
  - Agent链
  - agent chain
  - 工作流编排
  - 流水线
---

# Agent Chain — 声明式多 Agent 工作流编排

> 用 YAML 或 JSON 定义 Agent 协作链，自由组合 50+ 专业 Agent，实现从需求分析到代码实现的全自动工作流。

---

## 核心理念

### 问题

传统的 AI 辅助开发通常是一次性问答。对于复杂任务（如"从零开发一个功能"），需要反复切换 Agent 角色、手动传递上下文、协调并行工作 — 效率低下且容易遗漏。

### 解决方案

**Agent Chain** 允许你事先用声明式 YAML/JSON 定义一个"Agent 协作链"，然后一键执行。类似于 CI/CD Pipeline，但是用 AI Agent 作为执行单元。

```yaml
# 从需求到代码审查，一条链完成
输入: "用户需要游戏素材库的标签过滤功能"
  ↓
Stage 1: product-manager      → 需求分析
  ↓
Stage 2: software-architect    → 方案设计
  ↓
Stage 3: [frontend-developer | backend-architect]  → 并行实现
  ↓
Stage 4: code-reviewer         → 代码审查
  ↓
Stage 5: reality-checker       → 验证交付
  ↓
输出: 完整的功能代码 + 审查报告 + 测试结果
```

---

## 触发条件

当用户输入以下命令时触发：
- `/agent-chain <chain-file.yaml>` — 执行指定的链定义
- `/agent-chain <chain-file.yaml> --input="..."` — 带输入执行
- `/agent-chain list` — 列出所有可用的链模板
- `/agent-chain validate <chain-file.yaml>` — 验证链定义文件

---

## 执行流程

### Step 1: 解析链定义文件

读取 YAML/JSON 文件，按 `schemas/chain-schema.json` 进行校验。解析：
- 链的基本信息（name, version, description）
- 阶段定义（stages 数组）
- 输入要求
- 输出配置

### Step 2: 验证 Agent 可用性

检查阶段中引用的 Agent 是否在可用 Agent 列表中。如 Agent 不可用，给出清晰的错误提示和建议替代方案。

### Step 3: 按序执行阶段

```
for each stage in stages:
  if stage.type == "sequential" (默认):
    执行单个 Agent → 收集输出 → 存入上下文
  if stage.type == "parallel":
    并行启动 N 个 Agent → 等待全部完成 → 收集输出 → 存入上下文
```

**上下文传递规则**：
- 每个 Agent 的 Prompt 中可引用变量：
  - `{{input}}` — 链的初始输入
  - `{{prev}}` — 上一个阶段的完整输出
  - `{{prev.N}}` — 倒数第 N 个阶段的输出（`{{prev.1}}` = 上一阶段，`{{prev.2}}` = 上上个阶段）
  - `{{stage.<id>}}` — 指定 ID 阶段的输出（如 `{{stage.requirements}}`）
- 并行块中，每个子 Agent 可引用 `{{input}}` 和并行块之前的阶段输出

### Step 4: 错误处理

- **continue_on_error: false**（默认）：阶段失败时终止链，报告错误
- **continue_on_error: true**：记录错误但仍继续执行后续阶段
- **retry: N**：失败后自动重试 N 次（最大 3）
- **timeout: S**：单个 Agent 的超时秒数（默认 120s）

### Step 5: 生成最终输出

根据 `output.format` 配置格式化输出：
- `text` — 纯文本（最后一个阶段的输出）
- `markdown` — 结构化 Markdown 报告
- `json` — 完整 JSON（包含所有阶段的输入输出）

---

## 变量系统详解

| 变量 | 含义 | 可用范围 |
|:-----|:-----|:--------|
| `{{input}}` | 链的初始输入 | 所有阶段 |
| `{{prev}}` | 上一个阶段的完整输出 | 非首个阶段 |
| `{{prev.1}}` | 上 1 个阶段（同 `{{prev}}`） | 非首个阶段 |
| `{{prev.2}}` | 上 2 个阶段 | 第 3 阶段起 |
| `{{prev.3}}` | 上 3 个阶段 | 第 4 阶段起 |
| `{{stage.<id>}}` | 指定 ID 阶段的输出 | 该阶段之后的阶段 |
| `{{stage.<id>.findings}}` | 指定阶段的特定字段 | 该阶段之后 |
| `{{timestamp}}` | 当前时间戳 | 所有阶段 |
| `{{chain.name}}` | 链的名称 | 所有阶段 |

---

## 链定义语法参考

```yaml
# 链定义完整语法
name: my-chain                    # 链名称（必填）
version: 1.0.0                    # 语义化版本（必填）
description: 链的描述              # 可选

input:                            # 输入定义（可选）
  required: true                  # 是否必须提供输入
  schema:                         # 输入的 JSON Schema
    type: object
    properties:
      task:
        type: string

stages:                           # 阶段列表（必填，至少1个）
  - id: analyze                   # 阶段ID（必填，唯一，snake_case）
    agent: product-manager        # Agent类型（必填）
    prompt: |                     # Agent指令（必填，支持变量）
      分析以下需求：
      {{input}}
      请输出结构化的需求文档。
    description: 需求分析阶段      # 可选
    continue_on_error: false      # 错误时是否继续（默认false）
    retry: 1                      # 失败重试次数（0-3）
    timeout: 120                  # 超时秒数（10-600）
    output_as: requirements       # 输出别名（可选）

  - id: design
    agent: software-architect
    prompt: |
      基于以下需求设计方案：
      {{stage.analyze}}
    depends_on:                   # 显式依赖（可选，通常自动推断）
      - analyze

  - id: implement                 # 并行阶段
    parallel:
      - id: frontend
        agent: frontend-developer
        prompt: |
          基于设计实现前端：
          {{stage.design}}

      - id: backend
        agent: backend-architect
        prompt: |
          基于设计实现后端：
          {{stage.design}}

  - id: review
    agent: code-reviewer
    prompt: |
      审查以下实现：
      前端：{{stage.frontend}}
      后端：{{stage.backend}}

output:                           # 输出配置（可选）
  format: markdown                # text | markdown | json
  template: |                     # 可选的自定义模板
    # {{chain.name}} 执行结果
    ...
```

---

## 可用 Agent 角色

### 🔴 P0 — 核心团队（每次会话可用）

| Agent ID | 职责 |
|:---------|:-----|
| `code-reviewer` | 代码审查，检查质量/安全/性能 |
| `reality-checker` | 功能验证，Bug 复现，效果测试 |

### 🟡 P1 — 功能开发

| Agent ID | 职责 |
|:---------|:-----|
| `software-architect` | 跨模块架构设计，数据流设计 |
| `frontend-developer` | UI 组件实现，ReactFlow 节点开发 |
| `backend-architect` | API 路由设计，数据库设计 |
| `prompt-engineer` | AI Prompt 编写和优化 |
| `ai-engineer` | AI API 集成，多模型编排 |
| `minimal-change-engineer` | AI 生成代码的精准修改 |
| `rapid-prototyper` | 快速验证方案可行性 |
| `game-designer` | 游戏策划/机制/关卡设计 |

### 🟢 P2 — 按需调用

| Agent ID | 职责 |
|:---------|:-----|
| `appsec-engineer` | 应用安全审计 |
| `security-architect` | 安全架构审查 |
| `performance-benchmarker` | 性能瓶颈检测 |
| `accessibility-auditor` | 无障碍合规检查 |
| `api-tester` | 后端 API 测试 |
| `ui-designer` | 组件 UI 设计 |
| `ux-architect` | 用户流程设计 |
| `brand-guardian` | 视觉一致性检查 |
| `product-manager` | 新功能规划，需求梳理 |
| `feedback-synthesizer` | 用户反馈分析 |
| `sprint-prioritizer` | 任务优先级排序 |
| `technical-writer` | 技术文档编写 |
| `devops-automator` | CI/CD 和基础设施 |
| `game-audio-engineer` | 游戏音效设计 |

---

## 使用示例

### 基础用法

```bash
# 执行链定义文件
/agent-chain chains/bug-fix.yaml --input="登录按钮点击无响应"

# 列出所有可用链模板
/agent-chain list

# 验证链定义是否正确
/agent-chain validate my-chain.yaml

# 带详细日志执行
/agent-chain chains/feature-dev.yaml --input="添加暗色模式" --verbose
```

### 快速创建链

```bash
# 从模板创建新链
/agent-chain new feature-dev --name="my-feature"

# 这会基于 examples/feature-dev-chain.yaml 创建一个可编辑的副本
```

---

## 错误处理策略

### 内置重试

```yaml
stages:
  - id: flaky-api
    agent: ai-engineer
    prompt: 调用外部API生成内容...
    retry: 3        # 失败后最多重试3次
    timeout: 300    # 每次调用最多等5分钟
```

### 优雅降级

```yaml
stages:
  - id: optional-audit
    agent: accessibility-auditor
    prompt: 无障碍审查...
    continue_on_error: true  # 即使失败也继续执行后续阶段
```

### 依赖管理

```yaml
stages:
  - id: deploy
    agent: devops-automator
    prompt: 部署到生产环境...
    depends_on: [test, review]  # 必须等 test 和 review 都完成
```

---

## 与 Code Squad 的关系

`agent-chain` 是通用工作流编排框架，`code-squad` 是它的一个特化应用。

```yaml
# 你可以用 agent-chain 定义一个 code-squad 等效链
name: custom-code-review
stages:
  - id: review
    parallel:
      - { id: sec, agent: appsec-engineer, prompt: "安全审查: {{input}}" }
      - { id: perf, agent: performance-benchmarker, prompt: "性能审查: {{input}}" }
      - { id: a11y, agent: accessibility-auditor, prompt: "无障碍审查: {{input}}" }
      - { id: qual, agent: code-reviewer, prompt: "质量审查: {{input}}" }
  - id: report
    agent: code-reviewer
    prompt: |
      综合以下审查结果生成报告：
      安全：{{stage.sec}}
      性能：{{stage.perf}}
      无障碍：{{stage.a11y}}
      质量：{{stage.qual}}
```
