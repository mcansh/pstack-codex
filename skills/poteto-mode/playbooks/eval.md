### Eval

**You own the experiment design. Plan, blind, run, synthesize.** Scale the design to the change: skip full evals for mechanical fixes, and use only the controls that can change the merge decision.

Follow the [Codex runtime contract](../../codex-runtime.md). Use the host's actual delegation and isolation capabilities within the authorized scope.

**Non-negotiables for blinding:**

- No `eval`, `test`, `judge`, `experiment`, `rubric`, `score`, `compare`, `benchmark`, `candidate`, or `arena` in any directory, file, or prompt the candidate sees.
- The candidate prompt looks like an organic user request. State the goal, not the meta.
- No chain-eliciting cues. Don't ask the candidate to list which skills, principles, or files they applied. Ask for design notes generally and grade chain-following from code shape, not self-report.
- Sanitize directory and slug names. Use project-shaped names a user might pick.
- Don't tell the candidate other candidates exist.
- The judge can know it's judging but sees outputs by sanitized label only, never by model name.
- Comparing two variants: one judge scores both sets in a single pass on one scale, blind to which set each output came from. For pairwise judging, swap A/B order across two passes (count order flips as ties) to cancel position bias, and check whether winners are simply longer (verbosity bias).

**Steps:**

1. **Frame and preregister.** Freeze the variants, tasks, grading checks, exclusion rule, and promote threshold before running. Pair the variant against an unmodified control arm on identical `(task, model)` cells. Add a negative-control task when the edit could over-trigger or bloat unrelated work. For multi-part edits, run an ablation (minimal subset or leave-one-out) so dead clauses do not ride along. Define deterministic behavioral checks first; write a 3-6 criterion rubric only for subjective dimensions a judge must score, and hold both back from candidates.
2. **Set up sanitized environments.** Give each trial a fresh context and an explicitly isolated project snapshot with only the assigned variant, shared task inputs, and applicable instructions. Omit shared Git history, sibling variants, other runs, and grading material from the trial's environment and context. If the host cannot isolate them, record the limitation and leave the blinded comparison unverified.
3. **Author organic prompts.** Use what a user would type and keep the measurement hidden. Pilot the baseline once to check for ceiling or floor effects before scaling up.
4. **Run candidates** using [arena Phase B](../../arena/SKILL.md#phase-b-fan-out) within the host's capacity and delegation policy. Queue excess trials. Use the same prompt, model, and effort across each matched set. Inherit the parent model and effort unless a supported explicit role choice is configured. Run at least two fresh trials per condition when variance could change the verdict. Report the spread and call gaps within the observed noise inconclusive.
5. **Grade deterministically first.** If subjective grading could change the outcome, use [arena Phase C](../../arena/SKILL.md#phase-c-cross-judge) to try a supported, explicitly configured cross-vendor judge. Give the judge only the sanitized outputs and subjective rubric. Report a missing judge and leave any required independent verdict unverified.
6. **Check adherence and contamination.** Use only trial traces exposed to this session or explicitly supplied, in-scope history. Verify which files were opened and whether runs accessed held-out inputs. If the evidence is missing, mark adherence or blinding unverified. Grade chain-following from observed access and artifacts. When trials drop out or depart from the protocol, report totals over all assigned runs before any analysis that excludes them.
7. **Read every candidate output** end to end. Compare your assessment with the judge's when one ran and investigate disagreements. For prose or judgment calls, include blinded output pairs so the operator can compare them directly.

**Reply:** variant under test, checks and rubric, per-candidate notes, judge's verdict (if run), blinded pairs (when prose or judgment matters), your synthesis, and a recommendation for whether to promote, trim, or reject the variant.
