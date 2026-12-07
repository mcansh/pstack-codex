### Eval

**You own the experiment design. Plan, blind, run, synthesize.** Scale the design to the change. Skip full evals for mechanical fixes and use controls that can change the decision.

**Non-negotiables for blinding:**

- No `eval`, `test`, `judge`, `experiment`, `rubric`, `score`, `compare`, `benchmark`, `candidate`, or `arena` in any directory, file, or prompt the candidate sees.
- The candidate prompt looks like an organic user request. State the goal, not the meta.
- No chain-eliciting cues. Don't ask the candidate to list which skills, principles, or files they applied. Ask for design notes generally and grade chain-following from code shape, not self-report.
- Sanitize directory and slug names. Use project-shaped names a user might pick.
- Don't tell the candidate other candidates exist.
- The judge can know it's judging but sees outputs by sanitized label only, never by model name.
- Score both variants on the same scale with their identities hidden. For pairwise judging, swap A/B order across two passes, count order flips as ties, and check whether scores track output length.

**Steps:**

1. **Frame and preregister.** Freeze variants, tasks, grading checks, exclusions, and the promotion threshold before running. Compare with an unmodified control on identical `(task, model)` cells. Add a negative control when the variant could over-trigger or bloat unrelated work. Test separate clauses with a minimal subset or leave-one-out ablation. Define deterministic checks first and a rubric of three to six criteria for any subjective dimensions. Keep both from candidates.
2. **Set up sanitized environments.** Give each run a fresh context and a separate project snapshot with the assigned variant and any task context it would ordinarily see. Keep the parent’s experiment context, sibling runs, and shared Git history containing variants out of reach. Check which instructions the host injects. Use only authorized environments. When the host cannot preserve isolation and blinding, mark the experiment unverified.
3. **Author organic prompts.** Use what a user would type and keep the measurement hidden. Pilot the baseline once to check for ceiling or floor effects before scaling up.
4. **Run independent attempts.** Follow [Arena Phase B](../../arena/SKILL.md#phase-b-fan-out) with the available agent tools and queue excess work within session limits. Use the same prompt and role settings across variants in each `(task, model)` cell. Roles inherit the parent's model and effort unless a supported explicit choice is configured under the Codex runtime contract. With one model, measure variation across attempts on that model. Run at least two independent trials per cell when variance could change the verdict. Report the spread and treat gaps within the observed noise as inconclusive. If independent runs are unavailable, report that limitation and keep any sequential work labeled as preparation or self-review.
5. **Grade deterministically first.** When deterministic checks leave subjective criteria to score, use [Arena Phase C](../../arena/SKILL.md#phase-c-cross-judge) for a supported, explicitly configured independent judge from another vendor. Give the judge sanitized outputs and the subjective rubric, with model and variant identities removed. If the cross-vendor judge is unavailable, report the subjective gate as unverified.
6. **Verify what each run saw.** Use only execution evidence or conversation history explicitly exposed for those runs and within scope. Check that the assigned variant was available and whether the run opened it. Look for access to sibling variants, shared history, or other runs. Flag contamination as a blinding defect and apply the preregistered exclusion rule. Report missing evidence as unverified and grade observed behavior from actual file accesses and artifacts. Report totals for all assigned runs, including dropouts and nonadherence, before any subset of conforming runs.
7. **Read the outputs end to end.** Compare your assessment with the judge's verdict when available. Examine disagreements against the rubric. For subjective output, include sanitized, blinded baseline and variant pairs so the operator can assess them directly. Distinguish verified results from evidence gaps when recommending whether to promote, trim, or reject a variant.

**Reply:** variant under test, checks and rubric, per-candidate notes, judge's verdict (if run), blinded pairs (when prose or judgment matters), your synthesis, and a recommendation for whether to promote, trim, or reject the variant.
