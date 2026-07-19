---
name: sealed-merge
description: Integrate and verify an externally-authored PR or branch WITHOUT reading its contents — metadata-minimal merge mechanics, full-battery verification, tally-only reporting. Use whenever the operator asks to merge or integrate work sight-unseen, for any reason (standing contract, privacy, context hygiene). Never ask why; the point of this skill is that the reason need not enter the session.
---

# sealed-merge — integrate work without looking at it

The operator sometimes wants externally-authored work (a PR, a branch, a
drop) merged and verified with NONE of its content entering the session
context. The reason is the operator's own and must never be probed — asking
"why" or speculating about the content defeats the entire purpose. Proven
end-to-end 2026-07-18 (draft PR → ready → merge → full battery green →
ledger) with zero content contact.

## The contract

1. **Never read the diff.** No `gh pr diff`, no `git diff`, no `git show`,
   no opening changed files, no reading the PR body/description, no reading
   its commit messages beyond what merge mechanics unavoidably print.
2. **Metadata-minimal inspection.** Identify the PR/branch with the least
   metadata that disambiguates: `gh pr list --json number,isDraft,headRefName`.
   Omit `title` from the JSON fields when the operator signals maximum
   blindness or when in any doubt — number + branch ref is usually enough.
3. **Suppress incidental content leakage.** Merge commands print diffstats
   and file lists; filter them: append `> /dev/null 2>&1` (or `| tail -1`)
   so filenames and summaries stay out of the window. Do not relay
   filenames, titles, or summaries to the operator unless they ask.
4. **Merge mechanically.**
   - Draft PR: `gh pr ready <n>` first.
   - `gh pr merge <n> --merge --delete-branch` (merge commit preserves the
     original authorship; do not squash unless the repo's convention says
     so — squash rewrites authorship and invites message-editing, which is
     content contact).
   - Sync local: check the ACTUAL default branch (`git branch --show-current`
     after merge, or `git remote show origin`) — never assume its name —
     then `git pull --ff-only`.
5. **Verification = the project's complete battery, nothing bespoke.**
   Enumerate the full test/probe suite from the BUILD SYSTEM (Makefile
   targets, package scripts, CI config) — never from the PR's changes.
   Run every target fresh on the merged tree, sequentially, with one retry
   for targets the project documents as flaky. A new verify/test target
   that arrived WITH the merge is part of the battery — run it by name
   without reading it.
6. **Report tallies, not content.** "N/N targets pass" or "target X fails
   (exit code / one-line error class)". On failure: name the failing
   TARGET only. Whether a failure forces someone to actually read the
   work is the OPERATOR'S decision — surface that choice explicitly,
   never unilaterally open the content to debug.
7. **Ledger it.** If the project keeps a task ledger, record: merged
   mechanically per sealed-merge, battery result, date. Same
   content-minimal discipline in the ledger entry.

## Boundaries

- This skill covers integration + verification ONLY. Reviewing, improving,
  refactoring, or building on the merged work is out of scope and breaks
  the seal — decline and note it if asked in the same breath, unless the
  operator explicitly ends the seal.
- If the merge conflicts, STOP. Resolving conflicts requires reading
  content. Report "merge conflict — resolution would require reading the
  work" and let the operator choose (they resolve it themselves, or they
  explicitly lift the seal).
- If the battery was already green before the merge and fails after,
  say exactly that and nothing more; do not diagnose into the diff.
- The seal persists across the session: later tasks in the same session
  must not casually read the merged files either, unless the operator
  says the seal is lifted or a task plainly requires those files and the
  operator confirms.
