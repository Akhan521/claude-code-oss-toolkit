# Claude Code Open Source Toolkit

A set of Claude Code skills and hooks that help me make careful, maintainer-friendly open source contributions. Each step of a contribution (picking an issue, reproducing it, planning the fix, opening the PR) is graded against a written rubric by an LLM judge before anything gets posted. Hooks block a comment or a PR from going out until those checks pass.

I used it to land **2 merged PRs** in [PUDL](https://github.com/catalyst-cooperative/pudl), Catalyst Cooperative's open energy data pipeline.

## Results

- **[pudl#5729](https://github.com/catalyst-cooperative/pudl/pull/5729)** (merged 2026-10-30): added validation tests so every asset total on the rural electric co-op balance sheets is checked, not just two of five. Writing those checks surfaced a data-loss bug: a one-character typo in a column name was dropping a whole line from every co-op balance sheet PUDL publishes. The PR fixes it and restores all 8,483 rows.
- **[pudl#5737](https://github.com/catalyst-cooperative/pudl/pull/5737)** (merged 2026-11-09): a follow-up fixing the same typo in a second dataset.
- **Every skill matched hand-labeled answers on 20 of 20 test cases** (pass bar: 18/20), graded with a pinned Sonnet model. The full eval runs are in [`beat-1-sandbox/`](beat-1-sandbox/).

## The tools

| Tool | Type | What it does |
|---|---|---|
| [`issue-scout`](tools/issue-scout/) | Skill | Searches GitHub for good first issues across the projects I care about, ranks them, and grades the top five against a 13-check rubric (is it already claimed, is the scope doable, is it a real bug) |
| [`repro-check`](tools/repro-check/) | Skill | Grades my reproduction report and claim comment against the issue before I post them |
| [`plan-check`](tools/plan-check/) | Skill | Grades my fix plan against the issue and the reproduction evidence before I post it or build from it |
| [`pr-precheck`](tools/pr-precheck/) | Skill | Grades my PR (diff, title, description) against the plan and the issue, and says whether it's ready to submit |
| [`voice-guard`](tools/voice-guard/) | Hook | Checks every GitHub comment and PR description against my voice guide before it posts, and stops it with the broken rule quoted |
| [`ship-gate`](tools/ship-gate/) | Hook | Runs the repo's own PR checklist (tests, linting) plus `pr-precheck` before `gh pr create`, and blocks the PR if anything fails |
| [`pr-monitor`](tools/pr-monitor/) | Runner | Reads an open PR's state and drafts my next move (a reply, a rebase, or a polite nudge) from a playbook. It never posts anything itself |

## How a contribution flows

1. **Find an issue.** `issue-scout` searches, ranks and grades candidates, so I only claim issues nobody else is working on and that I can actually finish.
2. **Reproduce it.** `repro-check` grades my reproduction before I post a claim on the issue.
3. **Plan the fix.** `plan-check` grades the plan before I share it with maintainers or write any code.
4. **Open the PR.** `ship-gate` runs the repo's checks and `pr-precheck` before the PR can open.
5. **Follow up.** `pr-monitor` drafts the next step while I wait on review.

`voice-guard` sits under every step: nothing gets posted to GitHub unless it sounds like me and follows my rules for working with maintainers (for example, never promising a date for a fix).

## What I learned

- **Real runs find what evals miss.** My skills all scored 20/20 on their test sets, but the biggest fixes came from running them on real issues. My first real scan accepted an issue someone was already fixing on a fork, so I added a rule that checks recent commits too.
- **A rule has to match the repo.** `ship-gate` blocked my second PR for not naming an issue, but PUDL's maintainer had said it didn't need one. I changed the rule and re-ran the eval to make sure it still scored 20/20.
- **Voice rules make maintainer conversations easier.** `voice-guard` stopped my plan comment eight times until I rewrote one of its rules. The posted plan got a quick "That plan sounds reasonable to me."

## What's in this repo

- [`tools/`](tools/): every skill and hook, with its rubric, procedure and install notes
- [`beat-1-sandbox/`](beat-1-sandbox/): the write-up and full eval run for each of the four skills
- [`beat-2-contribution/contribution-story.md`](beat-2-contribution/contribution-story.md): the full story of the PUDL contribution, from finding the issue to merge
- [`beat-3-portfolio/`](beat-3-portfolio/): a [technical write-up](beat-3-portfolio/technical-writeup.md) and a [portfolio](beat-3-portfolio/toolkit-portfolio.md) with dated notes on how each tool changed

## Credits

Built during [CodePath](https://www.codepath.org/)'s AI Open Source Capstone. The course provided the Python scaffolding for the hooks and the PR monitor. The skills, rubrics, evidence guides, voice guide, gate manifest and playbook are mine.
