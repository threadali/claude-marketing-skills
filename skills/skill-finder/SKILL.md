---
name: skill-finder
description: Find the right 360 Marketing skill, agent or pack for a job and give the exact install command. Use when asked which skill to use, what skills are available, what to install, where to start with marketing, SEO, ads, content or a website, or when a goal is described without naming a skill, such as "I need more leads", "help me grow my site", "what can you do for my business" or "which Claude skill does this". Also use when one request covers several areas and needs an order of work.
metadata:
  version: 1.0.0
---

# Skill finder

The 360 Marketing marketplace holds one pack per kind of work. This skill reads what the person wants, picks the pack and the skill that do it, and puts the steps in the order that pays off first. It answers in under a minute so the real work can start.

**Source.** Built from the field method of Ali Sheikh ([rankarrow.com](https://rankarrow.com)), refined on real client work.

## Before you start (three lines)
1. The outcome the person wants, in their words (more calls, more sales, a faster site, a client report).
2. What exists today (a site, an ad account, a list, nothing yet).
3. Whether a `marketing-context.md` file is in the project. Read it if it is there.

Fill a gap with a sensible default and say which default you took. Ask only when the outcome itself is unclear.

## The method
1. **Name the outcome in one line.** "More booked calls for a dental clinic in Austin" beats "marketing help".
2. **Match it to a pack.** Use the table below.
3. **Pick at most three steps.** One step when the job is a single clear task. Up to three, in order, when it spans packs.
4. **Check what is installed.** A skill or agent you can see in this session is installed. For anything else give the install command shown under the table below.
5. **Answer in the output format, then offer to start step one.**

## Quick match
| The person wants | Pack |
|---|---|
| Rank higher on Google, an SEO audit, keywords, content briefs, local SEO | `page-one-seo` |
| To be named by ChatGPT, Perplexity or Google AI answers | `answerable-aeo` |
| Google Ads or Meta Ads that pay back | `click-magnet-ads` |
| More enquiries or sales from the visitors they already get | `converted-cro` |
| Copy that sounds like a person, a brand voice | `human-touch-copywriting` |
| Emails that reach the inbox, flows and newsletters | `inbox-ready-email` |
| Posts for LinkedIn, X, Facebook or Reddit | `feed-worthy-social` |
| Short videos, scripts, storyboards, YouTube | `scroll-stopper-video` |
| Press coverage and earned links | `press-worthy-pr` |
| Tracking, GA4, UTM rules, dashboards | `measured-analytics` |
| Prospects, outreach, discovery calls, proposals | `pipeline-full-sales` |
| To run an agency with less manual work | `seo-agency-autopilot` |
| To build, test, debug or release a site or app | `ship-it-webdev` |
| An interface that looks hand made, UX, accessibility | `pixel-perfect-design` |
| A faster site, Core Web Vitals | `fast-lane-performance` |
| A hardened site or app, scanner findings fixed | `locked-down-security` |
| A plan or a check across all of the above | this pack, `marketing-plan` or `marketing-audit` |
| To know how marketing went this week and what to do next | this pack, `weekly-review` |

Every pack installs the same way. Add the marketplace once with `/plugin marketplace add threadali/claude-marketing-skills`, then run `/plugin install` followed by the pack name and `@360-marketing`, for example `/plugin install page-one-seo@360-marketing`. This table is enough to answer. Open `references/packs.md` only when the person asks what a pack covers in detail.

## Order when a job spans packs
1. Measure. Nothing else can be judged without tracking.
2. Fix what blocks. A site that is slow, unsafe or hidden from search wastes every visit.
3. Convert. Make the page and the offer work for the visitors already arriving.
4. Attract. Search, AI answers, social, press, then paid traffic.
5. Keep. Email, reviews and repeat business.

Paid traffic comes after tracking and the landing page work, never before.

## Rules that matter
- Never invent a skill name. Name a skill only if you can see it in this session or it is listed in `references/packs.md`. Otherwise name the pack and what it covers.
- The pick is a suggestion. The person confirms before anything is installed or started.
- Do not send the person to a pack for a job a skill in this session already does.
- If the job needs facts about the business and no context file exists, suggest `business-context` as step zero.
- If nothing fits, say so plainly and do the job without a skill.

## Output format
1. The outcome in one line.
2. A table with step, pack, skill or agent, why it comes at this point, and "installed" or the install command.
3. One line on what you need from the person to start step one.
