---
name: cp-workflows
description: >
  Foundation rules for Cognitive Pairing during migration. Load with
  any cp-* skill to resolve scope and distinguish legacy artifacts and
  skills from the experimental work-based flow.
---

# cp-workflows

Foundation rules for Cognitive Pairing during its migration. Load this
skill with any `cp-*` skill to resolve the nearest `.cp/` scope and
understand which contracts are current and which are experimental.

## Migration

Legacy artifacts and skills remain available while the work-based
model is tested. Do not delete or silently convert existing material.

- `cp-hydrate` and `cp-session-end` are candidates for replacement by
  `cp-start` and `cp-sync`.
- `cp-plan` and `cp-project` are candidates for replacement by
  `cp-work`; `cp-compact` by `cp-sync`; `cp-checkpoint` by
  `cp-milestone`. `cp-prune` may be retired after migration.
- `cp-start`, `cp-work`, `cp-sync`, and `cp-milestone` exist but are
  experimental. Their use does not automatically retire legacy skills.
- `project.md`, `plans/`, `memory/active.md`, and `checkpoints/`
  coexist with `works/`. Keep their existing content until a reviewed
  migration establishes what belongs in each work.

The legacy session flow is `cp-hydrate` at the start and optionally
`cp-session-end` at the close. The proposed flow selects one work with
`cp-start`, reconciles it with `cp-sync`, and marks significant states
with `cp-milestone`. A sync is useful before a context compaction or
pause; a milestone is optional and requires human approval to commit.
Do not require a session-end ritual or a milestone for routine work.
Follow the selected skill's existing contract during migration; when
invoking a legacy skill, warn that it follows the older artifact flow
rather than silently redirecting its writes to a work. Neither flow
authorizes running the other automatically.

## Work-Based Flows

Use the skill that matches the human's intent:

```text
New work:  cp-brainstorming (if needed) -> cp-work
Resume:    cp-start -> select an existing work -> orient
Progress:  cp-sync -> reconcile and report -> offer milestone if warranted
Milestone: cp-milestone -> cp-sync -> review scope and message
           -> explicit approval -> commit
Archive:   cp-work -> confirm completion or abandonment -> move to
           works/archive/
Reopen:    cp-work -> human selects archived work -> move back to works/
```

`cp-start` is read-only: it selects and orients around an existing work,
but does not create one. Use `cp-work` to create, reshape, archive, or
reopen a work. A standalone `cp-sync` may offer a milestone when
verified progress seems significant, but it never starts `cp-milestone`
automatically. Detailed archive and reopen rules belong to `cp-work`;
`cp-start` excludes archived works from active selection. A milestone is
not inherently terminal, though `cp-milestone` may offer an explicit
archive move when the human confirms the final PR is ready and approves
that move in the commit scope. Keep this map concise and put safeguards
in each skill's own contract.

CP tracks its own intent, decisions, and tasks; PR and work-item links
are references, not mirrored external states. For implementation work,
the confirmed final PR becoming ready for review is the handoff boundary.
Merge and external work-item closure are not CP tasks or archive gates.
If review requires substantive follow-up on an archived work, use
`cp-work` at the human's request to reopen it or create a separate work,
according to scope.

## Reading and coherence

Read only the relevant `.cp/` artifacts directly in the main context.
Do not load every work or delegate small file reads to a sub-agent.
At orientation, use the selected skill's required context. Treat that
context as a starting point, not an immutable snapshot: before
reconciling or editing a work, read its latest version, even if it was
read earlier. At minimum, check its executive summary and tasks;
consult decisions, risks, and other sections when relevant, and
preserve unaffected content. Ask if the conversation and the current
file cannot be reconciled reliably.

Canon now recognizes direct, scoped reading and the coexistence of
legacy and work-based skills. Follow the legacy skill's own artifact
contract when it is explicitly invoked; do not silently turn a
legacy operation into a work-based one.

## Maintaining a selected work

When the human has opted into a work document, keep that selected work
useful during ordinary collaboration, not only when `cp-work` or
`cp-sync` runs. Record consequential settled choices, concrete risks,
new constraints, and other information needed to resume the work as
they emerge. Prefer an existing section; add a named section when
the content warrants its own place. Do not add empty sections or
turn open alternatives into decisions or vague concerns into risks.
Respect a human choice not to capture an insight. `cp-sync` reviews
the work for meaningful omissions or drift; it is not the only time
the work can change.

The executive summary and pending tasks are the primary reading path.
`cp-sync` also reviews the whole selected work for obsolete detail,
distilling resolved history while retaining evidence and decisions
that still serve open work or retention obligations. Its advisory
size range is not a cap on necessary context. This cleanup does not
authorize pruning legacy sources or other works.

## Artifact precedence

Canon is human-approved and scope-wide. While legacy artifacts exist,
their previous precedence remains `Canon > Project > Plan > Memory >
Checkpoint`. The proposed work model keeps canon shared and makes one
selected work the operational state; do not merge unrelated works or
silently resolve contradictory artifacts during migration.

## `.cp/` Resolution

**Always use the `scripts/find-cp-dir.sh` script** bundled with this
skill to resolve the nearest `.cp/` directory. Never search downward
from the repository root; that can select the wrong monorepo scope.

Run it from the current working directory with the skill base path
supplied by the skill context:

```bash
bash /path/to/cp-workflows/scripts/find-cp-dir.sh
```

The script walks **upward** from `$PWD` (or a given path) and
returns the first `.cp/` it finds. Exit codes:

| Code | Meaning |
|------|---------|
| `0` | Found — path printed to stdout |
| `1` | Not found — stopped at `.git/` boundary |
| `2` | Not found — reached `$HOME` with no git root |

Exit code `1` → `.cp/` absent at this scope; suggest `cp-discover`.
Exit code `2` → not inside a git repo; inform the human.

**Monorepo scoping:** The first `.cp/` found wins. A `.cp/` inside
a subdirectory (e.g. `docs/pci/vikingcloud-templates/.cp/`) scopes
context to that area. The root-level `.cp/` is only reached if no
scoped one exists above the cwd.

---

## Rules

- Human triggers entry-point skills manually (no auto-execute)
- Agent must not commit without explicit human permission
- Skills never specify model names — only intent
- Canon additions require human approval
