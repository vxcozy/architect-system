# Reference

Complete specification of every skill, file format, scoring system, and state transition in the architect system.

## Skills

### `/audit`

**Purpose**: Productivity analyst. Maps workflow, scores tasks, builds automation plan.

**Inputs**:
| Source | File | Required |
|--------|------|----------|
| Compounder feedback | `system/compounder/week-*.md` (latest, `## Feed to Audit` section) | No |
| Prior audit | `system/audit-report.md` | No |
| System state | `system/state.md` | No |
| Lessons | `tasks/lessons.md` | No |

**Output**: `system/audit-report.md`

**Phases**: Discovery (interview) → Scoring → 4-Week Plan → Approval Gate

---

### `/architect`

**Purpose**: Solution architect. Creates implementation blueprints.

**Inputs**:
| Source | File | Required |
|--------|------|----------|
| Audit report | `system/audit-report.md` | Recommended |
| Existing blueprints | `system/blueprints/*.md` | No |
| System state | `system/state.md` | No |
| Lessons | `tasks/lessons.md` | No |

**Output**: `system/blueprints/{slug}-blueprint.md`

**Phases**: Problem Definition → Approach Map → Implementation Blueprint → Dependency Check → Approval Gate

---

### `/analyst`

**Purpose**: Engineering reviewer. Scores work through four lenses.

**Inputs**:
| Source | File | Required |
|--------|------|----------|
| Blueprint or code | `system/blueprints/{slug}-blueprint.md` or source files | Yes |
| System state | `system/state.md` | No |
| Lessons | `tasks/lessons.md` | No |
| User standards | `CLAUDE.md` or equivalent | No |

**Output**: `system/reviews/{slug}-review.md`

**Phases**: Architecture Scan → Code Quality Pass → Reliability Check → Performance Scan → Verdict

---

### `/refinery`

**Purpose**: Convergence loop. Iterates until quality thresholds are met.

**Inputs**:
| Source | File | Required |
|--------|------|----------|
| Analyst review | `system/reviews/{slug}-review.md` | Recommended |
| Artifact to refine | Blueprint or code files | Yes |
| Prior iterations | `system/refinery-log.md` | No |
| System state | `system/state.md` | No |

**Output**: `system/refinery-log.md` (appended) + refined artifact (overwritten in place)

**Loop**: Score → Diagnose → Rewrite → Re-score → Convergence Check (max 5 iterations)

---

### `/compounder`

**Purpose**: Weekly review partner. Closes the feedback loop.

**Inputs**:
| Source | File | Required |
|--------|------|----------|
| All system files | `system/*` | Yes |
| Prior reviews | `system/compounder/week-*.md` (last 4) | No |
| Tasks | `tasks/todo.md`, `tasks/lessons.md` | No |

**Output**: `system/compounder/week-{YYYY-WNN}.md`

**Phases**: Progress Check → Friction Log → Next Week's Targets → Pattern Recognition → System Map → Feed to Audit

---

### `/architect-system`

**Purpose**: Orchestrator. Manages the loop.

**Inputs**: `system/state.md`

**Modes**:
| Mode | Trigger | Behavior |
|------|---------|----------|
| Full Loop | "full loop", "start the system" | Runs all 5 steps with approval gates |
| Single Step | "run audit", "run architect" | Runs one specific step |
| Resume | "continue", "resume", "next step" | Picks up from `system/state.md` |
| Status | "status", "where am I?" | Reports state, no execution |

---

## Scoring Systems

### Audit: Task Scoring

| Dimension | Scale | Measures |
|-----------|-------|---------|
| Time Cost | 1-10 | Hours per week. 1 = minutes, 10 = full day |
| Energy Drain | 1-10 | Mental load including rumination, dread, context-switching |
| Feasibility | 0.3 / 0.7 / 1.0 | 1.0 = fully automatable, 0.7 = partially, 0.3 = needs human judgment |

**Formula**: `Automation Score = (Time Cost + Energy Drain) x Feasibility`

| Score | Classification |
|-------|---------------|
| >= 14 | Automate Now |
| 8-13 | Automate Next |
| < 8 | Manual OK |

### Analyst: Four-Lens Scoring

Each lens scored 1-10:

| Lens | Evaluates |
|------|-----------|
| Architecture | System design, boundaries, data flow, scaling, simplicity |
| Code Quality | Readability, DRY, error handling, edge cases, tech debt |
| Reliability | Failure modes, test coverage, assertion quality, recovery |
| Performance | Bottlenecks, memory, caching, resource cleanup |

**Verdicts**:

| Verdict | Condition | Next Step |
|---------|-----------|-----------|
| APPROVE | All lenses >= 8 | Compounder |
| REVISE | Any lens 5-7 | Refinery |
| REJECT | Any lens < 5 | Architect (redesign) |

### Refinery: Convergence Rules

| Condition | Action |
|-----------|--------|
| All dimensions >= 8/10 | Stop: converged |
| Delta < 0.5 on all dimensions for 2 iterations | Stop: diminishing returns |
| Iteration count >= 5 | Stop: iteration limit |

---

## File Formats

### `system/state.md`

```markdown
# System State

## Current Position
- **Last Step**: audit | architect | analyst | refinery | compounder | none
- **Last Run**: YYYY-MM-DD HH:MM
- **Status**: complete | in-progress | failed | initialized
- **Loop Count**: N

## Active Workstream
- **Current Task**: {task name}
- **Task Slug**: {kebab-case-slug}
- **Phase**: audit | architect | analyst | refinery | compounder

## Output Registry
| Step | File | Last Updated | Status |
|------|------|-------------|--------|

## Next Recommended Step
- **Step**: {step name}
- **Reason**: {why}
```

### `system/audit-report.md`

```markdown
# Audit Report
**Generated**: YYYY-MM-DD
**Loop**: N
**Compounder Input**: {file path or "none"}

## Workflow Map
| Task | Frequency | Time Cost | Energy Drain | Feasibility | Automation Score | Classification |
|------|-----------|-----------|-------------|-------------|-----------------|----------------|

## Priority Ranking
1. **{Task}** — Score: X.X — {Classification}

## 4-Week Plan
### Week N: {Task Name}
- Approach: ...
- Setup steps: ...
- Expected savings: ...
- Trigger → Process → Output
```

### `system/blueprints/{slug}-blueprint.md`

```markdown
# Blueprint: {Task Name}
**Slug**: {slug}
**Generated**: YYYY-MM-DD
**Source**: {origin}

## Problem Definition
## Approach (selected + alternatives)
## Implementation Blueprint (phased)
## Preflight Checklist
## First Action
```

### `system/reviews/{slug}-review.md`

```markdown
# Review: {Task Name}
**Slug**: {slug}
**Generated**: YYYY-MM-DD
**Reviewing**: {artifact path}

## Scores (table)
## Verdict: APPROVE | REVISE | REJECT
## Issues (grouped by severity)
## Refinery Targets (if REVISE)
```

### `system/refinery-log.md`

Append-only log. Each session contains iterations with scores, deltas, diagnoses, and changes.

### `system/compounder/week-{YYYY-WNN}.md`

```markdown
# Weekly Review: Week NN, YYYY

## Progress Check (planned vs actual, velocity)
## Friction Log (table with severity and root cause)
## Next Week's Targets
## Patterns (recurring success/failure, improving/worsening)
## System Map (active automations, in progress, queue, cumulative impact)
## Feed to Audit (new friction, priority adjustments, tasks to add/remove)
```

---

## State Transitions

```
(fresh)         → audit
audit           → architect (user selects task, slug generated)
architect       → analyst
analyst APPROVE → compounder
analyst REVISE  → refinery
analyst REJECT  → architect (redesign)
refinery converged    → compounder
refinery limit hit    → analyst (re-review)
compounder      → audit (next loop)
```

---

## Directory Structure

```
architect-system/
├── .claude/
│   ├── settings.local.json
│   └── skills/
│       ├── audit/SKILL.md
│       ├── architect/SKILL.md
│       ├── analyst/SKILL.md
│       ├── refinery/SKILL.md
│       ├── compounder/SKILL.md
│       └── architect-system/SKILL.md
├── skills/                          # skills.sh format (same content)
│   ├── audit/SKILL.md
│   ├── architect/SKILL.md
│   ├── analyst/SKILL.md
│   ├── refinery/SKILL.md
│   ├── compounder/SKILL.md
│   └── architect-system/SKILL.md
├── system/
│   ├── state.md
│   ├── audit-report.md              # generated
│   ├── blueprints/                  # generated
│   ├── reviews/                     # generated
│   ├── refinery-log.md              # generated
│   └── compounder/                  # generated
├── tasks/
│   ├── todo.md
│   └── lessons.md
└── docs/
    ├── tutorial.md
    ├── how-to.md
    ├── reference.md
    └── explanation.md
```
