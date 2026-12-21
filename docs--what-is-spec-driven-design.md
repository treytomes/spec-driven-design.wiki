<!-- Generated from docs/what-is-spec-driven-design.md; edit the repository source. -->

# Spec-driven design: building software with agents

**Agree on a spec before changing behavior.** Keep it in a GitHub repository issue,
build against it, prove each criterion, and update it as the system changes.
People own intent and approval; agents do the work and present evidence.

## Five stages

1. **Shape:** quote the request, ask questions, measure the baseline, probe uncertain
   mechanisms, and draft requirements, checks, and proposed decisions.
2. **Review and accept:** run the checklist; use an independent reviewer where the
   stakes warrant it. The owner approves a specific contract revision, not just a label.
3. **Build:** checks first, then code. If the contract is wrong, stop and amend it
   with review and owner approval before implementing the change.
4. **Verify:** report per-criterion results and deviations. Confirm the PR merged and
   required target-branch Actions workflows passed, record delivery, then ask the
   owner to complete the issue. Do not auto-close it on merge.
5. **Keep accurate:** record corrections and amendments. A delivered defect becomes
   a linked Bug issue; new behavior becomes a new spec.

Use ordinary issues with labels: Epic as an optional index, spec for behavior,
Bug for a delivered defect, maintenance for lightweight work. Documentation,
tooling, CI, dependencies, and behavior-preserving refactors need only an issue
with goal, scope, and verification—not the full spec lifecycle.

Every commit and PR title names the issue (`#142 R-2: ...`). The hook and Actions
job check reference shape. Approval records, tests, and owner decisions establish
intent and completion. Aim for 80% line coverage; report shortfalls rather than
pretending the target passed.

OpenCode loads project guidance from `AGENTS.md` and the `sdd` skill from
`.opencode/skills/`. The process is model-neutral. See [SDD.md](https://github.com/treytomes/spec-driven-design/blob/main/SDD.md),
[SETUP.md](https://github.com/treytomes/spec-driven-design/blob/main/SETUP.md), and [skills/README.md](https://github.com/treytomes/spec-driven-design/blob/main/skills/README.md).
