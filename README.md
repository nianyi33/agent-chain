# ⛓️ Agent Chain — 声明式多 Agent 工作流编排

<div align="center">

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-orange)](https://claude.ai/code)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)](https://github.com/ai-empowerment-engine/agent-chain)

**用 YAML 定义 Agent 协作链，自由组合 50+ 专业 AI Agent**

Sequential · Parallel · Context Passing · Error Handling

[快速开始](#-快速开始) · [链定义语法](#-链定义语法) · [示例](#-示例) · [Agent 目录](#-agent-角色目录)

</div>

---

## 📖 What is Agent Chain?

**Agent Chain** 让你用声明式 YAML/JSON 定义"AI Agent 协作流水线"，然后一键执行。

```
传统方式：你 → Agent A → 复制结果 → Agent B → 复制结果 → Agent C → ...
              每次都要手动传递上下文，效率低下

Agent Chain：你 → [YAML 链定义] → 🔄 自动执行 → 📊 完整交付物
              一次定义，自动编排，串行+并行，上下文自动传递
```

### 核心理念

像写 CI/CD Pipeline 一样编排 AI Agent 工作流：

```yaml
# 5 分钟定义一个完整的开发流水线
stages:
  - id: analyze
    agent: product-manager        # 需求分析
    prompt: 分析需求: {{input}}

  - id: design
    agent: software-architect     # 方案设计
    prompt: 设计方案: {{prev}}

  - id: implement                 # 🚀 并行实现
    parallel:
      - { agent: frontend-developer, prompt: "..." }
      - { agent: backend-architect, prompt: "..." }

  - id: review
    agent: code-reviewer
    prompt: 审查: {{stage.implement}}
```

---

## 🚀 快速开始

### 安装

```bash
# 1. 克隆仓库
git clone https://github.com/ai-empowerment-engine/agent-chain.git

# 2. 链接到 Claude Code
claude code skills install ./agent-chain

# 3. 运行第一个链
/agent-chain examples/code-review-chain.yaml --input="src/"
```

### 30 秒上手

```bash
# 列出所有内置链模板
/agent-chain list

# 执行代码审查链（4路并行）
/agent-chain examples/code-review-chain.yaml --input="src/components/"

# 执行 Bug 修复链
/agent-chain examples/bug-fix-chain.yaml --input="登录按钮点击无响应"

# 执行功能开发链
/agent-chain examples/feature-dev-chain.yaml --input="添加暗色模式"

# 执行游戏锻造链
/agent-chain examples/game-forge-chain.yaml --input="做一个贪吃蛇游戏"

# 基于模板创建自己的链
/agent-chain new feature-dev --name="my-feature-chain"
```

---

## 📋 链定义语法

### 基本结构

```yaml
name: my-chain              # 链名称（必填）
version: 1.0.0              # 语义化版本（必填）
description: 链的描述        # 可选
tags: [tag1, tag2]          # 分类标签

input:                      # 输入定义（可选）
  required: true
  description: 需要什么输入
  default: 默认值

config:                     # 全局配置（可选）
  verbose: true
  default_timeout: 300
  max_parallel: 4

stages:                     # 阶段列表（必填）
  - id: stage-1             # 阶段 ID（必填，唯一）
    agent: agent-name       # Agent 类型（必填）
    prompt: 指令文本        # Agent 指令（必填，支持变量）
    # 可选配置
    description: 阶段说明
    depends_on: [stage-0]
    continue_on_error: false
    retry: 1
    timeout: 120
    output_as: alias-name

  - id: parallel-stage      # 并行阶段
    parallel:
      - id: worker-a
        agent: agent-a
        prompt: "..."
      - id: worker-b
        agent: agent-b
        prompt: "..."

output:                     # 输出配置（可选）
  format: markdown          # text | markdown | json
  save_to_file: true
  file_path: "./output/"
```

### 变量系统

| 变量 | 含义 | 示例 |
|:-----|:-----|:-----|
| `{{input}}` | 链的初始输入 | `分析这个需求: {{input}}` |
| `{{prev}}` | 上一个阶段的完整输出 | `基于以下分析设计方案: {{prev}}` |
| `{{stage.<id>}}` | 指定阶段输出 | `参考需求: {{stage.requirements}}` |
| `{{timestamp}}` | 当前时间戳 | `生成时间: {{timestamp}}` |
| `{{chain.name}}` | 链的名称 | `由 {{chain.name}} 生成` |

### 并行执行

```yaml
stages:
  - id: parallel-review
    parallel:                          # 4 个 Agent 同时运行
      - id: sec
        agent: appsec-engineer
        prompt: "安全审查: {{input}}"
      - id: perf
        agent: performance-benchmarker
        prompt: "性能审查: {{input}}"
      - id: a11y
        agent: accessibility-auditor
        prompt: "无障碍审查: {{input}}"
      - id: qual
        agent: code-reviewer
        prompt: "质量审查: {{input}}"

  - id: report                        # 等 4 个都完成后执行
    agent: code-reviewer
    prompt: |
      安全: {{stage.sec}}
      性能: {{stage.perf}}
      无障碍: {{stage.a11y}}
      质量: {{stage.qual}}
      请综合生成报告。
```

### 错误处理

```yaml
stages:
  - id: critical-step
    agent: ai-engineer
    prompt: 调用外部 API...
    retry: 3              # 失败重试 3 次
    timeout: 300          # 超时 5 分钟

  - id: optional-step
    agent: accessibility-auditor
    prompt: 可选的无障碍审查...
    continue_on_error: true  # 失败后继续执行
```

---

## 📚 示例

### 1. Bug 修复链 (`examples/bug-fix-chain.yaml`)

```
复现 Bug → 定位根因 → 精准修复 → 审查 → 验证
```

4 个阶段，从 Bug 描述到验证修复的完整流程。

### 2. 功能开发链 (`examples/feature-dev-chain.yaml`)

```
需求分析 → 方案设计 → [前端实现 | 后端实现] → 审查 → 验证
```

5 个阶段，含前后端并行实现。从 PRD 到可交付代码。

### 3. 代码审查链 (`examples/code-review-chain.yaml`)

```
[安全 | 性能 | 无障碍 | 质量] → 综合报告
```

4 路并行审查 + 综合报告。Code Squad 的 Agent Chain 等效实现。

### 4. 游戏锻造链 (`examples/game-forge-chain.yaml`)

```
游戏策划 → 架构设计 → 代码实现 → [代码审查 | 品牌检查 | 策划复核] → 玩测
```

6 个阶段，含 3 路并行质量把关。AI赋能引擎的核心能力展示。

---

## 🤖 Agent 角色目录

### 🔴 P0 — 核心 Agent（每次可用）

| Agent ID | 职责 | 擅长 |
|:---------|:-----|:-----|
| `code-reviewer` | 代码审查 | 质量/安全/性能审查 |
| `reality-checker` | 功能验证 | Bug 复现、效果测试 |

### 🟡 P1 — 开发 Agent（开发时调用）

| Agent ID | 职责 | 擅长 |
|:---------|:-----|:-----|
| `software-architect` | 软件架构 | 系统设计、技术选型 |
| `frontend-developer` | 前端开发 | React/Vue/组件实现 |
| `backend-architect` | 后端开发 | API/数据库/服务端 |
| `prompt-engineer` | Prompt 工程 | AI Prompt 优化 |
| `ai-engineer` | AI 集成 | 多模型编排、流式处理 |
| `minimal-change-engineer` | 精准修改 | 最小改动原则 |
| `rapid-prototyper` | 快速原型 | 快速验证方案 |
| `game-designer` | 游戏策划 | 玩法/机制/关卡 |

### 🟢 P2 — 专业 Agent（按需调用）

| 分类 | Agent ID | 职责 |
|:-----|:---------|:-----|
| 🔒 安全 | `appsec-engineer` | 应用安全审计 |
| 🔒 安全 | `security-architect` | 安全架构设计 |
| ⚡ 性能 | `performance-benchmarker` | 性能瓶颈检测 |
| ♿ 无障碍 | `accessibility-auditor` | WCAG 合规检查 |
| 🧪 测试 | `api-tester` | API 测试 |
| 🎨 设计 | `ui-designer` | UI 视觉设计 |
| 🎨 设计 | `ux-architect` | 用户体验设计 |
| 🎨 设计 | `brand-guardian` | 品牌一致性 |
| 📊 产品 | `product-manager` | 需求分析/PRD |
| 📊 产品 | `feedback-synthesizer` | 反馈分析 |
| 📊 产品 | `sprint-prioritizer` | 优先级排序 |
| 📝 文档 | `technical-writer` | 技术文档 |
| 🎵 游戏 | `game-audio-engineer` | 游戏音效 |
| ⚙️ 运维 | `devops-automator` | CI/CD/基础设施 |

---

## 🆚 Agent Chain vs Code Squad

| 维度 | Agent Chain | Code Squad |
|:-----|:-----------|:-----------|
| **定位** | 通用工作流编排框架 | 专项代码审查工具 |
| **Agent** | 自由组合 50+ Agent | 固定 4 维度审查 |
| **编排** | 串行 + 并行 + 条件 | 固定 4 路并行 |
| **定义** | YAML/JSON 声明式 | 一行命令调用 |
| **灵活性** | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| **上手难度** | 中等（需学 YAML 语法） | 低（一条命令） |
| **适用场景** | 复杂多步骤开发流程 | 日常代码审查 |

> 💡 **Tip**: 你也可以用 Agent Chain 定义 Code Squad 等效的审查链（见 [code-review-chain.yaml](examples/code-review-chain.yaml)）

---

## 🗺️ 路线图

- [ ] **v1.1**: 条件执行（`condition` 字段）
- [ ] **v1.2**: 循环阶段（`loop` 支持）
- [ ] **v1.3**: 链模板市场（分享/发现社区链）
- [ ] **v2.0**: 可视化链编辑器（ReactFlow 拖拽编排）
- [ ] **v2.1**: 并行跨模型执行（Claude + GPT 混合链）
- [ ] **v2.2**: CI/CD 集成（GitHub Actions 触发链执行）

---

## 🤝 贡献

### 贡献新的链模板

1. 在 `examples/` 目录创建新的 `.yaml` 文件
2. 确保通过 schema 验证：`/agent-chain validate your-chain.yaml`
3. 提交 PR，附带链的说明和使用示例

### 贡献新的 Agent

1. Agent 定义在 AI赋能引擎 主项目中
2. 在此提交 PR，将新 Agent 添加到本文档的"Agent 角色目录"中

### 开发指南

```bash
# 验证链定义
/agent-chain validate examples/my-chain.yaml

# 测试执行（verbose 模式）
/agent-chain examples/my-chain.yaml --input="test" --verbose

# 检查输出
cat ./output/my-chain-*.md
```

---

## 📄 许可证

MIT License © 2026 AI赋能引擎团队

---

## 🔗 相关项目

- [Code Squad](../plan2-code-squad/) — 多维度代码审查（Agent Chain 的特化应用）
- [AI赋能引擎](https://github.com/ai-empowerment-engine) — 主项目

---

<div align="center">

⛓️ **Chain Your Agents. Ship Faster.**

*Define once. Execute automatically. Deliver completely.*

</div>
