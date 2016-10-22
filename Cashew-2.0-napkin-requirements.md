Thoughts for the next major version of cashew.

# Motivation
Current system has deficiencies stemming from an overly simple approach to tracking budget. This was fine for my purposes at the time, but now I crave more flexibility.

## Deficiencies
* Explicit distinction between "known" and "unknown" payables and receivables. It is very rare that you know _exactly_ how much you will get paid or have to pay for a given line item that happens on a recurring basis.
* No support for one-time payables/receivables. This is by design (outside of v1's scope), but no more!!
* No good way to track recurring costs that are included in the cost of another line item: e.g. a monthly phone bill that you always pay with a credit card.

## Ideas for improvement
* There shouldn't really be a preset/known amount: just historical values with different aggregate operation options, e.g. average, last, maybe others.
* The debt-to-income chart is really a kind of projection. Why not combine historical data with this "projection."