# Example: what a session looks like

A sanitized example of two sessions - one first-run (where the skill discovers your YNAB setup) and one ongoing run (where it just gets to work). All names, amounts, and IDs are fake.

---

## First run

You've cloned the skill, pasted your token into `config.local.md`, and opened Cowork.

> **You:** Run the YNAB Amazon categorizer.

> **Claude:** I see two budgets in your YNAB: "Home Budget" and "Side Project". Which one has your Amazon CC?

> **You:** Home Budget

> **Claude:** Got it. Looking at your credit cards in Home Budget, I see "Amazon CC", "Citi DoubleCash", and "Chase Sapphire". Based on transaction history, the "Amazon CC" account has Amazon as its primary payee - that one? (If you spread Amazon across multiple cards, just run the skill against each card separately.)

> **You:** yes

> **Claude:** Saved. Future runs will skip these questions.
>
> Pulling unapproved transactions... 6 found.
>
> Opening Amazon transactions page... ✓
>
> Cross-referencing each charge to its order... ✓
>
> Reading order item details... ✓
>
> ### Dry-Run - Amazon CC (6 unapproved)
>
> | # | Date | Amount | Item(s) | Proposed | Notes |
> |---|---|---|---|---|---|
> | 1 | 05-12 | -$23.47 | Cat litter (40 lb) | **Pets / Animals** | |
> | 2 | 05-13 | -$18.99 | Magnesium glycinate 240mg | **Supplements** | |
> | 3 | 05-13 | -$41.20 | Brass garden hose quick-connect set | **Lawn & Garden** | |
> | 4 | 05-14 | -$87.55 | Bluetooth keyboard + USB-C dock | **Computers & Tech** | Both items same category, no split |
> | 5 | 05-15 | -$12.99 | Hallmark thank-you cards 12-pack | **Birthdays & Holidays** | |
> | 6 | 05-15 | -$54.10 | Sunbeam heating pad (FSA-eligible) | **Home Essentials** ⚠ first time | Could also be Medical or Self Care - let me know |
>
> One question on #6 (heating pad): I'm proposing Home Essentials since the body-care/in-home consumable rule felt closest, but Medical or Self Care are also reasonable. Which do you prefer?
>
> OK to apply with the rest as listed?

> **You:** Home essentials is right. Apply.

> **Claude:** ✓ Applied: 6 transactions updated. All approved.
>
> Added a rule to `rules.md`: heating pads / FSA-eligible pain-relief devices → Home Essentials.

The skill will use that rule for any future heating pad / similar item without needing to ask. Over time, `rules.md` grows and asks become rarer.

---

## A later run, three months later

Same trigger, but now `rules.md` has thirty-something confirmed rules and the skill knows your setup.

> **You:** Run the YNAB Amazon categorizer.

> **Claude:** Pulling unapproved transactions... 9 found.
>
> [reads orders]
>
> ### Dry-Run - Amazon CC (9 unapproved)
>
> | # | Date | Amount | Item(s) | Proposed |
> |---|---|---|---|---|
> | 1 | 08-04 | -$15.99 | Trash bags 90-ct | **Home Essentials** |
> | 2 | 08-05 | -$33.40 | Lawn fertilizer 5lb bag | **Lawn & Garden** |
> | 3 | 08-06 | -$28.99 | Memory foam pillows (2-pack) | **Home Essentials** |
> | 4 | 08-07 | -$112.30 | Bike chain + tire levers + handlebar tape | **Bikes & Parts** (split, see below) |
> | 5 | 08-08 | -$9.49 | Multivitamin (60ct) | **Supplements** |
> | 6 | 08-09 | -$67.20 | Camping tent stakes + headlamp | **SPLIT** - first time seeing camping gear |
> | 7 | 08-10 | -$24.99 | Drip-coffee filters | **Home Essentials** |
> | 8 | 08-11 | -$45.00 | Dog dental chews | **Pets / Animals** |
> | 9 | 08-12 | -$18.10 | Picture frame (4×6) | **Furniture & Decor** |
>
> ### Splits
>
> **#4 - Bikes order, $112.30:**
> - $79.85 → Bikes & Parts (chain $58.99 + tire levers $12.99)
> - $32.45 → Bikes & Parts (handlebar tape $24.99)
> - *Both items same category, collapsing to single $112.30 → Bikes & Parts*
>
> **#6 - Camping order, $67.20:**
> - $23.50 → Tools & Equipment (tent stakes $19.99)
> - $43.70 → Tools & Equipment (LED headlamp $36.99)
> - *Same category - single $67.20 → Tools & Equipment* — but flagging because I haven't seen camping gear before. If you'd rather route to a different category (you have Travel and Vacations & Trips - either fit?), say so.
>
> OK to apply?

> **You:** yes apply

> **Claude:** ✓ Applied: 9 transactions updated. Added rule: camping/outdoor recreation gear → Tools & Equipment.

That's the steady state - quick scan, one approval, done.

---

## Why this is better than YNAB's auto-categorization

YNAB's auto-categorizer sees only "Amazon $54.10". It usually picks one default category for all Amazon charges (which is often unrelated to what you actually bought). That means every Amazon transaction has to be manually re-categorized in the UI, and split transactions for mixed orders are tedious to build.

This skill reads the actual order, knows which items were in it, picks categories from your *real* YNAB category list, and builds splits automatically. Approval happens in one PATCH call. Over time, the rules grow so future runs handle more cases without asking.
