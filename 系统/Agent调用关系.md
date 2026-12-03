---
title: Agent 调用关系全景
tags: [系统, 架构]
updated: 2026-12-02
---

# Agent 调用关系全景

> 一张图说清：谁在监听、谁在调谁、哪里重复、哪里有坑。

## 一、平台入口（谁收消息）

| 渠道 | 账号/ID | 消费者 | 状态 |
|---|---|---|---|
| Telegram | kyoukawa 7312412961 | Hermes gateway telegram 适配器 | ✅ 正常 |
| 微信 iLink | bot `343b64b21ba9@im.bot` / 用户 `o9cq804-...@im.wechat` | **两个进程同时在抢**（见坑1） | ⚠️ |
| 本地 api_server | 127.0.0.1:8642 | Hermes gateway | ✅ |

## 二、Hermes 主机网关（单一进程）

一个 gateway 进程，挂多个 **profile**，每个 profile 有独立 skills/plugins/cron/memories，并暴露一个 api_server 回调：

```
Hermes gateway (host, 1 进程)
 ├─ default(主)      ← Telegram DM / 微信 / 本地
 ├─ opsbot           ← 127.0.0.1:8642/p/opsbot/v1
 ├─ studybot         ← .../studybot/v1
 ├─ corpusbot        ← .../corpusbot/v1
 ├─ codebot          ← .../codebot/v1
 ├─ claudebot        ← .../claudebot/v1
 └─ weixin           ← .../weixin/v1
```

## 三、微信调用链（重点，当前最乱）

同一个 iLink bot 账号被 **两条独立长轮询** 同时消费：

```
微信用户 小川
   │  (iLink getupdates 长轮询)
   ├──────────────► Hermes gateway weixin 适配器
   │                   └─ 跑 Hermes agent(玖) → sendmessage 回
   │                   └─ ⚠️ 00:38 起卡在「活跃子agent #30170」，消息只入队不回
   │
   └──────────────► WSL: weixin_bridge.py (systemd --user weixin-bridge.service)
                       └─ 调 claude -p (gxwtf 网关) → sendmessage 回
                       └─ ✅ 稳定，~4-5s 回一条
```

**现状（2026-12-02 01:00）**：停掉了 WSL 桥 → 微信全哑；发现 Hermes weixin 侧卡死；重新拉起桥 → 恢复。当前实际只有 WSL 桥在回话。

### 坑 1：双消费者 = 双回复 / 抢会话
- 两边各自维护 sync buf，都收同一条消息、各自回。
- 只要两边都活着 → 每条消息 2 条回复。
- 停一边 → 另一边若卡死则全哑。

### 坑 2：Hermes weixin 会话卡死
- 收到长消息会 delegate_task 派子 agent；子 agent 挂住（#30170）→ 会话 busy → 后续消息入队不处理。
- 清法：重启 gateway（但**不能从 gateway 进程内部重启**，会被 SIGTERM 带走）。

## 四、Worker（谁干活）

```
Hermes(default) ── claude -p ──► Claude Code（gxwtf 网关模型）
               ── pi / pi-web ─► 本机 127.0.0.1:8192（gxwtf free）
               ── ollama ──────► 本机 127.0.0.1:11434（qwen2.5-coder:7b，本地）
WSL weixin_bridge ─ claude -p ─► Claude Code（微信专用链路，绕过 Hermes）
```

## 五、定时任务（cron，9 个，多为 on）

| 任务 | 周期 |
|---|---|
| 每日早报 5am | 0 5 * * * |
| x-monitor-3h | 0 */3 * * * |
| tg-digest-3h | 15 */3 * * * |
| 微信聊天记录每日同步 | 0 3 * * *（喂 jiu-ft 数据）|
| daily-model-probe-quota | 0 6 * * * |
| pi-web-health-check | */30 * * * * |
| hardlabor-pr-review | 0 */6 * * * |
| Morning briefing / 每日一题 | off |

## 六、开机自启（Windows Startup）

- `Hermes_Gateway.vbs` → 启动主机网关（含微信适配器）
- `WSL-Bridge-KeepAlive.lnk` → 保活 WSL 微信桥
- `Ollama.lnk` → 本地模型服务
- `vault-live.lnk` → Obsidian vault git 自动同步
- `wp-autostart.vbs` → WSL Docker WordPress

## 七、真正的混乱点 / 待决策

1. **微信到底谁来当脑子？**
   - A. 只用 WSL 桥（claude -p）：快、稳；但 Hermes 的 persona/工具/记忆用不上，且抢会话。
   - B. 只用 Hermes weixin：能用玖+工具+记忆；但会因 subagent 卡死而静默。
   - 建议：**微信入站只留一个**；若要 Hermes 当脑子，先修 subagent 卡死。
2. **6 个 profile 是否都需要**：opsbot/studybot/corpusbot/codebot/claudebot/weixin 各自独立配置，难维护。
3. **双 consumer 必须消掉其一**，否则要么双回复要么全哑。

## 八、决策记录

- 2026-12-02：暂定 **WSL 桥作为微信唯一回复者**；Hermes weixin 侧待清理（重启 gateway 时一并修）。
