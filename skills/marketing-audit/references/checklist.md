# Marketing audit checklist

Mark each check pass, fail or not checked. A fail needs evidence. Most checks work from live pages alone. The ones that need account access say so.

## 1. Measure
| Check | How to check | Needs access |
|---|---|---|
| An analytics tag loads on every page type | View source or the network panel on the home page, a money page and a blog post | No |
| The money action is tracked as a conversion | Submit a test form or click the phone link and look for the event | Analytics |
| Leads have one home | Ask where form fills, calls and chats end up | Owner |
| Campaign links carry UTM tags with one naming rule | Open recent emails, ads and social posts | No |
| Search Console is verified for the live domain | Ask or check the property list | Search Console |
| The consent banner and the tags agree | Decline cookies and see what still fires | No |
| Calls are counted | Look for call tracking or a click event on phone links | Analytics |

## 2. Foundation
| Check | How to check | Needs access |
|---|---|---|
| Every page loads over HTTPS and http redirects to it | Request the http version of three URLs | No |
| One version of the domain answers, the rest redirect | Try with and without www | No |
| robots.txt does not block money pages | Read `/robots.txt` | No |
| An XML sitemap exists and lists pages that should rank | Read `/sitemap.xml` or the path named in robots.txt | No |
| No money page carries noindex or a canonical to another page | View source of each money page | No |
| Field speed passes. Largest Contentful Paint at 2.5 seconds or less, Interaction to Next Paint at 200 milliseconds or less, Cumulative Layout Shift at 0.1 or less, at the 75th percentile | Public field data for the origin, lab test as a fallback | No |
| The site is usable on a phone | Load money pages at 390 pixels wide | No |
| Links on money pages do not lead to errors | Click through the main navigation and page links | No |
| The platform, theme and plugins are current | Ask, or read the version if it is public | Owner |
| Basic security headers are present | Read the response headers for HSTS and content type options | No |
| AI crawlers are not blocked by accident | Read robots.txt for rules against known AI user agents | No |

## 3. Convert
| Check | How to check | Needs access |
|---|---|---|
| The headline says what is sold, for whom and where | Read the first screen of each money page | No |
| One main action is visible without scrolling | Phone and desktop | No |
| Proof sits near the action | Reviews, numbers, client logos, photos of real work | No |
| The form asks only for what the first reply needs | Count the fields | No |
| The phone number is tappable and the same everywhere | Tap it on a phone, compare header, footer and contact page | No |
| Price or a clear next step is shown | Read the page as a buyer | No |
| The page matches the ad or search that leads to it | Compare ad text or query with the headline | Ads for paid |
| The thank you step confirms and says what happens next | Submit a test enquiry | No |
| Enquiries get a reply within a working day | Ask, or time the reply to the test enquiry | Owner |

## 4. Attract
| Check | How to check | Needs access |
|---|---|---|
| Each service or product has its own page | Compare the offer list with the site | No |
| Titles and main headings are unique and say what the page is about | Read the titles of the main pages | No |
| A search for the brand name shows the right site and profile | Search it | No |
| The Google Business Profile is claimed, complete and has recent reviews (local businesses) | View the public profile | No |
| AI assistants describe the business correctly | Ask two assistants what the business is and who is best for its service in its area | No |
| Organic search brings visits to money pages, not only the blog | Landing page report | Search Console |
| Paid search terms match what is sold | Search terms report | Ads |
| Paid conversions are counted once and correctly | Compare ad platform conversions with real leads | Ads |
| Social profiles use the same name, link and description | Open each profile | No |
| Real sites mention or link to the business | Search for the brand name excluding its own domain | No |

## 5. Keep
| Check | How to check | Needs access |
|---|---|---|
| An email list exists and people agreed to join it | Ask, and look for a sign up form | Owner |
| The sending domain has SPF, DKIM and DMARC | Look up the DNS records | No |
| A new enquiry or buyer gets a follow up | Submit a test enquiry and wait | No |
| Customers are asked for a review | Ask about the process | Owner |
| Reviews get a reply | Read the public reviews | No |
| There is a reason to come back | A reminder, a repeat offer, a newsletter | Owner |
| Happy customers are asked to refer | Ask about the process | Owner |
