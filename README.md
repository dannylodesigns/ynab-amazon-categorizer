# YNAB Amazon Categorizer

A Claude skill that categorizes your pending Amazon credit-card transactions in YNAB by reading the actual Amazon order behind each charge.

> "$54.98 Amazon" doesn't tell you whether it was groceries, garden tools, or a gift. This reads the order, knows what's in it, picks categories from your existing YNAB budget, and proposes splits for mixed orders. You approve, it patches YNAB.

![Demo: categorizing Amazon transactions in YNAB through Cowork](demo.gif)

## What it does

- Pulls unapproved transactions from your Amazon CC account in YNAB.
- Opens the Amazon transactions page in your own logged-in browser (it doesn't touch your password).
- Cross-references each YNAB charge to the matching Amazon order.
- Reads the order's actual items.
- Proposes a category for each transaction using **your existing YNAB categories first**. Only if nothing existing genuinely fits, and you agree, will it suggest creating a new one (which you'd add yourself in YNAB - the API doesn't allow programmatic category creation). For mixed-category orders, builds a YNAB split with each item's share pro-rated by price.
- Shows you a dry-run table.
- After your "yes apply", PATCHes everything in one bulk call - all marked approved, all with helpful memos.
- Learns: any new item type you confirm gets remembered for next time.

## Setup is one step

You paste your YNAB API token into a config file. **That's it.** The skill discovers your budget, your Amazon CC account, and your existing categories on its own. You never edit a rules file or look up UUIDs.

### Install

This is a Cowork skill. Drop it into your Cowork skills folder:

```bash
git clone https://github.com/dannylodesigns/ynab-amazon-categorizer.git \
  ~/.claude/skills/ynab-amazon-categorizer
```

Or clone wherever you keep skills and symlink. The folder contains `SKILL.md` which is what Cowork loads.

### Add your token

```bash
cd ~/.claude/skills/ynab-amazon-categorizer
cp config.example.md config.local.md
```

Open `config.local.md` and paste your YNAB Personal Access Token (get one at [app.ynab.com/settings/developer](https://app.ynab.com/settings/developer)) into the `ynab_api_token:` line. Leave the other two fields empty - the skill fills those in for you.

### Make sure you're logged into Amazon

The skill reads your Amazon order details through your own browser session. As long as you're already signed into Amazon in the Chrome instance that Cowork connects to, you're set. The skill will not log you in or touch your password.

### Run it

In Cowork chat:
> "Run the YNAB Amazon categorizer."

Or set up a scheduled task to run it weekly.

**On the first run**, the skill will ask which YNAB budget to use (if you have more than one), confirm which credit card is your Amazon CC, and save those choices for future runs. After that, just type the trigger and it does the work.

## Files in this repo

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself - what Cowork loads. Contains the workflow logic. |
| `README.md` | This file. |
| `config.example.md` | Template config. Copy to `config.local.md` (gitignored) and paste your token. |
| `example-run.md` | Sanitized example of what a session looks like end-to-end. |
| `demo.gif` | The demo embedded above. |
| `LICENSE` | MIT. |
| `.gitignore` | Keeps `config.local.md` and `rules.md` (your learned rules) out of git. |

There is no rules template to fill in. The skill creates `rules.md` automatically on first run and grows it as you confirm categorizations.

## What's safe / what's not

- ✅ Your YNAB token stays in `config.local.md` which is gitignored. It is sent only to YNAB's API, never to anywhere else.
- ✅ Learned category rules stay local in `rules.md` (also gitignored).
- ✅ Amazon order data is read in your own logged-in browser session. No scraping happens off your machine.
- ✅ Every YNAB write is preceded by your explicit "yes apply" confirmation in chat.
- ❌ Don't commit `config.local.md` or `rules.md` to a public repo.
- ❌ Don't run this against a YNAB budget you don't own.

## Why this exists

YNAB's auto-categorizer can't see what's actually in an Amazon order. It picks one default category for all Amazon charges, which usually means manual re-categorization for everything. For high-Amazon-volume households, that's hours per month of clicking through transactions.

This pushes the work into a 5-minute confirm-and-apply session driven by reading the actual orders.

## Caveats

- **Amazon CC only.** If you spread Amazon spending across multiple cards, run the skill once per card or fork it.
- **Order visibility limit.** If an order doesn't appear on Amazon's transactions page (older than the visible window), the skill will flag it for you to look up manually.
- **No deletes.** The skill never deletes transactions. If YNAB has duplicates or wrongly-routed transfers, those need manual cleanup in YNAB's UI.
- **You stay in control.** Dry-run is always shown before any change. Nothing is applied without your explicit confirmation in the chat.
- **Existing categories first, no bloat by default.** The skill always tries to fit items into categories you already have. Only after exhausting your existing options and getting your explicit OK will it suggest a new category - and you'd add that yourself in YNAB.

## Contributions

PRs welcome. Particularly interested in:

- Other "container merchant" support (Walmart, Costco, Target, Home Depot order portals)
- Better Amazon-side parsing (the order page DOM changes occasionally)
- Multi-account YNAB support (one config, many CC accounts)

## License

MIT - see LICENSE file.

## Credits

Built with Claude in Cowork mode. The flow was iterated on real Amazon data over a few weeks until it could run mostly autonomously.
