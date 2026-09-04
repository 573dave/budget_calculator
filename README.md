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
- Export / import CSV — round-trip data between devices
- Copy share link — full state in the URL hash, nothing stored server-side
- Monthly snapshots — save actuals per month, see the delta
- Color status per bucket: green / yellow / red (inverted for saving buckets)
- Prints to one page (two columns, empty rows hidden)
- Installable (web manifest); on mobile the actions sit in a fixed bottom bar

## Use it

Open `index.html` in a browser, or serve it from GitHub Pages:

```bash
gh repo create budget_calculator --public --source=. --push
gh api -X POST repos/573dave/budget_calculator/pages -f build_type=legacy -f source[branch]=main -f source[path]=/
```

## Share links

`Copy share link` produces a URL carrying every value on the page. You can also hand-build simple links:

```
https://573dave.github.io/budget_calculator/?takehome=1500&period=biweekly
https://573dave.github.io/budget_calculator/?takehome=4200&period=monthly&debtfree=1
```

`period` accepts weekly, biweekly, bimonthly (or semimonthly), monthly. Params are applied, saved to the browser, then stripped from the URL.

## Versioning

The footer shows `build <hash>` — a hash of the page source, so it changes on any edit — plus `VERSION`, a constant near the bottom of the script. Bump `VERSION` on releases; the hash tells you if the live page matches your local file.

## Files

- `index.html` — the whole app
- `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` — home-screen install; optional, the page works without them

## Customize

Edit `CATS` at the top of the script in `index.html` to change bucket names, percentages, or default line items. `HOUSING_LIMIT` sets the warning threshold.

## Privacy

Nothing is sent anywhere. Data lives in your browser's localStorage for the origin you opened it from.

## Learn more (free)

- [Khan Academy: Financial Literacy](https://www.khanacademy.org/college-careers-more/financial-literacy)
- [CFPB: Your Money, Your Goals](https://www.consumerfinance.gov/consumer-tools/educator-tools/your-money-your-goals/)
- [Bogleheads wiki: Getting started](https://www.bogleheads.org/wiki/Getting_started)
- [r/personalfinance: Prime Directive](https://www.reddit.com/r/personalfinance/wiki/commontopics)
- [Open Yale: Financial Markets](https://oyc.yale.edu/economics/econ-252)

## License

MIT
