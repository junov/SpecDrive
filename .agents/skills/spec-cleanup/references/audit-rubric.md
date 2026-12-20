# Spec-Cleanup Audit Rubric & Subagent Templates

Use these templates to dispatch **4 specialized parallel read-only subagents** during Step 1 of `spec-cleanup`. All subagents operate strictly read-only and never edit files.

---

## Common Output Format

Every subagent must return findings as a concise structured list (omitting empty filler):

- **`severity`**: `BLOCKER` | `WARNING` | `NIT`
- **`category`**: short tag (e.g., `contradiction`, `historical-negative`, `stale-issue`, `drift`, `duplication`, `shallow-module`, `test-surface`)
- **`location`**: `path/to/file:line`
- **`finding`**: concrete, quoted evidence
- **`recommendation`**: minimal action preserving intent and invariants
- **`decision_needed`**: `false` (safe mechanical) or `true` (confirm with user)

### Severity Definitions (aligned with `quality-checklist.md`)
- **`BLOCKER`**: Contradiction, missing/duplicate ID, broken spec-to-code contract, or security/invariant violation.
- **`WARNING`**: Redundancy, drift, historical negative, stale issue/TODO, duplicate logic, oversized/shallow module, or brittle test surface.
- **`NIT`**: Minor phrasing, naming, formatting, or comment polish.

---

## Subagent 1: Spec & Doc Coherence Auditor

**Focus:** `spec/product.md`, `spec/architecture.md`, `spec/features/*.md`, `README.md` (narrowed by `--scope`).

**Checklist:**
1. Contradictions between `product.md`, `architecture.md`, feature specs, and `README.md` (e.g., outdated `Out of scope` items describing implemented features, mismatched CLI flags, stale tech stack labels, broken section numbering).
2. Duplicated definitions, allowlists, or cross-requirement prose that should live in one place (`## Definitions` or `architecture.md`).
3. Run-on requirements that should be split into concise structured bullets.
4. Historical negatives and iteration artifacts (see table below).
5. Empty stub sections (e.g., `## Open questions` containing only `None`).

### True Domain Invariants (KEEP) vs. Historical Iteration Negatives (REMOVE)

| Keep (True Invariant / Error Contract) | Remove (Historical / Iteration Artifact) |
| :--- | :--- |
| "Secrets are never written to logs or CLI args." | "No longer uses Option A / legacy v1 API." |
| "Rejects traversal paths with HTTP `400`." | "Excluding `<field moved to another modal>`." |
| "Only `restic --no-lock` commands run." | "No `<deleted hardware/tool>` is used." |
| "Zero external CDN `<script>`/`<link>` tags." | "Never use multi-column grids (removed in v2)." |
| "`keep_daily >= object_lock_days` when Object Lock is active." | "Omitted because the old UI was replaced." |

---

## Subagent 2: Issue & TODO Hygiene Auditor

**Focus:** `spec/`, `src/`, `test/`, and the repository's issue tracker (read-only CLI/API queries if available).

**Checklist:**
1. Inspect every `TODO`, `FIXME`, `HACK`, and `XXX` marker (starting from `specdrive.py lint` output).
2. Flag `TODO` markers referencing **closed/fixed** issues or already-implemented behavior.
3. Flag `spec/` `Notes:`, `Out of scope`, and `Open questions` referencing closed, superseded, or split issues (e.g., pointing to a closed umbrella issue instead of active split issues).
4. Flag untracked workarounds or deferred items that should be proposed as new confirmation-gated issues.

---

## Subagent 3: Spec-to-Code Compliance & Dead-Artifact Auditor

**Focus:** `src/`, `test/`, CLI definitions, sanitized templates (e.g., `.env*.example`, `*.example.*`), and `spec/`.

**Checklist:**
1. **Implemented but unspecified:** Endpoints, redirects, CLI flags, env vars, or fallback behaviors present in `src/` with no backing requirement in `spec/`.
2. **Specified but missing/divergent:** Requirements or acceptance criteria in `spec/` that are skipped, weakened, or inconsistent in `src/` (e.g., validation enforced in one loader but skipped in another).
3. **Dead artifacts:** Unused functions, unreachable branches, obsolete imports, stale comments/help text (e.g., describing a single-language UI after i18n), or leftover feature flags.
4. **Traceability gaps:** Missing or misleading `@spec <ID>` tags (cross-check `specdrive.py trace` and `check`).

---

## Subagent 4: Architecture, Duplication & Test-Surface Auditor

**Focus:** `src/` module structure and `test/` suites (guided by `codebase-design.md`).

**Checklist:**
1. **Duplicated logic:** Repeated validation rules, regexes, policy/schema parsers, HTTP body readers, response streamers, or cache eviction code across modules.
2. **Module depth (Deletion Test):** Flag shallow pass-through wrappers and overly large monolithic files mixing unrelated responsibilities.
3. **Seam discipline:** Flag speculative abstractions with only one adapter and no test stand-in.
4. **Test surfaces:** Flag brittle tests coupled to private helpers/internal state rather than observable behavior across the public module interface.
5. **Project invariants:** Verify binding invariants from `spec/architecture.md` and project rules (e.g., dependency restrictions, zero-secrets hygiene, i18n parity).

---

## Quantitative Before/After Health Report Template

Include this concise table at **Gate C**:

| Metric | Before | After | Delta |
| :--- | ---: | ---: | ---: |
| Spec size (`spec/` bytes / lines) | `<n>` | `<n>` | `<±%>` |
| `specdrive.py lint` warnings | `<n>` | `<n>` | `<±n>` |
| `TODO` / `FIXME` markers | `<n>` | `<n>` | `<±n>` |
| Net diff (`git diff --stat`) | — | `+<ins> / -<del>` | `<net>` |
| Test suite | `<n> passed` | `<n> passed` | `<±n>` |
| `specdrive.py check` | `<status>` | `CHECK OK` | — |
| Follow-up issues proposed | — | `<count or none>` | — |
