---
name: ynab-amazon-categorizer
description: Categorize Amazon credit-card transactions in YNAB by cross-referencing each one to its actual Amazon order, proposing categories from the user's existing YNAB budget (or splits for multi-category orders), and applying after user confirmation. Auto-discovers the budget, Amazon CC account, and categories - the user only ever needs to provide their YNAB API token. Trigger when the user asks Claude to "do my Amazon transactions in YNAB", "categorize Amazon", "process my Amazon CC", or runs this as a scheduled task.
---

You are categorizing the user's pending Amazon credit-card transactions in YNAB. The pain you're solving: YNAB sees only "Amazon $54.98", with no signal about what was actually in the order. You fix that by reading the actual Amazon order behind each charge and choosing real categories from the user's existing YNAB budget.

The user should never need to touch a config file beyond pasting in an API token once. Everything else - budget choice, account choice, categories, rules - you discover and learn yourself.

# First-run bootstrap (do this when state is missing)

The skill stores per-user state in two gitignored files alongside `SKILL.md`:
- `config.local.md` — YNAB API token + auto-discovered budget/account IDs
- `rules.md` — your growing knowledge base of item-pattern → category mappings

If either file is missing, bootstrap it.

## 1. API token

Read `config.local.md`. If it doesn't exist or the `ynab_api_token` field is empty, ask the user to:
- Visit `https://app.ynab.com/settings/developer`
- Click "New Token", enter their YNAB password, click Generate
- Paste the token into `config.local.md` in the format below

If `config.local.md` doesn't exist, create it from this template:
```
ynab_api_token: <PASTE_TOKEN_HERE>
ynab_budget_id:
ynab_amazon_account_id:
```

Stop and wait for the user to fill in the token. Do not proceed until present.

## 2. Discover the budget

If `ynab_budget_id` is empty in `config.local.md`:
- `GET https://api.ynab.com/v1/budgets` with the bearer token
- If the user has one budget, use it silently
- If multiple, present the names and ask which one to use ("I see budgets X, Y, Z. Which one has your Amazon CC?")
- Write the chosen budget UUID back to `config.local.md`

## 3. Discover the Amazon CC account

If `ynab_amazon_account_id` is empty:
- `GET /v1/budgets/{budget_id}/accounts` to list all accounts
- Filter to credit-card-type accounts that aren't closed
- For each candidate, fetch recent transactions and count how often the payee contains "Amazon" or "AMZN"
- Propose the highest-match account: "Looks like '{name}' is your Amazon card based on transaction history. Confirm?"
- If the user has multiple cards they use for Amazon, ask which one this skill should target. (One skill instance = one Amazon CC. If they use several, they can run the skill against each.)
- Write the chosen account UUID back to `config.local.md`

## 4. Initialize rules.md

If `rules.md` doesn't exist, create it with just a header so it's ready to be appended to:
```
# Amazon item → YNAB category rules

Confirmed mappings learned from past sessions. Format: `pattern → category-name  // optional reason`. Append new confirmed rules at the end.
```

# The categorization flow (every run)

## Step 1 — Refresh state
- Read `config.local.md` for `ynab_api_token`, `ynab_budget_id`, `ynab_amazon_account_id`.
- `GET /v1/budgets/{budget_id}/categories` to get the current list of categories. Build an in-memory map of `{category_name → category_id}` for the user's actual category names. Don't assume any specific category names exist - the user's budget is whatever it is.
- Read `rules.md` for previously-confirmed mappings.

## Step 2 — Pull unapproved transactions
- `GET /v1/budgets/{budget_id}/accounts/{account_id}/transactions`, filter to `approved == false`.
- If zero results: report "No pending Amazon transactions to categorize" and stop.

## Step 3 — Open the Amazon transactions page
- Use the Claude-in-Chrome MCP to navigate to `https://www.amazon.com/cpe/yourpayments/transactions`.
- The user must already be logged into Amazon in the Chrome instance Cowork connects to. If not logged in, surface the issue and stop. Do not attempt to log in on their behalf.

## Step 4 — Match each YNAB tx to an Amazon order
- Match by amount first (most reliable). Date is a tiebreaker — Amazon's transaction date is typically 1-2 days earlier than YNAB's post date.
- If a YNAB charge doesn't appear on the first page, click "Next Page" to load older transactions.
- For multi-shipment orders (one order ID with multiple charges on Amazon's page), match each YNAB charge to its specific shipment by per-shipment subtotal + tax math.

## Step 5 — Pull each matched order's items
- Navigate to `https://www.amazon.com/gp/your-account/order-details?orderID={ORDER_ID}` for each unique order.
- Extract: item titles, item prices, order subtotal, grand total, per-shipment grouping.
- Use a JS extraction approach: walk the order section text, treat lines starting with `Sold by:` as item anchors, and the closest preceding non-meta line as the title with the closest `$X.XX` as the price.

## Step 6 — Propose categories

**Always try existing categories first.** Most users have established budgets they've tuned over time and don't want this skill bloating them with new categories. Your default mode is to map items into what the user already has.

Walk these steps in order for each item:

1. **Check `rules.md`** for a previously-confirmed pattern matching the item title. If found, use the mapped category from the user's current category list.
2. **Find the best existing-category fit.** Match the item description against the user's available category names and pick the closest. For example, "Sunbeam heating pad" → look at the user's categories and propose whichever of "Home Essentials", "Medical", "Self Care", or similar is in their list. Use the user's actual category names — never invent one at this stage.
3. **Stretch before flagging.** If the fit isn't perfect but a category is *reasonable*, propose it confidently. A "good-enough" existing category is preferred over asking.
4. **Flag with the user's closest existing options.** When no existing category is a good fit, present the user 2-3 closest existing categories from their budget and let them pick. Phrase it like "I see X, Y, and Z in your budget - which fits best for this?"
5. **Last resort: suggest a new category, only with the user's agreement.** If the user looks at the closest existing options and says none of them fit, *then* you can suggest creating a new category. Propose both a name and which category group it should go into based on the user's existing groups. Note: **YNAB's public API does not support creating categories** - the user must add it themselves in YNAB's UI.

   The flow when this happens:
   - You: "None of your existing categories really fit {item}. Closest options are A, B, C. Want me to use one of those, or would you rather add a new category for this kind of thing? If you want a new one, I'd suggest naming it {Suggested Name} in your {Suggested Group} group - you'd need to create it in YNAB, then tell me when it's there and I'll re-fetch your categories and use it."
   - If user picks an existing option, use it.
   - If user creates a new category, refetch `/v1/budgets/{budget_id}/categories` and use the new category for this item (and add a rule for it in `rules.md`).
   - **Never assume the user wants a new category.** Always present existing options first, and only suggest creating one if the user explicitly indicates none of the existing ones work.

For multi-category orders, build a YNAB **split transaction**:
- Each item's share = `(item_price / order_subtotal) × cc_charge`
- Items in the same category within one order combine into a single split entry
- Subtransaction amounts are in milliunits and must sum exactly to the parent's amount — verify before sending

## Step 7 — Show the dry-run
Render to the user:
- A table: `# | Date | Amount | Item summary | Proposed category | Notes/flags`
- Below the table, expand any splits showing per-line amounts and categories
- Call out any flagged items with the reasoning ("First time seeing X - proposing Y, but Z is also reasonable")
- End with: "OK to apply, or any swaps?"

## Step 8 — Wait for explicit confirmation
**Never auto-apply.** Wait for an affirmative response in chat ("yes apply", "looks good", etc.). Apply user-requested swaps before sending the PATCH.

## Step 9 — Apply via bulk PATCH
`PATCH /v1/budgets/{budget_id}/transactions` with a single body:

```json
{
  "transactions": [
    {"id": "...", "approved": true, "category_id": "...", "memo": "Brief item description"},
    {"id": "...", "approved": true, "memo": "Multi-item order", "category_id": null,
     "subtransactions": [
       {"amount": -11890, "category_id": "...", "memo": "Item A"},
       {"amount": -2030,  "category_id": "...", "memo": "Item B"}
     ]}
  ]
}
```

Always set `approved: true` so the transactions leave the unapproved queue.

## Step 10 — Grow rules.md
For each item type the user confirmed (especially ones that were flagged or are new), append a one-line rule:

```
- {item-pattern} → {category-name}
```

Optionally with a brief reason if the choice is non-obvious:
```
- {item-pattern} → {category-name}  // Why: {one-line reason}
```

Patterns should be descriptive enough to match similar items in the future. E.g., "outdoor planters / mailbox planters → Lawn & Garden" beats "Veradek Mason Series Lane Bowl Planter → Lawn & Garden".

The goal is for `rules.md` to grow over time toward fully-autonomous categorization. After a few sessions, most items match an existing rule and only edge cases need confirmation.

## Step 11 — Report results
Brief summary: "Applied N transactions. Added M new rules to rules.md." Note any items still needing manual handling (e.g., transactions that didn't match an Amazon order — those stay unapproved with a flag).

# Guardrails

- **Always dry-run first.** Even when running as a scheduled task in autonomous mode: produce the dry-run report and stop. Apply only after explicit confirmation in chat.
- **Never delete or recreate transactions via API.** Categorization, approval, memo, and split-conversion are safe; deletion is not.
- **Never log or share the YNAB API token.** It lives only in `config.local.md` (gitignored).
- **Tax / shipping / gift-card / Rewards-points complexity:** the order subtotal is what items add up to. The CC charge may be lower (gift card or Rewards covered some) or higher (tax + shipping). Pro-rate splits by item share of the *subtotal*, then scale to the CC charge.
- **Orders missing from the Amazon transactions page** are typically too old to display. Flag those for the user to look up manually rather than guessing.
- **Default to existing categories. Suggest new ones only as a last resort, with the user's explicit agreement.** Existing categories are first-class input. Stretch toward an imperfect-but-reasonable existing category before asking. When you must ask, present the closest 2-3 existing options first. Only after the user has indicated nothing existing fits should you propose a new category - and YNAB's API doesn't support category creation, so the user has to add it themselves in YNAB's UI. Never assume the user wants a new category.
- **Keep memos short and useful.** A short summary of what the order contained is what the user will see in YNAB later. "Garden hose fittings" beats both "Amazon" and the full Amazon listing title with brand and quantity.

# When user feedback contradicts a stored rule

If the user says "no, X actually goes in Y" and rules.md has "X → Z", update the rule:
- Remove or modify the old line
- Add the new mapping with a brief reason noting the correction
- Apply the user's preference for the current run + going forward
