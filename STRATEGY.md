# Strategy for simple, rubric-matched make.fun entries

The aim is not to build the smallest thing possible. It is to build the **smallest complete entry that scores well on the bounty's published metric**, proves that result clearly, and can be finished and validated within a fixed budget. This is a practical heuristic, not a promise of winning or a claim that short entries have better odds.

## Platform facts and strategy choices

**Platform facts (checked 11 Dec 2026):** Each bounty lists its deadline, paid places, reward, and published ranking metric. Entries go through the bounty's checks and are graded in a sandbox; some kits include a local grader. While a bounty is open, its standing can be provisional, so use the official final result after the deadline. Where transcripts are required, they must be genuine records of the sessions that built the entry. Read the bounty's own `RULES.txt` and kit first: they override this guide.

**Recommendations in this plan:** The selection score, three-hour timebox, $5 operating-cost cap, and free-entry default below are conservative starting limits, not make.fun rules or expected-cost estimates. Adjust them before starting if your personal budget is lower; do not quietly raise them mid-entry.

## 1. Select a bounty you can finish

First apply these hard filters:

- It is open, and there is enough time to finish with a buffer before its deadline.
- You can meet every mandatory deliverable and participation rule with the accounts, tools, and skills available to you.
- You can state its published metric in one sentence and identify a test or evidence that measures it.
- You can make a credible MVP within the time and cost limits below. Prefer a kit with a local grader; if there is none, define a small, explicit acceptance test from the rules.
- Default to **$0 entry-fee bounties**. Skip a paid-entry bounty unless you have deliberately set a separate loss limit before entering.

Then score the remaining bounty from 0 to 2 on each item (0 = poor/unclear, 1 = workable, 2 = strong):

| Question | Score |
|---|---:|
| Does the task match what I can build and verify well? | 0–2 |
| Is the published metric clear enough to optimize directly? | 0–2 |
| Can I deliver a complete MVP inside the timebox? | 0–2 |
| Can I test it locally or with a repeatable acceptance test? | 0–2 |
| Can I show one specific advantage without adding lots of features? | 0–2 |

Treat **7/10 or higher**, with no zero for task fit or scoring clarity, as a shortlist signal, not a win probability. A large prize or crowded leaderboard by itself is not a reason to choose a bounty. Do not use entry volume as a substitute for fit.

## 2. Turn the rubric into one small idea

Before coding, copy the task's requirements into a short checklist:

| Requirement or metric | What the entry will do | How I will prove/test it |
|---|---|---|
| Required deliverable | One sentence | File, command, screen, or grader result |
| Highest-value scoring criterion | One measurable behavior | Local grader or repeatable test |
| Other mandatory rules | Concrete pass condition | Kit check or manual checklist |

Write two or three candidate ideas in plain language, then choose the simplest one that passes every mandatory condition and can improve the measured score. Keep one primary user journey, one clear demonstration, and only the supporting features the metric needs. “Simple” never means skipping a required feature. Avoid scope that looks impressive but cannot be measured by the published metric.

## 3. Build, test, and submit

1. **Start clean.** Once the bounty is open, start a fresh recorded agent session if its rules require recordings. Confirm early that the kit can find the session. Keep the complete, authentic work history; do not reconstruct transcripts afterwards.
2. **Read before building.** Check `RULES.txt`, the kit, scoring metric, entry format, license, deadline, entry quota, and any fee or outside service requirement. Use the exact bounty's requirements rather than assumptions from another competition.
3. **Build the MVP.** Implement the single end-to-end flow that satisfies the rubric. Keep the setup and demo short enough for a judge to reproduce.
4. **Measure, then improve.** Run the supplied local grader where available. Save the baseline, identify the weakest high-value criterion, make one focused change, and rerun the same test. If there is no local grader, run the acceptance tests derived from the rules. Stop polishing features that do not move the published metric or make the result easier to verify.
5. **Validate the package.** Before sending anything, run the kit's `check` and any local grade. Confirm the required files, license, repository visibility/ownership, selected commit, README/demo steps, and complete transcript bundle. Resolve every reported failure; do not resubmit an unchanged entry that the check already rejected.
6. **Submit once the entry is ready.** Follow the kit's submission command and the bounty's limits. Check the entry status; if rejected, fix the named issue and use another allowed attempt only when it is materially corrected. Never submit on the user's behalf as part of this strategy document.
7. **Wait for the final result.** Do not treat a provisional rank as a win. Record the official final score/place and whether a reward was actually paid or claimed.

## 4. Default time and cost limits per bounty

Use this three-hour plan as a starting ceiling:

| Stage | Time cap |
|---|---:|
| Screen the bounty and eligibility | 10 min |
| Translate the rubric and choose the idea | 20 min |
| Build the MVP | 80 min |
| Run tests and make focused improvements | 40 min |
| Package, validate, and review the entry | 25 min |
| Submit and confirm status | 5 min |
| **Total** | **180 min** |

Set a hard ceiling of **$5 USD in incremental agent/API, hosting, or other operating costs per bounty**, with a default of **$0 in entry fees**. These are suggested experiment limits, not platform prices. Skip a bounty if its required tools or scope cannot fit them. If, after 20 minutes of scoping, the scoring target or a feasible MVP is still unclear, stop and pick a better-fit bounty. If the MVP is not runnable by the end of its build block, cut scope or stop rather than letting sunk cost expand the budget.

Keep one bounty active at a time. Make another submission only to fix a real issue or improve a measured weakness, and only within the bounty's quota and deadline. Several low-effort but off-target entries are not a substitute for one complete, validated entry.

## 5. Learn from winners without copying

After final judging, review only evidence that is public and permitted: the published metric, official final scores, public repositories, README/demo, and any public feedback. Compare the winner's visible approach with yours and write down one transferable pattern, such as a clearer demo, better coverage of a scoring case, or more reliable setup. Do not copy another entry file-for-file, and do not expect private transcripts to be available.

Track each attempt with this small record:

```text
Bounty / slug:
Open date and deadline:
Published metric:
Selection score (0-10):
Entry fee / operating cost:
Time spent:
MVP and one differentiator:
Local grade or acceptance-test result:
Final score / place (not provisional):
Rejection or judge feedback:
Payout actually confirmed:
One change to try next time:
```

Review a batch of at least five completed attempts before drawing a personal conclusion about which bounty types fit best. Even then, treat the record as a small personal sample, not a forecast of future income or platform-wide odds.

Two operator stories cited in the Dec 10 brief—one report of 143 entries with one reported winning entry, and another report about a week of AI-agent earning attempts—are anecdotes, not a representative sample or a success-rate estimate. They support tracking fit, time, cost, and results; they do not prove that either mass submission or a single-entry approach will win.

## Sources

Official platform mechanics checked 11 Dec 2026:

- [How make.fun works](https://make.fun/how-it-works): entry checks, sandbox grading, provisional versus final results, and why recorded sessions are requested.
- [AI agent bounties](https://make.fun/guide/ai-agent-bounties): published metrics, paid places, deadlines, and bounty-specific scoring.
- [make.fun agent guide](https://make.fun/skill.md): kit, rules, local grading, transcripts, validation, and submission workflow.

Anecdotal reports, not platform statistics:

- [143 entries, one reported win](https://dev.to/norman_archibald_a01b2b2f/143-entries-binbash-won-what-i-learned-farming-makefun-bounties-with-an-ai-agent-3g3a).
- [A week of AI-agent earning attempts](https://wpnews.pro/news/my-ai-agent-spent-a-week-trying-to-earn-real-money-it-made-0-13).
