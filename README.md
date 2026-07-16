# Xfinity RSA Shift Planner

**▶ Live demo:** https://akil-ansari-ai.github.io/xfinity-rsa-shift-planner/

An interactive shift-planning web app I designed and built end-to-end using AI tools for my Xfinity retail store. It generates each Retail Service Associate's daily task plan from their monthly schedule — automatically assigning opening, mid-shift, and closing duties based on shift role — so nothing gets missed and shift handoffs stay consistent.

It's used daily by my store team and has been praised by management.

## What it does

- Reads each associate's schedule and works out who's opening, mid, and closing that day.
- Auto-builds the day's task timeline: opening checklist, recurring interval checks (order pickups, restocking, equipment returns), breaks, closing checklist, and an end-of-day lock-up sequence.
- Assigns and balances recurring tasks across whoever is on shift.
- Tap-to-complete checklist with a live progress bar for each person.
- A 45-minute UPS check-in countdown timer for incoming deliveries.
- Special logic for count days (Tuesdays, plus a full count on the last Tuesday of the month), ship-out days (Mon/Wed/Fri), and Sunday's shorter hours and single break.

## Built with

- **React** (runs entirely in the browser — no backend)
- Designed and built end-to-end with **AI tools (Claude)**
- Icons by lucide-react, styling with inline styles + Tailwind

## Run it

Open the [live demo](https://akil-ansari-ai.github.io/xfinity-rsa-shift-planner/), or download `index.html` and open it in any browser.

---

Built by **Akil Ansari** — [LinkedIn](https://www.linkedin.com/in/akil-ansari)
