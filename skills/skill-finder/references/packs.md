# Rank Arrow packs

Every pack is a Claude Code plugin in the `rankarrow` marketplace. Add the marketplace once, then install the packs you need.

```
/plugin marketplace add threadali/rankarrow-claude-skills
```

Each pack has a lead agent or a set of skills. After install, ask in plain words and Claude picks the skill. Run `/plugin` to see what a pack holds.

| Pack | What it covers | Install |
|---|---|---|
| `rankarrow` | Skill finder, business context file, marketing audit across channels, 90 day marketing plan, weekly review, marketing lead agent | `/plugin install rankarrow@rankarrow` |
| `page-one-seo` | Site audits, technical SEO, keyword research, topical maps, content briefs, article writing, schema, local SEO, link building, SEO reporting | `/plugin install page-one-seo@rankarrow` |
| `answerable-aeo` | Answer engine optimization, AI search visibility, answer blocks, entity building, citation tracking for ChatGPT, Perplexity and Google AI | `/plugin install answerable-aeo@rankarrow` |
| `click-magnet-ads` | Google Ads and Meta Ads audits, campaign structure, ad copy, creative, tracking, reporting | `/plugin install click-magnet-ads@rankarrow` |
| `converted-cro` | Landing pages, A/B tests, trust signals, forms, checkout fixes | `/plugin install converted-cro@rankarrow` |
| `human-touch-copywriting` | Brand voice, messaging, landing page copy, removing AI tells from drafts | `/plugin install human-touch-copywriting@rankarrow` |
| `inbox-ready-email` | Deliverability, SPF, DKIM and DMARC, lifecycle flows, newsletters, segmentation | `/plugin install inbox-ready-email@rankarrow` |
| `feed-worthy-social` | Posts for LinkedIn, X, Facebook and Reddit that sound human | `/plugin install feed-worthy-social@rankarrow` |
| `scroll-stopper-video` | Short video scripts, storyboards, animated explainers, captions, YouTube SEO | `/plugin install scroll-stopper-video@rankarrow` |
| `press-worthy-pr` | Story angles, journalist outreach, link earning campaigns | `/plugin install press-worthy-pr@rankarrow` |
| `measured-analytics` | GA4, tag setup, UTM rules, conversion tracking, dashboards | `/plugin install measured-analytics@rankarrow` |
| `pipeline-full-sales` | Prospecting, outreach, discovery calls, proposals | `/plugin install pipeline-full-sales@rankarrow` |
| `seo-agency-autopilot` | Client intake, proposals, onboarding, delivery pipelines, client reporting | `/plugin install seo-agency-autopilot@rankarrow` |
| `ship-it-webdev` | Planning, building, code review, testing, debugging, safe releases | `/plugin install ship-it-webdev@rankarrow` |
| `pixel-perfect-design` | UI, UX, design systems, accessibility, diagrams | `/plugin install pixel-perfect-design@rankarrow` |
| `fast-lane-performance` | Core Web Vitals, images, caching, page speed fixes | `/plugin install fast-lane-performance@rankarrow` |
| `locked-down-security` | Hardening, security headers, WordPress and app security, fixing scanner findings | `/plugin install locked-down-security@rankarrow` |

## Skills you can name without looking

These are the skills in this pack. For every other pack, name a skill only when you can see it in the session.

| Skill | Job |
|---|---|
| `skill-finder` | Pick the pack and skill for a job |
| `business-context` | Write the one context file every other skill reads |
| `marketing-audit` | Check a business across tracking, site, conversion, traffic and retention |
| `marketing-plan` | Turn a goal into a 90 day plan across channels |
| `weekly-review` | Compare the week with the plan and set at most three actions |

## Keeping packs current

```
/plugin marketplace update rankarrow
```

To remove a pack run `/plugin uninstall <pack>@rankarrow`.
