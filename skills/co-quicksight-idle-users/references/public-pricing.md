# `public_prices` mode: subscription pricing evidence and quotation

Read this at stages 2 and 4 of `guided.md` only when the customer explicitly asked for a public-price estimate (`scope.pricing_mode:"public_prices"`). A failed billing read brings you here only when the customer accepted list-price estimates for that case (`references/billing-cost-explorer.md`). `savings.md` holds the savings formula and the limits of this per-user model.

If the pricing page cannot be fetched, or it does not establish the rate for the confirmed edition, plan and role, the quotation is unknown: the row is `error` for a failed fetch and `needs_evidence` otherwise, `costs` is `not_calculated`, and the issue names the page. The reference rates below are a check against the fetched page, never a substitute for it.

For an explicitly chosen **`public_prices`** mode, establish role, edition, monthly/annual plan or term, currency, applicable region/offer and independently billable subscription quantity. ListUsers alone establishes none of the pricing/entitlement facts. DescribeAccountSubscription or supplied account records can establish edition/authentication, but not every term, commitment or cross-account license. Fetch the [official pricing page](https://aws.amazon.com/quicksight/pricing/), retain the relevant complete pricing evidence, URL and retrieval date, and verify applicability. Reference USD monthly unit rates checked 2026-11-17 are:

| Confirmed edition/plan and allowed role | Monthly unit rate | Twelve-month subscription-cost illustration |
|---|---:|---:|
| Enterprise AUTHOR or ADMIN | 24 | 288 |
| Enterprise AUTHOR_PRO or ADMIN_PRO | 40 | 480 |
| Enterprise READER_PRO | 20 | 240 |
| Standard AUTHOR or ADMIN, annual plan | 9 | 108 |
| Standard AUTHOR or ADMIN, monthly plan | 12 | 144 |

Recheck these rates for the actual assessment; they are not perpetual constants. Execute `quotedAnnualSubscriptionCost = monthlyUnitRate * establishedBillableQuantity * 12`, retaining the unrounded inputs/expression. This forward illustration is not CUR annualization; do not divide it by 30. If a known plan establishes one independently billed subscription for a selected user, an explicitly requested estimated projection may supply a **previously absent** `resource.annualCost` with that quotation and labeled provenance. Preserve original input separately and never overwrite a supplied annualCost. Run the unchanged native assignment/guards on this constructed input; call its saving a conditional gross subscription-saving estimate, not billed or marginal account savings.

## The script's `public_prices` mode

`scripts/assess.py --pricing-mode public_prices` makes the same quotation from two reads instead of the pricing page:

- `quicksight:DescribeAccountSubscription` gives the edition. Only `ENTERPRISE` is quoted. For `STANDARD` the plan (monthly or annual) is not readable, and `ENTERPRISE_AND_Q` has its own products; those rows are `needs_evidence` and ask for a supplied cost. An answer without an edition is a failed read.
- `pricing:GetProducts` (`AmazonQuickSight`, in `us-east-1`) gives the monthly rate per subscription kind: the global monthly Enterprise user product for AUTHOR and ADMIN (the script's `PUBLIC_QUERIES` holds the exact filters), and the paid `Author Pro Subscription` or `Reader Pro Subscription` product of the assessed region for the Pro roles. The script reads every page. Exactly one product in the answer, with one positive per-user on-demand price, establishes the rate; anything else, a second product of any unit or term included, is `needs_evidence`. A PriceList of another shape is a failed lookup.

The quote is `monthlyUnitRate * 1 * 12`, with basis `public_price`. The script does not read the account's plan, and an annual Enterprise commitment is listed lower, so the quote is conditional: a user that passed every other check is `needs_evidence` (the request names the plan or a supplied cost) and holds the quote in `details.conditional_quotes`, as `{plan, basis, currency, monthly_unit_rate, annual_cost}`. Its `costs` is `{"status":"not_calculated"}`, checks 7 and 8 are `not_evaluated`, and it is not totaled. A user a check rejected, or with a check that could not be evaluated (for example a failed or missing activity, tag or asset read, an identity whose sign-ins the lookup is not shown to see, an opt-out value that is not a string), gets no quote, and its kind is not looked up: a quote says that the user is otherwise eligible. After a billing fallback (`--allow-public-fallback`) the same holds for each user without a billed rate, and only the kinds of those users are looked up; the run stays `billing`. A denied or failed read is one run-level issue and `error` rows, never a zero cost. The reads are saved in `evidence/public-prices.json`.
