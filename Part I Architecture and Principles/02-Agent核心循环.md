# 第2章 Agent 核心循环

## 2.1 本质

整个系统的核心是 `query.ts`——一个 **1,730 行**的文件，包含一个 AsyncGenerator 函数。它是 Claude Code 的"心脏"，所有接口（CLI/SDK/IDE）都通过它驱动。

---

## 2.2 核心引擎：agentLoop

```typescript
async function* agentLoop(params: LoopParams): 
  AsyncGenerator<Message | Event, TerminalReason>
```

**为什么用 AsyncGenerator（异步生成器）？**

1. **背压控制**：生成器只在消费者调用 `.next()` 时才产出。REPL 的 React 渲染器忙时，生成器自然暂停。无缓冲溢出、无消息丢失。

2. **返回值语义**：返回类型是 `Terminal`——一个可辨识联合体，精确编码循环停止的原因（10 种终止状态）。

3. **可组合性**：通过 `yield*` 委托，透明转发所有产出值和最终返回值。无需回调、无需 Promise 包装。

---

## 2.3 9 步循环管线

每轮迭代按顺序执行以下步骤：

```
设置解析 → 状态初始化 → 上下文组装 → 5级预模型压缩器 
→ 模型调用 → 工具分发 → 权限门控 → 工具执行 → 停止条件检查
```

| 步骤 | 职责 | 关键操作 |
|------|------|---------|
| 1. 设置解析 | 读取配置 | 解析 LoopParams |
| 2. 状态初始化 | 构建状态对象 | 创建/重建 LoopState |
| 3. 上下文组装 | 拼装消息列表 | SystemPrompt + 对话历史 + 工具定义 |
| 4. 预模型压缩 | 管理上下文窗口 | 5级压缩管线（详见第4章） |
| 5. 模型调用 | 发送请求 | 调用 LLM API |
| 6. 工具分发 | 解析模型输出 | 提取 tool_use 块 |
| 7. 权限门控 | 安全检查 | 7层授权管线（详见第7章） |
| 8. 工具执行 | 运行工具 | 并发/排他执行策略 |
| 9. 停止条件 | 判断终止/继续 | 评估 TerminalReason |

---

## 2.4 10 种终止状态

循环停止的原因被精确编码为 10 种终止状态：

```
blocking_limit · image_error · model_error · aborted_streaming 
· prompt_too_long · completed · stop_hook_prevented · aborted_tools 
· hook_stopped · max_turns
```

| 终止状态 | 触发条件 |
|---------|---------|
| `completed` | 模型正常返回文本响应，无工具调用 |
| `max_turns` | 达到最大迭代次数限制 |
| `prompt_too_long` | 所有压缩尝试后仍超出上下文窗口 |
| `blocking_limit` | 权限请求被永久拒绝 |
| `model_error` | API 调用失败且无法恢复 |
| `aborted_streaming` | 用户中断流式响应 |
| `stop_hook_prevented` | Stop Hook 阻止继续 |
| `hook_stopped` | Hook 主动终止循环 |

---

## 2.5 7 种继续状态

循环不停止而是继续的情况，同样被精确编码：

```
collapse_drain_retry · reactive_compact_retry · max_output_tokens_escalate 
· max_output_tokens_recovery · stop_hook_blocking · token_budget_continuation 
· next_turn
```

| 继续状态 | 含义 |
|---------|------|
| `next_turn` | 正常下一轮迭代 |
| `token_budget_continuation` | Token 预算未用完，继续生成 |
| `collapse_drain_retry` | 上下文折叠后重试 |
| `reactive_compact_retry` | 反应式压缩后重试 |
| `max_output_tokens_escalate` | 输出 token 不足，升级重试 |
| `max_output_tokens_recovery` | 输出 token 恢复重试 |
| `stop_hook_blocking` | Stop Hook 阻塞，等待处理 |

---

## 2.6 设计决策

**为什么用 AsyncGenerator 而非其他模式？**

这是一个深思熟虑的选择。对比三种常见模式：

| 模式 | 背压 | 返回值语义 | 可组合性 |
|------|------|-----------|---------|
| Callback/Promise | 无 | 弱 | 需要包装 |
| EventEmitter | 无（fire-and-forget） | 无 | 需要适配 |
| **AsyncGenerator** | **天然支持** | **强（Terminal类型）** | **yield* 委托** |

AsyncGenerator 是唯一同时满足三个需求的设计。这让 SDK 消费者能够精确控制消费节奏，同时保证循环终止原因的类型安全。
