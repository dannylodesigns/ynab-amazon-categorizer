# Config

Copy this file to `config.local.md` (which is gitignored) and paste your YNAB API token below. **The other two fields will be filled in automatically by the skill on first run** - leave them empty.

```
ynab_api_token: <PASTE_YOUR_YNAB_TOKEN_HERE>
ynab_budget_id:
ynab_amazon_account_id:
```

## How to get a YNAB API token

1. Go to https://app.ynab.com/settings/developer
2. Under "Personal Access Tokens", click **New Token**
3. Enter your YNAB password and click Generate
4. Copy the token immediately - YNAB only shows it once
5. Paste it after `ynab_api_token:` above

That's the only manual setup. On first run, the skill will:
- Show you your YNAB budgets and ask which one to use (or auto-pick if you only have one)
- Look at recent transactions across your credit card accounts to identify which one is your Amazon CC, then ask you to confirm
- Save both choices to this file so future runs are zero-friction

You should never need to look up UUIDs by hand.
