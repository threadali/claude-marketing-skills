---
name: business-context
description: Build or update one marketing context file that every other skill reads, so the business, offer, customers, competitors, voice, numbers and limits are written down once. Use when starting work for a new business, client or product, when asked to set up context, a client profile, a brand brief or an ideal customer profile, when a skill keeps asking the same background questions, or when the offer, pricing, audience or goals have changed and the file needs an update.
metadata:
  version: 1.0.0
---

# Business context

Most weak marketing output comes from missing facts, and most wasted time comes from giving the same facts again in every chat. This skill writes them once into `marketing-context.md` at the project root. Audits, plans, briefs, ads and emails then start from the same confirmed picture.

**Source.** Built from the field method of Ali Sheikh ([rankarrow.com](https://rankarrow.com)), refined on real client work.

## Before you start (restate in five lines)
1. The business and its website, if it has one.
2. Whether this is a new file or an update to an existing one.
3. Sources you can read (the site, a pitch deck, past briefs, reviews, call notes).
4. Who will confirm the facts.
5. What the file will be used for first (an audit, a plan, ads, content).

## The method
1. **Read before you ask.** Pull what you can from the site and the files in the project. The home page, service or product pages, the about page, pricing, reviews and any brief already written.
2. **Fill the template with suggestions.** Use `references/template.md`. Every line you fill is marked "suggested" with its source next to it. A line you cannot fill says "not known".
3. **Ask for the gaps in one batch.** At most seven questions, plain words, most important first. Skip anything the sources already answered.
4. **Get it confirmed.** Show the draft. The person changes or approves each section. Only then does a line change from "suggested" to "confirmed".
5. **Write the file.** Save `marketing-context.md` with the confirmation date at the top.
6. **Update, never restart.** On a later run, change only the sections that moved and add a dated line to the change log at the bottom.

## What goes in the file
| Section | What it holds |
|---|---|
| Business | What it sells, where, since when, how it makes money |
| Offer | Products or services, prices or price range, what makes someone choose it |
| Customers | Who buys, the problem in their words, what stops them buying |
| Competitors | Three to five named alternatives and how the business differs from each |
| Proof | Reviews, numbers, case results, awards, each with its source |
| Voice | Two or three real samples, words to use, words to avoid |
| Channels today | What is live, what works, what was tried and dropped |
| Goals and numbers | The baseline, the target and the date |
| Limits | Budget, hours each week, approvals needed, anything ruled out |
| Not known yet | Open facts and who can answer them |

## Rules that matter
- A fact needs a source. The site, a document, or the person saying it. Never fill a gap with a guess that reads like a fact.
- Numbers are labelled "given" or "assumed". An assumed number never becomes a target.
- Customer wording is copied as said, in quotes, from reviews or calls. It is the most useful part of the file.
- Keep the file short enough to read in three minutes. Detail belongs in linked documents.
- No passwords, keys, personal data of customers or private financials go in the file.
- Other skills read this file but only this skill changes it.

## Output format
1. The file `marketing-context.md`, following the template.
2. A short note listing what is confirmed, what is still suggested and what is not known.
3. The next skill that makes sense, usually `marketing-audit` or `marketing-plan`.
