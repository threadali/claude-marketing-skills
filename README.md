# Rank Arrow · Claude Skills and Agents for Marketing, SEO and Web

Claude skills and agents for marketing, SEO, ads, content and web work, in one Claude Code plugin marketplace. Add it once, install the packs you need and ask Claude in plain words. It is for business owners, marketers, agencies and developers who want Claude to work the way a good agency does.

[![License MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code plugin marketplace](https://img.shields.io/badge/Claude%20Code-plugin%20marketplace-orange.svg)](#install-in-60-seconds)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-SKILL.md-green.svg)](#what-you-get)

## Install in 60 seconds

In Claude Code run

```
/plugin marketplace add threadali/rankarrow-claude-skills
/plugin install rankarrow@rankarrow
```

Then just ask. "Which skill do I need to get more leads", "Run a marketing audit of example.com" or "Build a 90 day marketing plan for my clinic". Claude picks the right skill by itself.

Every other pack installs from the same marketplace. For the SEO pack run

```
/plugin install page-one-seo@rankarrow
```

<details>
<summary>Copy the skills by hand</summary>

Clone the repo and copy the skill folders into your Claude skills folder. This works in macOS, Linux and Git Bash on Windows.

```
git clone https://github.com/threadali/rankarrow-claude-skills
mkdir -p ~/.claude/skills
cp -r rankarrow-claude-skills/skills/* ~/.claude/skills/
```

Each skill is a plain folder with a `SKILL.md` file, so any agent that reads the Agent Skills format can use it.

</details>

<details>
<summary>Update or remove</summary>

```
/plugin marketplace update rankarrow
/plugin uninstall rankarrow@rankarrow
```

</details>

## What you get

A small core pack that gets the facts straight, finds what is broken, plans the work, points you to the right pack for each part and checks the results every week.

```mermaid
flowchart LR
  A[Business context] --> B[Marketing audit]
  B --> C[Marketing plan]
  C --> D[The right pack]
  D --> E[Weekly review]
  E --> C
```

| Skill | Ask it to |
|---|---|
| `skill-finder` | Pick the pack and the skill for a job and give the install command |
| `business-context` | Write your business, offer, customers, voice and numbers into one file every skill reads |
| `marketing-audit` | Check tracking, site health, conversion, traffic and retention and rank the ten fixes worth doing first |
| `marketing-plan` | Turn a goal into a 90 day marketing plan sized to your real budget and hours |
| `weekly-review` | See what moved this week, which work to keep or stop and the three things to do next |

| Agent | Talk to it when |
|---|---|
| `marketing-lead` | A request covers more than one channel and you want one plan and one answer |

## Every Rank Arrow pack

One marketplace, one pack for each kind of work. Install only what you need.

| Pack | What it does for you | Install |
|---|---|---|
| [Page One · Claude SEO Skills](https://github.com/threadali/page-one-seo-claude-skills) | Technical audits, keyword research, topical maps, content briefs, schema, local SEO and reporting | `/plugin install page-one-seo@rankarrow` |
| [Answerable · Claude AEO Skills](https://github.com/threadali/answerable-aeo-claude-skills) | Answer engine optimization so ChatGPT, Perplexity and Google AI name your brand | `/plugin install answerable-aeo@rankarrow` |
| [Click Magnet · Claude Ads Skills](https://github.com/threadali/click-magnet-ads-claude-skills) | Google Ads and Meta Ads audits, campaign structure, ad copy and tracking | `/plugin install click-magnet-ads@rankarrow` |
| [Converted · Claude CRO Skills](https://github.com/threadali/converted-cro-claude-skills) | Landing pages, A/B tests, forms and checkout fixes | `/plugin install converted-cro@rankarrow` |
| [Human Touch · Claude Copywriting Skills](https://github.com/threadali/human-touch-copywriting-claude-skills) | Brand voice, messaging and copy that does not read like AI | `/plugin install human-touch-copywriting@rankarrow` |
| [Inbox Ready · Claude Email Marketing Skills](https://github.com/threadali/inbox-ready-email-claude-skills) | Deliverability, lifecycle flows, newsletters and segmentation | `/plugin install inbox-ready-email@rankarrow` |
| [Feed Worthy · Claude Social Media Skills](https://github.com/threadali/feed-worthy-social-claude-skills) | LinkedIn, X, Facebook and Reddit posts that sound human | `/plugin install feed-worthy-social@rankarrow` |
| [Scroll Stopper · Claude Video Skills](https://github.com/threadali/scroll-stopper-video-claude-skills) | Short video scripts, storyboards, captions and YouTube SEO | `/plugin install scroll-stopper-video@rankarrow` |
| [Press Worthy · Claude Digital PR Skills](https://github.com/threadali/press-worthy-pr-claude-skills) | Story angles, journalist outreach and link earning campaigns | `/plugin install press-worthy-pr@rankarrow` |
| [Measured · Claude Analytics Skills](https://github.com/threadali/measured-analytics-claude-skills) | GA4, tag setup, UTM rules, conversion tracking and dashboards | `/plugin install measured-analytics@rankarrow` |
| [Pipeline Full · Claude Sales Skills](https://github.com/threadali/pipeline-full-sales-claude-skills) | Prospecting, outreach, discovery calls and proposals | `/plugin install pipeline-full-sales@rankarrow` |
| [SEO Agency Autopilot · Automate Your SEO Agency](https://github.com/threadali/seo-agency-autopilot-claude-skills) | Client intake, onboarding, delivery pipelines and client reporting | `/plugin install seo-agency-autopilot@rankarrow` |
| [Ship It · Claude Web Dev Skills](https://github.com/threadali/ship-it-webdev-claude-skills) | Planning, building, code review, testing, debugging and safe releases | `/plugin install ship-it-webdev@rankarrow` |
| [Pixel Perfect · Claude Design Skills](https://github.com/threadali/pixel-perfect-design-claude-skills) | UI, UX, design systems, accessibility and diagrams | `/plugin install pixel-perfect-design@rankarrow` |
| [Fast Lane · Claude Web Performance Skills](https://github.com/threadali/fast-lane-performance-claude-skills) | Core Web Vitals, images, caching and page speed fixes | `/plugin install fast-lane-performance@rankarrow` |
| [Locked Down · Claude Security Skills](https://github.com/threadali/locked-down-security-claude-skills) | Hardening, security headers, WordPress and app security | `/plugin install locked-down-security@rankarrow` |

## A worked example

I asked Claude Code this with only the core pack installed.

```
I run a dental clinic in Austin and want more booked appointments from my website.
Which skills should I use and in what order?
```

The `skill-finder` skill loaded and came back with this plan.

| Step | Pack | Skill | Why it comes here | Status |
|---|---|---|---|---|
| 0 | Rank Arrow core | `business-context` | Writes down your services, prices, insurance, area and competitors one time, so you don't have to repeat them for every later step. | Installed |
| 1 | Rank Arrow core | `marketing-audit` | Checks whether calls and bookings are being tracked, finds what is losing you visitors, and lists the ten fixes worth doing first. | Installed |
| 2 | `converted-cro` | Booking page and form fixes | Gets more of your current visitors to book: tap-to-call buttons, an easy booking form, insurance and pricing info, reviews near the booking button. | `/plugin install converted-cro@rankarrow` |
| 3 | `page-one-seo` | Local SEO | Brings in new patients: your Google Business Profile, searches like "dentist near me" in Austin, and pages for each service. | `/plugin install page-one-seo@rankarrow` |

It also said why paid ads wait until the booking page works, and asked for three things before starting. The whole reply, unedited, is in [docs/examples/skill-finder-dental-clinic.md](docs/examples/skill-finder-dental-clinic.md).

## How it behaves

Every skill restates your brief, works from your data and marks anything it could not check as not checked instead of guessing. Suggestions stay suggestions until you confirm them. Nothing is published, posted, bought or sent for you, and no skill promises rankings, leads or revenue.

## Questions people ask

### What are Claude skills?

A skill is a folder with a `SKILL.md` file that teaches Claude how to do one job well. Claude reads the short description of every installed skill and loads the full instructions only when your request matches, so an installed skill takes very little room in the conversation until it is needed.

### How do I install Claude skills in Claude Code?

Add a marketplace with `/plugin marketplace add`, then install a plugin from it with `/plugin install`. The two lines at the top of this page do that for this repo. You can also copy a skill folder into `~/.claude/skills` by hand.

### What is the difference between a skill, a plugin and a marketplace?

A skill does one job. A plugin is a pack of skills and agents that install together. A marketplace is a list of plugins you can install from. This repo is a marketplace that lists every Rank Arrow pack, and it is also a small plugin of its own.

### Do I have to install every pack?

No. Start with the core pack and ask the skill finder what your job needs. It names the pack and gives you the install line.

### Do these skills work outside Claude Code?

The skills are plain Markdown in the open Agent Skills format, so tools that read `SKILL.md` folders can use them. The plugin commands on this page are for Claude Code. The agents need Claude Code.

### Are the skills free?

Yes. Everything here is under the MIT licence. You only need your own Claude plan.

### Do the skills need paid SEO or marketing tools?

No. They work from live pages and whatever data you already have, such as Search Console, analytics or an ads export. With less data you get a narrower answer and a clear list of what was not checked.

## Why I built this

I run an SEO and marketing agency. These are the methods my team uses on client accounts every week. I wanted Claude to follow the same order of work and the same checks, so what comes back is something you can act on.

## Contributing

Ideas and fixes are welcome as issues or pull requests. Please follow the [Contributor Covenant](https://www.contributor-covenant.org/). Report security problems privately through GitHub security advisories. To check the repo before a pull request run `python scripts/validate.py`.

## Credits

Made by Ali Sheikh. [Rank Arrow](https://rankarrow.com) · [LinkedIn](https://www.linkedin.com/in/thread-ali/) · [YouTube](https://www.youtube.com/@AliSheikhSEO) · [Facebook](https://www.facebook.com/AliSheikhSEO/)

**License** [MIT](LICENSE)
