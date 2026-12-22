# fee.fi

**A private, local app for your household's money: what you spend each month, and where the year is heading.**

fee.fi runs on your Windows PC and keeps everything there. It has no account to create, no cloud, and no AI inside. It reads the files your bank and your payroll site already give you.

This repository holds the **installers and updates only**. To install fee.fi, go to **[Releases](../../releases/latest)**.

---

## What it does

fee.fi has three parts, shown down the left of the window.

### fee.fi: this month

Your spending, from your bank and card statements.

- **Import:** read a CSV export from your bank or card. fee.fi works out which account it's for and shows the rows before anything is saved.
- **Review:** give each new merchant a category once. "Save as a rule" files it automatically next time.
- **Transactions:** every transaction, by day, with filters and totals.
- **Budget:** a budget per category, with bars showing where you are and how fast you're spending.
- **Analysis** and **Cash flow:** spending by area, group and category over time, money moving between your accounts, and anything unusual.
- **Bank accounts:** each account's balance, and how up to date it is.

### fo.fum: this year

Your pay, taxes, savings and net worth, worked out for the whole year.

- **Upload pay statements:** read a PDF statement from your payroll site. Only the figures are kept, never the file.
- **Paychecks** and **Pay breakdown:** every paycheck in the year, and where your gross pay goes.
- **Taxes:** whether you're heading for a refund or a bill, federal and state, why, and what to change on your W-4. Every figure opens to show how it was worked out, job by job, so you can see where a difference came from.
- **Health, Savings, Net worth** and **Investment statements:** your HSA and health costs, what's going into each account, and the household's balance sheet by quarter.
- **Scenarios:** try a change (a bigger 401(k), a W-4 tweak, a bonus) and see the effect before you make it.
- **Year-end:** what's left to do before 31 December, in January, and by 15 April.
- **AI brief:** a single file summarising your year, to paste into an AI chat of your choice or share with an adviser. You choose what goes in, and fee.fi checks it for names and account details before you copy it.

### set.up: this app

Balances, year figures, jobs and pay settings, categories, rules, backups and updates.

**fo.fum gives planning estimates, not tax advice.** It covers a typical W-2 household (married filing jointly or single), US federal tax and one state. Anything it doesn't model is listed on the Taxes screen.

---

## Before you install

- **Windows 10 or 11, 64-bit.** No administrator rights needed.
- **Microsoft WebView2,** which draws fee.fi's window. Most Windows 11 PCs already have it. If yours doesn't, fee.fi offers it. It's free and takes about a minute.
- Nothing else. **You don't need Python or anything else installed:** everything fee.fi needs is in the installer.

## Install

1. Open the **[latest release](../../releases/latest)** and download **`feefi-app-win-Setup.exe`**.
2. Run it. Windows may say it **protected your PC**, because fee.fi isn't signed yet. Click **More info**, then **Run anyway**. You'll see that once per download.
3. fee.fi installs for you alone and opens. **First-run setup** then walks you through:
   - **your fee.fi folder:** where your statements, exports and backups will live. Somewhere in Documents is a good choice.
   - **shortcuts:** Start menu and Desktop, both optional. fee.fi always puts a shortcut in your fee.fi folder.
   - **your accounts and household,** or **demo data** if you'd like to look around first.

## Getting started

**For this month** (fee.fi):

1. From your bank's website, download a **CSV** of recent transactions for each account and card.
2. Put the files in your fee.fi folder's **`Inbox`**, then open **Import**.
3. Open **Review** and give each merchant a category. Most only need doing once.
4. Set a few budgets on **Budget**, then watch the **Dashboard**.

Then repeat steps 1 and 2 every week or two. Your Inbox empties as files are imported, and each file moves to `Imported`.

**For the year** (fo.fum):

1. In **set.up → Jobs & pay**, add each job: pay frequency, salary, 401(k) and W-4.
2. **Upload pay statements:** download a PDF from your payroll site and read it in. The latest statement per job is what the projection reads.
3. Check **Taxes** and **Overview**. Add balances (**set.up → Balances**) and investment statements when you have them.

**fee.fi's "?" buttons** explain each screen as you go.

## Where your data lives

| | What's there | |
|---|---|---|
| **Your fee.fi folder** | `Inbox`, `Imported`, `Exports`, `Backups` (your backups), `Templates`, `TaxTables`, and a fee.fi shortcut | Yours, like a Documents folder. fee.fi never deletes anything here |
| **fee.fi's own folder** (in Windows' app data) | the database, the log, automatic backups | Hidden. You don't need to open it |

**Nothing leaves your PC,** with one exception you control: checking for updates (below). fee.fi sends nothing about you or your money anywhere.

**Back up:** Settings → Backups → **Back up now** puts a copy in your fee.fi folder's `Backups`. Copy that to a USB drive or your own cloud storage now and then.

## Keeping fee.fi private

fee.fi can ask for a password before it shows anything. Turn it on in
**Settings → Security**, or when you first set fee.fi up.

It is meant for one thing: stopping someone who shares your PC **and your
Windows login** from opening fee.fi and reading your finances. It is not
protection against someone determined — your data files are not encrypted, and
the statements and backups in your fee.fi folder stay readable. If you want
real separation, give each person their own Windows account; each one gets its
own fee.fi.

When you turn the lock on, fee.fi shows you a **recovery code** once. Write it
down or print it and keep it somewhere away from the PC. If you forget your
password, that code is how you set a new one.

**Lost both?** Close fee.fi, then delete this file:

```
%LOCALAPPDATA%\fee.fi\lock.json
```

The lock is gone and your data is untouched. That is on purpose: a password
that keeps a child out should never keep you out.

**Hide amounts** is the other half, and needs no password. The button at the
bottom of the menu — or Ctrl+H — replaces every dollar figure on screen with
`••••` until you switch it back. Useful when somebody can see your screen. It
changes only what is displayed.

## Updating

**Settings → Updates → Check for updates.** If there's a newer fee.fi, it shows the version and the download size, links to what's new, and updates when you say so. Only the changed parts are downloaded. Your data is backed up before the update is applied.

Check when fee.fi starts is **off** by default. With it off, fee.fi never connects to the internet. With it on, it asks GitHub once per launch whether there's a newer version, and sends nothing else.

## Tax tables each year

fee.fi ships with the current year's federal tables and Minnesota's. For **another state**, or **next year before an update brings it**, your fee.fi folder's **`TaxTables`** has a README and the prompts for making the file with an AI chat, plus the shipped files to copy the shape from.

- **Choosing your state:** set.up → Jobs & pay, in each year's household card.
- **Checking a year:** to see how close fee.fi gets, enter a past year's W-2s and return on **Year figures**, then look at **Taxes** for that year.

## Removing fee.fi

- **Uninstall from Windows' Apps:** removes the program and the shortcuts fee.fi made, and **keeps all your data.** Reinstall, and everything is still there.
- **Settings → Data → Remove fee.fi from this PC:** the same, with the option to also delete fee.fi's own data. It offers a final backup first.
- **Your fee.fi folder is never deleted.** Clear it out yourself if you want to.

## Questions or problems

Use this repository's **[Issues](../../issues)** tab:

- **Something's wrong:** open an issue saying what you did, what happened, and what you expected. Include the version (Settings → Updates shows it) and which screen it was.
- **An idea or a question:** open an issue too.

**Issues here are public.** Never post:

- account numbers, real amounts or balances
- names, addresses or employers
- screenshots that show any of those
- fee.fi's log or database

Describe the shape instead ("the December paycheck is about $300 higher than the statement"), or crop and blur a screenshot first. If more detail is needed, you'll be asked to share it privately.

**Release notes** for each version are on its [release page](../../releases).

---

*fee.fi is a personal project, shared with a small group as is. This repository holds installers and update packages only. There's no source code here.*
