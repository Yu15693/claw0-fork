# OpenClaw 学习笔记 S03-S10 总览

这组笔记是对 `claw0/sessions/zh/s03` 到 `s10` 的补充阅读记录。

阅读目标不是复述教程代码, 而是回答三个问题:

```text
这一节解决什么真实问题?
claw0 的教学模型和真实 OpenClaw 有什么差异?
如果以后回看源码, 应该抓住哪条主线?
```

## 总体主线

S03-S10 可以串成一条完整的 Agent 运行链路:

```text
S03 Sessions
  -> 把对话历史持久化为可重建 transcript

S04 Channels
  -> 把不同平台消息转换成系统可处理的事件/回复契约

S05 Routing
  -> 决定这条消息交给哪个 agent, 使用哪个 session_key

S06 Intelligence
  -> 在模型调用前组装 prompt、skills、memory、workspace 上下文

S07 Heartbeat / Cron
  -> 让 agent 不只响应用户, 也能被后台事件主动唤醒

S08 Delivery
  -> 模型生成回复后, 通过可靠 outbound 管道尽量送达外部平台

S09 Resilience
  -> 模型调用失败时, 通过压缩、profile failover、fallback model 尽量恢复

S10 Concurrency
  -> 多来源并发触发时, 通过 session/global lane 保护状态一致性
```

这几节从不同角度补齐了一个生产级 Agent 的基本骨架:

```text
持久化
接入
路由
上下文
主动性
投递可靠性
模型调用容错
并发控制
```

## 最重要的结论

### 1. session 文件不是 messages[] 缓存

S03 的关键是:

```text
session JSONL 是 transcript/event log, 不是已经组装好的 messages[] 快照。
```

每次运行时需要从 transcript 重建模型需要的上下文。压缩结果是否持久化, 是真实系统里非常关键的设计点。

### 2. Gateway 不是所有消息渠道的统一业务入口

S04 一开始容易误解:

```text
Gateway = 所有 channel 的统一入口
```

但真实 OpenClaw 更接近:

```text
Gateway 管生命周期、控制面、WebChat/协议层;
channel plugin 自己监听平台消息、转换消息, 并调用 core 能力。
```

这带来灵活性, 也带来更高耦合。

### 3. routing 不是只选 agent

S05 的 routing 要分成两个问题:

```text
agent_id    = 谁来回复
session_key = 带哪段历史来回复
```

`dm_scope` 这类配置本质上是 session 隔离策略。

### 4. OpenClaw 的智能层很重

S06 的核心不是“读几个 Markdown 文件”, 而是:

```text
模型调用前会组装大量系统指令、workspace/bootstrap、skills、memory、runtime 信息。
```

默认初始上下文可能达到 15k-20k+ tokens。prompt 很强, 但也可能影响指令遵循和缓存稳定性。

### 5. Heartbeat/Cron 是主动触发, 不是独立聊天系统

S07 中:

```text
Heartbeat 通过普通 reply pipeline 运行, 忙时跳过或延后。
Cron 可以写 system event 后唤醒, 也可以 isolated/current/session 方式执行。
```

它们是主动触发来源, 不是另一套完全独立的 agent。

### 6. Delivery 是 outbound 可靠性增强

S08 不改变 agent/session/routing。

它只解决:

```text
回复已经生成后, 怎么尽量可靠地发送出去。
```

真实 OpenClaw 是 best-effort reliability enhancement, 不是严格事务系统。

### 7. Resilience 是模型调用容错层

S09 解决:

```text
模型超时、限流、账号失效、billing、上下文超限时, 本轮对话是否能自动恢复。
```

真实 OpenClaw 会区分错误原因和失败阶段。timeout 默认不会污染 auth profile 健康状态。

### 8. Concurrency 是执行前的状态保护层

S10 中真实 OpenClaw 的关键是:

```text
session:<sessionKey> lane + global lane
```

默认语义:

```text
同一个 session 串行;
普通主回复全局最多 4 个 session 并发;
subagent 默认 8;
cron 默认 1。
```

AstrBot 对比之下更简单:

```text
event_queue + create_task 并发处理;
local agent 通过 session lock 串行同会话;
没有 OpenClaw 这种统一 global lane。
```

## 推荐回看顺序

如果时间很少, 按下面顺序回顾:

```text
1. notes/s03.md: session JSONL 和 compaction 是否持久化
2. notes/s05.md: agent_id 与 session_key 的区别
3. notes/s06.md: system prompt / workspace / memory 的真实重量
4. notes/s10.md: session lane + global lane 并发模型
5. notes/s09.md: failover / cooldown / fallback model
6. notes/s04.md: Gateway 与 channel plugin 的真实边界
7. notes/s07.md: heartbeat/cron 主动触发
8. notes/s08.md: outbound delivery 可靠性
```

如果只想建立架构图, 先读:

```text
S03 -> S05 -> S06 -> S10
```

如果想理解生产可用性, 再读:

```text
S07 -> S08 -> S09
```

如果想比较 OpenClaw 和 AstrBot, 重点读:

```text
S04
S05
S10
```

