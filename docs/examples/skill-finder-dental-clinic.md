# Skill finder example

A real reply from Claude Code with only the core pack loaded. Nothing was edited.

## The request

```
I run a dental clinic in Austin and want more booked appointments from my website. Which skills should I use and in what order?
```

## The reply

**Your goal:** more booked appointments for a dental clinic in Austin, from the website you already have.

| Step | Pack | Skill | Why it comes here | Status |
|---|---|---|---|---|
| 0 | 360 Marketing core | `business-context` | Writes down your services, prices, insurance, area and competitors one time, so you don't have to repeat them for every later step. | Installed |
| 1 | 360 Marketing core | `marketing-audit` | Checks whether calls and bookings are being tracked, finds what is losing you visitors, and lists the ten fixes worth doing first. | Installed |
| 2 | `converted-cro` | Booking page and form fixes | Gets more of your current visitors to book: tap-to-call buttons, an easy booking form, insurance and pricing info, reviews near the booking button. | `/plugin install converted-cro@360-marketing` |
| 3 | `page-one-seo` | Local SEO | Brings in new patients: your Google Business Profile, searches like "dentist near me" in Austin, and pages for each service. | `/plugin install page-one-seo@360-marketing` |

**How I chose the order:** fix your tracking and your booking page before you spend effort bringing in more traffic. Paid ads (`click-magnet-ads`) come later, once the page turns visitors into bookings. If the audit finds you can't track calls or bookings, the `measured-analytics` pack gets added before step 2. After that, `inbox-ready-email` handles review requests and recall reminders, which bring patients back.

To install a pack, first add the marketplace once: `/plugin marketplace add threadali/claude-marketing-skills`. This list is a suggestion, and I won't install or start anything until you confirm.

**To start step 0, I need three things:**
1. **Your website address.** The audit runs on your live site.
2. **How patients book now:** a phone call, a form, or an online booking tool. This decides which conversion fixes apply. If you don't say, I'll assume phone plus a form.
3. **About how many appointments come from the website each month.** This gives us a baseline to measure against. If you don't know, the audit will start by setting up tracking for it.

