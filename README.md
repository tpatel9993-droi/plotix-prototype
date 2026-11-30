# BhuRakshak Odisha (ଭୂରକ୍ଷକ) – Land mutation alerts

**SOA TechXpress 2026 · TX-LAW-02 · Law**
*Land Mutation Surveillance and Pre-Dispute Alert System for Odisha's Rural Property Holders*

**Live demo:** _add the GitHub Pages link here_  
**Repo:** _add the GitHub repo link here_

![BhuRakshak command center](screenshots/03-nightly-sync.jpg)

## The problem
In rural Odisha, land records can be changed (a *mutation*) without the recorded owner ever finding out. Landowners get no alert when their record in Bhulekh changes. By the time a farmer learns of a fraudulent mutation, often years later during a loan, a sale or a field visit, a costly court case is the only way back.

- About **two in three civil cases** in India are about land and property (DAKSH).
- More than **83%** of Odisha's people live in rural areas (Census 2011).
- **93%** of Odisha's 48.7 lakh farm holdings are small or marginal (Agriculture Census 2015-16).

## What BhuRakshak does
1. **Register a plot**: the owner, a family member or a CSC / PACS / Gram Panchayat volunteer adds the Khata and Plot numbers from the ROR (Khatiyan) and any phone number.
2. **Watch every night**: the Record of Rights and new mutation cases for every watched plot are compared with the previous day's copy. Watching **pending mutation cases**, not only final records, means the owner hears about it **before an order is passed**.
3. **Score the change** with explainable rules, each shown with its points:
   | Rule | Points |
   |---|---|
   | No registered deed number in the mutation | +35 |
   | Applicant is not a recorded co-sharer or heir | +15 |
   | Land class (kisam) changed | +15 |
   | Recorded owner is 70+ or lives away | +10 |
   | Area reduced or plot split | +10 |
   | Another change on the same Khata in 90 days | +10 |
   | Case filed and listed within 7 days | +10 |
   | Owner's phone not on the notice | +5 |
   | Succession with death certificate, all heirs agree | −25 |
   | Registered sale deed found and matches | −25 |

   Base 15 for any change. **High ≥ 60 · Medium 35–59 · Low < 35.**
4. **Call in Odia**: an IVR voice call any phone can take, plus an SMS. *Press 1 if you know about it, 2 to object, 9 to hear again.*
5. **Object in time**: a filled objection draft to the Tahasildar, a countdown to the end of the notice period, the documents to carry, and a request button for free legal aid (DLSA, helpline **15100**).

BhuRakshak is **decision support**: the Tahasildar decides every case, every score shows its reasons, and genuine changes (inheritance with documents, registered sales) score low.

## Screens
| | |
|---|---|
| ![Overview](screenshots/01-overview.jpg) **Overview**: the problem, how it works, who it's for | ![Command center](screenshots/02-command-center.jpg) **Command center**: flagged plots on a map of Khordha's tahasils, record diff, risk reasons |
| ![Alert list](screenshots/04-alert-list.jpg) **Alert list**: ranked by risk, notice deadline, status | ![Landowner](screenshots/05-landowner.jpg) **Landowner**: my plots, alert card, register a new plot |
| ![Odia IVR](screenshots/06-odia-ivr-call.jpg) **Odia IVR call**: script with English meaning, keypad 1 / 2 / 9, SMS | ![Objection](screenshots/07-objection.jpg) **Objection**: draft petition, deadline, documents, legal aid, timeline |
| ![Insights](screenshots/08-insights.jpg) **Insights**: why changes were flagged, by tahasil, repeat applicants, today vs BhuRakshak | ![Mobile](screenshots/09-landowner-mobile.jpg) **Works on a phone** |

## Try it
1. **Command center** → press **▶ Run tonight's record sync**: three new changes appear, including a second transfer on the same Pahala plot by the same company (risk 90).
2. Click any row or map pin to see what changed, the applicant, and why it scored that way.
3. **Call owner in Odia** → **Place the alert call** → press **2** on the keypad. The case becomes *Owner objected*.
4. **Objection** → the draft is filled in for that plot; **Mark as submitted** moves the timeline on.
5. **Landowner** → register another plot; the first plot shows the live alert.

URL shortcuts: `#center`, `#owner`, `#ivr`, `#objection`, `#insights`.

## Tech
Single-file web app (`index.html`): HTML, CSS and plain JavaScript, **no libraries, no build step, works offline**. The map is a hand-drawn SVG schematic of Khordha district's tahasils (not to scale).

Planned production stack: Next.js PWA for the command center, Supabase (PostgreSQL, Auth) for watched plots and alerts, a nightly job that reads Bhulekh RoR and mutation case data (with the Revenue & Disaster Management Department's permission, or through officials' access), Exotel / Twilio IVR with recorded Odia prompts, SMS gateway (DLT-registered templates), and DLSA referral by API or email.

## Not built yet (planned)
Live Bhulekh connection, real IVR and SMS sending, login for officials, e-filing of objections, hearing-date tracking from the Tahasil, and a review of the Odia script by a native speaker.

## Team Plotix (ITER, SOA)
Tirth Patel (Leader) · Anushka (Presenter) · _add other members_

*All plots, owners, applicants and changes in the demo are simulated. Notice periods shown are demo values; the real period follows the mutation notice issued by the Tahasil. Odia text is a draft for review.*
