# How-To Guides

## Install the System

### Via skills.sh (recommended)

```bash
npx skills add vxcozy/architect-system
```

This installs all 6 skills into your project's `.claude/skills/` directory.

### Clone the full repo

```bash
git clone https://github.com/vxcozy/architect-system.git
cd architect-system
```

Open a Claude Code session inside the directory. Skills, the `system/` state layer, and `tasks/` tracking are all included.

### Copy to global skills directory

```bash
git clone https://github.com/vxcozy/architect-system.git /tmp/architect-system
cp -r /tmp/architect-system/.claude/skills/* ~/.claude/skills/
```

Skills will be available in every Claude Code session. The `system/` directory needs to exist in each project where you run the loop.

### Cherry-pick individual skills

Each skill works independently:

```bash
cp -r .claude/skills/audit ~/.claude/skills/       # Just the audit
cp -r .claude/skills/refinery ~/.claude/skills/     # Just the convergence loop
cp -r .claude/skills/analyst ~/.claude/skills/      # Just the code reviewer
```

---

## Run a Single Step

Each skill is independently invocable. No need to run the full loop:

```
/audit            # Score your workflow
/architect        # Blueprint a solution
/analyst          # Review code or a plan
/refinery         # Iterate on quality
/compounder       # Weekly review
```

---

## Run the Full Loop

```
/architect-system full loop
```

The orchestrator runs all 5 steps in sequence, with an approval gate between each. It handles state, slug management, and transitions.

---

## Resume After a Break

If you paused the loop mid-cycle (even days ago):

```
/architect-system resume
```

It reads `system/state.md`, determines the next step, and picks up where you left off.

---

## Check System Status

```
/architect-system status
```

Reports: last step, when it ran, what outputs exist, what the next step should be. No execution.

---

## Customize the Analyst's Standards

Embed your engineering preferences directly. The analyst uses them to calibrate scoring:

Add to your project's `CLAUDE.md` or tell the analyst directly:

```
MY ENGINEERING STANDARDS:
> Repetition is debt. Flag duplicated logic aggressively.
> Tests are non-negotiable. Over-test rather than under-test.
> Handle more edge cases, not fewer.
> Explicit beats clever.
```

The analyst will reference your standards in its review: "Per your standard on repetition, this duplication should be extracted."

---

## Use the Refinery with Custom Scoring Dimensions

The refinery defaults to the analyst's 4 lenses (architecture, quality, reliability, performance). But you can give it custom criteria for non-code work:

**For writing:**
```
Criteria: hook strength, clarity, specificity, emotional resonance, actionability
```

**For research:**
```
Criteria: source quality, reasoning depth, applicability, logical structure, honesty
```

**For emails:**
```
Criteria: tone, brevity, clarity of ask, personalization, professional warmth
```

Tell the refinery your criteria when you invoke it, and it'll score against those instead.

---

## Use the Audit Without the Full System

The audit works standalone for quick productivity analysis. You don't need the full loop:

```
/audit
```

It interviews you, scores your tasks, and produces a plan. The plan is useful on its own even if you never run the other skills.

---

## Add Skill Chaining Permissions

If you're using the orchestrator to chain skills automatically, your `.claude/settings.local.json` needs:

```json
{
  "permissions": {
    "allow": [
      "Skill(audit)",
      "Skill(audit:*)",
      "Skill(architect)",
      "Skill(architect:*)",
      "Skill(analyst)",
      "Skill(analyst:*)",
      "Skill(refinery)",
      "Skill(refinery:*)",
      "Skill(compounder)",
      "Skill(compounder:*)",
      "Skill(architect-system)",
      "Skill(architect-system:*)"
    ]
  }
}
```

---

## Reset the System

To start fresh (clears all generated outputs but keeps skills intact):

```bash
# Clear outputs
rm -f system/audit-report.md system/refinery-log.md
rm -f system/blueprints/*.md system/reviews/*.md system/compounder/*.md

# Reset state
cat > system/state.md << 'EOF'
# System State

## Current Position
- **Last Step**: none
- **Last Run**: --
- **Status**: initialized
- **Loop Count**: 0

## Active Workstream
- **Current Task**: --
- **Task Slug**: --
- **Phase**: --

## Output Registry
| Step | File | Last Updated | Status |
|------|------|-------------|--------|
| Audit | system/audit-report.md | -- | empty |
| Architect | system/blueprints/ | -- | empty |
| Analyst | system/reviews/ | -- | empty |
| Refinery | system/refinery-log.md | -- | empty |
| Compounder | system/compounder/ | -- | empty |

## Next Recommended Step
- **Step**: audit
- **Reason**: Fresh system. Run /audit to map your workflow and identify automation targets.
EOF
```
