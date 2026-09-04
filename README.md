# Net pay budget

A single-file budget calculator. Enter take-home pay, get a six-bucket target split, then fill in what you actually spend and see where you land.

No build, no dependencies, no backend. Everything stays in your browser.

## The split

| Bucket | % | Covers |
|---|---|---|
| Housing | 30 | Rent/mortgage, property tax, HOA, home insurance, utilities, internet |
| Living | 25 | Groceries, fuel, car (payment, insurance, maintenance), phone, health premiums, childcare, minimum debt payments |
| Play | 10 | Dining out, subscriptions, hobbies, gifts |
| Debt payoff / emergency fund | 10 | Extra payments on anything over ~7% APR, then fill a 3–6 month emergency fund |
| Short-term goals | 10 | Sinking funds: car replacement, trips, holidays, annual bills |
| Long-term | 15 | 401(k) to match, then Roth IRA, then index funds |

Flip the **debt-free** toggle once debt is gone and the emergency fund is full; the 10% rolls into long-term (25%).

Housing over 30% of net triggers a warning, because that's usually the number that breaks a budget.

## Features

- Weekly, biweekly, twice-monthly, or monthly pay
- Itemized line items per bucket; add your own
- Target vs actual per bucket, per paycheck and per month
- Autosaves to localStorage; Reset clears it
- Export CSV
- Prints to one page (two columns, empty rows hidden)

## Use it

Open `index.html` in a browser, or serve it from GitHub Pages:

```bash
gh repo create budget --public --source=. --push
gh api -X POST repos/{owner}/budget/pages -f build_type=legacy -f source[branch]=main -f source[path]=/
```

## Customize

Edit `CATS` at the top of the script in `index.html` to change bucket names, percentages, or default line items. `HOUSING_LIMIT` sets the warning threshold.

## Privacy

Nothing is sent anywhere. Data lives in your browser's localStorage for the origin you opened it from.

## License

MIT
