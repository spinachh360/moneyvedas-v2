# moneyvedas-v2 — design demo

A NerdWallet-style redesign demo for **MoneyVedas** (moneyvedas.in), translated for India.

This is a **preview/demo**, not the live site. It exists so the design direction can be
viewed and judged before anything is rebuilt on the production site.

## What's inside

- `index.html` — hub-style homepage: hero, trust strip, topic hubs, featured calculator, rates snapshot, latest lessons, "why us" band
- `calculators.html` — the calculators hub
- `ppf.html` — working PPF calculator (deposit-at-start-of-year model; default ₹1,50,000 × 15 yrs @ 7.1% = ₹40,68,209)
- `sip.html` — working SIP calculator (defaults match Lesson 15: ₹10,000/mo @ 12% × 10 yrs = ₹23,23,391)
- `rates.html` — small-savings rates, Oct–Dec 2026 quarter
- `learn.html` — lessons hub
- `lesson-mcx.html` — article template with the real Lesson 18 content, condensed
- `credit-cards.html` — NerdWallet-style product comparison cards for Indian consumers (cashback / travel / beginner / online shopping), with affiliate-link slots
- `loans.html` — personal / home / car / education loan explainers with indicative ranges
- `emi.html` — working EMI calculator (₹5,00,000 @ 11% × 5 yrs = ₹10,871/month)

## Design system

One shared stylesheet (injected into every page by `build.py` in the source workspace):
Plus Jakarta Sans with NerdWallet's own web palette — brand green #008254, deep green
#006642, pale mint #ACE7D4 — near-square 10px corners and almost no shadow, like theirs.
Content is MoneyVedas' own: the live site's hero line, research-library headlines and
the step-up SIP numbers.
Production rules still apply on the real site: education only, no affiliate links,
no advice, no product rankings.

## View it

Enable GitHub Pages (Settings → Pages → deploy from branch `main`, root folder) and open
the published URL, or open any HTML file directly in a browser.
