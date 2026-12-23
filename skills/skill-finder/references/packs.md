# 360 Marketing packs

Every pack is a Claude Code plugin in the `360-marketing` marketplace. Add the marketplace once, then install the packs you need.

```
/plugin marketplace add threadali/claude-marketing-skills
```

Each pack has a lead agent or a set of skills. After install, ask in plain words and Claude picks the skill. Run `/plugin` to see what a pack holds.

| Pack | What it covers | Install |
|---|---|---|
| `360-marketing` | Skill finder, business context file, marketing audit across channels, 90 day marketing plan, weekly review, marketing lead agent | `/plugin install 360-marketing@360-marketing` |
| `page-one-seo` | Site audits, technical SEO, keyword research, topical maps, content briefs, article writing, schema, local SEO, link building, SEO reporting | `/plugin install page-one-seo@360-marketing` |
| `answerable-aeo` | Answer engine optimization, AI search visibility, answer blocks, entity building, citation tracking for ChatGPT, Perplexity and Google AI | `/plugin install answerable-aeo@360-marketing` |
| `click-magnet-ads` | Google Ads and Meta Ads audits, campaign structure, ad copy, creative, tracking, reporting | `/plugin install click-magnet-ads@360-marketing` |
| `converted-cro` | Landing pages, A/B tests, trust signals, forms, checkout fixes | `/plugin install converted-cro@360-marketing` |
| `human-touch-copywriting` | Brand voice, messaging, landing page copy, removing AI tells from drafts | `/plugin install human-touch-copywriting@360-marketing` |
| `inbox-ready-email` | Deliverability, SPF, DKIM and DMARC, lifecycle flows, newsletters, segmentation | `/plugin install inbox-ready-email@360-marketing` |
| `feed-worthy-social` | Posts for LinkedIn, X, Facebook and Reddit that sound human | `/plugin install feed-worthy-social@360-marketing` |
| `scroll-stopper-video` | Short video scripts, storyboards, animated explainers, captions, YouTube SEO | `/plugin install scroll-stopper-video@360-marketing` |
| `press-worthy-pr` | Story angles, journalist outreach, link earning campaigns | `/plugin install press-worthy-pr@360-marketing` |
| `measured-analytics` | GA4, tag setup, UTM rules, conversion tracking, dashboards | `/plugin install measured-analytics@360-marketing` |
| `pipeline-full-sales` | Prospecting, outreach, discovery calls, proposals | `/plugin install pipeline-full-sales@360-marketing` |
| `seo-agency-autopilot` | Client intake, proposals, onboarding, delivery pipelines, client reporting | `/plugin install seo-agency-autopilot@360-marketing` |
| `ship-it-webdev` | Planning, building, code review, testing, debugging, safe releases | `/plugin install ship-it-webdev@360-marketing` |
| `pixel-perfect-design` | UI, UX, design systems, accessibility, diagrams | `/plugin install pixel-perfect-design@360-marketing` |
| `fast-lane-performance` | Core Web Vitals, images, caching, page speed fixes | `/plugin install fast-lane-performance@360-marketing` |
| `locked-down-security` | Hardening, security headers, WordPress and app security, fixing scanner findings | `/plugin install locked-down-security@360-marketing` |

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
/plugin marketplace update 360-marketing
```

To remove a pack run `/plugin uninstall <pack>@360-marketing`.
