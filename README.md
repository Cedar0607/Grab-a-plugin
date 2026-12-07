# Grab-a-plugin

A repo trying to test dsh super-agent and sharpen the skills.

## Superagent 架构图

```mermaid
flowchart TB
  subgraph SRC["触发来源"]
    direction LR
    GH["GitHub<br/>议题 · 拉取请求 · 评论 · 持续集成"]
    FS["飞书（可选）<br/>群聊 · 话题"]
  end

  subgraph CORE["调度核心（dsh-superagent）"]
    ENGINE["引擎<br/>工单 · 订阅 · 决策 · 输入"]
    MAIN["主会话<br/>评估请求 · 决定接单与路由"]
    POLICY["策略<br/>授权 · 准入 · 规则"]
    EXEC["执行器<br/>会话与目录分配"]
    STORE[("SQLite 状态库")]
    OUT["发件箱<br/>回复排队与回执"]
  end

  subgraph WORK["执行层"]
    W1["执行会话 1<br/>独立工作目录"]
    W2["执行会话 2<br/>独立工作目录"]
    TOOLS["工具链<br/>GitHub 命令行 · 飞书命令行 · 本地命令 · 子代理"]
  end

  subgraph PEOPLE["人"]
    PERSON["团队成员"]
    PANEL["网页管理面板"]
  end

  GH -->|"事件与轮询"| ENGINE
  FS -->|"事件与轮询"| ENGINE
  ENGINE -->|"候选请求"| MAIN
  MAIN -->|"接单 · 忽略 · 停止"| ENGINE
  POLICY -->|"授权与准入"| ENGINE
  ENGINE -->|"创建并派工"| EXEC
  EXEC -->|"启动"| W1
  EXEC -->|"启动"| W2
  W1 -->|"使用"| TOOLS
  W2 -->|"使用"| TOOLS
  W1 -->|"进展、阻塞与完成"| EXEC
  W2 -->|"进展、阻塞与完成"| EXEC
  EXEC -->|"上报进展与结果"| ENGINE
  ENGINE <-->|"读写"| STORE
  ENGINE -->|"排队"| OUT
  OUT -->|"回复原会话"| GH
  OUT -->|"回复原会话"| FS
  PERSON -->|"提问 · 指令 · 审批"| GH
  PERSON -->|"提问 · 指令 · 审批"| FS
  PERSON -->|"查看与操作"| PANEL
  PANEL -->|"管理"| ENGINE
```

上图展示 dsh-superagent 的主要链路：GitHub 和飞书上的请求进入调度核心，主会话评估后决定是否接单，执行器为每张工单启动独立会话，结果经发件箱回复到原会话。

## Project Plan

This repository is a hands-on sandbox for the dsh super-agent. Small, realistic
tasks are used to test the agent end to end and to find the rough edges in its
skills.

**Goals**

- Confirm the agent can take a task from issue to reviewable pull request,
  asking for missing context when needed.
- Exercise the workflows the agent relies on most: issue triage, documentation
  updates, small code changes, review replies and CI fixes.
- Turn each failure into a concrete improvement to the agent's instructions or
  skill files.

**Phases**

1. **Baseline** — set up the repository and verify the basic issue → branch →
   pull request loop.
2. **Workflow coverage** — run one task per common workflow and record what
   works.
3. **Hardening** — fix the gaps found in phase 2 and re-run the failed cases.
4. **Reference** — keep the lessons learned in the repository as a starting
   point for future experiments.

**Tracking** — every task starts as a GitHub Issue and is delivered as a
focused pull request for review before merge.
