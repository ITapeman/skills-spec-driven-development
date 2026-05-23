# Spec-Driven Development

A [Claude Code](https://claude.ai/code) skill that enforces a structured, spec-first development workflow. Before writing any code, it drives you through requirements clarification, technical design, and task decomposition — ensuring every feature is fully understood and planned before implementation begins.

## Why?

AI coding assistants tend to jump straight into code. This leads to:

- Misunderstood requirements that require rework
- Missing edge cases discovered late in development
- Inconsistent code that doesn't follow project conventions
- No traceability between what was asked and what was built

Spec-Driven Development fixes this by enforcing a phased workflow with hard gates between each phase.

## How It Works

```
User Request → Knowledge Loading → Requirements Clarification → Requirements Doc → Design Doc → Task List → Implementation → Retrospective
```

### Phase Overview

| Phase | What Happens | Output |
|-------|-------------|--------|
| 0. Knowledge Loading | Loads project-specific coding conventions, architecture rules, and gotchas from `.claude/knowledge/` | Context for all subsequent phases |
| 0.5. Requirements Clarification | Uses the `grill-me` skill to ask clarifying questions until all ambiguity is resolved | Clarified requirements |
| 1. Requirements Doc | Writes `requirements.md` with business rules, acceptance criteria, and scope boundaries | `specs/{feature}/requirements.md` |
| 2. Design Doc | Writes `design.md` with data models, API design, and implementation approach | `specs/{feature}/design.md` |
| 3. Task List | Decomposes design into bite-sized tasks (1-3 files each) with exact file paths and acceptance criteria | `specs/{feature}/tasks.md` |
| 4. Implementation | Executes tasks sequentially with compile verification after each task | Code changes |
| 4.5. Retrospective | Runs full compile, checks spec compliance against `design.md`, reviews git status | Verification report |
| 5. Knowledge Capture | Extracts reusable conventions and writes them back to `.claude/knowledge/` | Updated knowledge base |

### Hard Gates

The skill uses `<HARD-GATE>` markers to enforce discipline:

- **No requirements doc without clarification** — `grill-me` must run first, no exceptions
- **No code before explicit user approval** — User must say "enter implementation phase"
- **No task marked done without compile verification** — `mvn compile` must pass

### Anti-Rationalization

Built-in Red Flags table catches common AI self-justification patterns:

| AI Excuse | Correct Behavior |
|-----------|-----------------|
| "The requirements are clear, no need to ask" | Still run grill-me for quick confirmation |
| "These two docs are small, I'll output them together" | Must output one at a time, wait for confirmation |
| "This task is too simple for compile verification" | Every task requires compile verification |
| "I'll write some scaffold code, it doesn't count as implementation" | No code files before user says "enter implementation phase" |

## Installation

1. Copy the skill directory to your project:

```bash
cp -r spec-driven-development/ .claude/skills/
```

2. (Optional) Set up the knowledge base:

```bash
mkdir -p .claude/knowledge
```

Create `.claude/knowledge/INDEX.md` with your project's convention categories:

```markdown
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
```

3. Add trigger keywords to your `CLAUDE.md`:

```markdown
## Skill Triggers

This project uses the **spec-driven-development** skill.

**Check every user message for these trigger keywords:**

| Chinese | English |
|---------|---------|
| 新增、功能、需求、实现、添加、开发、创建 | feature, implement, create, add, develop |

- User message contains trigger keywords → invoke `spec-driven-development` skill
- No trigger keywords (bug fix, refactor, config change, minor edit) → normal processing
```

## File Structure

```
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
```

## Usage

Just describe a new feature using trigger keywords:

```
新增一个物料齐套率计算功能
```

```
Implement a new inventory allocation feature
```

The skill will automatically take over and guide you through each phase.

### Skip to a Specific Phase

You can jump ahead if some phases are already done:

- "需求已经确认了，直接写设计文档" → Skip to Phase 2
- "设计和任务都确认了，进入实现阶段" → Skip to Phase 4

### Trigger Knowledge Capture Manually

```
沉淀文档
```

## Example Workflow

```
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
```

## Customization

### Knowledge Base

The knowledge base is project-specific. Populate `.claude/knowledge/` with your own conventions:

- **always** — Rules that apply to every task (naming, annotations, layering)
- **database** — Table design conventions, SQL patterns, Mapper XML rules
- **api** — Controller/Service/DTO patterns, request/response formats
- **architecture** — Module dependencies, package structure
- **common** — Framework-specific utilities, shared logic templates
- **gotchas** — Known pitfalls, framework limitations, compatibility issues

### Task Granularity

Default granularity is 1-3 files per task. Adjust in the Task Granularity Rules section of `SKILL.md` if needed.

### Debugging Discipline

The built-in debugging rule: if the same issue fails 3 consecutive fix attempts, stop and reconsider the design. This prevents the "change one line and retry" loop.

## Requirements

- [Claude Code](https://claude.ai/code) CLI or desktop app
- `grill-me` skill installed (for Phase 0.5 requirements clarification)
- Build tool available in PATH (e.g., `mvn` for Java projects)

## License

MIT
