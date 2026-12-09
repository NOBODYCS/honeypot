# Honeypot — what the app does today

**A plain-language book about the app as it currently works.**

This describes Honeypot version 1.0.0 as built from repository state `3e7b570`
(constitution 2.1.3), written on 2026-12-09. It is deliberately honest: where the app and its
written specifications disagree, or where a feature stops short of what you might expect, the
book says so (see [Part 6](#part-6--where-the-app-and-its-specifications-disagree)).

**Who this is for.** The two people who use the app. You need no technical knowledge.

**What it is also for.** Every feature below has a stable reference (`F-01`, `F-14`, `R-03`…). When
you want the app to behave differently, quote the reference and describe the change — see
[Part 7](#part-7--how-to-use-this-book-to-request-a-change). Nothing in this book is a promise
about the future; it is a photograph of the present.

---

## Contents

1. [Before you start](#part-1--before-you-start)
2. [The money model, in plain language](#part-2--the-money-model-in-plain-language)
3. [The screen](#part-3--the-screen)
4. [Feature reference](#part-4--feature-reference)
5. [Rules the app always enforces](#part-5--rules-the-app-always-enforces)
6. [Where the app and its specifications disagree](#part-6--where-the-app-and-its-specifications-disagree)
7. [How to use this book to request a change](#part-7--how-to-use-this-book-to-request-a-change)

---

# Part 1 — Before you start

## 1.1 What Honeypot is

Honeypot is a small web app for **exactly two people** who share a household and want to split
shared costs **in proportion to what each of you earns**, instead of cutting everything in half.

It runs on your own machine — a small server in your home network — and you open it in a browser.
Despite the name, it has nothing to do with security honeypots.

## 1.2 The one idea behind it

If one of you earns twice as much as the other, a 50/50 split is not fair. The fair split is
**the same percentage of each person's own salary**: each of you puts the same slice of your own
income towards the costs you share. The app computes that split for you, continuously, and then
tracks who actually paid what so that the two of you can settle up at the end of the month.

Everything in the app is downstream of that one sentence.

## 1.3 One month at a time

The app works in **calendar months**. Each month is its own self-contained plan:

- you plan the month at the start,
- you log shared spending as it happens,
- you close the month at the end,
- the closed month moves into history, frozen.

Nothing carries over. No debt, no leftover, no balance moves from one month to the next by
itself. Each month starts clean.

## 1.4 What the app deliberately is not

These are choices, not gaps to be filled:

- **No passwords, no accounts, no login.** Anyone who can reach the app can see and change
  everything. It is meant to live on a home network behind your own VPN or router.
- **No bank connection.** The app never talks to a bank. You type what happened.
- **No budget-versus-actual reporting.** The plan states what should happen; the app does not
  then grade you against it. (See [F-17](#f-17--planned-amounts-are-not-compared-with-what-you-spent).)
- **No third person.** Exactly two profiles.
- **No rollover, no savings goals, no projections into future months.**
- **No notifications.** It records and calculates; it does not nag.

## 1.5 Your data lives on the server, not in the app's code

Profile names, salaries, plan items, expenses, leftover entries, your chosen theme and language
all live in one database file on the server. The code that ships contains only generic defaults
("Partner A", "Partner B", a sample category list). Nothing about your household is stored in the
app itself.

---

# Part 2 — The money model, in plain language

This is the heart of the app and the part most worth reading carefully. Every figure you see on
screen follows from the nine steps below.

## 2.1 Two salaries

At the top of the plan are two salary fields: **Salary: <name>** for each of you. These are
**net monthly** amounts, in whatever currency the app is set to. They belong to the month — a new
month starts with the previous month's salaries copied in as an editable starting point.

Salaries drive almost everything. Change a salary and every percentage and every split on screen
moves immediately.

## 2.2 Your share of the household

From the two salaries the app derives each person's **share of the household**, a simple
proportion:

```
share(A) = salary(A) / (salary(A) + salary(B))
```

With salaries 5,000.00 and 3,000.00 the combined income is 8,000.00, so A's share is 62.5% and
B's share is 37.5%.

This share is a *percentage of the household's income*, and it is the default for splitting every
shared cost. It is not the same thing as the percentage of your own salary that you spend on the
household — see [2.7](#27-the-same-slice-of-your-own-salary-the-fairness-test).

## 2.3 Shared costs, in two kinds

Shared costs are everything you both benefit from. The app keeps them in two separate lists
because they behave differently:

| Kind | Examples | How the amount is set |
|---|---|---|
| **Fixed shared costs** | rent, utilities, internet | One amount per item, the same every month |
| **Variable shared costs** | groceries, eating out, household | A *planned estimate* per item, which you then top up with real spending |

Fixed costs are treated as **already paid**. They are never entered as expenses; they simply
reduce what each of you has left. Variable costs get a planned figure for reference, and the real
spending goes into the spending log.

Adding the two lists gives the **shared plan** — the total of everything you share on paper.

## 2.4 Each cost can override the split

The salary share is the *default*. Any individual shared item can be split differently, with its
own pair of percentages, as long as the two add up to 100.

You do that with the two-sided split editor on each item card
([F-09](#f-09--the-two-sided-split-editor)). Leave both boxes empty and the item follows the
salary split, recalculated whenever a salary changes. Fill them in and that item keeps your
custom split.

This is how you handle the one-off exception — the storage unit only one of you wanted, the
subscription the other one insisted on — without disturbing the rest of the month.

## 2.5 Your contribution to shared costs

Your **contribution** is your share of the shared plan: what you pay towards shared costs, out of
your own salary.

```
contribution(A) = shared plan × share(A)
```

With a shared plan of 2,200.00 and A's share of 62.5%, A's contribution is 1,375.00.

Note which number this uses: the **planned** shared total — fixed costs plus the planned variable
estimates — not what you have actually spent so far. That is deliberate. The contribution is the
size of your obligation for the month, and it does not wobble every time someone buys milk.

## 2.6 There is no shared pot

An older version of this app had a shared pot that both partners paid into. It is gone, on
purpose.

Each of you pays your share **from your own money, directly**. The app never asks you to move
money into a joint account first. What it computes instead is the *net position between the two
of you*, so that at the end of the month one simple transfer makes things even.

## 2.7 The same slice of your own salary (the fairness test)

The app also shows your contribution as a percentage of **your own salary**:

```
% of own salary(P) = contribution(P) / salary(P)
```

Because the contribution is a salary-proportional split of a common total, these two percentages
come out **equal**: A pays 1,375.00 of 5,000.00 (27.5%), B pays 825.00 of 3,000.00 (27.5%). Both
of you spend the same slice of your own income on the household. That equality *is* what the app
means by fair, and it is why the app can tell you "fair share = equal % of own salary — both pay
27.5%".

Percentage-of-household (62.5% / 37.5%) and percentage-of-own-salary (27.5% / 27.5%) are two
different numbers measuring two different things. The app shows both and labels them separately,
because mixing them up is the single easiest way to misread the screen.

## 2.8 What you actually paid, and settling up

The spending log records shared expenses. Each expense can optionally name **who actually paid**:

- **Paid by a partner** — that person fronted the money from their own pocket. The app adds it to
  that person's **fronted** total.
- **No one named** — the app assumes each of you paid your own share directly. This spending
  reduces both of your leftovers but creates **no** debt between you.

At the end, the app balances the *sum* of everything fronted against the salary share:

```
settle(P) = fronted(P) − share(P) × (all money fronted by both of you)
```

Positive means that person put in more than their fair part and **gets money back**. Negative
means they owe. The two numbers always add up to zero, which is the arithmetic guarantee that one
transfer settles the month.

The app does not show you two numbers. It shows you one sentence naming who pays whom, and by how
much. If the balance is even — including the case where nobody fronted anything — it says
**"Even — nothing to settle"**.

Example: A fronts 250.00 of shared spending, B fronts nothing. A's fair part of 250.00 is 156.25.
A put in 93.75 more than their part, so the app says: *"A chipped in 93.75 more this month — B
pays it back."*

## 2.9 Two leftovers, both your own money

Finally, the app works out what each of you has left. There are two lines, and they are yours
alone — the other person's numbers never leak into them.

**After shared costs** — live, moving as you log spending:

```
left after shared costs(P) = salary(P) − fixed share(P) − share(P) × shared spending logged so far
```

**After personal costs** — the same figure, minus your personal spending:

```
left after personal costs(P) = left after shared costs(P) − personal spending(P)
```

Two things are worth being explicit about:

1. These use **what you have actually logged so far**, not the plan. Log another grocery shop and
   both numbers drop immediately. That is the point: they are live.
2. They measure **your share of the costs**, not the cash sitting in your account. If you fronted
   a bill, your bank balance is down by the full amount while this figure only drops by your
   share. The difference is exactly what the settle-up line corrects. Read the leftover lines as
   "what my share of this month costs me", and the settle-up line as "what moves between us to
   make reality match".

## 2.10 Personal expenses, and chipping in

Things only one of you pays for — installments, medication, therapy, a course — go in that
person's own side panel, never in the shared lists.

A personal expense reduces **only its owner's** leftover. But any personal item can carry an
optional **"<partner> chips in"** percentage. If B chips in 30% of a 300.00 personal cost of A's,
then A carries 210.00 and B carries 90.00, and at close the app prints that item in a **Personal
support** table so it is visible in money rather than buried in a percentage.

Chip-in never touches the shared split. It is a separate, explicit, item-by-item arrangement.

## 2.11 A whole month, worked through

Round numbers, one month:

| | A | B |
|---|---|---|
| Salary | 5,000.00 | 3,000.00 |
| Share of household | 62.5% | 37.5% |

Plan: rent 1,600.00 (fixed), groceries 600.00 (variable) → shared plan **2,200.00**.

Shared spending logged during the month: 250.00 paid by A, 150.00 paid by no one → 400.00 total.

| Figure | A | B |
|---|---|---|
| Contribution to shared costs | 1,375.00 | 825.00 |
| % of own salary | 27.5% | 27.5% |
| After shared costs | 3,750.00 | 2,250.00 |
| Personal spending | 300.00 (no chip-in) | — |
| After personal costs | 3,450.00 | 2,250.00 |

Settle-up: A fronted 250.00, A's fair part of that is 156.25 → **"A chipped in 93.75 more this
month — B pays it back."**

Check the "after shared costs" arithmetic for A: 5,000.00 − 1,000.00 (62.5% of rent) − 250.00
(62.5% of the 400.00 logged) = 3,750.00. Yes.

## 2.12 What is never carried over

Closing a month freezes it. The next month starts with the previous month's *item names and
amounts* and *salaries* copied in as editable defaults — and nothing else. No balances, no
leftovers, no debts, no "who still owes whom from last month". If a debt was never settled in
real life, the app does not know and does not remind you.

---

# Part 3 — The screen

Everything happens on one page. There are no separate pages to navigate.

## 3.1 The shape of it

```
┌──────────────────────────────────────────────────────────────────────┐
│ header: profile · month · status · balance · save      Settings …     │
├─────────────┬────────────────────────────────────┬───────────────────┤
│  Partner A  │  Month plan                        │  Partner B        │
│  personal   │  Live figures                      │  personal         │
│  expenses   │  Spending log                      │  expenses         │
└─────────────┴────────────────────────────────────┴───────────────────┘
```

- **Left and right panels** — one partner each, mirror images, holding that person's personal
  expenses. A's side is tinted with the primary accent, B's with the secondary accent, so the two
  never blur together.
- **The centre column** — the three main cards: the month plan, the live figures, the spending
  log.
- **Everything else** — Settings, History, Leftover log, the month summary and the confirmation
  prompt — opens as a panel or dialog over the same page.

## 3.2 The header, left to right

| Element | What it shows |
|---|---|
| **Profile switch** | Which profile you are currently acting as. Remembered by your browser. |
| **Month switch** | Every month in the app, newest first, each marked open or closed. Pick one to view it. |
| **Status badge** | `open` or `closed` for the month on screen. |
| **Balance badge** | The amount to settle, with no direction — it appears only when there is something to settle. |
| **Save indicator** | `Saving…`, then `Saved.`, or a warning naming how many rows were skipped. |
| **Settings / History / Leftover log** | Open those panels. Always available. |
| **New month** | Creates the next free month. Greyed out while a month is still open. |
| **Close month** | Freezes the month on screen. Greyed out when the month is already closed. |

## 3.3 Reading the screen at a glance

Three visual devices carry the money story:

- **A split bar** under the "% of shared costs" heading — two coloured segments showing how the
  shared plan divides between you, with a legend beneath naming both people and both percentages.
- **A fairness line** — either "Fair share = equal % of own salary — both pay 27.5%" or both
  percentages side by side when they differ.
- **Mirrored partner columns** — each person's four figures stacked on their own side, under their
  own name.

## 3.4 Tooltips: hover, don't guess

Every visible label in the app is also a tooltip trigger. Hover a label for about two seconds and
a short explanation appears. Use the keyboard (Tab to the label) or tap it on a touchscreen and it
opens immediately, without the wait.

The tooltip explains the label in two or three sentences **and then works an example from your
own current numbers** — your actual salaries, your actual plan, your actual spending so far. So
"Contribution to shared costs" does not explain a formula in the abstract; it says, in effect:
*your salary is this, the combined income is that, the shared plan is this, therefore your
contribution is this*.

Escape dismisses a tooltip. It also closes when focus or the pointer leaves the label.

## 3.5 Messages and saving

- **Saving is automatic** while you edit the plan. The plan has no Save button at all; the only
  button that saves a whole panel is the one in Settings. Within a fraction of a second of you
  stopping typing, the edit is on the server ([F-25](#f-25--autosave)).
- **The save indicator** in the header tells you what happened: `Saving…`, `Saved.`, or a warning
  when rows were skipped because they had no name or no amount.
- **Toasts** — short messages at the bottom of the screen, gone after about four seconds — confirm
  saves and report problems. Server problems arrive as readable sentences, not codes.

## 3.6 Themes

Each **profile** owns a theme, not the browser. Six preset families, each with a light and a dark
mode:

| Preset | Character |
|---|---|
| **Paper** | warm off-white base, deep teal accent — the default |
| **Ink** | cool grey base, amber accent |
| **Sunrise** | warm peach base, burnt orange accent |
| **Berry** | pink-tinted base, deep berry accent |
| **Ocean** | cool blue base, deep blue accent |
| **High contrast** | maximum separation, for difficult screens or bright rooms |

A preset changes colours, fonts, corner radii, spacing density and shadows together — it is a
whole look, not a colour swap. **Layout never changes**: both partners see identical structure and
identical information, only dressed differently.

Because the theme belongs to the profile, switching profile switches the look. You cannot edit the
other person's theme: Settings only ever shows your own.

## 3.7 Language

English and Polish, switchable in Settings. The switch applies on Save, and it covers the
interface, the tooltips, month labels, error messages, and number and date formatting. Amounts
keep their currency but change their formatting convention to match the language.

---

# Part 4 — Feature reference

Each entry states what the thing is, how you use it, what rules govern it, and what it does not do.

## Month and profile

### F-01 — Choosing your profile

*What.* On your first visit the app asks "Which one are you?" and offers one button per profile.

*How.* Click your name. That is it.

*Rules.* The choice only **prefills forms and picks your theme**. It grants nothing and blocks
nothing: both partners can edit every field in the app at any time. Your choice is remembered by
your browser (not by the server), so a different browser or a cleared cache asks again. The
dialog cannot be dismissed until you choose — no Escape, no clicking outside.

*Does not.* Authenticate you. There is no password anywhere.

---

### F-02 — Switching profile

*What.* A dropdown in the header listing both profiles.

*How.* Pick the other name. The theme changes instantly to that person's.

*Rules.* Same as F-01 — convenience, not identity. The switch is remembered per browser.

---

### F-03 — The month selector

*What.* A dropdown in the header listing every month the app knows about, newest first, each
labelled `open` or `closed`.

*How.* Pick a month to view it.

*Rules.* On load, the app opens the **open** month if there is one. If no month is open, the
centre column shows the "No month open" empty state and the dropdown merely points at the newest
month — it does not display it. Pick a month from the dropdown to view any month, including a
closed one read-only. If there are no months at all, the dropdown says "No months yet" and offers
to create one.

*Does not.* Change what is open. Looking at an old month never reopens it.

---

### F-04 — Creating a month

*What.* Either of two buttons — **Create month** in the empty state, or **New month** in the
header — creates a month.

*How.* Click it. There is no date picker and no question.

*Rules.*
- The app picks the **first free calendar month starting from today's month**, moving forward if
  needed. If today is in December and December exists, you get January.
- Only **one month can be open at a time**. While a month is open, **New month** is greyed out.
- A new month is **prefilled** from the most recent month: every plan item (fixed, variable and
  personal, with names, amounts, owners and per-item splits) and both salaries. All of it is
  ordinary editable content — nothing else follows, no expenses, no leftovers, no balance.
- Closing a month never creates the next one automatically. You press the button.

*Does not.* Let you choose which month to create. The month is decided for you.

---

## The plan

### F-05 — Salaries

*What.* The first block of the month plan: one money field per partner, labelled with their name.

*How.* Type an amount. There is no Save button — it saves itself.

*Rules.* Stored per month, so editing January's salary never changes February's. Copied into a new
month as a starting point. Zero is allowed. Changing a salary immediately recomputes every
percentage, every default split, every figure and every suggestion on screen.

---

### F-06 — The share hint and the fairness line

*What.* A single line of text under the salaries, and the same statement repeated in the live
figures card next to the split bar.

*How.* Read it. It updates as you type.

*Rules.* When both partners spend the same percentage of their own salary, it says
**"Fair share = equal % of own salary — both pay 27.5%"**. When they differ, it lists both:
**"A 27.5% · B 28.1% of own salary"**. Hovering it explains what "fair" means here in plain words
and with your live numbers.

*Does not.* Judge, grade, warn or colour-code. It states a fact.

---

### F-07 — Fixed shared costs

*What.* The list of shared costs that are the same every month — rent, utilities, internet.

*How.* Press **Add** for a new item, type a name and an amount. Every keystroke saves. Press
**Remove** to delete the item.

*Rules.*
- Fixed costs are **treated as already paid**. They are never entered as expenses, and the app
  never asks whether you paid the rent this month.
- Each item has its own split editor ([F-09](#f-09--the-two-sided-split-editor)).
- Items appear as small cards, not table rows: name, amount, then the split row beneath.
- A new row with no name or a zero amount is not stored. The save indicator tells you how many
  rows were skipped.

---

### F-08 — Variable shared costs

*What.* The list of shared costs that vary — groceries, eating out, household supplies.

*How.* Same as fixed costs: **Add**, name, amount, **Remove**.

*Rules.* Identical to fixed costs, with one difference in interpretation: the amount you type here
is a **planned estimate**, a reference figure you expect to spend. The real spending goes into the
spending log.

*Does not.* Compare your plan with your actual spending. The estimate is a note to yourself, not a
budget the app enforces. See [F-17](#f-17--planned-amounts-are-not-compared-with-what-you-spent).

---

### F-09 — The two-sided split editor

*What.* On every shared item card, a row reading **Split** followed by two percentage boxes with a
slash between them — one per partner.

*How.* Type in either box. The other box updates so the pair always totals 100. Leave **both**
boxes empty to return to the automatic salary split. The **auto** button clears both at once.

*Rules.*
- Empty boxes show **greyed placeholder numbers** — what the salary split would give right now.
  Placeholders are not values; they follow your salaries whenever those change.
- Filled boxes are a **fixed decision** for that one item and no longer follow salaries.
- Percentages are whole numbers from 0 to 100. Typing `abc` leaves the box empty; typing `150`
  becomes `100`.
- Both boxes are labelled with the partners' names and carry a tooltip explaining exactly what the
  percentage means.
- Each person's box is tinted with their own accent colour, so it is obvious which side is which.

*Does not.* Accept a pair that does not total 100 — the app keeps them synchronised.

---

### F-10 — Fair-share suggestions

*What.* A small chip on an item card showing a split such as `60/40`, plus a button in the
salaries block reading **Apply all suggestions (3)**.

*How.* Click the chip to accept that one split. Click the button to accept every suggestion at
once.

*Rules.*
- Suggestions appear only where the app can improve fairness — that is, on items using the
  automatic salary split, or on custom-split items when equalising is otherwise impossible.
- Accepting a suggestion **fills the ordinary split boxes** with ordinary numbers. You can edit
  them afterwards or press **auto** to undo. Nothing is applied silently, ever, and nothing is
  applied when the page loads.
- The chips recompute live as you edit salaries, amounts and splits.
- When an exactly equal percentage is not reachable with whole numbers, the app says so in the
  chip's tooltip and offers the closest possible split.
- Suggestions are **advice about the plan**. They never change the money model and never affect
  the close.

---

### F-11 — Personal expenses

*What.* Each partner's private cost list, in their own side panel.

*How.* Press **Add** in your panel, type a name and an amount.

*Rules.*
- Personal items belong to exactly one profile and reduce **only that person's** leftover.
- They never enter the shared plan, the split bar, or the settle-up.
- They are not expenses: nothing about them appears in the spending log.
- Copied into a new month along with everything else in the plan.

---

### F-12 — Partner chip-in on a personal item

*What.* A percentage box on each personal item card labelled **"<partner> chips in"**.

*How.* Type a percentage from 0 to 100. The default is 0 and is shown as `0`.

*Rules.*
- The percentage is the **partner's** part of that one item. The owner always carries the rest.
- It appears in the month summary under **Personal support**, in money, naming both people.
- It never changes the shared split, the contribution, or the settle-up.
- Blank behaves like 0 for computing what the partner carries.

---

## The live figures

### F-13 — The live figures card

*What.* The centre column's money picture, recomputed from your inputs on every keystroke.

It contains, in order:

1. **The split bar** under "% of shared costs" — two coloured segments of the shared plan, with a
   legend such as "A — 62.5%", "B — 37.5%", and the fairness line beneath.
2. **Two partner columns**, each headed with the person's name and their percentage of the shared
   plan, each showing four rows:

| Row | Meaning |
|---|---|
| **Contribution to shared costs** | Your share of the planned shared total, out of your own salary |
| **% of own salary** | That contribution as a slice of your own salary |
| **After shared costs** | Salary minus your fixed share minus your share of what has been logged so far |
| **After personal costs** | The previous row minus your personal spending |

3. **Between you two** — the settle-up sentence, or "Even — nothing to settle".

*Rules.* Every row is a label you can hover for a worked example computed from your live numbers.
The section headers are accented per partner: A's side in the primary accent, B's in the secondary.

*Note on the two different denominators.* The **contribution** uses the *planned* shared total.
The **after shared costs** figure uses *what you have logged so far*. They are answering different
questions — "what do I owe for the month" versus "where do I stand right now" — and it is normal
for them to move independently.

---

## The spending log

### F-14 — Logging an expense

*What.* A form at the top of the spending log with four fields and one button.

| Field | Notes |
|---|---|
| **Category** | Free text with suggestions from your category list. Typing a new name **creates that category** immediately, in Settings ([F-20](#f-20--categories-created-from-the-log)). |
| **Description** | What it was for. |
| **Amount** | Digits and one decimal separator; both `.` and `,` are accepted. |
| **Paid by** | A partner's name, or "Split by share (no one fronted)". |

*How.* Fill in, press **Add expense**. The form keeps the category and the payer for the next
entry and clears the description and amount.

*Rules.*
- The log is for **shared spending only** — things you both benefit from. Personal costs live in
  the side panels and are never logged here. The form says so in a line above it.
- Amount must be greater than zero. Integer cents are stored, so 12.345 is rounded to 12.35 on
  leaving the field.
- Description is required.
- Choosing a partner as payer marks the money as **fronted** by that person, which feeds the
  settle-up. Choosing "no one" means each of you pays your own share directly, creating no debt.
- **There is no date field.** The app stamps each expense with today's date, adjusted into the
  month being viewed. You cannot backdate an expense or enter one for a day in the past.
- No planned-item link. An expense is not attached to any variable plan item.

*Does not.* Support receipts, splits within a single expense, multiple payers, or negative
amounts (refunds).

---

### F-15 — Editing and removing an expense

*What.* Every row in the log has **Edit** and **Remove** buttons, while the month is open.

*How.* **Edit** loads the row into the form above; the button becomes **Save** and a **Cancel**
appears beside it. **Remove** deletes the row permanently.

*Rules.* Removing is **immediate, with no confirmation** — a deliberate decision, so that fixing a
typo does not require a dialog. Only **Close month** and discarding unsaved Settings ask for
confirmation.

*Does not.* Offer undo. A removed expense is gone.

---

### F-16 — The totals strips

*What.* Two strips of small chips between the form and the table.

**Who fronted what:**

| Chip | Meaning |
|---|---|
| **Paid by <A>** | Total that A fronted personally |
| **Paid by <B>** | Total that B fronted personally |
| **Each paid their share** | Total logged with no payer named |

**By category:** one chip per category used this month, with a colour dot, the category name and
the total.

*Rules.* Both strips count only the current month's log and update on every change. Category
colour is assigned from the category name itself, so the same category keeps the same colour
everywhere — in the strip, in the table, in Settings.

---

### F-17 — Planned amounts are not compared with what you spent

*What.* There is no plan-versus-actual table, no variance, no over-budget warning.

*Why.* By design: the app states what reality should look like, and the two of you match reality
to the app — not the other way round. A budget-versus-actual report would quietly turn the plan
into a scorecard.

*What you get instead.* The variable plan amounts stay visible in the plan; the totals strips show
what was actually spent; and **after shared costs** drops live as you log. You can see the
difference by reading two places on the same screen. The app does not compute the difference for
you.

---

### F-18 — Month close

*What.* The **Close month** button in the header, available while a month is open.

*How.* Click it. The app first saves any pending edit, then asks **"Close this month? Plan and
expenses will lock."** Confirm and the month closes.

*Rules.*
- Closing **freezes** the month: the plan, the salaries and the spending log become read-only.
- The app stores a **frozen snapshot** of the summary at that moment. History shows that snapshot
  forever, even if the underlying model is later changed.
- Closing cannot be undone. There is no reopen.
- Closing does **not** create the next month. The **New month** button becomes available straight
  after.
- The month summary opens automatically when closing finishes.

*Does not.* Ask you to fill anything in first, check that anything was logged, or verify that fixed
costs were actually paid.

---

### F-19 — The month summary

*What.* A dialog showing the frozen picture of the month, opened after closing and reachable later
through History.

It contains:

1. **Contributions — `<month>`** — one row per partner with five columns:

| Column | Meaning |
|---|---|
| Name | The partner |
| **Contributions** | Their share of the shared plan |
| **Paid out of pocket** | What they fronted personally |
| **After shared costs** | Leftover after shared costs at close |
| **After personal costs** | Leftover after personal costs at close |

2. **The settle-up sentence**, or "Even — nothing to settle".
3. **Personal support** — only if some personal item had a chip-in percentage: one row per such
   item, showing the owner's part and the partner's part in money.

*Rules.* Every column header and figure caption carries a tooltip with a worked example. Numbers
are the values at the moment of closing, not today's.

---

## Categories, history, leftovers

### F-20 — Categories created from the log

*What.* The Category field in the spending log suggests existing categories but accepts any text.

*Rules.* Typing a category that does not exist yet **creates it immediately** and adds it to the
shared category list in Settings — no visit to Settings needed, and no Save pressed. Category
matching ignores case, so `Groceries` and `groceries` are the same category. Categories are capped
at 60 characters.

---

### F-21 — History

*What.* A panel listing every closed month, newest first, each rendered as the same summary you saw
when you closed it.

*Rules.* Read-only, always. Old months never change. If a month was closed under an older version
of the money model, its summary still renders — legacy snapshots fall back gracefully rather than
showing blanks.

*Does not.* Show the plan or the expense rows of a closed month, only the summary table, the
settle-up line and any personal-support lines. (The data is still there; the panel does not show
it.)

---

### F-22 — The leftover log

*What.* A panel where each partner records what they did with their leftover money — after the
month is closed.

*How.* Choose the profile, an amount, a category from the list, and an optional note. Press **Add
entry**. Entries can be removed individually.

*Rules.*
- Opens once there is at least one closed month. Before that it says the log opens after the first
  close.
- It always refers to the **most recently closed month**, and only that month. Older months are
  not reachable here.
- Amount must be greater than zero. Category is required and comes from the Settings list. The
  note is free text.
- Entries are informational: they are never read back into any calculation, any leftover figure, or
  any future month.

*Does not.* Change anything about the month it belongs to. It is a diary, not a ledger.

---

## Settings

### F-23 — Your profile: name, theme, mode

*What.* The first section of Settings, headed **Your profile**, with the note that these apply only
to you.

*How.* Edit your name; pick one of the six presets from a grid of swatches with names; choose
**light** or **dark**; or press **Reset to default** to return to Paper in light mode.

*Rules.*
- The theme **previews live** as you click presets and modes, so you see it before saving.
- Saving is required: nothing here is stored until you press the single **Save** button at the
  bottom.
- Closing Settings without saving **reverts the preview** to your saved theme — no half-applied
  theme is left behind.
- If you have unsaved changes and try to close Settings — by button, Escape or clicking outside —
  the app asks **"Discard unsaved settings changes?"** first.
- Only your own profile is editable here. There is no way to change the other person's name or
  theme.

*Does not.* Offer free colour pickers. The six presets are fixed and pre-checked for contrast, so
no combination can make text unreadable.

---

### F-24 — App settings: currency, language, categories

*What.* The second and third sections of Settings.

| Setting | Behaviour |
|---|---|
| **Currency** | A three-letter code such as `EUR` or `PLN`. Changing it reformats every amount in the app. |
| **Language** | English or Polski, applied on Save. |
| **Expense categories** | An editable list. Each row has a colour dot, a name field and **Remove**; **Add** appends an empty row. |

*Rules.*
- Currency must be a three-letter code; the app uppercases what you type.
- Categories are trimmed and de-duplicated ignoring case when saved. Blank rows are dropped.
- Categories feed three places: the spending log's suggestions, the log's per-category totals, and
  the leftover log's category picker.
- Removing a category does **not** touch expenses already logged under it; they keep their label.
- Settings has exactly **one Save button**, at the bottom, and it saves the profile section and
  the app section together — there is no per-section save. (The spending log's edit flow also has
  a button labelled Save, but that saves the single row being edited.)

---

### F-25 — Autosave

*What.* Every change inside the month plan saves itself.

*How.* Nothing to do. Stop typing.

*Rules.*
- A short pause after your last keystroke triggers the save (roughly 0.7 seconds).
- The header indicator reads `Saving…` then `Saved.`.
- If any row was skipped because it had no name or a zero amount, the indicator says so and gives
  the count: *"Saved. 2 row(s) skipped — they need a name and an amount of above 0."*
- Switches that would discard pending work — changing the month, closing the month — save first,
  so an edit made a moment ago is never lost.
- The spending log, the leftover log and Settings do **not** autosave. Those are explicit actions
  (Add, Save).

---

### F-26 — Read-only states

*What.* A closed month is visible but frozen.

| Area | While open | While closed |
|---|---|---|
| Salaries, fixed, variable, personal | editable | disabled, but values visible |
| **Add** buttons and **Remove** buttons | present | gone or disabled |
| Spending log form | present | form hidden |
| Expense **Edit** / **Remove** | present | gone |
| **Close month** | enabled | greyed out |
| **New month** | greyed out | enabled |
| Leftover log | n/a | editable, most recent closed month only |

The plan sections of a closed month show the note *"This month is closed and read-only."*

---

### F-27 — Confirmation dialogs

*What.* Only two actions ask before they act:

1. **Close month** — "Close this month? Plan and expenses will lock."
2. **Discard unsaved settings changes?** when leaving Settings with unsaved edits.

Everything else — removing a plan item, removing an expense, removing a leftover entry — happens
immediately.

*Rules.* Every dialog can be closed three ways: its Close or Cancel button, the Escape key, and
clicking outside it. The profile chooser at first visit is the single exception to the escape and
outside-click rules, because there is nothing sensible to return to.

---

## Part 5 — Rules the app always enforces

### R-01 — Money is stored in whole cents

Every amount is held as a whole number of cents, never as a decimal that could drift. Every split
assigns the odd cent to one side, so the two shares always add up **exactly** to the total. You
will never see a plan where the two halves are a cent apart.

### R-02 — Derived numbers are never inputs

Shares, contributions, leftovers, the settle-up — all of it is recomputed from the raw inputs
every time it is shown. The only derived thing ever stored is the **frozen snapshot of a closed
month**, and it is used for display in History and nowhere else.

### R-03 — One open month at a time

The app cannot have two months open. Creating a month while one is open is blocked at the button,
and if it were attempted another way the server refuses.

### R-04 — Months are calendar months

A month is identified by its calendar year and month. There are no custom periods, no 4-4-5
accounting, no quarters.

### R-05 — Validation

| Thing | Enforced |
|---|---|
| Plan item amount | whole cents, zero or more |
| Expense amount | whole cents, greater than zero |
| Leftover amount | whole cents, greater than zero |
| Expense description | required |
| Expense date | must fall inside the month (the app sets it) |
| Split percentage | whole number, 0–100 |
| Personal item owner | one of the two profiles |
| Currency | three letters |

### R-06 — Everything is editable by both partners

There are no permissions, no locks per person, and no "only the owner can edit this". Whichever
profile is selected, every field on the screen accepts input. The profile only decides prefills,
theme and which side of the screen your personal expenses sit on.

### R-07 — Failure is explained, not dumped

Errors arrive as readable sentences in the current language — "Another month is still open.",
"That month already exists.", "The leftover log is for closed months." — rather than raw server
text or a stack trace.

### R-08 — Accessibility is enforced, not hoped for

Every interactive element is a real native control, reachable and operable by keyboard, with a
visible focus ring. Text can be enlarged to 200% and the layout reflows at phone width without
sideways scrolling. Buttons wrap rather than truncate. Contrast meets WCAG 2.2 AA in every theme
preset, in both light and dark modes. Animations respect the system's reduced-motion setting. An
automated test suite checks these properties on every change.

---

## Part 6 — Where the app and its specifications disagree

The app's written specification is a design document; the app is what you actually meet. A few
places have drifted apart. They are listed here because you will notice them, and because a change
request is the right response to any of them — not confusion.

| # | What you will notice | Why it is like this |
|---|---|---|
| **D-1** | **Expenses have no date.** Every expense is stamped with today's date, clamped into the month you are viewing. You cannot log a purchase from three days ago and have it show that date. | The date field was removed from the form as a simplification; the server still requires and validates a date, so the app supplies today's. |
| **D-2** | **No expense is linked to a planned variable item.** The plan's variable amounts therefore never accumulate actuals, and the "unplanned" total is simply the whole log. | The planned-item link was removed from the form along with the date field. The data model still supports the link; nothing in the interface sets it. |
| **D-3** | **The balance badge in the header shows only a number, with no direction.** It tells you *how much* to settle, not *who pays whom*. The sentence naming both people appears in the live figures and in the summary. | The badge is a glance indicator; the direction lives one line below it. |
| **D-4** | **Fixed costs are assumed paid, silently.** Nothing in the app records whether the rent actually left the account, and nothing will ever flag it. | A deliberate model choice: the app states the ideal, and reality follows it. |
| **D-5** | **A closed month's plan and expense rows are stored but not shown anywhere.** History renders the frozen summary — the table, the settle-up sentence and any personal-support lines — but never the plan or the log itself. | History displays the stored snapshot; the underlying rows stay in the database, unreachable from the interface. |
| **D-6** | **The leftover log's read-only branch is unreachable.** The panel always targets the most recently closed month, so the "Read-only" note never appears. | The restriction it describes is real, but the panel's own behaviour already satisfies it. |
| **D-7** | **Removing a category does not relabel past expenses.** A deleted category keeps appearing in the log's totals for expenses already logged under it. | Categories are copied onto each expense when it is logged, not looked up live. |
| **D-8** | **Changing the currency converts nothing.** Switch from one currency to another and 5,000.00 simply becomes 5,000.00 in the new currency. | Amounts are stored as plain whole units of money; the currency code is only an instruction for how to print them. Convert the numbers yourself before switching. |
| **D-9** | **The leftover log's category picker is empty if you have no categories.** Then no entry can be added, because a category is required. | Categories are the only source for that picker; there is no free-text fallback there. |
| **D-10** | **Creating a month never asks which month.** It always takes the first free calendar month from today forward. | Intentional: it removes a decision nobody wanted to make. If you want a specific month, this is the constraint that would have to change. |

---

## Part 7 — How to use this book to request a change

The point of this document is to make change requests precise. A request in the form
*"make the spending log better"* is unanswerable; a request that names a feature and states the
desired end behaviour is a specification.

### 7.1 The shape of a good request

> **Change to F-14 (Logging an expense).**
> Today: every expense is stamped with today's date and the date is not shown or editable.
> I want: a date field on the form that defaults to today, and each log row to show its date.
> Must keep: amounts as whole cents; the log stays shared-spending only; the month must still
> refuse dates outside itself.
> Because: I often log several days of spending at once on a Sunday.

Four parts: **which feature**, **what it does today**, **what it should do instead**, and **what
must not break**. The last one matters most, because many features here are load-bearing.

### 7.2 Things that are entangled — change them together or not at all

If a request touches the list on the left, these others move too:

| If you change… | Then these follow |
|---|---|
| Salaries (F-05) | every percentage, every default split, every figure, every suggestion |
| The default split (F-09) | the split bar, the fairness line, both contributions, both leftovers, the settle-up |
| Fronted amounts (F-14 payer) | the settle-up, the balance badge, the summary's "Paid out of pocket" column |
| What counts as shared spending (F-14) | both leftover rows, the totals strips, the settle-up |
| The close behaviour (F-18) | History, the leftover log, and every fixed snapshot already stored |
| The money model itself (Part 2) | everything — including how old closed months read |

### 7.3 Things stated as non-goals in the current design

If you want one of these, say so explicitly; it is a change of intent, not a feature request:

- a bank connection or statement import (R-01 through R-08 are unaffected, but the design says no)
- a third person
- a password or login
- plan-versus-actual comparisons or over-budget warnings
- rollover of balances, leftovers or debts between months
- editing a closed month
- notifications or reminders

### 7.4 How to tell it worked

Every change to the interface is checked by an automated suite before it is accepted: both
languages complete, every colour pair readable, every button wired, every control keyboard
reachable, nothing clipping at large text sizes. If you describe a change in terms of behaviour
rather than appearance, those checks will hold the result to it.

---

## Glossary

| Term | Meaning |
|---|---|
| **Shared plan** | Fixed shared costs plus planned variable shared costs |
| **Share of household** | Your salary divided by the two salaries added together |
| **Contribution** | Your share of the shared plan, paid from your own salary |
| **% of own salary** | Your contribution divided by your own salary — equal for both partners when the split is fair |
| **Fronted** | Money one partner paid out of their own pocket for shared spending |
| **Settle-up** | The net amount that moves from one partner to the other so both carry their fair part |
| **Left after shared costs** | Salary minus your fixed share minus your share of what has been logged so far |
| **Left after personal costs** | The above, minus your personal spending |
| **Chip-in** | A partner's share of one of the other's personal expenses |
| **Frozen snapshot** | The summary stored when a month closes, shown in History and never recalculated |
| **Read-only** | Visible but not editable — the state of every closed month |
