Spec-Driven Development / 规格驱动开发
English | 中文


English
A Claude Code skill that enforces a structured, spec-first development workflow. Before writing any code, it drives you through requirements clarification, technical design, and task decomposition — ensuring every feature is fully understood and planned before implementation begins.

Why?
AI coding assistants tend to jump straight into code. This leads to:

Misunderstood requirements that require rework
Missing edge cases discovered late in development
Inconsistent code that doesn't follow project conventions
No traceability between what was asked and what was built
Spec-Driven Development fixes this by enforcing a phased workflow with hard gates between each phase.

How It Works
User Request → Knowledge Loading → Requirements Clarification → Requirements Doc → Design Doc → Task List → Implementation → Retrospective
Phase Overview
Phase	What Happens	Output
0. Knowledge Loading	Loads project-specific coding conventions, architecture rules, and gotchas from .claude/knowledge/	Context for all subsequent phases
0.5. Requirements Clarification	Uses the grill-me skill to ask clarifying questions until all ambiguity is resolved	Clarified requirements
1. Requirements Doc	Writes requirements.md with business rules, acceptance criteria, and scope boundaries	specs/{feature}/requirements.md
2. Design Doc	Writes design.md with data models, API design, and implementation approach	specs/{feature}/design.md
3. Task List	Decomposes design into bite-sized tasks (1-3 files each) with exact file paths and acceptance criteria	specs/{feature}/tasks.md
4. Implementation	Executes tasks sequentially with compile verification after each task	Code changes
4.5. Retrospective	Runs full compile, checks spec compliance against design.md, reviews git status	Verification report
5. Knowledge Capture	Extracts reusable conventions and writes them back to .claude/knowledge/	Updated knowledge base
Hard Gates
The skill uses <HARD-GATE> markers to enforce discipline:

No requirements doc without clarification — grill-me must run first, no exceptions
No code before explicit user approval — User must say "enter implementation phase"
No task marked done without compile verification — mvn compile must pass
Anti-Rationalization
Built-in Red Flags table catches common AI self-justification patterns:

AI Excuse	Correct Behavior
"The requirements are clear, no need to ask"	Still run grill-me for quick confirmation
"These two docs are small, I'll output them together"	Must output one at a time, wait for confirmation
"This task is too simple for compile verification"	Every task requires compile verification
"I'll write some scaffold code, it doesn't count as implementation"	No code files before user says "enter implementation phase"
Installation
Copy the skill directory to your project:
cp -r spec-driven-development/ .claude/skills/
(Optional) Set up the knowledge base:
mkdir -p .claude/knowledge
Create .claude/knowledge/INDEX.md with your project's convention categories:

# Knowledge Index

## always（load every time）
- coding-conventions.md — Naming conventions, annotations, layering rules

## database（load when touching DB/Mapper）
- database-conventions.md — Table design, field naming, Mapper XML patterns

## api（load when touching Controller/API）
- api-conventions.md — Controller/Service/DTO patterns

## architecture（load when touching module structure）
- architectural-patterns.md — Module dependencies, package structure

## gotchas（load when encountering tricky issues）
- troubleshooting.md — Framework limitations, compatibility traps
Add trigger keywords to your CLAUDE.md:
## Skill Triggers

This project uses the **spec-driven-development** skill.

**Check every user message for these trigger keywords:**

| Chinese | English |
|---------|---------|
| 新增、功能、需求、实现、添加、开发、创建 | feature, implement, create, add, develop |

- User message contains trigger keywords → invoke `spec-driven-development` skill
- No trigger keywords (bug fix, refactor, config change, minor edit) → normal processing
File Structure
.claude/
├── skills/
│   └── spec-driven-development/
│       └── SKILL.md                    # The skill definition
└── knowledge/
    ├── INDEX.md                        # Convention index (entry point)
    ├── coding-conventions.md           # [always] Coding standards
    ├── architectural-patterns.md       # [architecture] Module/structure rules
    ├── database-conventions.md         # [database] DB/Mapper conventions
    ├── api-conventions.md              # [api] Controller/Service patterns
    ├── common-patterns.md              # [common] Utility patterns
    └── troubleshooting.md             # [gotchas] Known pitfalls

specs/
└── {feature-name}/
    ├── 原需求/                         # Original requirement artifacts
    ├── requirements.md                 # Phase 1 output
    ├── design.md                       # Phase 2 output
    └── tasks.md                        # Phase 3 output
Usage
Just describe a new feature using trigger keywords:

新增一个物料齐套率计算功能
Implement a new inventory allocation feature
The skill will automatically take over and guide you through each phase.

Skip to a Specific Phase
You can jump ahead if some phases are already done:

"需求已经确认了，直接写设计文档" → Skip to Phase 2
"设计和任务都确认了，进入实现阶段" → Skip to Phase 4
Trigger Knowledge Capture Manually
沉淀文档
Example Workflow
You: 新增一个修复旧件预警报表功能

Claude: [Phase 0] Loading knowledge base...
        [Phase 0.5] Invoking grill-me...

        I have a few questions about this feature:
        1. What's the data source for the warning report?
        2. Should it support real-time updates or scheduled batches?
        3. What are the alert thresholds?

You: [Answers questions]

Claude: [Phase 1] Writing requirements.md...
        [Presents requirements.md]
        Please confirm before I proceed to design.

You: 确认

Claude: [Phase 2] Writing design.md...
        [Presents design.md]
        Please confirm before I proceed to task breakdown.

You: 确认

Claude: [Phase 3] Writing tasks.md...
        [Presents tasks.md with 6 tasks]
        Please confirm and say "进入实现阶段" to start coding.

You: 确认，进入实现阶段

Claude: [Phase 4] Starting implementation...
        Task 1: Creating entity class...
        ✓ mvn compile passed → marked [x]
        Task 2: Adding Mapper XML...
        ✓ mvn compile passed → marked [x]
        ...
Customization
Knowledge Base
The knowledge base is project-specific. Populate .claude/knowledge/ with your own conventions:

always — Rules that apply to every task (naming, annotations, layering)
database — Table design conventions, SQL patterns, Mapper XML rules
api — Controller/Service/DTO patterns, request/response formats
architecture — Module dependencies, package structure
common — Framework-specific utilities, shared logic templates
gotchas — Known pitfalls, framework limitations, compatibility issues
Task Granularity
Default granularity is 1-3 files per task. Adjust in the Task Granularity Rules section of SKILL.md if needed.

Debugging Discipline
The built-in debugging rule: if the same issue fails 3 consecutive fix attempts, stop and reconsider the design. This prevents the "change one line and retry" loop.

Requirements
Claude Code CLI or desktop app
grill-me skill installed (for Phase 0.5 requirements clarification)
Build tool available in PATH (e.g., mvn for Java projects)
License
MIT


中文
一个 Claude Code 技能，强制执行结构化的规格优先开发流程。在编写任何代码之前，它会引导你完成需求澄清、技术设计和任务分解——确保每个功能在实现之前都被充分理解和规划。

为什么需要它？
AI 编码助手倾向于直接跳到编码。这会导致：

需求理解偏差，需要返工
边界条件在开发后期才发现遗漏
代码风格不一致，不符合项目规范
无法追溯需求到实现的对应关系
规格驱动开发通过强制分阶段工作流和硬门控来解决这些问题。

工作流程
用户需求 → 知识加载 → 需求澄清 → 需求文档 → 设计文档 → 任务清单 → 代码实现 → 收尾回顾
阶段总览
阶段	执行内容	产出物
0. 知识加载	从 .claude/knowledge/ 加载项目编码规范、架构规则和踩坑记录	后续所有阶段的上下文约束
0.5. 需求澄清	调用 grill-me 技能反复提问，直到消除所有歧义	澄清后的需求
1. 需求文档	编写 requirements.md，包含业务规则、验收标准和功能边界	specs/{功能名}/requirements.md
2. 设计文档	编写 design.md，包含数据模型、接口设计和实现方案	specs/{功能名}/design.md
3. 任务清单	将设计分解为小粒度任务（每个1-3个文件），包含精确文件路径和验收标准	specs/{功能名}/tasks.md
4. 代码实现	按顺序执行任务，每个任务完成后必须编译验证	代码变更
4.5. 收尾自检	运行全量编译，对照 design.md 逐项检查规格符合性，审查 git 状态	验证报告
5. 知识沉淀	提取可复用的规范，写回 .claude/knowledge/	更新后的知识库
硬门控（HARD-GATE）
技能使用 <HARD-GATE> 标记强制执行纪律：

未经澄清不得写需求文档 — 必须先运行 grill-me，没有例外
未经用户明确授权不得写代码 — 用户必须说"进入实现阶段"
未经编译验证不得标记任务完成 — 必须通过 mvn compile
反合理化表（Red Flags）
内置的反合理化表捕获 AI 常见的自我辩解模式：

AI 常见辩解	正确做法
"需求很清楚，不需要再问了"	仍需执行 grill-me，至少快速确认 3-5 个关键问题
"这两个文档内容少，一起输出吧"	必须逐个输出，逐个等用户确认
"这个任务很简单，跳过编译验证直接标记完成"	再简单的任务也必须编译验证
"我先写点代码框架，不算正式实现"	在"进入实现阶段"之前，任何代码文件都不允许创建
安装
将技能目录复制到你的项目中：
cp -r spec-driven-development/ .claude/skills/
2.（可选）搭建知识库：

mkdir -p .claude/knowledge
创建 .claude/knowledge/INDEX.md，定义项目的规范分类：

# Knowledge Index

## always（每次必加载）
- coding-conventions.md — 命名规范、注解使用、分层要求

## database（涉及数据库/Mapper时加载）
- database-conventions.md — 表设计、字段规范、Mapper XML写法

## api（涉及接口/Controller时加载）
- api-conventions.md — Controller/Service/DTO模式、请求响应规范

## architecture（涉及模块/结构时加载）
- architectural-patterns.md — 模块依赖关系、包结构规范

## gotchas（遇到奇怪问题时加载）
- troubleshooting.md — 框架限制、兼容性陷阱、容易犯错的地方
在 CLAUDE.md 中添加触发关键词：
## 技能触发提醒

本项目安装了 **spec-driven-development** 技能（规格驱动开发流程）。

**每次收到用户消息时，检查是否包含以下触发关键词：**

| 中文触发词 | 英文触发词 |
|-----------|-----------|
| 新增、功能、需求、实现、添加、开发、创建 | feature, implement, create, add, develop |

**触发规则：**
- 用户消息包含触发词 → 调用 `spec-driven-development` 技能
- 不包含触发词（bug修复、重构、配置修改、小改动） → 正常处理，不触发技能
文件结构
.claude/
├── skills/
│   └── spec-driven-development/
│       └── SKILL.md                    # 技能定义
└── knowledge/
    ├── INDEX.md                        # 规范索引（入口文件）
    ├── coding-conventions.md           # [always] 编码规范
    ├── architectural-patterns.md       # [architecture] 架构模式
    ├── database-conventions.md         # [database] 数据库规范
    ├── api-conventions.md              # [api] 接口规范
    ├── common-patterns.md              # [common] 通用写法
    └── troubleshooting.md             # [gotchas] 踩坑记录

specs/
└── {功能名称}/
    ├── 原需求/                         # 原始需求资料
    ├── requirements.md                 # 阶段1产出
    ├── design.md                       # 阶段2产出
    └── tasks.md                        # 阶段3产出
使用方式
使用触发关键词描述新功能即可：

新增一个物料齐套率计算功能
Implement a new inventory allocation feature
技能会自动接管并引导你完成每个阶段。

跳到指定阶段
如果某些阶段已经完成，可以跳过：

"需求已经确认了，直接写设计文档" → 跳到阶段2
"设计和任务都确认了，进入实现阶段" → 跳到阶段4
手动触发知识沉淀
沉淀文档
示例工作流
你: 新增一个修复旧件预警报表功能

Claude: [阶段0] 加载知识库...
        [阶段0.5] 调用 grill-me...

        关于这个功能我有几个问题：
        1. 预警报表的数据来源是什么？
        2. 需要支持实时更新还是定时批处理？
        3. 预警阈值是怎么定义的？

你: [回答问题]

Claude: [阶段1] 编写 requirements.md...
        [展示 requirements.md]
        请确认后我再继续设计。

你: 确认

Claude: [阶段2] 编写 design.md...
        [展示 design.md]
        请确认后我再继续任务拆分。

你: 确认

Claude: [阶段3] 编写 tasks.md...
        [展示包含6个任务的 tasks.md]
        请确认并说"进入实现阶段"开始编码。

你: 确认，进入实现阶段

Claude: [阶段4] 开始实现...
        任务1: 创建实体类...
        ✓ mvn compile 通过 → 标记 [x]
        任务2: 添加 Mapper XML...
        ✓ mvn compile 通过 → 标记 [x]
        ...
自定义
知识库
知识库是项目级别的。在 .claude/knowledge/ 中填充你自己的规范：

always — 每次都适用的规则（命名、注解、分层）
database — 表设计规范、SQL模式、Mapper XML规则
api — Controller/Service/DTO模式、请求响应格式
architecture — 模块依赖、包结构
common — 框架特有的工具类、公共逻辑模板
gotchas — 已知的坑、框架限制、兼容性问题
任务粒度
默认粒度为每个任务1-3个文件。如需调整，修改 SKILL.md 中的任务粒度规则部分即可。

调试纪律
内置调试规则：同一个问题连续修复3次失败后，必须停下来重新审视设计方案。这避免了"改一行试一下"的低效循环。

环境要求
Claude Code CLI 或桌面端
已安装 grill-me 技能（用于阶段0.5的需求澄清）
构建工具已在 PATH 中可用（如 Java 项目的 mvn）
许可证
MIT
