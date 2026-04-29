# Claude Code 架构深度技术解析

> 基于 v2.1.88 版本逆向分析（~1,900 个 TypeScript 文件，~512K 行代码）

覆盖 1 个核心项目、17 篇文章 / 16 章正文 / 多张架构图 / 13,500+ 行研究文本。

Claude Code 是 Anthropic 推出的命令行 AI 编程助手。本系列从源码出发，逐层拆解其架构设计——从 Agent 核心循环到五级压缩管线，从七层安全体系到六种子代理隔离模式，揭示"1.6% AI 决策 + 98.4% 确定性基础设施"的工程哲学。

---

## 研究结构

### 总纲

| 文件 | 摘要 |
|------|------|
| [总纲-Claude-Code技术主线分析](总纲-Claude-Code技术主线分析.md) | 五大子系统全貌、四个核心设计问题、三大元模式 |

### Part I 架构与原理（8 章）

| 章 | 标题 | 摘要 |
|----|------|------|
| [01](Part%20I%20Architecture%20and%20Principles/01-项目全景与核心发现.md) | 项目全景与核心发现 | 代码规模统计、五大子系统分层、四个核心设计问题 |
| [02](Part%20I%20Architecture%20and%20Principles/02-Agent核心循环.md) | Agent 核心循环 | 9步管线、AsyncGenerator设计、10种终止+7种继续状态 |
| [03](Part%20I%20Architecture%20and%20Principles/03-工具编排与函数调用.md) | 工具编排与函数调用 | 5步工具池组装、双执行路径、四种扩展机制对比 |
| [04](Part%20I%20Architecture%20and%20Principles/04-上下文管理与压缩.md) | 上下文管理与压缩 | 五层压缩管线、自动压缩阈值、Token预算管理 |
| [05](Part%20I%20Architecture%20and%20Principles/05-记忆与提示缓存.md) | 记忆与提示缓存 | CLAUDE.md四级层级、无向量数据库的文件式记忆 |
| [06](Part%20I%20Architecture%20and%20Principles/06-子代理管理.md) | 子代理管理 | 6种子代理类型、侧链转录、三种隔离模式 |
| [07](Part%20I%20Architecture%20and%20Principles/07-安全与权限系统.md) | 安全与权限系统 | 七层安全防线、授权管线、拒绝优先策略 |
| [08](Part%20I%20Architecture%20and%20Principles/08-会话持久化.md) | 会话持久化 | 三个持久化通道、链式修补、恢复不还原权限 |

### Part II 核心机制深度分析（8 章）

| 章 | 标题 | 摘要 |
|----|------|------|
| [09](Part%20II%20Core%20Mechanism%20Analysis/09-状态管理与不可变转换.md) | 状态管理与不可变转换 | LoopState 10字段、不可变转换模式、Continue站点 |
| [10](Part%20II%20Core%20Mechanism%20Analysis/10-隐匿模式与错误恢复.md) | 隐匿模式与错误恢复 | Withholding模式、升级阶梯、死亡螺旋防护 |
| [11](Part%20II%20Core%20Mechanism%20Analysis/11-Hook系统.md) | Hook 系统 | 27个事件、4种执行类型、PreToolUse拦截 |
| [12](Part%20II%20Core%20Mechanism%20Analysis/12-Skill系统与Plugin扩展.md) | Skill 系统与 Plugin 扩展 | SKILL.md格式、SkillTool注入、10种Plugin组件 |
| [13](Part%20II%20Core%20Mechanism%20Analysis/13-StreamingTool与并发执行.md) | StreamingTool 与并发执行 | 流式工具执行器、并发安全分类、排他性工具处理 |
| [14](Part%20II%20Core%20Mechanism%20Analysis/14-上下文折叠与虚拟投影.md) | 上下文折叠与虚拟投影 | 非破坏性投影、缓存感知压缩、断路器机制 |
| [15](Part%20II%20Core%20Mechanism%20Analysis/15-模型回退与依赖注入.md) | 模型回退与依赖注入 | FallbackTriggeredError处理、thinking签名剥离、QueryDeps |
| [16](Part%20II%20Core%20Mechanism%20Analysis/16-多代理架构演进.md) | 多代理架构演进 | 三代理架构、Sprint合约模式、Evaluator调优 |

### Appendix

| 文件 | 摘要 |
|------|------|
| [A-关键数据结构索引](Appendix/A-关键数据结构索引.md) | LoopState、TerminalReason、ToolUseContext 等核心类型 |
| [B-参考文献](Appendix/B-参考文献.md) | 源码分析报告、技术书籍、官方博客 |

---

## 怎么读

- **快速了解**：README → 总纲 → 第1章
- **理解核心循环**：第2章 → 第9章 → 第10章
- **理解上下文管理**：第4章 → 第14章
- **理解安全体系**：第7章 → 第11章
- **理解扩展机制**：第3章 → 第12章 → 第13章
- **理解多代理**：第6章 → 第16章
- **完整研究**：顺序阅读 1~16 章

---

## 源码基线

| 项目 | 版本 | 语言 | 代码规模 |
|------|------|------|----------|
| claude-code | v2.1.88 | TypeScript | ~1,900 文件 / ~512K 行 |
| 内置工具 | - | - | 54 个 |
| MCP 传输类型 | - | - | 7 种 |

---

## 许可

CC BY-SA 4.0
