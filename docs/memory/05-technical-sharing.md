# Claude Code 记忆系统技术分享

> 一份面向技术分享的主线稿：从“为什么需要记忆”出发，沿着一条记忆的生命周期，讲清 Claude Code memory 的真实代码设计。

---

## 0. 分享目标

这份文档不是 API 手册，也不是源码逐文件注释。它要回答三个问题：

1. Claude Code 为什么需要一套记忆系统？
2. 这套系统在真实代码里如何完成“保存、召回、注入、整理”？
3. 它为什么选择 Markdown 文件 + LLM 选择器，而不是向量数据库？

先给一句总括：

> Claude Code memory 是一套**文件化、可审查、可整理的长期协作记忆系统**。它不缓存当前代码世界，而是保存那些无法从代码、Git、文档中可靠推导出来的协作知识。

---

## 1. 问题：没有记忆的 Agent 每次都是初见

如果 Agent 没有跨会话记忆，用户会反复遇到这些问题：

- 用户偏好需要重复说明，比如“回复别太长”“不要 mock 数据库”。
- 项目动态会丢失，比如“本周四后冻结非关键合并”。
- 外部系统入口需要重复告知，比如“oncall 看哪个 Grafana 面板”。
- 用户纠正过的行为会再次出现，比如“不要在末尾总结 diff”。

但反过来，如果把所有历史都保存下来，也会制造新问题：

- 旧文件路径和旧函数名会误导当前代码修改。
- 临时任务状态会污染长期记忆。
- 记忆越积越多，召回成本和上下文噪音都会上升。

所以 Claude Code 的记忆系统不是“尽量多记”，而是围绕一个约束展开：

> 只记忆不可从当前项目状态推导的信息。

这条原则直接决定了后面的分类、存储、召回、整理方式。

---

## 2. 设计边界：记忆系统到底负责什么

Claude Code memory 负责的是“协作上下文”，不是代码索引。

| 应该记 | 不应该记 | 原因 |
| --- | --- | --- |
| 用户角色、偏好、工作方式 | 文件结构、代码架构 | 当前代码才是权威来源 |
| 用户对 Agent 行为的纠正或肯定 | Git 历史、谁改了什么 | `git log` / `git blame` 更可靠 |
| 项目动态、决策、截止日期 | 已修复 bug 的调试过程 | 修复应体现在代码和提交中 |
| 外部系统位置和查找入口 | `CLAUDE.md` 已有规范 | 避免重复维护两份事实 |

这也是它和 `CLAUDE.md` 的分工：

- `CLAUDE.md` 更像静态项目规则，适合团队共享、签入仓库。
- memory 更像动态协作知识，适合由 Agent 自动积累、用户随时修正。

### 四类封闭记忆

系统只允许四类记忆，避免标签无限膨胀：

| 类型 | 内容 | 例子 |
| --- | --- | --- |
| `user` | 用户画像、偏好、知识背景 | 用户熟悉 Go，但 React 经验少 |
| `feedback` | 用户对 Claude 行为的纠正或肯定 | 不要在响应末尾重复总结 |
| `project` | 无法从代码/Git 推导的项目动态和决策 | 2026-03-05 后冻结非关键合并 |
| `reference` | 外部系统入口 | 管道 Bug 追踪在 Linear INGEST 项目 |

这里最容易忽略的是 `feedback`：它不只保存批评，也保存用户认可的做法。否则 Agent 只会学会避错，却不会稳定复用用户已经满意的协作方式。

---

## 3. 总体心智模型：一条记忆的生命周期

理解这套系统，最清晰的方式不是按文件讲，而是按生命周期讲：

```text
用户/对话中出现值得长期保存的信息
        ↓
主 Agent 显式写入，或后台 extractMemories 提取
        ↓
写成 Markdown 主题文件，必要时更新 MEMORY.md 索引
        ↓
后续会话启动时加载记忆规则和入口索引
        ↓
每轮用户请求触发相关记忆预取
        ↓
Sonnet 从 frontmatter 清单中选择最多 5 条
        ↓
选中记忆以 meta attachment 注入上下文
        ↓
AutoDream 定期合并、去重、修剪、更新索引
```

对应到真实代码，可以分成四条主链路：

| 链路 | 解决什么问题 | 核心入口 |
| --- | --- | --- |
| 启动注入 | 告诉模型如何使用记忆，并加载入口索引 | `loadMemoryPrompt()`、`getMemoryFiles()` |
| 按需召回 | 当前问题需要哪些记忆 | `startRelevantMemoryPrefetch()`、`findRelevantMemories()` |
| 后台提取 | 对话结束后自动沉淀新记忆 | `executeExtractMemories()` |
| 周期整理 | 长期去重、修剪、纠偏 | `executeAutoDream()` |

这比“File Watcher → Vector DB → Prompt”更接近真实实现。普通 auto memory 没有向量库，也没有常驻文件监听器驱动主流程。

---

## 4. 存储层：为什么是 Markdown + frontmatter

自动记忆默认存储在项目维度目录：

```text
~/.claude/
└── projects/
    └── {sanitized-git-root}/
        └── memory/
            ├── MEMORY.md
            ├── user_role.md
            ├── feedback_testing.md
            ├── project_freeze.md
            ├── reference_linear.md
            ├── logs/
            │   └── YYYY/MM/YYYY-MM-DD.md
            └── team/
                ├── MEMORY.md
                └── ...
```

每条主题记忆是一个 Markdown 文件：

```markdown
---
name: 测试策略偏好
description: 集成测试必须使用真实数据库，不要 mock
type: feedback
---

集成测试必须使用真实数据库，不要 mock。

**Why:** 上季度 mock 测试通过但生产环境迁移失败，mock/生产差异掩盖了问题。

**How to apply:** 编写或审查测试时，确保数据库操作使用真实连接。
```

这个格式有三个作用：

1. **人可读可改**：用户可以直接打开文件修正记忆。
2. **机器可扫描**：`scanMemoryFiles()` 只需要读前 30 行 frontmatter。
3. **语义可召回**：`description` 是 Sonnet 选择相关记忆的核心输入。

### 路径解析与安全边界

路径由 `src/memdir/paths.ts` 解析，优先级是：

1. `CLAUDE_COWORK_MEMORY_PATH_OVERRIDE`
2. 用户/策略级 `settings.json` 的 `autoMemoryDirectory`
3. `{memoryBase}/projects/{sanitized-git-root}/memory/`

项目级 `.claude/settings.json` 不能设置 `autoMemoryDirectory`。这是安全设计：仓库内配置不应有能力把记忆写入目录重定向到 `~/.ssh` 之类敏感位置。

默认路径使用 canonical git root，因此同一仓库的不同 worktree 会共享同一套项目记忆，避免记忆孤岛。

---

## 5. 索引层：`MEMORY.md` 只做入口

`MEMORY.md` 不是记忆容器，而是入口索引。

推荐格式是一行一个短指针：

```markdown
- [用户角色](user_role.md) — 数据科学家，关注日志和可观测性
- [测试策略](feedback_testing.md) — 集成测试必须使用真实数据库
- [合并冻结](project_freeze.md) — 2026-03-05 起冻结非关键合并
- [Bug 追踪](reference_linear.md) — 管道 Bug 在 Linear INGEST 项目
```

为什么不把完整记忆都放进 `MEMORY.md`？

- 它通常会在会话上下文中作为入口加载。
- 它过大就会挤占上下文窗口。
- 它如果承载正文，就会和主题文件形成重复事实源。

`src/memdir/memdir.ts` 对入口文件做双重限制：

```text
MAX_ENTRYPOINT_LINES = 200
MAX_ENTRYPOINT_BYTES = 25_000
```

行限制处理正常增长，字节限制防止“少数超长行”绕过行数上限。截断警告还会提示模型把详细内容移回主题文件，这让错误提示本身成为修复指导。

---

## 6. 启动注入：先教模型怎么使用记忆

会话启动时，记忆系统先解决一个问题：模型要知道“有记忆目录、怎么写、什么时候读、哪些不能信”。

系统提示词链路是：

```text
src/constants/prompts.ts
  → systemPromptSection('memory')
  → loadMemoryPrompt()
  → buildMemoryLines() / buildCombinedMemoryPrompt() / buildAssistantDailyLogPrompt()
  → system prompt
```

`buildMemoryLines()` 注入的是行为规则：

- 四种记忆类型。
- 什么不该保存。
- 如何保存、遗忘、更新。
- `MEMORY.md` 是索引，不是正文。
- 用户说“忽略记忆”时要真的忽略。
- 召回内容必须验证，不要盲信。

另一条用户上下文链路负责加载入口文件：

```text
src/context.ts
  → getUserContext()
  → getMemoryFiles()
  → getClaudeMds()
  → user context
```

`src/utils/claudemd.ts` 会把 `CLAUDE.md`、规则文件和自动记忆入口一起拼进上下文。某些实验开关下，`filterInjectedMemoryFiles()` 会过滤 `AutoMem` / `TeamMem` 入口，让后续相关记忆预取承担更多召回职责。

这一步需要明确一个关键区别：

- system prompt 主要是“怎么用记忆”的规则。
- user context 通常包含 `MEMORY.md` 入口。
- 主题记忆内容不是全部启动时加载，而是按需召回。

---

## 7. 按需召回：不用向量库，改用 Sonnet 选择器

用户每次提问时，系统会尝试找出当前问题相关的记忆。链路是：

```text
src/query.ts
  → startRelevantMemoryPrefetch()
  → getRelevantMemoryAttachments()
  → findRelevantMemories()
  → scanMemoryFiles()
  → sideQuery(Sonnet)
  → readMemoriesForSurfacing()
  → relevant_memories attachment
```

### 7.1 扫描候选

`scanMemoryFiles()` 做的是轻量扫描：

1. 递归读取记忆目录里的 `.md` 文件。
2. 排除 `MEMORY.md`。
3. 只读每个文件前 30 行。
4. 解析 frontmatter 中的 `description` 和 `type`。
5. 带上 mtime，按修改时间倒序排序。
6. 最多保留 200 个候选。

它不会读取完整记忆正文，因为选择阶段只需要“这个文件大概是什么”。

### 7.2 交给 Sonnet 判断相关性

候选会被格式化成 manifest：

```text
- [feedback] feedback_testing.md (2026-03-15T10:30:00.000Z): 集成测试必须使用真实数据库
- [project] project_freeze.md (2026-03-10T15:00:00.000Z): 2026-03-05 起冻结非关键合并
```

`findRelevantMemories()` 调用 `sideQuery()`，让默认 Sonnet 模型从清单里选择最多 5 个文件名。输出使用 JSON schema 约束，防止模型输出不可解析的自然语言。

这里没有 embedding，也没有向量数据库。它选择 Sonnet selector 的原因是：

- 记忆数量通常有限，扫描 Markdown 足够。
- `description` 已经是高质量语义索引。
- LLM 能理解非字面关系，比如“部署”和“CI/CD 注意事项”。
- 文件系统更透明，用户可以直接审查和修正。

### 7.3 注入方式

选中的文件再由 `readMemoriesForSurfacing()` 读取正文，限制是：

```text
MAX_MEMORY_LINES = 200
MAX_MEMORY_BYTES = 4096
```

最终内容以 `relevant_memories` attachment 注入，形式是 `isMeta: true` 的用户消息。模型能看到，UI 不会把它当作普通用户消息展示。

这条链路通过 `startRelevantMemoryPrefetch()` 异步预取，尽量把 side query 延迟藏在主模型工作过程中。

---

## 8. 写入：主 Agent 显式写，后台 Agent 自动补

记忆写入有两种来源：

1. 用户明确说“记住这个”，主 Agent 直接按规则写入记忆文件。
2. 回合结束后，后台 `extractMemories` 检查最近对话，提取漏掉的长期信息。

自动提取链路是：

```text
src/utils/backgroundHousekeeping.ts
  → initExtractMemories()

src/query/stopHooks.ts
  → executeExtractMemories()
  → scanMemoryFiles()
  → formatMemoryManifest()
  → runForkedAgent()
  → Edit/Write 记忆目录
```

为什么用 forked agent？

因为“什么值得长期保存”不是简单规则能判断的。它需要理解对话语义、已有记忆、重复项和四类 taxonomy。

后台提取有严格边界：

| 机制 | 作用 |
| --- | --- |
| `hasMemoryWritesSince()` | 主 Agent 已写记忆时跳过，避免重复 |
| `pendingContext` | 上一次提取未结束时暂存最新请求，避免并发写 |
| 最多 5 turns | 防止后台任务失控 |
| `createAutoMemCanUseTool()` | 限制工具权限 |

工具权限是最小化的：

| 工具 | 权限 |
| --- | --- |
| Read / Grep / Glob | 允许 |
| Bash | 只允许只读命令 |
| Edit / Write | 仅允许 auto-memory 目录内 |
| MCP / Agent / 其他写操作 | 拒绝 |

这让后台智能任务可以发挥判断能力，但不能越权修改项目文件。

---

## 9. 整理：AutoDream 负责长期健康

如果只有写入，没有整理，记忆库会逐渐变成重复、过时、冲突的 Markdown 堆。

AutoDream 的定位是“后台记忆整合”：

```text
extractMemories：白天随手记笔记
AutoDream：晚上整理笔记本
```

触发入口同样在 `stopHooks.ts`，但执行前有多重门控：

```text
autoMemory enabled
  + autoDream enabled
  + 非 KAIROS
  + 非远程模式
  + 主 Agent
  + 距上次整合至少 24 小时
  + 至少积累 5 个新会话
  + 10 分钟扫描节流
  + 成功获取 .consolidate-lock
```

AutoDream 启动 forked agent 后，按四阶段执行：

1. **Orient**：查看记忆目录、`MEMORY.md`、主题文件和日志。
2. **Gather**：收集近期信号，必要时窄范围搜索会话转录。
3. **Consolidate**：合并重复，更新旧事实，删除被推翻内容，转换相对日期。
4. **Prune and index**：压缩索引，修剪过时指针，保持 `MEMORY.md` 在限制内。

`.consolidate-lock` 既是互斥锁，也是上次整合时间的记录。失败时会回滚锁时间，避免一次失败导致长期不再尝试。

---

## 10. 变体：KAIROS、Agent Memory、Team Memory

前面讲的是主线。实际系统还有三个变体，用来适配不同场景。

### 10.1 KAIROS：先追加日志，再后台蒸馏

普通模式通常写主题文件，并在需要时维护 `MEMORY.md`。KAIROS / assistant-mode 面向长期高频会话，改成先追加日志：

```text
logs/YYYY/MM/YYYY-MM-DD.md
```

后续再由 dream 流程把日志蒸馏成主题文件和索引。

这体现了一个设计取舍：高频写入时，先降低在线写入成本，把结构化整理放到后台。

### 10.2 Agent Memory：子代理自己的工作经验

主 Agent memory 存用户和项目协作上下文；Agent memory 存某类子代理的操作经验。

路径由 `src/tools/AgentTool/agentMemory.ts` 定义：

```text
user    → ~/.claude/agent-memory/{agentType}/
project → .claude/agent-memory/{agentType}/
local   → .claude/agent-memory-local/{agentType}/
```

Agent memory 使用 `buildMemoryPrompt()`，会把对应 `MEMORY.md` 内容直接拼进 Agent prompt，并复用同一套截断逻辑。具体是否启用取决于 agent definition 是否声明 memory 配置。

### 10.3 Team Memory：共享知识，但不共享个人偏好

Team memory 是 auto-memory 下的共享子目录：

```text
~/.claude/projects/{hash}/memory/team/
```

它要求 auto memory 已启用，并维护 private / team 两套目录和索引。

作用域建议是：

| 类型 | 默认位置 | 原因 |
| --- | --- | --- |
| `user` | private | 个人偏好不应强加给团队 |
| `feedback` | private 为主，团队规范可 team | 个人协作偏好和项目约定不同 |
| `project` | team 倾向 | 项目决策通常对团队有价值 |
| `reference` | team 倾向 | 外部系统入口通常是共享知识 |

`src/services/teamMemorySync/watcher.ts` 使用 Node `fs.watch` 监听 team memory 目录，debounce 后推送。这是记忆系统里真正的文件监听器，但它服务于团队同步，不是普通 auto memory 的主召回链路。

---

## 11. 信任模型：记忆只提供线索，不提供事实判决

记忆是 point-in-time observation，不是 live state。

相关记忆注入时，系统会根据 mtime 添加新鲜度提示。超过 1 天的记忆会提醒模型：代码行为、文件路径、行号可能已经过时，断言前必须验证。

这条规则非常重要：

> 记忆说 X 过去存在，不等于 X 现在仍然存在。

因此 `TRUSTING_RECALL_SECTION` 要求：

- 记忆提到文件路径时，用 Glob / Read 验证。
- 记忆提到函数或符号时，用 Grep 验证。
- 记忆和当前代码冲突时，以当前代码为准。

这也是 Claude Code memory 和“长期上下文缓存”的核心区别：它不是让模型盲信过去，而是让模型知道过去有哪些线索值得检查。

---

## 12. 常见误解与准确说法

| 误解 | 准确说法 |
| --- | --- |
| 使用了向量数据库 | 没有。是 Markdown 扫描 + frontmatter manifest + Sonnet selector |
| `MEMORY.md` 就是记忆正文 | 不是。它是入口索引，正文在主题文件里 |
| 普通 auto memory 靠 File Watcher | 不是。普通 auto memory 靠启动读取、按需预取、stop hook 提取和 AutoDream |
| 相关记忆进入 system prompt | 不准确。相关记忆以 `relevant_memories` meta attachment 注入 |
| 记忆越多越好 | 不是。需要 AutoDream 长期修剪，否则会过时、重复、噪音化 |

---

## 13. 端到端总图

```mermaid
flowchart TD
    A["对话中出现长期有价值的信息"] --> B{"主 Agent 是否显式保存？"}
    B -->|是| C["写入 Markdown 主题文件<br/>必要时更新 MEMORY.md"]
    B -->|否| D["stopHooks 触发 extractMemories"]
    D --> E["forked agent 判断是否值得保存<br/>受限工具权限"]
    E --> C

    C --> F["后续会话启动"]
    F --> G["loadMemoryPrompt()<br/>注入记忆行为规则"]
    F --> H["getMemoryFiles() / getClaudeMds()<br/>加载入口索引"]

    I["用户提出新请求"] --> J["startRelevantMemoryPrefetch()"]
    J --> K["scanMemoryFiles()<br/>读取 frontmatter manifest"]
    K --> L["findRelevantMemories()<br/>Sonnet 选择最多 5 条"]
    L --> M["readMemoriesForSurfacing()"]
    M --> N["relevant_memories meta attachment"]

    G --> O["主 Agent 处理任务"]
    H --> O
    N --> O
    I --> O

    C --> P["AutoDream 定期触发"]
    P --> Q["合并 / 去重 / 修剪 / 更新索引"]
    Q --> C
```

如果只讲一张图，讲这张。它把写入、启动、召回、整理放在同一条生命周期里，比按模块罗列更容易理解。

---

## 14. 源码导航

| 模块 | 文件 | 作用 |
| --- | --- | --- |
| 路径与开关 | `src/memdir/paths.ts` | `getAutoMemPath()`、`isAutoMemoryEnabled()`、路径安全校验 |
| 记忆提示词 | `src/memdir/memdir.ts` | `loadMemoryPrompt()`、`buildMemoryLines()`、`truncateEntrypointContent()` |
| 分类规则 | `src/memdir/memoryTypes.ts` | 四类记忆、保存/访问/排除规则 |
| 扫描 | `src/memdir/memoryScan.ts` | 扫描 `.md`、解析 frontmatter、生成 manifest |
| 相关选择 | `src/memdir/findRelevantMemories.ts` | Sonnet selector，最多返回 5 条 |
| 上下文注入 | `src/utils/claudemd.ts`、`src/context.ts` | 读取 `CLAUDE.md`、`MEMORY.md` 并拼入 user context |
| 附件注入 | `src/utils/attachments.ts` | 相关记忆预取、读取、meta attachment |
| 后台提取 | `src/services/extractMemories/` | forked agent 自动沉淀新记忆 |
| 周期整理 | `src/services/autoDream/` | AutoDream 门控、锁、整合 prompt |
| 子代理记忆 | `src/tools/AgentTool/agentMemory.ts` | Agent memory 三级作用域 |
| 团队记忆 | `src/services/teamMemorySync/` | team memory 同步、`fs.watch`、secret guard |
| 触发点 | `src/query/stopHooks.ts` | 回合结束触发提取和 AutoDream |
| 初始化 | `src/utils/backgroundHousekeeping.ts` | 初始化 extractMemories 和 AutoDream |

---

## 15. 分享时的讲法建议

建议按 25 分钟分享设计：

1. **3 分钟：问题引入**  
   没有记忆的 Agent 为什么反复“初见”，以及为什么不能把所有历史都保存。

2. **4 分钟：边界与原则**  
   只记不可推导信息，四类 memory，以及 `CLAUDE.md` 和 memory 的分工。

3. **4 分钟：存储模型**  
   Markdown + frontmatter + `MEMORY.md` 索引，解释为什么这是可维护接口。

4. **6 分钟：生命周期主线**  
   启动注入、按需召回、后台提取、AutoDream 整理四条链路串起来。

5. **3 分钟：纠正常见误解**  
   不用向量库，普通 auto memory 不靠 File Watcher，相关记忆不直接进 system prompt。

6. **3 分钟：扩展场景**  
   KAIROS、Agent Memory、Team Memory 各自解决什么问题。

7. **2 分钟：设计启发**  
   文件化接口、索引/正文分离、后台智能任务最小权限、召回必须验证。

最后可以用一句话收束：

> Claude Code memory 的价值不在于“记得多”，而在于把长期协作知识变成可读、可改、可召回、可整理、可怀疑的工程资产。
