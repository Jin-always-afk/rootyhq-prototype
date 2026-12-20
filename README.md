# Rooty HQ

A working prototype for **Rooty Meal Builder**: a fixed-price RM9.90 weekday lunch for a fast-food chain, where managers set the rules and AI picks the options.

**Live demo: https://USERNAME.github.io/rooty-hq/**

Built for the Kabel DXP Business Challenge (A&W Malaysia case, December 2026) by Team Putra Learner.

---

## The idea

A&W Malaysia needs lunch traffic back, but discounts have already hurt it once: food-aggregator sales fell RM14.9m after stackable discounts were removed (MUI Annual Report 2026, p. 33). Meanwhile the cheapest meal a customer can build in the A&W app is RM13.90, while rivals sell lunch under RM10.

Rooty Meal Builder is a new RM9.90 weekday lunch rather than a price cut:

- Managers set the price and a **minimum RM3 profit per meal**
- AI ranks the options by what sells together, time of day, outlet type and kitchen load
- A meal that fails the profit rule never reaches the screen
- No existing menu price changes, and the offer never stacks with vouchers

## What the prototype shows

**Customer kiosk** — a four-step tap flow: mood, meal, side, pay. No typing and no explanation text. The options change by outlet, time of day, kitchen load and whether the app QR was scanned.

**Manager overview** — each pilot outlet as Healthy, Watch or Fix, with a leaderboard against the RM10/day Go line, and a weekly mission per outlet that a manager approves before it reaches the kiosk.

**Outlet detail** — one outlet compared with the other four on profit, meals sold, trade-down and wait time, each with its threshold line.

**Advanced (5 guided steps)** — menu and supplier costs, the rules, which meals pass, the profit model (low / base / high) and the pilot scorecard. Type a new supplier cost or add a menu item, and every downstream number updates.

## Honest notes on the data

- Menu prices: 23 real items read from the A&W app on 18 December 2026
- Food cost percentages and item pairings: **team estimates**, not A&W data
- Pilot figures (outlet performance, day 12 of 28): **simulated for the demo**
- The AI chat and mission writer run only in the full version; everything else works here
- This is a student concept and is **not affiliated with, endorsed by, or connected to A&W**

## Running it

One self-contained HTML file. No build step, no dependencies, no tracking. Open `index.html` in any modern browser, or use the live link above.

## Team

Team Putra Learner, Universiti Putra Malaysia — Chong Jin (BBA), Ang Joe Win (Accounting), Teoh Xiao Yong (Data Science).
