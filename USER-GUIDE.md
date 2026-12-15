# Orbalance user guide

Orbalance is a personal budgeting app. It keeps your income and expenses, your repeating bills, a
balance, a monthly budget with savings goals, your loans, and graphs of where the money goes. It
runs on one Windows PC at home, and everyone opens it in the browser: on that PC, or on their phone
as an app on the home screen. Everyone in the family can have their own login, and each person sees only their own data.

This guide is for **Orbalance 1.11.0**. The version you have is at the bottom of your Account page.

**Orbalance has moved into Arkora.** 1.11.0 is Orbalance's last version: it keeps working and your
data stays on your PC, but there will be no more updates. The box at the top of the Overview says how
to carry on in Arkora.

- **Part 1** is for everyone who uses Orbalance.
- **Part 2** is for the person who runs Orbalance on their PC and lets the others in.

## Contents

- [Part 1: Using Orbalance](#part-1-using-orbalance)
  - [Opening Orbalance](#opening-orbalance)
  - [Asking for a login](#asking-for-a-login)
  - [Signing in](#signing-in)
  - [Your first time: the setup](#your-first-time-the-setup)
  - [The menu](#the-menu)
  - [Overview](#overview)
  - [New entry](#new-entry)
  - [Past entries](#past-entries)
  - [Repeating entries](#repeating-entries)
  - [Budget](#budget)
  - [Graphs](#graphs)
  - [Loans](#loans)
  - [Categories](#categories)
  - [Names](#names)
  - [Your Account page](#your-account-page)
  - [How Orbalance counts](#how-orbalance-counts)
  - [When the PC can't be reached](#when-the-pc-cant-be-reached)
  - [Limits](#limits)
- [Part 2: Running Orbalance](#part-2-running-orbalance)
  - [What you need](#what-you-need)
  - [Installing](#installing)
  - [Starting and stopping](#starting-and-stopping)
  - [The first time it opens](#the-first-time-it-opens)
  - [Updating to a new version](#updating-to-a-new-version)
  - [Uninstalling](#uninstalling)
  - [Phone access with Tailscale](#phone-access-with-tailscale)
  - [Giving your family access](#giving-your-family-access)
  - [Letting people in](#letting-people-in)
  - [Forgotten passwords](#forgotten-passwords)
  - [Backups](#backups)
  - [Going back to a backup](#going-back-to-a-backup)
  - [Where everything is kept](#where-everything-is-kept)
  - [When something goes wrong](#when-something-goes-wrong)
- [What's new](#whats-new)

---

# Part 1: Using Orbalance

## Opening Orbalance

Orbalance lives on one PC at home. Your phone reaches it through **Tailscale**, a free app that
makes a private connection between your own devices. Nothing is open to the internet: only
devices in the family's Tailscale network can even see the sign-in page.

- **On the phone:** switch Tailscale on, then tap the Orbalance icon on your home screen. The
  first time, the person who runs Orbalance gives you its address (it looks like
  `https://their-pc.tail1234.ts.net`). Open it in the browser and add it to your home screen:
  on an iPhone, Safari's **Share** button, then **Add to Home Screen**; on Android, Chrome's
  **⋮** menu, then **Add to Home screen** or **Install app**. From then on it opens full screen,
  like any other app.
- **On the PC that runs it:** click the **Orbalance** shortcut on the desktop or in the Start menu.

The PC has to be on for anything to change. When it is off, the phone still shows what it saw last
time, and you can still add new entries (see [When the PC can't be reached](#when-the-pc-cant-be-reached)).

## Asking for a login

<img src="images/ask-for-login.jpg" width="260" alt="The Ask for a login page">

Everyone signs in with their own name and password. If you don't have a login yet:

1. Open Orbalance and tap **Ask for a login** under the sign-in form.
2. Choose a **name** (up to 40 characters) and a **password** (at least 8 characters), and type
   the password a second time.
3. Tap **Ask for a login**.

Your login works once the person who runs Orbalance has let you in. Until then, signing in says
that your login is still waiting. Your entries are yours alone: nobody else who signs in can see
them, not even the person who lets you in.

## Signing in

<img src="images/sign-in.jpg" width="260" alt="The Sign in page">

Type your name and password and tap **Sign in**. Capitals don't matter in the name: "sam" signs in
as Sam.

A device **stays signed in until you sign out**, for up to a year from the last time you used it.
If someone else uses your phone or PC, sign out on your Account page first.

## Your first time: the setup

The first time you sign in, Orbalance asks for two things before anything else.

1. **Your starting balance:** all the money you have in your accounts and wallet together, at the
   end of a day you choose (today, or the end of last month). Use a minus sign if you're overdrawn.
   Orbalance counts from there: everything after that day changes the balance, everything up to
   and including that day is already part of it.
2. **Your first entries:** start with what repeats, like your salary and rent, then bills that are
   coming but not paid yet. You can also add earlier spending, so the graphs have something to
   show: entries dated up to your starting balance's day don't change the balance.

Tap **Finish setup** when you're done. You can change the starting balance later from the Overview
(**Starting balance**, under the balance).

## The menu

The menu is at the top of every page. On a phone it shows in two rows of four:
**Overview**, **New entry**, **Past entries**, **Budget**, **Graphs**, **Loans**, **Categories**
and **Names**. Your name at the top right opens your **Account** page. **Arkora** next to it opens
Arkora, the family hub on the same PC that Orbalance's money pages have moved into. Arkora has logins
of its own: sign in there with your Arkora name and password.

## Overview

<img src="images/overview.jpg" width="260" alt="The Overview">

The Overview is the start page. From the top:

- **Balance now:** all your money, from your starting balance and everything paid since.
- **At the end of** this month: what the balance will be once the income still coming in and the
  bills still to pay this month have happened.
- This month's four totals: **Income**, **Spent**, **Saved** and **Left over** (income minus spent
  minus saved). See [How Orbalance counts](#how-orbalance-counts).
- **+ Expense** and **+ Income**: quick ways to the New entry tab.
- **To confirm:** upcoming entries whose day has come. Tap **Mark paid** once the money has really
  gone, or tap the entry to change the amount first.
- **Newest entries**, and a link to all of this month's entries.

The person who runs Orbalance also sees a line when someone is waiting to be let in, and a warning
if a backup needs a look.

## New entry

<p>
<img src="images/new-entry.jpg" width="260" alt="The New entry tab">
<img src="images/review.jpg" width="260" alt="Checking an entry before it is saved">
</p>

Every new entry is made here. It starts as an expense; tap **This is income instead** to switch.

First choose what kind of entry it is:

- **Paid** (or **Received** for income): the money has already moved, so it counts in the balance now.
- **Upcoming:** a bill that isn't paid yet. It waits in Past entries, and counts once you mark it paid.
- **Repeats:** something that comes again and again, like rent or a salary. Give it a name, how
  often it repeats (every 1 to 12 months) and, if it ends, a last date. Each time its day comes, it
  adds an upcoming entry for you to mark paid.

Then fill in:

| Field | What to type |
|---|---|
| **Amount (€)** | Like `12,50`. Up to 1 000 000 €. |
| **Refund** | Tick it for money back, for example from a return. It lowers what was spent in that category instead of counting as income. |
| **Category** | Where the money went, or where it came from. Subcategories show as "Food › Groceries". |
| **Mandatory** | Rent and bills are mandatory; leave it off for things you could cut back on. It starts from the category's own setting. The graphs can show either kind on its own. |
| **Paid to / Paid by** | Who received the money and who paid. "Me" is you, and is filled in for you. Names you've used before are suggested as you type; a new name is added to your [Names](#names) list. For income it's **Received from** and **Received by**. |
| **Loan** | Only for expenses in a Loans category: which loan the payment pays back. |
| **Date** | The day the money moved (or will move). |
| **Tags** | Optional words to find entries by later, separated by commas, like `summer-trip`. |
| **Note** | Anything else, up to 200 characters. |

Tap **Save**. Orbalance shows the entry once more ("Save this expense?"). Nothing is saved until
you tap **Confirm and save**; **Change** goes back to the form.

**Your repeating entries**, at the bottom of the tab, lists what repeats (see
[Repeating entries](#repeating-entries)).

## Past entries

<img src="images/past-entries.jpg" width="260" alt="The Past entries tab">

This is where you look things up.

- **Search:** type words from a name, category, tag or note. **More filters** narrows it down to
  income or expenses, one category, or a date range. At most the newest 200 matches are shown.
- **Upcoming:** every entry that isn't paid yet, oldest first. Tap **Mark paid** (or
  **Mark received**) once the money has moved; only then does it change the balance.
- **The month:** the four totals and every entry of the month, newest first. The arrows go to the
  month before and after.

**Tap an entry** to open it. There you can fix anything and **Save**, or **Delete** it. An upcoming
entry opens as "Confirm expense": change what turned out different (the amount of an electricity
bill, say) and tap **Confirm**. An upcoming entry made by a repeating entry has **Skip** instead of
Delete: it is skipped this time only, and the repeating entry carries on.

## Repeating entries

<img src="images/repeating.jpg" width="260" alt="The Repeating entries list">

Open it from **Your repeating entries** at the bottom of the New entry tab. It lists your repeating
expenses and income, how often each one comes and when it comes next.

- When its month comes, each repeating entry adds an **upcoming** entry (Orbalance checks when it
  starts and every hour). Months when the PC was off are caught up the next time it starts.
- If a repeating entry falls on the 31st, shorter months use their last day.
- **Tap one to edit it.** Changes also apply to its upcoming entries that aren't confirmed yet.
  Entries already paid never change.
- **To stop one**, give it a last date: it stays in the list as Ended. **Deleting** one also deletes
  its upcoming entries that aren't confirmed yet; paid ones stay.
- **An expense every 2 to 12 months**, like car insurance once a year, gets a bit set aside for it
  each month on the Budget tab (see [Bills every 2 to 12 months](#bills-every-2-to-12-months)).

## Budget

<img src="images/budget.jpg" width="260" alt="The Budget tab">

The Budget tab gives each expense category a budget for this month and shows what is left of it.
At the bottom are your [savings goals](#savings-goals).

1. **This month's income** is all the income dated this month: what has come in and what is still
   coming (upcoming income). With no income entered for the month yet, every budget is 0 € and the
   page says so.
2. Each expense category gets a **percentage** of that income: its **budget** for the month, shown
   in euros next to the percentage.
3. Under each category: what you've **spent** there this month, what is **still to pay** there
   (upcoming bills up to the end of the month, overdue ones included), and what is **left**:
   budget − set aside − spent − still to pay. When that goes below zero it says **Over by** and the
   amount, in red. Subcategories count in their category, and Savings & investing and Loans have
   budgets like the rest.
4. The first time, the percentages are suggestions from common budgeting guidelines. Write over
   any of them and tap **Save**. If they don't add up to 100 %, the page says so, but you can still
   save them.

**New percentages count from this month on.** Earlier months keep the percentages they had, so
changing them today doesn't change last month's budgets.

**Carry over.** Each category has a **Carry over** switch, off at first. Turn it on and tap
**Save**, and what the category has left at the end of the month is added to its budget the next
month; going over takes it off next month's instead. Under the category it says, for example,
**+52,10 € carried over**, and what is left counts it.

- It starts with this month's leftover, so the first amount carried over shows next month.
- It keeps adding up month after month while the switch is on.
- Only what was paid counts. A bill that is still unpaid at the end of the month isn't taken off
  what is carried over; it stays under **still to pay** until you pay it.
- Turning the switch off drops what was carried. Turning it on again starts afresh from that month.
- The **Budget and spent** graph and the budget line on the Graphs tab count it too.

### Bills every 2 to 12 months

A repeating expense that comes every 2 to 12 months, like car insurance once a year or water every
3 months, gets a bit set aside for it each month, so the money is there when the bill comes. Nothing
to switch on: every such repeating entry gets it.

- **It comes from the bill's own category.** A car insurance of 480 € a year in Car › Insurance sets
  aside 40 € a month from Car's budget. Under Car it says, for example, **Set aside for Car
  insurance, due March 2027: 40,00 € a month · 360,00 € so far**, and what is left counts the 40 €.
- **The bill is paid from what was set aside**, not from that month's budget: when it comes it
  doesn't count as spent or still to pay in its category.
- **A bill added late** is spread over the months left before it, its own month included: added in
  December and due in March, 480 € is 120 € a month for four months, and 40 € a month after that.
  The same goes for repeating entries you had before version 1.7.0: they count from the month you
  updated.
- **What is set aside so far is kept apart:** it is taken off the money to plan with at the bottom
  of the page (**Set aside for bills still to come**).
- **A yearly cost without a bill**, like Christmas presents or a holiday, doesn't happen by itself:
  add a repeating entry for it every 12 months, and it gets a bit set aside like the rest.

**Amount to split** starts at this month's income. Type another amount to try it out, like a
calculator: the budgets and what is left change as you type; only the percentages are saved.

**Is the money there?** Under the categories, the **money to plan with** (your balance now + income
still coming this month − bills still to pay this month − what is set aside for bills still to come)
is set against what **your categories still have**. When the categories still have more than the
money to plan with, a warning says by how much: some categories are over, income is late, or the
month started below zero.

### Savings goals

At the bottom of the Budget tab, **Savings goals** shows what you are saving towards, like a holiday
or a rainy-day fund, each with a bar of how far it has come: for example **600,00 € of 1 500,00 €**.

- **Each goal has its own subcategory** of Savings & investing, with the goal's name. What you pay
  into that subcategory counts towards the goal (only what is paid; a refund there lowers it).
- **Add goal** asks what it is for: a subcategory of Savings & investing that has no goal yet, or
  **New goal**, which makes the subcategory with the name you type. Then the **target**, and
  optionally a date (**By**) and what you had **already saved** before your payments in Orbalance.
- **With a date**, the goal says how much to save each month to get there, for example **By 30 June
  2027: 128,58 € a month to get there**. The months are this month up to the date's month, both
  included, and the amount is worked out from what was saved at the start of this month, so paying
  this month's part doesn't change it.
- When the goals with a date need more each month than the **Savings & investing** budget, a
  warning says so.
- **Reached** shows once what is saved is at least the target. The goal stays until you remove it.
- When the date passes first, it says so, for example **30 June 2027 passed: 340,00 € short**. Tap
  the goal to give it a new date.
- **Tap a goal** to change its target, date or what was already saved, or to **Remove** it.
  Removing a goal keeps its subcategory and the payments in it. To rename a goal, rename its
  subcategory on the Categories page.

## Graphs

<p>
<img src="images/graphs.jpg" width="260" alt="Income and spending graph">
<img src="images/graphs-categories.jpg" width="260" alt="Spending by category">
<img src="images/graphs-budget.jpg" width="260" alt="Budget and spent">
</p>

Six graphs, for the month at the top of the page (the arrows change it). Graphs over time cover
the twelve months up to that month.

1. **Income and spending:** each month's income next to what was spent and saved, with what was
   left over as a line.
2. **Savings & investing:** everything put into savings so far, month by month.
3. **Budget and spent:** each category's budget for the month (see [Budget](#budget)) next to what
   was paid there. The light bar is the budget, the darker bar what was paid, and a thin upright
   line marks where the budget ends. A category that went over says **Over by** and the amount.
   Upcoming bills don't count here until they are paid. For a month that is over, the budgets come
   from the income that came in, with the percentages that counted that month. With **Carry over**
   on, the budget includes what was carried over. Money set aside for a bill every 2 to 12 months
   counts as paid in the month it is set aside, and the bill itself doesn't count again.
4. **Spending by category:** the month's spending per category. Tap a category to see its
   subcategories.
5. **Top recipients:** the ten shops, companies and people you paid the most in the twelve months.
6. **One category over time:** pick a category and see its spending month by month. For a
   category with a budget (not a subcategory), its budget each month is a line over the bars.

**Spending shown: All / Mandatory / Optional** changes the three spending graphs under it, so you
can see, for example, only what you could cut back on. Every graph has **Show as table**, with the
exact numbers.

## Loans

<p>
<img src="images/loans.jpg" width="260" alt="The Loans page">
<img src="images/loan.jpg" width="260" alt="A loan's page">
</p>

For a student loan, car loan or mortgage. Each loan works out what's left to pay from its interest
rates and payments, and how much of what you've paid went to interest.

- **The Loans page** shows what's left on each loan, and on all of them together at the top. A loan
  Orbalance can't work out yet says **Not known**; a paid-off loan says **Paid off** and goes last.
- **Add loan:** a name, its category under Loans (where its repayments go), the lender, and
  optionally the amount borrowed, the start date, a fee per payment, what's left to pay today (from
  the bank), the interest rate and a note. If it's the only loan in its category, the payments
  already in that category are linked to it.
- **Repayments** are ordinary expenses in a Loans category. On the expense, choose the loan; if the
  category has only one loan, it is chosen for you. Only paid ones count, not upcoming ones.
- **The loan's page** shows:
  - **Left to pay:** what is owed on the loan itself, like the bank shows it. The small line under it
    is the interest built up since the last payment, which the next payment pays.
  - When it will be **paid off** if you keep paying the same: the repeating entry in the loan's
    category, or else the newest payment once a month, with the rates you've entered (announced ones
    too). If a payment doesn't even cover the interest, it says the loan isn't getting smaller.
  - **Interest paid**, in all and this year, and **Fees paid** if the loan has a fee.
  - The rate now, the amount borrowed, what you've paid back, and the newest twelve payments, each
    with how it was split, such as "21,64 € interest · 98,36 € off the loan".
  - **What was left:** a graph of what was left at the end of each month, with **Show as table**.
- **Interest rates:** when the rate changes, add the new one with the day it starts. Earlier rates
  stay as history, and a rate announced ahead of time shows as **Coming**. A loan without any rate
  counts as interest-free.
- Deleting a loan deletes its rates and balances from the bank; its payments stay as ordinary
  expenses.

### How what's left is worked out

<img src="images/loan-graph.jpg" width="260" alt="What was left, and a balance from the bank">

- What is still owed builds interest every day at that day's rate: the amount × the rate ÷ 365.
- Each paid payment first pays the loan's fee (if it has one), then the interest built up since the
  payment before, and the rest lowers what's left. When a payment is too small for the interest, the
  rest of the interest is added to the loan.
- **Balances from the bank:** on the loan's page, add what the bank says is left, with its day (from
  the bank's app or a statement). It replaces Orbalance's own figure at the end of that day, after
  that day's payment, so small differences, such as the bank's own way of counting days, don't pile
  up. Adding one now and then keeps the figures close to the bank's. It's most exact on the day of a
  payment.
- **Where it starts:** Orbalance needs a figure to start from: the amount borrowed with its start
  date, or a balance from the bank. When there are several, it starts from the newest one on or
  before the day of the first payment linked to the loan. So if you started using Orbalance long
  after taking the loan, add the bank's balance from just before your first payment in Orbalance.
  Without any figure, the loan's page asks for one.
- These are Orbalance's own estimates: the bank's figures are the ones that count.
- Loan payments still count whole as spent everywhere else in Orbalance: the Overview, Budget and
  Graphs don't split off the interest.

## Categories

<img src="images/categories.jpg" width="260" alt="The Categories tab">

Every entry goes in a category. You start with a ready-made list (Housing, Food, Car, Phone &
subscriptions, Health, Clothing, Hobbies & entertainment, Gifts, Travel, Loans, Savings & investing,
Other; and Salary, Benefits, Sales, Gifts received and Other income), and can change it:

- **Add category** or **+ Add subcategory** (Car → Fuel, Insurance…). A subcategory can't have
  subcategories of its own.
- **Edit** renames a category, sets whether new expenses there start as **Mandatory**, or
  **hides** it: a hidden category stays on old entries but isn't offered for new ones.
- **Savings & investing** is special: money put there counts as saved, not spent. **Loans** is
  where loan repayments go.

## Names

<img src="images/names.jpg" width="260" alt="The Names tab">

The people, shops and companies money comes from or goes to. They are suggested as you type on an
entry, and typing a new one there adds it here too. You can also add one here, or **Edit** one to
fix its spelling (every entry with that name changes with it).

**Me** is you: it is filled in as who paid on expenses, and who received on income.

## Your Account page

<p>
<img src="images/account.jpg" width="260" alt="The Account page">
<img src="images/sign-out.jpg" width="260" alt="Signing out, the version and the user guide link">
</p>

Your name at the top right of every page opens it.

- **Change password:** type your current password, then the new one twice.
- **Sign out:** signs out this device only. It also removes everything the phone kept for offline
  use, so the next person to use it can't see your data. If new entries are still waiting on the
  phone to be sent, it asks first, because signing out deletes them.
- At the bottom: which **version** of Orbalance is running, and a link to this **user guide**.

The person who runs Orbalance also has links to the **Family** and **Backups** pages here, and sees
when a newer version is out (see [Updating to a new version](#updating-to-a-new-version)).

### Bills in your calendar

**Make a link** gives a secret link with your repeating bills' **names and due dates, never their
amounts**. Paste it into **Vikora** (Settings → Bills from Orbalance), the calendar app that can
run beside Orbalance on the same PC: your bills then show in its **Bills** calendar, and in Google
Calendar on your phone, each reminding you the day before.

- It lists your repeating expenses (not income) from last month to a year ahead. A bill you
  **skip** in Past entries is taken out, and one you move to another day moves.
- Anyone who has the link can see your bills' names and dates, so keep it to yourself.
- **New link** makes the old one stop working (paste the new one into Vikora). **Stop the link**
  stops it for good, until you make a new one.

## How Orbalance counts

- **Euros only**, stored to the cent, so totals are always exact.
- **The balance** is your starting balance, plus income, minus expenses (savings and loan
  repayments included, since that money leaves), counting only entries that are paid and dated
  after your starting balance's day. There is one balance for all your money: Orbalance has no
  separate bank accounts.
- **Upcoming entries** never change the balance until they are marked paid. They show as "still
  coming in" or "still to pay" for this month.
- **A month's totals** count paid entries only: **Income**; **Saved** (expenses in Savings &
  investing); **Spent** (every other expense); **Left over** = income − spent − saved.
- **A refund** is an expense with a minus sign: it lowers what was spent in its category, and never
  counts as income.
- **Mandatory or optional** is set on each expense, starting from its category's setting.

## When the PC can't be reached

When the PC is off, asleep, or out of reach (no signal, Tailscale off), the phone app still opens.

- **Browsing:** it shows the pages it kept the last time it could reach Orbalance, with a line at the
  top such as "Offline: showing what this phone saved on 2 December 2026, 14:05." The Overview, Past
  entries, the New entry forms, Budget, Graphs, Loans and your repeating entries are kept every time
  the app opens while Orbalance can be reached, and any other page you open is kept too. The graph
  filters still work.
- **Adding:** new entries can still be made on the New entry tab. After the review, tap
  **Keep on this phone**. They are sent by themselves, oldest first, the next time the app opens
  while Orbalance can be reached ("Sent 2 entries that were waiting on this phone.").
- **Not offline:** changing or deleting entries, marking them paid, repeating entries, and anything
  on the other pages. Those need the PC.
- **Saved on this phone** (the link at the top while entries are waiting) shows what is waiting, with
  **Send now** to try again by hand. If Orbalance refuses an entry when it arrives, the reason shows
  there: delete it and add it again with that fixed.

Offline pages only work through the phone app's `https://` address (and on the PC itself).

## Limits

Things Orbalance doesn't do, on purpose or because of how it's built:

- **Euros only**, and at most **1 000 000 €** in one entry.
- **Name lengths:** categories, loans, repeating entries and logins up to 40 characters; names on the
  Names list up to 60; notes up to 200; tags up to 30 characters and 10 per entry.
- **A subcategory can't have subcategories**, a repeating entry comes at most every 12 months, and
  each subcategory of Savings & investing has at most one savings goal.
- **Categories and names can't be deleted**, only hidden (categories) or renamed.
- **Search shows the newest 200 matches** at most.
- **The PC must be on** for anything except browsing kept pages and adding entries on the phone.
- **Offline, you can only add entries**: no changing, deleting, marking paid or repeating entries.
- **One person lets others in:** the first person to use Orbalance. That can't be handed over.
- **Logins can't be removed** once let in (only turned away while waiting).
- **The person who runs Orbalance can't reset their own password** from the app: keep it safe.
- **The screens are in English.**

Not built yet (on the list for later):

- Separate accounts (bank account, card, cash) with their own balances and transfers.
- Splitting one receipt across several categories.
- Tracking investments' value over time.
- A copy of the backups in the cloud, and running on a separate home server.
- Finnish screens.

---

# Part 2: Running Orbalance

This part is for you if Orbalance runs on your PC. You are also the person who lets the others in.

## What you need

- **A Windows PC that stays on** (it doesn't sleep; switching it off sometimes is fine).
- For phones: **Tailscale**, free for personal use, on the PC and on every phone.
- **A second place for the backups**, on another disk than the PC's own: a D: drive, a USB stick, or
  a folder that syncs to the cloud, such as OneDrive (see [Backups](#backups)).

## Installing

1. Open Orbalance's download page, <https://github.com/nicobagman1-blip/orbalance-download>. Under
   **Releases**, open the newest version and download its installer, such as
   `Orbalance-1.11.0.exe`.
2. Open the download. Windows may say "Windows protected your PC", because Orbalance isn't signed by
   a known publisher. Choose **More info**, then **Run anyway**.
3. Follow the installer's steps: Welcome, the licence (Orbalance is free, and comes as it is), then
   **Install** and **Finish**. It needs no administrator rights, and no Java or anything else:
   Orbalance brings its own.
4. Click the new **Orbalance** shortcut on the desktop to start it.

Orbalance is installed for your Windows user only, in `%LOCALAPPDATA%\Programs\Orbalance`, with an
**Orbalance** shortcut on the desktop, in the Start menu, and in the Startup folder (so it starts when
you sign in to Windows). Windows lists it in **Settings**, **Apps**, like other installed apps.

## Starting and stopping

- **Start it:** click the Orbalance shortcut. The Orbalance icon appears next to the clock
  ("Starting Orbalance…"), and the app opens in the browser a few seconds later.
- **Open it again:** click the shortcut again, or double-click the icon next to the clock. Only one
  Orbalance runs at a time; a second click just opens the browser.
- **Stop it:** right-click the icon next to the clock and choose **Quit**.
- **Starting with Windows:** when you sign in to Windows, Orbalance starts by itself in the
  background (the icon, no browser window), so phones can reach it all day. To stop that: Task
  Manager, **Startup apps**, **Orbalance**, **Disable**.
- If it can't start, a message box says why.

On the PC, Orbalance is at `http://localhost:8640`. It only listens on the PC itself: nothing else on
the home network or the internet can reach it directly.

## The first time it opens

1. Orbalance asks you to **choose your login**: the name and password you'll sign in with. You are
   the first person, so you are the one who lets the others in.
2. Then comes your own [first-time setup](#your-first-time-the-setup): your starting balance and
   your first entries.

## Updating to a new version

When a newer version is out, your Account page says so ("Orbalance 1.9.0 is available"), with a link
to it. Orbalance looks at the download page once a day for this; nothing of yours is sent.

1. Quit Orbalance: right-click its icon next to the clock, then **Quit**.
2. Download the new version's installer and run it, as when [installing](#installing). It replaces
   the old version.
3. Start Orbalance. Your data stays where it is, in `%LOCALAPPDATA%\Orbalance`. If the new version
   changes how the data is stored, it first makes an extra backup (see [Backups](#backups)).
4. Check the version at the bottom of your Account page.

If you forgot to quit Orbalance, the installer says some files are in use. Cancel it, quit Orbalance,
and run the installer again.

[What's new](#whats-new) lists what each version brought.

## Uninstalling

Open Windows **Settings**, **Apps**, **Installed apps**, then **Orbalance**, **Uninstall**. This removes
the app and its three shortcuts.

Your data and the backups stay. To remove them too, delete the folder `%LOCALAPPDATA%\Orbalance` and
your second backup folder by hand.

## Phone access with Tailscale

[Tailscale](https://tailscale.com) is a free private network between your own devices. The phone
reaches the PC through it from anywhere, and nothing is opened to the internet: only devices in your
Tailscale network can open the address.

Once:

1. On the PC: install Tailscale from <https://tailscale.com/download> and sign in.
2. On your phone: install the Tailscale app and sign in with the same account.
3. On the PC, right-click the Orbalance icon next to the clock and choose **Set up phone access…**.
   Windows asks for administrator rights. The first time, Tailscale asks in the browser to allow
   HTTPS certificates: allow it. At the end the window shows Orbalance's address, like
   `https://my-pc.tail1234.ts.net`.
4. On the phone, with Tailscale on, open that address, then add it to the home screen (see
   [Opening Orbalance](#opening-orbalance)).

From then on the Orbalance icon on the phone opens the app full screen. The PC has to be on with
Orbalance running, and Tailscale switched on on the phone.

To turn phone access off, run `tailscale serve --https=443 off` in a terminal opened as
administrator.

The address's HTTPS certificate is listed in public certificate logs, as every HTTPS certificate is,
so your PC's name and your Tailscale network's name can be seen there. That doesn't let anyone in:
only your Tailscale devices can open the address.

## Giving your family access

Each person's phone needs Tailscale with access to your PC. Two ways:

- **Your Tailscale account:** sign in to your own Tailscale account in the Tailscale app on their
  phone. Simplest, but their phone is then one of your devices.
- **Their own Tailscale account:** they make one, and you share your PC with them from Tailscale's
  admin console. They can reach only that PC.

Then give them Orbalance's address. They open it, add it to their home screen, and
[ask for a login](#asking-for-a-login).

## Letting people in

<img src="images/family.jpg" width="260" alt="The Family page">

When someone has asked for a login, the Overview says "1 person is waiting to be let in." Open
**Family** (from that line, or your Account page):

- **Let in:** their login works from now on. They start with the usual categories and their own
  first-time setup. Let in only people you know.
- **Turn away:** their request is deleted, and the name is free again.

The Family page also lists everyone who can sign in. Only you see the Family and Backups pages.
Everyone's data stays private, yours included: being the one who lets people in doesn't let you see
their entries.

## Forgotten passwords

If someone forgot their password, open **Family** and tap **New password** next to their name.
Type a new one twice, then tell it to them. They are signed out on every device, sign in with the new
password, and can change it on their Account page.

There is no way in the app to reset **your own** password, so keep it somewhere safe.

## Backups

Every day Orbalance runs, it copies its database (everyone's data) into two folders. With the second
one on another disk, one failing disk loses nothing:

- **The first folder:** `%LOCALAPPDATA%\Orbalance\backups`, on the PC's own disk.
- **The second folder:** the one you choose on the Backups page: another drive, a USB stick, or a
  folder that syncs to the cloud, such as OneDrive. Until you choose one, it is
  `D:\Orbalance\backups` when the PC has a D: drive. Without a D: there is no second folder yet, and
  the Backups page says what that risks.

It makes the copy when it starts, and checks every hour after that, so a PC that was off gets one
soon after it is switched on, and a USB stick soon after it is plugged in. Before a new version
changes the database, it makes an extra "before-update" copy too.

**Kept:** the newest 30 daily copies, and before those, the first copy of each month; and the newest
5 before-update copies. Nothing else in the folders is touched.

The **Backups** page (from your Account page, or the line at the bottom of the Overview) shows each
folder's newest copy and has a **Back up now** button.

**To choose the second folder,** type its whole path under **Choose the second folder**, like
`E:\Orbalance backups`, and tap **Save folder**. Orbalance makes a copy there at once and says whether
it worked. Leave the box empty for no second folder. The copies already in the old folder stay there.

If a copy can't be made, the Backups page says why. The Overview warns about it too: about the first
folder at once, and about the second only after **7 days** without a fresh copy, so a USB stick only
needs plugging in now and then.

## Going back to a backup

The Backups page lists these steps with the real file names.

1. Quit Orbalance: right-click its icon next to the clock, then **Quit**.
2. Open `%LOCALAPPDATA%\Orbalance`. Make a new folder there, for example `old`, and move
   `orbalance.db` into it, along with `orbalance.db-wal` and `orbalance.db-shm` if they are there.
   Keep them until you're sure the copy is the one you want.
3. Copy the backup you want (for example `orbalance-2026-12-02.db`) into `%LOCALAPPDATA%\Orbalance`
   and rename it `orbalance.db`.
4. Start Orbalance again, and check that the numbers are right.

Everyone's data goes back to that day, so tell the others: entries made since then need adding again.

## Where everything is kept

| What | Where |
|---|---|
| The app | `%LOCALAPPDATA%\Programs\Orbalance\Orbalance.exe` |
| The data (everyone's) | `%LOCALAPPDATA%\Orbalance\orbalance.db` |
| Backups | `%LOCALAPPDATA%\Orbalance\backups`, and the second folder (the Backups page shows it) |
| The log file | `%LOCALAPPDATA%\Orbalance\orbalance.log` |
| On the PC | `http://localhost:8640` |
| On the phones | the `https://…ts.net` address that **Set up phone access** showed |
| The phone access script | `%LOCALAPPDATA%\Programs\Orbalance\app\phone.bat` |

`%LOCALAPPDATA%` is usually `C:\Users\<your Windows name>\AppData\Local`. Type it in File Explorer's
address bar to go there.

## When something goes wrong

- **Orbalance doesn't start:** a message box says why. The log file may say more.
- **The phone only shows kept pages** ("Offline: showing what this phone saved…") although the PC is
  on: check that Tailscale is switched on on the phone, and that the Orbalance icon is next to the
  PC's clock.
- **"Windows protected your PC"** when installing: choose **More info**, then **Run anyway**
  (Orbalance isn't signed by a known publisher).
- **"A backup needs a look"** on the Overview: open the Backups page to see which folder failed and
  why. Often the second folder's drive or USB stick isn't plugged in, or is full.
- **"Not sent: open the page again":** a form was left open too long. Open the page again and send it
  once more.
- **Someone can't sign in** although they asked for a login: check the Family page; their login works
  only once you let them in.

---

# What's new

## 1.11.0: Orbalance has moved into Arkora

- This is **Orbalance's last version**. It keeps working and your data stays on your PC, but there
  will be no more updates.
- A box at the top of the **Overview** says so for everyone, with the steps to carry on in Arkora:
  open it and sign in with your Arkora login, choose **Orbalance** in its module switcher, and, for
  the person who runs Orbalance, bring the bills over with **Import**. **Open Arkora** opens it.
- **Arkora** at the top right replaces **Vikora**: Arkora took over from it.

## 1.10.0: Vikora for everyone

- **Vikora** at the top right is there for everyone signed in, not only for the person who runs
  Orbalance. Vikora 2.0.0 has a login for each family member, like Orbalance.

## 1.9.0: Bills in your calendar

- **Bills in your calendar** on your Account page: a secret link with your repeating bills' names
  and due dates, never their amounts, for Vikora's Bills calendar. See
  [Bills in your calendar](#bills-in-your-calendar).
- **Vikora** at the top right, next to your name, opens Vikora, the calendar app beside Orbalance.
  Only the person who runs Orbalance sees it.

## 1.8.0: Savings goals

- A **Savings goals** section at the bottom of the Budget tab: what you are saving towards, with a
  target, an optional date, and a bar of how far each goal has come.
- Each goal has its own subcategory of Savings & investing; what you pay into it counts towards
  the goal. **Add goal** can make the subcategory for you.
- With a date, a goal says how much to save each month to get there, and the page warns when the
  goals need more than the Savings & investing budget.
- A reached goal says **Reached**; a goal whose date passed says how much is short.
- See [Savings goals](#savings-goals).

## 1.7.0: Bills every 2 to 12 months

- A repeating expense every 2 to 12 months, like car insurance once a year, gets a bit set aside for
  it each month from its category's budget, and the bill is paid from that, not from the month's
  budget.
- Under the category: what is set aside a month and so far. What is set aside so far is taken off
  the money to plan with.
- A bill added late is spread over the months left before it. Repeating entries you already had
  count from the month you update.
- For a yearly cost like Christmas presents, add a repeating entry every 12 months.
- See [Bills every 2 to 12 months](#bills-every-2-to-12-months).

## 1.6.0: Carry over

- Each category on the Budget tab has a **Carry over** switch, off at first. With it on, what the
  category has left at the end of the month adds to its budget the next month, and going over takes
  it off.
- It counts from the month you turn it on. Turning it off drops what was carried.
- The graphs on the Graphs tab count it too.
- See [Budget](#budget).

## 1.5.0: Budget and spent

- A new graph on the Graphs tab, **Budget and spent**: each category's budget for the month next
  to what was paid there, with **Over by** and the amount where it went over, and Show as table.
- **One category over time** shows the category's budget each month as a line.
- See [Graphs](#graphs).

## 1.4.0: A budget for each month

- Each category's **budget** is now its percentage of **this month's income** (what came in and
  what is still coming), not of the money to plan with.
- Each category shows what was **spent**, what is **still to pay**, and what is **left**, or
  **Over by** and the amount when it's gone over.
- **New percentages count from the month you save them**; earlier months keep theirs. The
  percentages you had already saved count for every month before.
- The money to plan with is still on the page, as a check: it warns when your categories still have
  more than that.
- See [Budget](#budget).

## 1.3.0: What's left on your loans

- **Left to pay** on each loan, worked out from its interest rates and the payments linked to it,
  and on all loans together at the top of the Loans page. Paid-off loans say so and go last.
- **Interest paid** and **fees paid**, and how each payment was split between the fee, the interest
  and the loan itself.
- **When it will be paid off** at the pace you're paying, and a graph of what was left at the end of
  each month.
- **Balances from the bank** on a loan's page keep the figures in line with the bank's. Add loan has
  an optional **Left to pay today** for the same, and a loan can have a **fee per payment**.
- See [How what's left is worked out](#how-whats-left-is-worked-out).

## 1.2.0: The ready-made download

- **Install without building anything:** a Windows installer on the
  [download page](https://github.com/nicobagman1-blip/orbalance-download), with its own Java. It
  installs for your Windows user only, and Windows' Settings, Apps can uninstall it.
- **New versions:** the Account page of the person who runs Orbalance says when a newer version is
  out, with a link to it.
- **This user guide** is linked at the bottom of everyone's Account page.
- **Phone access** is set up from the Orbalance icon next to the clock: **Set up phone access…**.
- **The second backup folder** is chosen on the Backups page: another drive, a USB stick or a folder
  that syncs to the cloud. A PC without a D: drive no longer shows a backup warning all the time,
  and a USB stick only needs plugging in now and then.

## 1.1.0: Family logins

- Everyone signs in with their own name and password, and sees only their own entries, budget,
  loans, categories and names.
- New people ask for a login on the sign-in page. The first person lets them in or turns them away
  on the new **Family** page, and can set a new password for someone who forgot theirs.
- Each device stays signed in until signing out. Signing out also removes what the phone kept for
  offline use.
- The new **Account** page: change your password, sign out, and see which version is running.
- Data from 1.0 stays with the first person, who chooses their login the first time 1.1 opens.

## 1.0.0: The first full version

- **Income and expenses** with categories and subcategories, names, tags, notes, and a mandatory or
  optional mark; refunds as negative expenses.
- **New entry** for paid, upcoming and repeating entries, with a check before anything is saved.
- **Repeating entries** that add an upcoming entry each time they come; **Past entries** with search
  and marking upcoming ones paid.
- **A balance** from a starting balance, and a **first-time setup**.
- **Budget:** a percentage of the month's money to plan with, per category.
- **Five graphs**, with an All / Mandatory / Optional choice and tables.
- **Loans** with interest rate history and the payments made.
- **The Windows app:** one click to start, an icon next to the clock, starting with Windows.
- **On the phone:** an app on the home screen, through Tailscale.
- **Offline:** browsing what the phone kept, and adding entries that are sent later.
- **Backups:** a copy every day on C: and D:, and before every update.
