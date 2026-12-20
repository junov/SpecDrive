---
name: spec-cleanup
description: >-
  Audits and cleans up both specifications and derived code to remove contradictions,
  redundancies, historical negatives, stale issue/TODO references, dead artifacts, and
  architectural drift while enforcing strict spec compliance and deep-module design.
  Runs deterministic pre-checks (specdrive.py lint), dispatches 4 specialized parallel
  read-only audit subagents, interviews the user on substantial decisions, executes
  spec cleanup (Gate A) followed by code refactoring (Gate B/C), and records a
  Spec-Cleanup baseline (Gate D). Supports full or scoped cleanup modes.
---

# Spec-Cleanup

The `spec-cleanup` skill runs a holistic, two-phase audit and cleanup across `spec/`, `src/`, `test/`, and companion docs so living specifications and derived code remain crisp, contradiction-free, strictly compliant, and deeply modular after periods of rapid iteration.

* **Audit Rubric & Subagent Prompts**: [audit-rubric.md](references/audit-rubric.md)
* **Spec Quality Checklist**: [quality-checklist.md](../spec-author/references/quality-checklist.md)
* **Codebase Design Reference**: [codebase-design.md](../spec-author/references/codebase-design.md)
* **Helper Script**: `python scripts/specdrive.py <command>` (or `third_party/specdrive/scripts/specdrive.py` in host projects)

---

## Guardrails

- **No New Features During Cleanup:** Keep cleanup strictly focused on clarity, compliance, dead-artifact removal, and structural hygiene. If an audit uncovers a new feature idea or behavioral expansion, propose a confirmation-gated follow-up issue rather than implementing it during cleanup.
- **Preserve Requirement IDs & True Invariants:** Keep permanent `PREFIX-NNN` IDs intact (never reuse or renumber) unless removing a dead requirement with explicit user approval. Preserve every intrinsic domain, security, safety, and error invariant.
- **Human-in-the-Loop Gates:** Respect **Gate A** (spec review before code edits), **Gate B** (design doc for architectural refactors), **Gate C** (code review before accept), and **Gate D** (never run `accept --cleanup` without explicit approval).

---

## Scope & Invocation Modes

Choose the narrowest scope that addresses accumulated churn:

- **Full Cleanup (default):** All of `spec/`, `src/`, `test/`, and companion docs (e.g., `README.md`, sanitized templates).
- **Specs-Only (`--specs-only`):** Run Step 0–Step 3 (Gate A) only; accept spec-only cleanup once approved.
- **Code-Only (`--code-only`):** Run Step 0, code-focused subagents (#3 & #4), interview, Step 4 (Gate B/C), and Step 5.
- **Targeted Scope (`--scope <path>`):** Focus audits and edits on specific features, packages, or modules (e.g., `--scope spec/features/auth.md --scope src/auth`) to keep diffs compact and fast on larger repositories.

---

## Workflow Steps

### 0. Deterministic Pre-Checks (Baseline Metrics)
Run read-only diagnostics and record **before** metrics for the final report:
```bash
python scripts/specdrive.py status
python scripts/specdrive.py check
python scripts/specdrive.py trace
python scripts/specdrive.py lint [--scope <path> ...]
```
Also note the current test suite pass count and `spec/` total bytes/lines.

### 1. Parallel Specialized Audit (4 Read-Only Subagents)
Launch **4 specialized read-only subagents in parallel** using the prompt templates and output format in [audit-rubric.md](references/audit-rubric.md) (narrowing each subagent's scope when `--scope`, `--specs-only`, or `--code-only` is active):

1. **Spec & Doc Coherence Auditor:** Contradictions across `spec/` and `README.md`, duplicate rules/allowlists, historical negatives, stale iteration labels, empty stub sections, and run-on requirements.
2. **Issue & TODO Hygiene Auditor:** Cross-references `TODO`/`FIXME`/`HACK`/`XXX` markers, `Notes: Issue #N` links, and `Out of scope` pointers against open/closed tracker issues (read-only).
3. **Spec-to-Code Compliance & Dead-Artifact Auditor:** Finds implemented behavior missing from `spec/`, specified behavior missing or divergent in `src/`, unused helpers/flags/files, and stale CLI help strings or templates.
4. **Architecture, Duplication & Test-Surface Auditor:** Applies the Deletion Test, flags duplicated validation/transport logic, oversized files, speculative single-adapter seams, and brittle tests reaching past public interfaces.

Wait for all subagents to report back before modifying any files.

### 2. Synthesize Findings & Interview the User
1. Deduplicate and group all findings by severity (`BLOCKER`, `WARNING`, `NIT`).
2. Separate **Safe Mechanical Fixes** (obvious typos, stale comments, dead imports, exact duplicate helpers) from **Substantial Decisions** (pacing/scope, aggressive vs. conservative spec trimming, refactor depth, documenting vs. removing unspecified behavior, follow-up issues for discovered feature ideas).
3. **Interview the user** to confirm substantial changes before editing any file.

### 3. Phase 1 — Spec & Doc Consolidation (Gate A)
*(Skip if `--code-only`.)*
1. Edit only `spec/` (and approved companion docs like `README.md` or sanitized templates). Do **not** touch `src/` or `test/`.
2. Resolve contradictions, centralize repeated definitions (e.g., shared allowlists), replace run-on requirements with concise structured clauses, remove historical negatives while preserving true invariants, and update stale issue/doc links.
3. Verify:
   ```bash
   python scripts/specdrive.py check
   python scripts/specdrive.py lint [--scope <path> ...]
   ```
   Measure `spec/` byte/line reduction vs. Step 0.
4. **STOP at Gate A:** Present the concise summary of resolved contradictions, removed artifacts, and size/lint deltas. Wait for explicit approval before Phase 2.

### 4. Phase 2 — Code Compliance & Deep-Module Refactor (Gate B → Gate C)
*(Skip if `--specs-only`.)*
1. **Gate B (if architectural):** If the approved refactor changes `spec/architecture.md`, splits/merges major modules, or reshapes public interfaces, produce a concise Design Document and obtain approval before editing code.
2. Execute confirmed compliance fixes, dead-artifact removals, and deep-module refactorings in `src/` and `test/`, preserving `# @spec <ID>` tags and public module seams.
3. Verify:
   - Run the full native test suite from `spec/architecture.md` (plus syntax/static checks if applicable).
   - Run `python scripts/specdrive.py check` and `python scripts/specdrive.py lint [--scope <path> ...]`.
   - Inspect `git diff --stat` and `git status --short`.
4. **STOP at Gate C:** Present a summary of fixes/refactors alongside the **Quantitative Before/After Health Report** from [audit-rubric.md](references/audit-rubric.md) (spec size reduction, lint warnings before/after, net LOC, duplicates removed, test pass count, traceability status). Wait for explicit approval before committing.

### 5. Accept Cleanup Baseline (Gate D) & Optional `spec-submit`
**`accept` MUST NEVER run without explicit user approval.**
Once approved:
```bash
python scripts/specdrive.py accept --cleanup -m "<Brief summary of cleanup>"
```
This records a `Spec-Sync: v1` commit carrying **`Spec-Cleanup: v1`**, resetting the churn counter used by `specdrive.py lint` and `spec-submit`. Note any modified files outside `spec/`, `src/`, `test/` (e.g., `README.md`, templates) so they can be committed separately if approved, then propose running **`spec-submit`**.
