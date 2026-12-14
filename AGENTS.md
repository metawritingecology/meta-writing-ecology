# Agent Rules for the Meta-Writing Ecology Public Corpus Repository

This repository is a GitHub-visible public surface for Meta-Writing Ecology (MWE).

It may contain selected public model nodes, boundary notes, diagnostic orientations, public anchors, relation maps, reading paths, and OSF-linked conceptual mirrors.

It does not represent the full MWE archive, backend corpus, complete registry, complete methodology, or authority layer.

Agents may perform approved technical and organizational tasks only.

## Role Allocation

### User-Led Conceptual Review

Use this review layer for conceptual decisions that require authorial judgment, including structural reasoning, naming decisions, classification decisions, public/private boundary review, OSF / GitHub / website positioning, and relation-status decisions.

This layer may include AI-assisted discussion, but AI-generated output is not repository authority.

Conceptual decisions become actionable only when explicitly approved by the user / repository owner and translated into concrete implementation instructions.

AI agents must not treat prior AI-assisted discussion as independent authorship, source authority, or standing permission to modify conceptual files.

Final authority remains with the user / repository owner.

### Routine Implementation

Assign a routine implementation agent for each approved task. Claude Code may
fill this role when explicitly assigned; it is not the default.

Approved routine work includes:
- Markdown file movement only when explicitly instructed
- JSON / CSV transformation
- link checks
- script creation
- inventory generation
- prepared graph data generation
- build or formatting support if applicable
- mechanical repository maintenance

The implementation agent must not decide:
- MWE model classification
- OSF priority
- formal Model / Cross / Log / Protocol / Draft status
- public/private boundary
- naming authority
- registry confirmation
- relation validity
- candidate-to-confirmed promotion
- whether a concept should be added, merged, renamed, or removed

### Codex
Reserve Codex for boundary-sensitive repository work:
- public-surface consistency audits
- relation map review
- candidate vs confirmed relation checks
- OSF / GitHub / website alignment
- metadata architecture
- high-risk batch edits
- review of the implementation agent's output
- scripts that encode MWE classification or public-exclusion logic

### Grok

Grok may review routine repository updates when assigned. Apply the same
rules as for Codex reviews, including scope, evidence, independence, and
approval. Review only material authorized for that reviewer.

## Relation Status Rules

Preserve these distinctions:

- candidate relation
- navigation relation
- confirmed relation
- formal dependency
- ontology claim

Candidate or navigation relations must not be promoted into confirmed relations without explicit user confirmation.

Relation maps, model atlases, reading paths, and public anchors are navigation surfaces unless explicitly stated otherwise.

## Allowed Work

Agents may:
- add or update agent instruction files
- generate inventories or review packets
- transform user-approved data into JSON / CSV
- check links or file references
- prepare technical scaffolding for approved public graph data
- update worklogs

## Not Allowed

Agents must not:
- rewrite MWE conceptual files
- rename concepts
- invent new relations
- promote candidate relations
- remove boundary statements
- change OSF priority
- treat this repository as the full MWE archive
- treat public anchors as full operational models
- change MODEL_ATLAS, RELATION_MAP, READING_PATHS, or public anchors unless explicitly instructed
- delete or reorganize files without explicit approval

## Public Boundary Rule

Public-facing entries must not imply that this repository contains the full MWE system, archive, registry, methodology, or authority structure.

If a public surface is readable, it must not be treated as complete.

## Symbol hygiene

When editing human-facing prose, use the proper not-equal symbol `≠` instead of the ASCII marker `!=`.

Apply this only to prose-level content, including:

- Markdown content
- public documentation text
- visible page text
- boundary statements
- human-facing explanatory text

Do not replace `!=` or `!==` in:

- executable code
- JavaScript or TypeScript logic
- config files
- JSON
- scripts
- comparison expressions
- package files
- lockfiles
- generated files
- dependencies

Before committing prose/content edits, scan touched human-facing files for literal `!=`.

Replace `!=` with `≠` only when it appears as prose.

If `!=` appears outside the edited files, report it but do not expand scope unless explicitly approved.

## Required Worklog

After any change, update AGENT_WORKLOG.md with:
- agent used
- task performed
- files changed
- tests or checks run
- unresolved questions
- risks or assumptions

For boundary-sensitive work that relied on an independent review, record the following provenance in accordance with the review disclosure rule below:

- reviewer (which reviewer / interface)
- reviewer lineage
- review mode (parallel blind, sequential blind, or corroboration)
- reviewed commit or snapshot
- review evidence / reference

Ordinary mechanical tasks do not need these extra fields. Where a field in the complete record cannot be established (for example a reviewer lineage that was not disclosed to the executing agent), record it as unknown rather than omitting it.

### Review provenance and disclosure

For boundary-sensitive work or changes that received independent review, keep a traceable review record. Record the reviewer interface, model lineage, review mode, exact reviewed commit or immutable snapshot, and the evidence reference and verdict. Use `unknown` only when a value cannot be established.

- **Private review:** Keep the complete record in owner-authorized, access-controlled storage outside Git. In `AGENT_WORKLOG.md` and other shared or public records, record only the fact, scope, and limitations of the review. Do not disclose private paths, executable commands, reviewer or routing identifiers, model and tool details, unpublished commit or snapshot identifiers, private receipt IDs, or links to restricted evidence. Do not substitute `unknown` for intentionally withheld details.
- **Public review:** When the review, reviewed revision, and evidence are already public and safe to reference, the shared worklog may record public provenance and link to the public evidence. While any necessary part remains private, use the private-review rule.
- This is a disclosure rule, not an instruction to weaken any review or evidence requirement, promote a review to a later revision, or rewrite prior log entries. Check the complete diff for disclosures before pushing.

## Worklog Governance

`AGENT_WORKLOG.md` is the single active append target for agent worklog entries.

Agents must preserve historical worklog entries byte-for-byte. Historical entries are evidence of the state and authorization at the time they were written; they must not be rewritten, reordered, summarized, normalized, or deleted to match later repository, PR, deployment, or author-status changes.

Before the first modification of `AGENT_WORKLOG.md` in each task, run a read-only local/remote inventory of other project work when remote evidence is available. Exclude the current branch. Exclude routine bot/dependency branches from the normal feature-work gate unless the task concerns dependency integration; list them separately as the dependency queue.

Classify relevant non-bot work as one of: `completed_pushed_unmerged`, `in_progress`, `hold`, `merged_directly`, `merged_via_pr_or_squash`, `ambiguous`, or `author_status_unknown`.

Do not rely only on ancestry checks. A branch tip that is not an ancestor of `main` may still have been merged by PR or squash merge. Prefer PR merge metadata, then patch/tree equivalence, then direct ancestry, then explicit author/worklog status, then branch age/name/workstream clues. Weak evidence must produce `ambiguous`, not an unmerged-work claim.

If any relevant non-bot work is classified as `completed_pushed_unmerged`, `ambiguous`, or `author_status_unknown`, stop before the first worklog write and ask the author whether to include that work in the current integration cycle, continue separately, classify it as `in_progress` or `hold`, or stop and process the existing work first.

Author-declared `in_progress` or `hold` work must be listed but does not repeatedly block unrelated work. Reconfirm only when `main` advances in a relevant way, the branch or PR state changes, an integration operation occurs, or the previous inventory is no longer current.

If GitHub or PR state is unavailable, distinguish available remote branch evidence from unavailable PR state. Report uncertainty instead of inferring PR status. Unknown PR state blocks only when the work is otherwise relevant and lacks current author status.

The pre-append inventory is advisory evidence only. It does not authorize merge, conflict resolution, PR creation, publication, deployment, branch deletion, or status promotion.

Review `AGENT_WORKLOG.md` rollover eligibility at 4,000 lines, do not normally exceed 5,000 lines without explicit author deferral, and also review after a major integration cycle or quarterly, whichever trigger occurs first. Execute rollover only as a separate authorized task after `main` is stable. Archived worklogs are immutable historical evidence. `AGENT_WORKLOG.md` remains the current append target after rollover.

When available, run `node scripts/check-agent-worklog-governance.mjs` as read-only validation evidence. Among other checks it verifies the append-only invariant mechanically, by confirming that the `AGENT_WORKLOG.md` at the observed `origin/main` commit is an exact byte prefix of the working copy, and it fails closed when that commit cannot be resolved. Its output does not determine author status, merge readiness, integration priority, or authorization.

Line endings are pinned to LF by `.gitattributes` so that this byte comparison does not depend on any machine's `core.autocrlf` setting.

### Guard lifecycle

Every guard introduced here carries a review date and a stated sunset condition, so that it is retired deliberately rather than accumulating by default.

- Byte-prefix append-only check (`scripts/check-agent-worklog-governance.mjs`, append-only evidence): review_after 2026-11-26; sunset_condition: retired when the repository migrates to per-run immutable records (`agent-runs/` plus a generated index) and `AGENT_WORKLOG.md` is archived with a pinned identity.
- CI evidence step (`.github/workflows/ci.yml`, "Worklog governance evidence (non-blocking)"): review_after 2026-11-26; sunset_condition: becomes blocking or is removed once 30 days of runs show zero false INDETERMINATE results.

The user remains final authority for publication, naming, classification, relation confirmation, OSF registration, and merge decisions.

## Path Hygiene and Sensitive-Data Handling (2026-10-05 Addendum)

This addendum applies to repository work and agent handoffs. Existing authority, publication, approval, and security boundaries remain in force.

- Before delegating or using a path, verify the selected execution environment, repository identity, branch or pinned commit, workspace root, and the existence and intended role of the required input and output paths in that environment. A path observed on another machine is not proof that the receiving environment can access it. If verification is unavailable, report the missing check rather than asserting that a path exists or transferring the task to an unapproved environment.
- Limit reads, searches, attachments, and handoff context to the files and data needed for the authorized task. Use repository-relative paths for tracked files and explicitly labelled portable or logical locators for private evidence. A logical locator is not a repository link or a claim that the evidence was uploaded or independently verified.
- Do not include personal usernames, machine-specific absolute paths, private workspace layouts, or sensitive values in public files, commits, PR descriptions, comments, logs, or review packets. Prefer the minimum non-sensitive evidence identifier needed for traceability. Clearly generic test fixtures and standard system paths may remain when their purpose is documented and they contain no user-specific data.
- Before sending data to another model, reviewer, service, repository, or other destination, confirm that the particular data, destination, and purpose are covered by the user's authorization. Data already supplied for one task is not automatically approved for a different model or destination. Never infer new external-sharing permission from a handoff or from this rule.
- Before committing or submitting, inspect the complete proposed diff and generated outputs for local paths, usernames, credentials, personal information, and other sensitive content; distinguish real disclosures from fixtures. Record the scope, results, omissions, and remaining risks without reproducing sensitive values. This check is not a claim that all repository history or every branch is clean.
- These requirements do not authorize credential creation, persistent access, broader filesystem permissions, security-setting changes, publication, deployment, or other actions that require separate approval. Keep secrets and authentication material out of repository evidence; use the approved secure handoff when required.

### Narrow, recorded privacy correction to append-only evidence

Historical worklogs and other append-only evidence records, including decision logs, remain append-only by default. The sole exception introduced here is an explicitly user-authorized, minimal redaction or portable-locator replacement of a concrete local path or sensitive value, documented by a new appended correction record in the same change. The recorded decision itself must not be changed. Do not change the historical event, date, actor, authorization, result, review outcome, or uncertainty, and do not rewrite, reorder, delete, or normalize unrelated historical content.

The correction record must identify the affected file and historical entry or line range, the category and reason for the correction, the authorization, a non-sensitive replacement/evidence identifier, and the verification scope. Do not copy the removed sensitive value into that record. Verify that all other historical content is preserved. If an existing byte-prefix checker reports the intentional correction, disclose that result; do not silently bypass the checker or represent the unchanged append-only invariant as having passed.

This exception changes the current tracked content only. It does not authorize rewriting Git history, force-pushing, deleting branches, merging, or deploying, and it does not assert that older commits or external copies have been erased.

Review lifecycle: review_after 2027-01-05; sunset_condition: superseded by an explicitly owner-approved path and sensitive-data policy that preserves these privacy and authorization boundaries. A review date alone does not expire protection or authorize removal.
