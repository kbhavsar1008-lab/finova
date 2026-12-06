# FINOVA

**Plan your month. Own your money.**

FINOVA is a smart budget tracker prototype for salaried employees, young professionals, freelancers and households. It turns a monthly salary into a simple plan, tracks what you actually spend, and explains why it changed, with no jargon and no bank passwords.

**Live demo:** https://kbhavsar1008-lab.github.io/finova/

> This is a UX/UI prototype built for design review. It runs entirely in the browser. See [Limitations](#limitations).

---

## Demo login

| Field | Value |
|---|---|
| Email | `alex.morgan@email.com` |
| Phone | `+91 98765 43210` |
| Password | `finova123` |

You can log in with the email **or** the phone number. Both can be edited later on the Profile page.

---

## The workflow

1. **Landing page:** how FINOVA works and why it helps you keep a budget.
2. **Log in** with email or phone, plus a password.
3. **Income:** set your monthly take-home pay and a savings goal.
4. **Plan budget:** assign every dollar across categories and watch "left to assign" update live.
5. **Dashboard:** see spending, an interactive donut chart, budget status (On track, Close, Over) and recent expenses.
6. **Add expense:** record what you spent and see the dashboard update.
7. **Review:** see what changed and why, then approve a suggested plan for next month.
8. **Rewards and Profile:** earn points, edit your details, and log out when you're done.

---

## Features

- **Responsive layout:** desktop sidebar, mobile drawer menu.
- **Glassmorphism UI** with a blue-to-green gradient palette.
- **Animated charts:** donut sweep-in, bars that fill, and counting numbers.
- **Interactive donut chart:** hover or tap a section for its amount, share of spend, planned amount, remaining budget and status.
- **Scroll animations** and a scroll progress line, with reduced-motion support.
- **Gamification:**
  - points, levels and a daily streak
  - quests and badges
  - a weekly league
- **Profile:** edit name, email ID and contact number, with validation.
- **Login and logout**, with a landing page for signed-out visitors.
- **UX case study** page that prints to PDF (see below).

### How points are earned

| Action | Points |
|---|---|
| Daily check-in | +12 to +24 |
| Log an expense | +10 |
| Log 3 expenses (quest) | +30 |
| Set a savings goal of 20% or more | +20 |
| Approve your monthly plan | +50 |
| Review the month | +25 |
| Finish the month under budget | +40 |
| Approve next month's plan | +50 |
| Complete your profile | +30 |

A new level is reached every 150 points.

---

## Run it

No build step is needed. FINOVA is a single HTML file.

**Locally:** download `index.html` and open it in a browser.

**On GitHub Pages:**
1. Upload `index.html` to a public repository.
2. Go to **Settings, then Pages**.
3. Set **Source** to **Deploy from a branch**, choose **main** and **/(root)**, then **Save**.
4. Your site goes live at `https://kbhavsar1008-lab.github.io/finova/` in a minute or two.

---

## Download the UX case study

1. Log in and open **UX case study** in the sidebar.
2. Press `Ctrl + P` (`Cmd + P` on Mac).
3. Choose **Save as PDF**.

The page's print styles hide everything except the case study.

---

## Tech

- HTML, CSS and vanilla JavaScript in one file, with no framework and no dependencies
- Fonts: [Red Hat Display](https://fonts.google.com/specimen/Red+Hat+Display) and [Instrument Sans](https://fonts.google.com/specimen/Instrument+Sans) from Google Fonts
- Charts drawn with inline SVG

## Design

The visual system uses a blue-to-green gradient taken from the IITM Pravartak brochure:

| Role | Color |
|---|---|
| Royal blue | `#2B5FCE` |
| Teal | `#3E8DA5` |
| Fresh green | `#5AB57A` |
| Navy text | `#12263F` |

Amber and red are kept only for the "Close" and "Over" budget warnings.

Content rules:
- Planned amounts are always labelled apart from actual spending.
- Currency uses tabular numerals.
- FINOVA never asks for bank passwords, OTPs or PINs.

---

## Limitations

- **Demo login only.** The credentials are checked in the browser and are visible in the page's source code. This is not real security. Do not enter real personal or financial data.
- **No saved data.** Expenses, points and profile changes live in memory and reset when you refresh.
- **Sample data.** The starting expenses and the weekly league friends are made up.
- **Light theme only.** The glass design uses a single light theme.

## Roadmap

- Real sign-up, secure login and password reset
- A database so data is saved between visits
- Recurring bills and unpaid-commitment tracking
- Shared household budgets
- Streak freeze, no-spend day challenges and savings milestones
- User testing with 5 to 8 people, measuring time to the first approved plan

---

## Author

**Keval Satish Bhavsar**
[GitHub](https://github.com/kbhavsar1008-lab) · [LinkedIn](https://www.linkedin.com/in/keval-bhavsar-a20562117)

## License

Add a license here, for example MIT, or remove this section if you prefer.
