---
name: marketing-audit
description: Run a marketing audit of a business across tracking, website health, conversion, traffic channels and retention, and return the ten fixes worth doing first with evidence, effort and the pack that handles each. Use when asked for a marketing audit, a digital marketing health check, a review of a whole funnel, why leads or sales are flat, what to fix first, a second opinion on current marketing, or a first look at a new client before a proposal. For a deep check of one channel use that channel's own audit skill.
metadata:
  version: 1.0.0
---

# Marketing audit

One pass over the whole path from first visit to repeat customer. The point is to find the weakest link, because money spent downstream of a broken step is lost. The output is a short ranked list a business owner can act on this month, with a clear note of what was not checked.

**Source.** Built from the field method of Ali Sheikh ([rankarrow.com](https://rankarrow.com)), refined on real client work.

## Before you start (restate in five lines)
1. The business, its website and where it sells.
2. Business type (local service, online shop, software or B2B, publisher or creator).
3. The one action that earns money (a call, a form, an order, a booked demo).
4. Access you have. Live pages only, or also analytics, Search Console, ad accounts, the email tool.
5. Baseline numbers (visits, leads or orders, close rate). If none, say the audit has no baseline.

Read `marketing-context.md` first if it exists. If it does not, take what you can from the site and mark it "suggested".

## The method
1. **Walk the path as a customer.** Search for the business, land on the page, try to take the money action on a phone. Note every point of friction with a screenshot or a URL.
2. **Check the five areas in order.** The checks for each are in `references/checklist.md`.
   1. Measure. Can the business see what works?
   2. Foundation. Is the site reachable, safe, fast and visible to search engines and AI crawlers?
   3. Convert. Do the pages turn a visit into the money action?
   4. Attract. Which channels bring the right visitors, and which are missing?
   5. Keep. What happens after the first enquiry or sale?
3. **Mark every check.** Pass, fail or not checked. A fail carries evidence. A check you had no access for is "not checked", never a guess.
4. **Grade each fail.** Impact from 1 to 5, reach (how much of the traffic or revenue it touches) from 1 to 5, effort from 1 to 5. Priority is impact times reach divided by effort.
5. **Find the weakest area.** The earliest area in the order with a serious fail is where work starts, even if a later area looks worse.
6. **Write the deliverable.**

## Severity
| Level | Meaning | When |
|---|---|---|
| Blocker | Money or data is being lost today | This week |
| Major | Clearly caps results | This month |
| Minor | Polish | Backlog |

Always a blocker. The money action is not tracked. The main form, phone link or checkout fails on a phone. The money page is hidden from search. Ads run to a page that does not match the ad. Emails from the domain land in spam because authentication is missing.

## Rules that matter
- Ten fixes, not a hundred. A list nobody finishes helps nobody.
- Evidence or it is cut. A URL, a screenshot, a number with its date.
- Judge speed on field data from real users where it exists. Lab scores are a fallback and are labelled as lab scores.
- Never promise leads, rankings or revenue. Say what the fix makes possible.
- This is a wide check. When an area needs depth, hand it to its pack and say so.
- Suggestions stay suggestions until the person confirms them. Nothing is changed, sent or published for them.

## Hand offs
| Area with the problem | Pack |
|---|---|
| Tracking, GA4, UTM rules | `measured-analytics` |
| Speed and Core Web Vitals | `fast-lane-performance` |
| Security and headers | `locked-down-security` |
| Crawling, indexing, content, local search | `page-one-seo` |
| AI answers and citations | `answerable-aeo` |
| Landing pages, forms, checkout | `converted-cro` |
| Copy and voice | `human-touch-copywriting` |
| Google Ads and Meta Ads | `click-magnet-ads` |
| Email flows and deliverability | `inbox-ready-email` |
| Social, video, press | `feed-worthy-social`, `scroll-stopper-video`, `press-worthy-pr` |

## Output format
1. Summary in five sentences or fewer. Health in one line, the weakest area, the three biggest problems, what fixing them unlocks.
2. Area table. For each of the five areas the count of pass, fail and not checked.
3. The ten fixes, best priority first. Fix, evidence, area, severity, impact, reach, effort, pack that handles it.
4. What was not checked and what access would close the gap.
5. The "Limits" line, always last. Access level, whether pages were checked on a phone, and the date of the data.
