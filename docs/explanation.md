# Architecture & Design

Why the architect system works the way it does, and the decisions behind it.

## Why a System Beats a Prompt Collection

Most people collect prompts like recipes. They bookmark dozens, use two, forget the rest. Each prompt is an isolated event — it doesn't learn from the last time you used it, and its output doesn't feed into anything.

A system is different. It's a connected workflow where the output of step 1 becomes the input for step 2, and the insight from step 5 feeds back into step 1. Context accumulates. Patterns emerge. The system gets smarter the longer you run it.

The architect system is designed around this compounding property. Five skills, tightly connected, that get better over time.

## The Feedback Loop

The critical design choice is the compounder-to-audit bridge. Without it, you have a pipeline (one-directional). With it, you have a loop (cyclical, compounding).

Every week, the compounder writes a `## Feed to Audit` section containing:
- New friction items discovered during the week
- Priority adjustments based on real-world experience
- Tasks to add or remove from the plan
- Process improvements for the loop itself

The next audit reads this section and incorporates it into its scoring. Week 1 is a cold start. Week 2 is informed by one week of data. By week 8, the audit is informed by two months of accumulated patterns.

This means the system self-corrects. If the original audit overestimated a task's priority, the compounder catches it: "Task X took 3 hours to set up but only saves 10 minutes per week. Recommend deprioritizing." The next audit adjusts accordingly.

## File-Based State

All inter-skill communication happens through files in `system/`. There is no in-memory state, no database, no API. Files are the protocol.

This choice has three consequences:

1. **Resumability.** You can pause between steps for hours or days. The state persists in the filesystem. When you come back, any skill can read `system/state.md` and pick up where you left off.

2. **Inspectability.** Every piece of system state is a markdown file you can open and read. There's no hidden state. If something goes wrong, you can inspect the exact data that each skill consumed.

3. **Portability.** The system works in any directory on any machine with Claude Code. No setup, no configuration, no external services.

The tradeoff is that file I/O is the bottleneck. Skills must read files at startup and write files at completion. For the scale of work this system handles (weekly cycles, not millisecond operations), this is an acceptable cost.

## Approval Gates

Every skill presents its results and waits for user approval before writing to disk. This is intentional friction.

The system is opinionated but not autonomous. It proposes, you decide. The audit suggests priorities — you adjust them. The architect recommends an approach — you pick one. The analyst scores your work — you decide what to fix.

This pattern prevents runaway automation. An AI that silently rewrites your blueprint based on its own review would be faster, but you'd lose control and trust. The approval gates keep you in the loop while the system handles the analysis.

## Dual-Axis Scoring

The audit scores tasks on two dimensions: time cost and energy drain. Most productivity systems only measure time. That's incomplete.

A 15-minute task that sits in the back of your mind all day has high energy drain. A 2-hour task that you do and forget has low energy drain. The energy drain dimension captures the invisible cost — the rumination, the dread, the context-switching tax.

The formula multiplies both dimensions by feasibility:

```
Automation Score = (Time Cost + Energy Drain) x Feasibility
```

This surfaces tasks that are both time-consuming AND mentally draining AND automatable. Those are the highest-leverage targets.

## Convergence Over Perfection

The refinery doesn't aim for perfection. It aims for convergence.

The stopping rules are designed to prevent endless iteration:
- **Threshold met** (all 8/10): Good enough to ship.
- **Diminishing returns** (< 0.5 improvement per iteration): Further iteration won't help. A fundamentally different approach might.
- **Iteration limit** (5 rounds): Mechanical limit to prevent runaway loops.

The 8/10 threshold is deliberate. It's not 10/10. Shipping at 80% quality with the option to iterate later beats polishing to 100% on the wrong thing.

## Progressive Complexity

The system is designed to be adopted gradually:

- **Week 1**: Just the audit. Useful on its own.
- **Week 2**: Add the architect. Now you plan before building.
- **Week 3**: Add the analyst. Now you review what you built.
- **Week 4**: Add the refinery. Now quality converges.
- **Week 5**: Add the compounder. The loop closes.

Each skill is independently useful. You don't need the full loop from day one. But the full loop is where the compounding happens — the whole is greater than the sum of its parts.

## The Orchestrator's Role

The orchestrator (`/architect-system`) exists for convenience, not necessity. Every skill can be run independently.

The orchestrator handles the boring parts: reading state, determining the next step, managing slug consistency across skills, and presenting status. It's the conductor, not a player. It delegates to the individual skills and manages transitions.

You can run the full loop manually (run `/audit`, then `/architect`, etc.) and get the same results. The orchestrator just removes the cognitive load of remembering where you are.

## Slug Consistency

When the orchestrator selects a task from the audit plan, it generates a kebab-case slug (e.g., "automate-weekly-report") and stores it in `system/state.md`. Every downstream skill uses this slug in its filename:

```
system/blueprints/automate-weekly-report-blueprint.md
system/reviews/automate-weekly-report-review.md
```

This ensures all skills reference the same workstream. Without slug consistency, the analyst might review a different blueprint than the one the architect created, or the refinery might target the wrong review.

## Rolling Window

The compounder reads the last 4 weekly reviews, not all of them. This is a context management decision.

As the system accumulates weeks of reviews, the total context grows. Reading 20 weekly reviews would consume significant context window space and add noise. The rolling window keeps the compounder focused on recent patterns while older insights are preserved in each review's "Updated System Map" section — a summary that compounds without requiring full history.

## Model Agnosticism

The architecture is model-agnostic by design. The intelligence lives in the workflow structure and the accumulated context files, not in any particular model's capabilities.

The skills follow the Agent Skills open standard. They work with Claude Code today, but the same SKILL.md files can be consumed by any compatible agent. The file-based state layer doesn't depend on any model feature. The scoring systems are explicit (not emergent from model behavior).

This means the system survives model upgrades. When a better model ships, the workflow keeps working — it just gets better inputs at each step.
