---
name: no-prose
description: "Audit unstructured agent-facing prose, replace enforceable rules with code, types, lints, and tests, and evaluate remaining text by blinded ablation. Use for $no-prose."
disable-model-invocation: true
---
Read [Codex runtime contract](../codex-runtime.md) before executing this skill. It governs tools, models, settings, history, delegation, and authorization in all referenced files.

# No prose

Audit agent-facing prose and replace enforceable rules with executable code, types, lints, or tests. Use blinded ablation to measure the value of remaining text.

Scope defaults to project files in the repository. Honor any narrower scope the caller names. Make edits only when authorized and keep audit-only requests read-only. Active instructions and permissions still govern the audit and each eval run.

## 1. Inventory and classify

List agent-facing files in scope, including `AGENTS.md`, project skills under `.agents/skills/`, and relevant architecture or spec docs. For multi-file audits, record per-file and total byte sizes before and after authorized edits. Classify each claim as a restatement of existing behavior, a mechanically enforceable rule, or a judgment call.

For an audit-only request, report findings and proposed changes after the inventory.

## 2. Enforce first and delete dead prose

Apply [Encode Lessons in Structure](../principle-encode-lessons-in-structure/SKILL.md) before ablating prose.

1. Delete claims that restate code, types, package scripts, or rules an existing linter or compiler check already enforces.
2. Encode remaining mechanically enforceable claims in types, typed APIs, actionable lints, or tests. Verify each new check accepts valid behavior and fails on a real violation before removing the replaced prose.
3. Preserve operational, runtime, security, and policy guardrails unless an authorized, verified replacement covers the same scope. Keep governing instructions and rules that communicate authorization or require judgment.
4. Keep `AGENTS.md` concise and place task-specific guidance in on-demand skills or path-scoped instructions.

If only essential guardrails remain, summarize the findings and stop.

## 3. Run a blinded ablation eval on surviving prose

Follow the [Eval playbook](../poteto-mode/playbooks/eval.md) for isolation, blinding, grading, and evidence requirements. If the host cannot supply independent isolated runs, in-scope evidence of what they accessed, or any judge needed by the rubric, report the ablation as unverified. Keep prose whose removal depends on that result.

1. Pick one or two representative repository tasks with objective criteria and automated probes.
2. Pre-register the prune rule before running any arm. For example, drop the larger text set unless its median beats the smaller set by at least 2 points with no probe regressions.
3. Run three fresh, isolated replicates per condition using clean snapshots that differ only in the agent-facing text under test. Use the same host instructions and permissions across all three conditions.
   - Condition A has the full current instructions and skills.
   - Condition B has domain-only instructions.
   - Condition C has minimal root instructions and omits the skills and extra docs under test.
4. Check each run's explicitly exposed, in-scope execution evidence for actual file opens and leaks. Distinguish text supplied in context from files the agent opened. Flag access to other variants or runs, including via shared Git history.
5. Grade blinded diffs and built artifacts. Strip branch names, commit SHAs, and agent notes before passing artifacts to a judge. Run the probes first. Use the Eval playbook's cross-vendor judge for subjective criteria when needed, counterbalancing order for pairwise comparisons.

## 4. Report, prune by the rule, and encode failures

1. Report the scorecard across Conditions A, B, and C with medians, replicate spreads, probe pass rates, and byte sizes before and after.
2. List docs and skills that verified runs left unopened, observed leaks or blinding defects, evidence gaps, and cases where extra text helped or hurt.
3. Apply the preregistered prune rule only to authorized edits with verified evidence. Preserve the guardrails in Step 2.
4. Encode recurring failure modes from the replicates in tests, types, or lints where possible.
