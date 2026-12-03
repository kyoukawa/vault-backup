---
title: 多 Agent 编排器 - 四层架构
tags: [系统, 架构, 多agent, hermes]
source: https://x.com/ErwinWu000/status/2127418399672463751
original: How to Build a Multi-Agent Orchestrator from Scratch (Erwin, 2026-11-30)
updated: 2026-12-03
---

# 多 Agent 编排器 - 四层架构

> 作者 Erwin（前阿里 / Shopee，HCI 博士，@ErwinWu000）。拆 T3 Code、Orca 的架构，从零推导一个多 agent 编排工具需要的模块，以及每层的真实工程取舍。不写样板代码，只讲目标和权衡。

## 零、先分清两个词

- **Agent Harness**：Claude Code、Codex 这类原生 harness，给单个模型套上执行环境（工具链、prompt 格式、agentic loop）。模型是**针对这套 loop 和工具格式后训练**的，所以自家模型配自家 harness 效果最好。
- **Orchestration Tool**：T3 Code、Orca 这类，**架在多个 harness 之上**，不替换底层，把互不知情的 harness 编成一个团队。
- 反例：OpenCode、DeepSeek Harness 支持在一个 harness 里塞多家模型——那叫共享同一套工具，不是编排。编排要解决的是**跨 harness 协作**。

把不同 provider 的 harness 摆到一张桌上，四个紧耦合的工程问题会依次冒出来：

1. 能力注入：底层模型怎么知道自己活在编排器里、能召唤别的 agent？
2. Agent 间通信：两个 agent 之间没有直连管道，消息和任务怎么走？
3. 状态与容错：随时可能崩溃，全局状态怎么保住？
4. 上下文交接：每个 harness 有自己的隔离 session，换模型怎么不丢历史不丢 prompt cache？

## 一、能力注入

编排器的第一件事不是调度，是让模型知道两件事：你在我的宿主环境里、你有能力召集其他 agent。

两条路：

- **MCP**（T3 Code 走这条）：编排器起一个 MCP server，把 `delegate_task` 之类的动作注册成标准工具，JSON schema 直接塞进模型 API 的 `tools` 参数。
- **CLI + Skill**（Orca 走这条）：系统提示指向一份 Skill 手册，需要协作时模型读手册，自己在终端敲编排器命令。

取舍：

| 维度 | 胜者 | 原因 |
|---|---|---|
| 可靠性 / 遵从度 | MCP | 参数类型和必填项走模型原生 tool-calling，有约束解码兜底，几乎不出错。CLI 要模型手拼 shell 字符串，记错 flag、引号翻车、不读手册凭记忆瞎猜都会发生 |
| 复杂流程组合 | CLI | 一次 Bash 调用里能把编排命令接成 Unix 管道：跑 `git diff` → `jq` 解析 → `for` 循环一次扇出三个子任务。MCP 每个工具调用都是孤立往返 |
| 接入成本 | CLI | 零摩擦，能开终端的 agent 立刻入伙。MCP 在某些 agent 上还要插件或手动接线 |
| 上下文开销 | CLI + Skill | MCP 把每个注册工具的完整 schema 预加载进上下文，不做编排的轮次也得交 token 税。CLI + Skill 按需加载 |

## 二、Agent 之间怎么说话

Agent 从不直接对话，编排器永远是中间人。中间层有两种设计：

### 1. RPC 执行树（T3 Code 风格）

像 async 函数调用：协调者调委派工具 → 起一个 worker → 拿到 thread 句柄 → 自己继续干别的，异步等 worker 返回。

好处是简单，编排器几乎不用管中间运行态。

坏处一遇到真协作就露馅：后端 worker 写到一半不知道 spec 里某个 API 字段，纯 RPC 只有请求/响应，worker 只能停下把问题当半成品结果抛回协调者；就算支持续同一个句柄，每次来回也都是新的一轮往返。

后果两个：
- 协调者变成传话筒，管理碎片化的 resume 周期和重派，主线程 context 被撑爆。
- worker 之间无法直连。A 只想问 B 一个字段名，也得绕协调者，全队天花板被一个瓶颈卡死。

### 2. 常驻信箱队列（Orca 风格，Actor 模型）

每个活跃 agent 都是真实、常驻的实体，有自己的收件地址。

同一个被卡住的 worker：不销毁重启，而是发一条消息给正确的队友然后原地挂起。编排器拦截消息、查收件人状态——对方在跑工具就把消息排队，等这轮跑完再投；回复一到，编排器把挂起的 worker 从断点唤醒。

这样摆脱了「调用即销毁」的临时执行，得到真正的双向 async 和 worker 点对点通信，不用惊动协调者。代价是工程量：路由、排队、挂起、唤醒生命周期全归编排器管。

有意思的是**前沿原生 harness 也在向 Mailbox 收敛**，差别只在信箱放哪：

- 本地 JSON 文件：Claude Code 的 Agent Teams，每个 teammate 一个 JSON inbox。
- 进程内存队列：Codex Multi-Agent V2。
- 外部数据库：Orca 用 SQLite，换取持久化和依赖触发。

## 三、状态持久化与容错

拨开术语，基线都一样：运行时状态存外部数据库或 JSON + 锁。差别在**防的是失败生命周期的哪一段**——执行前的可靠派发，执行后的旧结果隔离。

**派发前（T3 Code，可靠投递）**：它是多客户端同步控制面，状态一致性优先。既要改库状态又要起进程，如果刚把任务标成 running 就崩，重启后得到僵尸任务。

解法是 **Transactional Outbox**：状态更新和待派发命令在同一事务里提交，后台循环扫描执行。客户端断线、崩溃后依旧严格同步。

**派发后（Orca，并行 worktree 调度 + 隔离过期 worker）**：任务给了 A，A 挂了，协调者超时重派给 B；几分钟后 A 诈尸，把 B 的新产出覆盖了。

解法是**把逻辑 Task 和每次具体 Dispatch 拆开**：每次重派铸新的 Dispatch ID。过期 worker 带着旧 ID 回来报告，编排器直接丢地上。

两者不是二选一：Outbox 的重试本身会产生重复派发，Dispatch ID 的 fencing 就是天然的第二道防线，生产级编排器通常两个都要。

## 四、换模型时的上下文交接（T3 Code 的 Context Handoff）

日常场景：同一 thread，第 1-3 轮用 Codex 写实现 → 第 4-5 轮切 Claude Code 设计重构 → 第 6 轮切回 Codex 落地。

天真做法是第 6 轮开一个全新 Codex session，把 1-5 轮重放一遍。两个代价：
1. Codex 前 3 轮的 prompt cache 全废，token 按全价重算。
2. 更糟：前 3 轮 Codex 通过工具调用读过的文件内容全没了，得重新读一遍代码库。

T3 Code 的解法是**把一段对话拆成两层**：

- **AppThread**（面向用户的账本）：完整记录 1-6 轮。
- **ProviderThread**（引擎映射表）：记每个底层 harness 的原生 session ID，外加一个游标，标记「已同步到第几轮」。

第 6 轮切回 Codex：查表发现 Codex 原生 session 已同步到第 3 轮，只缺 4-5 轮 → 复用原 session，只补 delta。第 7 轮切回 Claude Code，同样处理。

> 注意 prompt cache 的 TTL（各 provider 几分钟到一小时不等）。

## 五、拼起来

四层叠完就是一个多 agent 编排器的完整骨架：

- **能力注入**：MCP 求严格遵从 vs CLI + Skill 求管道弹性与低 context。
- **通信**：RPC 执行树求简单 vs 常驻 Mailbox 求真 async 点对点。
- **状态容错**：Transactional Outbox 扛崩溃 + Task/Dispatch 分离 fence 过期 worker。
- **上下文交接**：双层 thread 账本 + delta 同步，保住各 harness 的 cache 和工具记忆。

Part 2 预告：怎么在更底层驱动 harness、多 agent 并行时怎么避免冲突、不同 agent 的工作权限怎么管。

---

## 六、对照到 Hermes（我们自己的落地）

| 文章层 | Hermes 现状 | 证据 | 结论 |
|---|---|---|---|
| 能力注入 | 平台 toolset 极窄，MCP 工具走 `tool_search` 按需加载 | `config.yaml` `platform_toolsets.telegram = [hermes-telegram, auto_model_switch]` | 已站在 CLI+Skill 省 token 一侧，不用改 |
| 通信 | 两套都在 | `state.db`: `async_delegations`(delegation_id / delivery_state / delivery_attempts / delivery_claim) + `resumable_subagents`(subagent_id / pinned / expires_at) | mailbox 式可续对话已具备，来回追问的子任务优先用可续 subagent |
| 派发前容错 | Outbox 等价物 | `runs_idempotency.db`(scope/idempotency_key/fingerprint/run_id/owner_pid) + `cron.catch_up_missed: true` | 已具备；自己写脚本派 worker 时要照抄幂等键 |
| 派发后容错 | fencing 等价物 | `state.db`: `session_turn_leases`(holder/expires_at) + `worker_executions.owner_epoch/generation` | 已具备；手写 dispatch 要带代次 |
| 上下文交接 | **单层 messages 账本，没有 ProviderThread** | 无对应表；换 provider 后 cache 全失效 | 唯一真缺口：长任务中途别反复切模型，要切先落摘要 |

### 由此定的三条执行规则

1. 长任务不要在中途反复切 provider（额度 fallback 也算切换），prompt cache 会全丢；要切先写 brief 落盘再开新会话。
2. 子任务需要来回追问 → 用可续 subagent（`delegate_task` 的 continue），别每次重开。
3. 自己派 worker 的脚本必须带幂等键 + 派发代次，防诈尸结果覆盖新结果。

延伸：技能 `openminis/system-steward` 的 `references/orchestration-4-layers.md`（同一套内容的操作版）。
