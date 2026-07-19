# sealed-merge

A [Claude Code](https://claude.com/claude-code) skill that lets an agent
integrate and verify an externally-authored PR or branch **without reading
its contents**.

Sometimes you need work merged sight-unseen: a standing contract with a
contributor, privacy constraints, or keeping certain material out of an
AI session's context entirely. This skill encodes the full discipline so
"use sealed-merge on PR #12" is all you have to say.

What it does:

- identifies the PR with the least metadata that disambiguates (even
  titles can stay unread)
- merges mechanically with output suppressed, so filenames and diffstats
  never enter the session
- verifies by running the project's complete test battery, enumerated
  from the build system rather than from the PR
- reports pass/fail tallies only
- stops hard on merge conflicts (resolving one requires reading, which
  is the operator's call, not the agent's)
- keeps the seal for the rest of the session

## Install

Copy the skill into your Claude Code skills directory:

    mkdir -p ~/.claude/skills/sealed-merge
    curl -o ~/.claude/skills/sealed-merge/SKILL.md \
      https://raw.githubusercontent.com/lerugray/sealed-merge/main/SKILL.md

Then in any session: "use sealed-merge to integrate PR #N".

## License

MIT.
