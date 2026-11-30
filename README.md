# BhuRakshak Odisha – Land Mutation Surveillance & Pre-Dispute Alert System

**SOA TechXpress 2026 · TX-LAW-02 · Law**
*Land Mutation Surveillance and Pre-Dispute Alert System for Odisha's Rural Property Holders*

**Live demo:** _https://tpatel9993-droi.github.io/plotix-prototype/_  
**Repo:** _https://github.com/tpatel9993-droi/plotix-prototype_
**Youtube Explainer Video!:** _https://youtu.be/oTSyn-bAx8Y_

![BhuRakshak dashboard](/01-dashboard.jpg)

## The problem
Land mutation fraud and unauthorised changes to land records are among the most common causes of civil disputes in rural Odisha. Registered landowners (raiyats) get **no alert** when their record in Bhulekh is changed. By the time a farmer finds out about a fraudulent mutation, a costly court case is usually the only way back, and reversing it is slow and hard without a lawyer.

- About **two in three civil cases** in India are about land and property (DAKSH).
- More than **83%** of Odisha's people live in rural areas (Census 2011).
- **93%** of Odisha's 48.7 lakh farm holdings are small or marginal (Agriculture Census 2015-16).

## What BhuRakshak does
1. **Intercept** – every new mutation filing at the Sub-Registrar / Revenue Inspector stage is checked against the landholder's verified Record of Rights (RoR), anchored with a SHA-256 hash.
2. **Audit with GIS + rules** – a Bhu-Naksha style cadastral viewer shows the plot, its neighbours and the disputed area; a risk index (0–100) is built from anomaly signals such as:
   - Aadhaar e-sign / OTP absent or mismatched
   - Same-day Power of Attorney or after-hours registration
   - Circle-rate undervaluation against the IGR benchmark
   - Boundary or polygon overlap with a neighbouring plot
   - Living owner shown as deceased (fake heirship)
   - Transfer of Scheduled Tribe land without permission (OSATIP)
3. **Odia IVR alert** – the raiyat gets a voice call and SMS in Odia on any phone. **Key 1 freezes** the mutation, **Key 2 approves** a genuine transaction, **Key 9 repeats** the message.
4. **Stay and object** – pressing 1 puts the case on hold for the objection window with a live countdown, and the **objection petition drafter** builds a petition to the Tahasildar in **English or Odia**, ready to download, copy or print.

## Screens
| | |
|---|---|
| ![IVR and stay](/02-ivr-alert-and-stay.jpg) **RoR guard + Odia IVR**: intercepted case, phone IVR with keys 1/2/9, stay countdown | ![GIS](/03-gis-risk-audit.jpg) **Bhu-Naksha GIS & risk audit**: cadastral map, disputed area, anomaly scoring |
| ![Petition](/04-stay-petition.jpg) **Objection / stay petition** in English or Odia | ![RoR](/05-record-of-rights.jpg) **Record of Rights (Khatiyan)** view with hash |
| ![Register](/06-citizen-registration.jpg) **Citizen portal**: register a holding with proof, or OTP login | ![Odia UI](/07-odia-interface.jpg) **Full Odia interface** with one click |
| ![Mobile](/08-mobile.jpg) **Works on a phone** | |

## Demo data
4 registered raiyats in 4 districts and 16 intercepted mutation filings, for example:

| Raiyat | District | Example cases |
|---|---|---|
| Ramesh Chandra Sahu | Balangir | Forged PoA sale (risk 94), illegal batwara, fake heirship, canal bund cut |
| Sulochana Majhi | Balangir | Non-tribal transfer of ST land (risk 98), forged gift deed, migrant GPA fraud |
| Bipin Bihari Swain | Cuttack | Double sale deed (risk 96), −52% undervaluation, Sabik-Hal mismatch, unprobated will |
| Damodar Naik | Sambalpur | Hirakud command land sale (risk 92), boundary shift, fake adoption deed, KCC mortgage release |

## Try it
1. Pick a raiyat, then a flagged case.
2. Press **Play Odia Alert** to hear the IVR (uses the browser's voice; Odia voice depends on the device), or upload / record a real voice clip for the case.
3. Press **Key 1 · Freeze**: the case is stayed, the KPIs update and the countdown starts. **Reset case** undoes it.
4. Open **2. Bhu-Naksha GIS & Risk Audit** to see the disputed area and the scoring factors.
5. Open **3. Stay Petition**, switch between English and Odia, then **Download**, **Copy** or **Print**.
6. Use **Citizen Login / Register RoR** to enrol your own plot; it gets a simulated test alert.

## Tech
Single-file web app (`index.html`): HTML + JavaScript, **Tailwind CSS**, Font Awesome icons and Google Fonts (Inter, Plus Jakarta Sans, JetBrains Mono, **Noto Sans Oriya**) loaded from CDNs. Voice uses the browser's Web Speech API with Web Audio chimes; custom clips use the MediaRecorder API. No backend; all data is simulated in the page.

Planned production stack: change-data-capture from Bhulekh / LRMS and Sub-Registrar data (with Revenue Department permission), Bhu-Naksha map layers, a rule + ML risk engine, an IVR provider with recorded Odia prompts, DLT-registered SMS, Aadhaar e-Sign, and e-filing of objections.

## Notes
- All names, plots, case numbers and documents are simulated.
- Legal references in the demo (mutation rules, objection window, form numbers) should be checked against the current Odisha rules before a real pilot.
- BhuRakshak is decision support: the Tahasildar decides every mutation.

## Team Plotix (ITER, SOA)
Tirth Patel · Anushka Behera · Rajnandini Choubey · Ayush Kumar · Lucky Bharti
