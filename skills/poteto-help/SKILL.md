---
name: poteto-help
description: Explain pstack for Codex setup, skill selection, playbooks, and runtime limits. Use when asked how to use this plugin.
disable-model-invocation: true
---

# Poteto help for Codex

Read [Codex runtime contract](../codex-runtime.md) first.

For a help request, read [README](../../README.md) and answer without starting the task. For a work request, read [poteto-mode](../poteto-mode/SKILL.md) and do the authorized work.

- Setup and role models: [setup-pstack](../setup-pstack/SKILL.md).
- Find expert terms for what you are building: [reframe](../reframe/SKILL.md). It checks cited sources and rewrites your description. Use [sharpen](../sharpen/SKILL.md) next if you want to turn the description into a deeper prompt.
- Rewrite a prompt before sending it: [sharpen](../sharpen/SKILL.md). Returns a deeper prompt with expert methods, raw sources, and an outside check; leaves execution to a later request.
- Understand code or rationale: [how](../how/SKILL.md), [why](../why/SKILL.md).
- Design alternatives: [architect](../architect/SKILL.md), [arena](../arena/SKILL.md).
- Review and impact: [interrogate](../interrogate/SKILL.md), [blast-radius](../blast-radius/SKILL.md).
- Parallel work: [swarm](../swarm/SKILL.md). Requires available agent tools and respects their capacity.
- App proof: [create-verification-skill](../create-verification-skill/SKILL.md), [maintain-verification-skill](../maintain-verification-skill/SKILL.md).
- Formal proof: [create-formal-verification-skill](../create-formal-verification-skill/SKILL.md), [maintain-formal-verification-skill](../maintain-formal-verification-skill/SKILL.md). Use for races or invariants tests rarely reach; maintain checks when covered code changes.
- Behavior and proof charts: [statechart](../statechart/SKILL.md). Draw TLA+ user flows with shortest paths to rule violations, or audit a Lean 4 theorem and chart its lemma dependencies and proof steps.
- Chat updates and decisions: [ketchup](../ketchup/SKILL.md). Lists every pending user decision with evidence and risk.
- Subtitled video catch-up: [ketchup-video](../ketchup-video/SKILL.md). Requires an available video renderer and frame inspection tools; pending decisions remain in text.
- Prior work: [recall](../recall/SKILL.md). Uses only exposed in-scope history.
- Personal style and lessons: [automate-me](../automate-me/SKILL.md), [reflect](../reflect/SKILL.md).
- Audit agent-facing prose: [no-prose](../no-prose/SKILL.md). It replaces enforceable guidance with checks and uses blinded ablation to evaluate optional text. [Correct](../correct/SKILL.md) starts from mistakes agents repeatedly make.

Playbooks belong to poteto-mode, not separate slash commands. Read its index to select bug fix, feature, refactoring, performance, shipping, babysit, or planning. Large or cross-cutting programs route to figure-it-out; there is no orchestration playbook. Use `$poteto-mode` plus a concrete goal and a pass/fail check. Use the exact namespaced name shown by Codex if another plugin supplies the same skill name.

Defaults inherit the current Codex model and effort. Different-model panels require actual supported models and user configuration. Cloud agents, persistent loops, Cursor Custom Modes, Grok Bot routines, Benny automations, and the upstream Claude Code adapter are not supplied by this port. A session without delegates can work sequentially, but cannot claim independent verification. See [compatibility](../../docs/COMPATIBILITY.md).

Check setup only when it changes the answer. If `~/.config/pstack/codex-models.md` is missing, roles inherit the parent model. For setup or cost questions, offer [setup-pstack](../setup-pstack/SKILL.md) once. For runtime proof questions, check for a project verification skill. For races or invariants, check for a formal verification skill and whether its recorded revision still covers the code.

Keep the answer short. Give one concrete prompt when helpful and link the installed file or its actual public copy in mcansh/pstack-codex.
