![Preview](assets/preview.png)

![Banner](assets/banner.jpg)

# The Inheritance Verdict

**Live:** https://thebullbrew.github.io/inheritance-verdict/
**Repo:** https://github.com/thebullbrew/inheritance-verdict

## What it does
Prices an inherited house three honest ways — sell now, rent it for a few years then sell, or one heir keeps it and buys out the rest — and gives a seal verdict: SELL CLEAN / SELL IT / RENT IT / CLOSE CALL.

- Sell-now net after selling costs, mortgage, and capital-gains tax on the **stepped-up basis**, split per heir
- The step-up, priced: tax owed today vs the tax that would have been owed on the original owner's basis — the saving, in dollars
- Rental road with vacancy, expenses, appreciation, and depreciation recapture at the later sale
- Sibling buyout math: equity per heir and the total one keeper must pay the others
- Break-even rent solver (the rent at which renting actually matches selling), appreciation sensitivity table, the cost of months spent deciding, 4 presets, saveable cases, copy summary

## The method
Inherited property gets a basis stepped up to its value at the date of death, and it is automatically long-term for capital gains. That makes "sell soon after inheriting" one of the most tax-efficient sales in the code — and makes renting a decision that should have to beat that clean exit on the numbers, not on sentiment. This tool forces that comparison, then prices the family option (one heir keeps it) so the buyout conversation starts from a written valuation, not a dinner-table guess.

## Run it
Open `docs/index.html` in any browser, or visit the live link above. Everything is client-side; cases save to your browser's local storage only.
