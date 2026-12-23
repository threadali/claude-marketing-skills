---
name: weekly-review
description: Run a short weekly marketing review that compares this week with the plan, explains what moved, applies the stop rules and sets at most three actions for next week. Use when asked for a weekly marketing review, a marketing check in, a Monday report, how marketing is going, what changed this week or this month, whether to keep or stop a campaign, or what to do next week. For a first look at a business use marketing-audit, and for a new 90 day plan use marketing-plan.
metadata:
  version: 1.0.0
---

# Weekly review

A plan only pays off when someone checks it. This skill takes the week's numbers, holds them against the plan and ends with a short list of decisions. It should take the person ten minutes to read and act on.

**Source.** Built from the field method of Ali Sheikh ([rankarrow.com](https://rankarrow.com)), refined on real client work.

## Before you start (restate in five lines)
1. The business and the goal, as a number and a date.
2. The dates under review and the dates you compare them with.
3. The moves that should be running, from the plan.
4. The numbers you were given and where each came from.
5. What changed outside marketing (prices, stock, holidays, staff, a site release).

Read `marketing-context.md`, the current marketing plan and the last review if they are in the project. With no plan, review against the goal and say that no plan was found. With no numbers, ask for the smallest useful set, which is spend, visits, leads or orders, and sales for the last five weeks.

## The method
1. **Check the data first.** Confirm that tracking still works before you explain any drop. A number that falls to zero, doubles overnight or disagrees with the real count of leads is a tracking question until shown otherwise.
2. **Compare full weeks.** Use Monday to Sunday or the business's own week. Set the week beside the one before it and beside the average of the four weeks before it. For a seasonal business add the same week last year when it exists.
3. **Fill the scorecard.** One row for each step from spend to sale, using the format below.
4. **Separate signal from noise.** Give the count next to every percentage. With fewer than about 30 leads or orders in a week, read the four week trend and do not act on one week alone.
5. **Explain the biggest moves.** Take the two or three largest changes. Name the likely cause, the evidence for it and how sure you are. Write "cause not known" when the evidence is thin.
6. **Judge every running move.** Hold it against the early sign and the stop rule in the plan, then give one verdict from the table below.
7. **Set next week.** At most three actions, each with an owner, a day and the number it should change. Carry over unfinished actions first. An action carried over twice is done now, made smaller or dropped.

## Verdicts
| Verdict | When it fits | What happens |
|---|---|---|
| Keep | The early sign is there and cost is inside the plan | Leave it alone |
| Fix | The work is live but one clear step is failing | One change, checked next week |
| Wait | Too early or too little data | Write the date it will be judged |
| Stop | The stop rule has been met | Propose the stop and where the hours or money go |
| Not started | The work never went live | Name what blocks it |

## Scorecard
| Step | This week | Last week | Four week average | Plan | Source |
|---|---|---|---|---|---|
| Spend | | | | | |
| Visits | | | | | |
| Leads or orders | | | | | |
| Cost per lead or order | | | | | |
| Sales closed | | | | | |

Add a row only when it leads to a decision. An empty cell says "not known".

## Rules that matter
- Do the maths from the raw counts. Average cost is total spend divided by total leads, never the average of daily averages.
- Sales lag behind leads. Say how long a lead usually takes to close before judging this week's leads on this week's sales.
- Two platforms can claim the same sale. Do not add up conversions from different ad platforms. Use the business's own count of leads or orders as the total.
- A result after a change is not proof that the change caused it. Say what else happened that week.
- Bad news goes in the first three lines.
- Never fill a gap with an estimate that reads like a fact.
- Pausing, spending more and publishing are proposals. The person confirms each one.

## Hand offs
| What the review finds | Where it goes |
|---|---|
| Tracking looks broken | `measured-analytics` |
| Search visits are slipping | `page-one-seo` |
| Ad cost is rising | `click-magnet-ads` |
| Visits hold but leads fall | `converted-cro` |
| Leads hold but sales fall | `pipeline-full-sales` |
| Several steps are failing at once | `marketing-audit` in this pack |
| Two stop rules are met or the goal has changed | `marketing-plan` in this pack |

## Output format
1. The answer in three lines. On track or not, the biggest change, the one decision needed.
2. The scorecard.
3. What moved and why. Two or three items with evidence and how sure you are.
4. Running moves, each with its verdict.
5. Next week. At most three actions with owner, day and the number each should change.
6. What was not known, and who can answer it.

Offer to save the review as `reviews/YYYY-MM-DD.md` in the person's project so the next one can check whether the actions were done.
