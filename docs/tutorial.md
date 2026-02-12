# Tutorial: Your First Productivity Loop

This tutorial walks you through one complete cycle of the architect system. By the end, you'll have audited your workflow, designed a solution, reviewed it, refined it, and run your first weekly review.

## Before You Start

You need:
- Claude Code CLI installed
- The architect-system skills installed (see [Installation](how-to.md#install-the-system))

## Step 1: Run the Audit

Open a Claude Code session in your project directory and run:

```
/audit
```

The audit skill will interview you about your workflow. It asks about recurring tasks, what you dread, where you context-switch, and what you'd delegate first.

Answer conversationally. When it asks follow-up questions, give specifics — the more concrete you are, the better the scoring.

After the interview, it presents a scored task inventory:

```
| Task            | Time Cost | Energy Drain | Feasibility | Score | Class        |
|-----------------|-----------|-------------|-------------|-------|--------------|
| Weekly report   | 7         | 8           | 1.0         | 15.0  | Automate Now |
| Email triage    | 5         | 6           | 0.7         | 7.7   | Automate Next|
```

Review the scores. Adjust anything that feels wrong — your intuition matters. When you're satisfied, approve the plan. The audit saves to `system/audit-report.md`.

## Step 2: Blueprint Your Top Task

Now take the highest-scoring task and design a solution:

```
/architect
```

The architect reads your audit report and asks which task to blueprint. Pick the top one. It will:

1. Restate the problem and confirm understanding
2. Present 2-3 approaches ranked by simplicity
3. Build a phased implementation plan
4. Check dependencies

The key output is the blueprint in `system/blueprints/`. Each phase produces something testable, and each has a rollback point if something goes wrong.

## Step 3: Build It (On Your Own)

The architect system doesn't build for you — it plans. Take the blueprint and build the solution using whatever tools you prefer (Claude Code, Cursor, manual coding).

Keep the blueprint open as your guide. Check off phases as you complete them.

## Step 4: Review What You Built

Once something is working:

```
/analyst
```

Point the analyst at your blueprint or your actual code. It reviews through four lenses:

- **Architecture**: Are the boundaries clean?
- **Code Quality**: Is it readable, DRY, handling edge cases?
- **Reliability**: Can it fail silently? What's untested?
- **Performance**: Any obvious bottlenecks?

Each lens gets a score from 1-10. The verdict determines what happens next:

- **APPROVE** (all 8+): You're done. Move to the weekly review.
- **REVISE** (any 5-7): Send it to the refinery.
- **REJECT** (any below 5): Back to the architect for a redesign.

## Step 5: Refine (If Needed)

If the analyst said REVISE:

```
/refinery
```

The refinery reads the analyst's review, knows exactly which dimensions are weak, and iterates. It scores, diagnoses the specific problem (not vague — it points to exact locations), rewrites, and re-scores.

It stops automatically when:
- All dimensions hit 8/10
- Improvement plateaus (less than 0.5 points per iteration)
- It hits 5 iterations (time for a fundamentally different approach)

## Step 6: Run the Weekly Review

At the end of the week:

```
/compounder
```

The compounder reads everything the system produced this week. It asks about friction, reviews progress against plan, and spots patterns.

The critical output is the `## Feed to Audit` section at the bottom of the weekly review. This contains friction items, priority adjustments, and recommendations that the next audit will consume automatically.

## What Happens Next

Next time you run `/audit`, it reads the compounder's feedback. Your second audit is informed by real data from your first week. The third audit is informed by two weeks of data. The system compounds.

You don't need to run the full loop every week. Run `/audit` when you need to reprioritize. Run `/compounder` every week to capture what happened. The other skills fill in as needed.

## Using the Orchestrator

For a more guided experience, use the orchestrator instead of individual skills:

```
/architect-system
```

It reads the system state, tells you where you are in the loop, and offers to run the next step. It handles the sequencing, slug consistency, and state transitions automatically.
