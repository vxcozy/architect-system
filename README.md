# Architect System

A multi-agent Claude Code skill system that turns five prompts into a compounding productivity loop. Each skill feeds the next. The system gets smarter the longer you run it.

```
AUDIT → ARCHITECT → ANALYST → REFINERY → COMPOUNDER → back to AUDIT
```

## The Problem

Most people collect prompts like recipes — bookmark 47, use 2, forget the rest. Isolated prompts don't compound. A system does: the output of step 1 becomes the input for step 2, and the insight from step 5 feeds back into step 1.

## The Loop

| Step | Skill | What It Does |
|------|-------|-------------|
| 1 | `/audit` | Maps your workflow, scores tasks by time cost + energy drain, builds a 4-week automation plan |
| 2 | `/architect` | Creates implementation blueprints before you build anything — approach maps, phased steps, rollback points |
| 3 | `/analyst` | Reviews work through 4 lenses (architecture, quality, reliability, performance), delivers APPROVE / REVISE / REJECT |
| 4 | `/refinery` | Convergence loop — scores, diagnoses, rewrites, re-scores until all dimensions hit 8/10 or diminishing returns |
| 5 | `/compounder` | Weekly review — tracks velocity, logs friction, spots patterns, feeds insights back into the next audit |

Plus `/architect-system` — the orchestrator that runs the full loop or individual steps.

## How It Works

**File-based state.** All inter-skill communication happens through files in `system/`. No in-memory state. You can pause between steps for days and resume exactly where you left off.

**The feedback bridge.** The compounder writes a `## Feed to Audit` section in each weekly review. The next audit reads this section, incorporating real-world friction data into its scoring. Each loop is informed by the last.

**Approval gates.** Every step presents results and waits for your approval before writing. You stay in control.

```
system/state.md           ← loop position tracker
system/audit-report.md    ← audit output → read by architect
system/blueprints/        ← architect output → read by analyst
system/reviews/           ← analyst output → read by refinery
system/refinery-log.md    ← refinery iterations
system/compounder/        ← weekly reviews with "Feed to Audit"
```

## Installation

### Option A: Clone into a project

```bash
git clone https://github.com/vxcozy/architect-system.git
cd architect-system
```

Then open a Claude Code session inside the directory. The skills are auto-discovered.

### Option B: Copy skills to your global Claude directory

```bash
# Copy all 6 skills
cp -r .claude/skills/* ~/.claude/skills/

# The system/ and tasks/ directories stay project-local
```

### Option C: Cherry-pick individual skills

Each skill works independently. Copy just the ones you need:

```bash
# Just the audit skill
cp -r .claude/skills/audit ~/.claude/skills/

# Just the refinery convergence loop
cp -r .claude/skills/refinery ~/.claude/skills/
```

## Quick Start

Don't try to run all five from day one. Build up gradually:

**Week 1**: Run `/audit`. Map your workflow. Identify your top automation targets. Automate the easiest one.

**Week 2**: Run `/architect` on your second target. Get a blueprint before building.

**Week 3**: Run `/analyst` to review what you built in weeks 1-2. Fix what's broken.

**Week 4**: Run `/refinery` on your most important output. Watch the quality converge.

**Week 5**: Run `/compounder`. Review everything. The feedback loop closes — now the system compounds.

Or skip the gradual approach and run `/architect-system` to get the full orchestrator.

## Commands

```
/architect-system              → System status + options
/architect-system full loop    → Run all 5 steps with approval gates
/architect-system resume       → Continue from where you left off
/architect-system status       → Status report, no execution

/audit                         → Map workflow, score tasks, build plan
/architect                     → Design implementation blueprint
/analyst                       → 4-lens review with verdict
/refinery                      → Convergence loop until quality threshold
/compounder                    → Weekly review + feedback bridge
```

## Scoring System

### Audit Scoring

Tasks are scored on two dimensions most people miss:

- **Time Cost** (1-10): Hours per week
- **Energy Drain** (1-10): Mental load even when you're not doing it — the rumination tax

```
Automation Score = (Time Cost + Energy Drain) × Feasibility
```

A 15-minute task that lives in the back of your mind all day can score higher than a 2-hour task that doesn't bother you.

### Analyst Scoring

Work is reviewed through four lenses, each scored 1-10:

| Lens | What It Catches |
|------|----------------|
| Architecture | Boundaries, data flow, scaling, unnecessary complexity |
| Code Quality | Readability, duplication, error handling, edge cases |
| Reliability | Silent failures, test gaps, recovery paths |
| Performance | Bottlenecks, memory, caching opportunities |

**Verdicts**: APPROVE (all ≥ 8) → ship it. REVISE (any 5-7) → send to refinery. REJECT (any < 5) → back to architect.

### Refinery Convergence

The refinery runs a disciplined loop: score → diagnose → rewrite → re-score → check.

Stops when:
- All dimensions ≥ 8/10 (converged)
- Improvement < 0.5 points for 2 iterations (diminishing returns)
- 5 iterations reached (limit — needs a different approach)

## Project Structure

```
architect-system/
├── .claude/
│   ├── settings.local.json          # Skill chaining permissions
│   └── skills/
│       ├── audit/SKILL.md           # Step 1
│       ├── architect/SKILL.md       # Step 2
│       ├── analyst/SKILL.md         # Step 3
│       ├── refinery/SKILL.md        # Step 4
│       ├── compounder/SKILL.md      # Step 5
│       └── architect-system/SKILL.md # Orchestrator
├── system/                          # Shared state (auto-populated)
│   ├── state.md
│   ├── blueprints/
│   ├── reviews/
│   └── compounder/
├── tasks/                           # Task tracking
│   ├── todo.md
│   └── lessons.md
└── README.md
```

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- Claude Pro, Max, or Team plan

## License

MIT
