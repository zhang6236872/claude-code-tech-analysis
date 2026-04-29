# 附录 A — 关键数据结构索引

> 本附录汇总 Claude Code 源码中的核心类型和数据结构，供快速查阅。

---

## 核心类型

| 类型名 | 定义位置 | 用途 |
|--------|---------|------|
| `LoopState` | `query.ts` | Agent 循环的完整状态（10 个字段） |
| `TerminalReason` | `query.ts` | 循环终止原因（10 种终止 + 7 种继续） |
| `LoopParams` | `query.ts` | Agent 循环的输入参数 |
| `ToolUseContext` | `tools/` | 工具执行的上下文环境 |
| `Message` | `types.ts` | 消息类型（文本/工具调用/工具结果） |
| `QueryDeps` | `query.ts` | 循环的 4 个注入依赖 |

---

## LoopState 字段详解

| 字段 | 类型 | 默认值 | 用途 |
|------|------|--------|------|
| `messages` | `Message[]` | `[]` | 当前对话消息列表 |
| `toolUseContext` | `ToolUseContext` | 新建 | 工具执行环境 |
| `autoCompactTracking` | - | 空 | 压缩状态追踪 |
| `maxOutputTokensRecoveryCount` | `number` | `0` | 输出 token 恢复计数 |
| `hasAttemptedReactiveCompact` | `boolean` | `false` | 反应式压缩一次性标志 |
| `maxOutputTokensOverride` | `number` | `undefined` | 输出 token 升级值 |
| `pendingToolUseSummary` | `Promise` | `null` | Haiku 摘要异步结果 |
| `stopHookActive` | `boolean` | `false` | Stop Hook 活跃标志 |
| `turnCount` | `number` | `0` | 轮次计数器 |
| `transition` | `Continue \| undefined` | `undefined` | 上次继续原因 |

---

## TerminalReason 终止状态

| 状态 | 类型 | 说明 |
|------|------|------|
| `completed` | 终止 | 正常完成 |
| `max_turns` | 终止 | 达到最大轮次 |
| `prompt_too_long` | 终止 | 上下文溢出 |
| `blocking_limit` | 终止 | 权限被永久拒绝 |
| `model_error` | 终止 | API 调用失败 |
| `aborted_streaming` | 终止 | 用户中断 |
| `stop_hook_prevented` | 终止 | Hook 阻止 |
| `hook_stopped` | 终止 | Hook 终止 |
| `image_error` | 终止 | 图片处理错误 |
| `aborted_tools` | 终止 | 工具被中断 |

---

## TerminalReason 继续状态

| 状态 | 类型 | 说明 |
|------|------|------|
| `next_turn` | 继续 | 正常下一轮 |
| `token_budget_continuation` | 继续 | 预算未用完 |
| `collapse_drain_retry` | 继续 | 上下文折叠重试 |
| `reactive_compact_retry` | 继续 | 反应式压缩重试 |
| `max_output_tokens_escalate` | 继续 | 输出升级 |
| `max_output_tokens_recovery` | 继续 | 输出恢复 |
| `stop_hook_blocking` | 继续 | Hook 阻塞 |

---

## 关键文件路径速查

| 文件 | 行数 | 核心职责 |
|------|------|---------|
| `query.ts` | ~1,730 | Agent 核心循环 |
| `tools/registry.ts` | - | 工具注册表 |
| `context_compressor.ts` | - | 5 级压缩管线 |
| `approval.ts` | - | 权限审批系统 |
| `skills_guard.ts` | - | Skill 安全守卫 |

---

## 关键常量

| 常量 | 值 | 用途 |
|------|------|------|
| `AUTOCOMPACT_BUFFER_TOKENS` | `***` | 自动压缩缓冲 |
| `MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES` | 3 | 断路器阈值 |
| `MAX_OUTPUT_TOKENS_RECOVERY_LIMIT` | 3 | 输出恢复上限 |
| 继续阈值 | `0.9` | 90% 预算使用率 |
| 收益递减阈值 | 500 tokens | 提前停止判定 |
