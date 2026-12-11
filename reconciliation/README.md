# Trade reconciliation and FIFO P&L prototype

A Python tool that compares trade executions with clearing records, flags mismatches, and calculates first-in, first-out (FIFO) profit and loss. Built with AI assistance. All data is synthetic.

## Reproduce

Python 3.10+, standard library only. From this directory:

~~~sh
python -m unittest -v
python demo.py
~~~

The demo generates inputs in data/ and CSV, JSON and SQLite reports in reports/ (both git-ignored). All records are synthetic. CI runs both commands on Python 3.10 and 3.13 on every push.

## Test output

From `python -m unittest -v` and `python demo.py`, run on Python 3.13 on December 11, 2026:

~~~text
test_account_isolation ... ok
test_bad_date ... ok
test_bad_side ... ok
test_contract_isolation ... ok
test_csv_sqlite_exports ... ok
test_duplicate_clearing_quarantines_both ... ok
test_duplicate_execution ... ok
test_each_mismatch_field ... ok
test_empty ... ok
test_exact_match ... ok
test_extra ... ok
test_fifo_lot_order ... ok
test_fractional_quantity ... ok
test_full_long_pnl_after_fees ... ok
test_inconsistent_multiplier ... ok
test_invalid_fifo_rejected ... ok
test_invalid_numeric ... ok
test_large_dataset_expected_breaks ... ok
test_missing ... ok
test_missing_field ... ok
test_option_multiplier ... ok
test_partial_close_fee_allocation ... ok
test_partial_fills_match_by_exec_not_order ... ok
test_position_reversal ... ok
test_repeatable ... ok
test_short_cover ... ok
test_tolerance_boundary ... ok
test_tolerance_inside ... ok
test_tolerance_outside ... ok
test_zero_quantity ... ok

----------------------------------------------------------------------
Ran 30 tests in 0.117s

OK
~~~

~~~json
{
  "execution_rows": 2000,
  "clearing_rows": 2010,
  "matched": 1900,
  "exception_rows": 90,
  "validation_rows": 30,
  "exception_types": {
    "missing_clearing": 10,
    "field_mismatch": 70,
    "clearing_only": 10
  },
  "validation_types": {
    "duplicate_id": 20,
    "nonfinite_number": 10
  }
}
~~~

Every count traces back to [`demo.py`](demo.py):

- **Clearing rows:** 1,990 are copied from the executions (the first 10 are dropped). Adding 10 clearing-only rows and 10 duplicate copies gives 2,010.
- **Matched:** start from 2,000 executions and subtract the 10 missing from clearing, the 70 with a changed field, the 10 whose clearing ID is duplicated and the 10 whose clearing price is NaN. That leaves 1,900.
- **Quarantined rows:** the 20 duplicate-ID rows and the 10 NaN rows go to validation. They are not counted as matches or as breaks.

## Measured results

- 2,000 execution rows, representing 500 round trips with separate partial fills across five simulated accounts.
- 2,010 clearing rows; 1,900 matches.
- 90 planted reconciliation exceptions: 10 missing, 10 clearing-only, 70 mismatches across quantity, price, fee, side, account, multiplier and trade date.
- 30 validation rows: 20 rows sharing 10 duplicated IDs, plus 10 nonfinite prices. Duplicates are quarantined, never silently overwritten.

These are known planted discrepancies, not real-world detection accuracy estimates. Execution ID is the join key; partial fills have distinct IDs. Exact contract symbols and accounts remain isolated. Price comparisons use an explicit Decimal tolerance.

## FIFO and tests

FIFO supports long closes, short covers, partial closes, reversals, explicit contract multipliers and per-unit opening/closing fee allocation. Open-lot fees remain deferred. Input order is the authoritative execution sequence; real feeds require authoritative ordering before accounting. Decimal numbers are serialized as text.

Tests include hand-calculated $98 net stock and $998 option round trips, fee proration, FIFO lot order, account/contract isolation, empty and invalid input, all comparison fields, tolerance boundaries, duplicate handling, deterministic planted discrepancies, and CSV/SQLite row counts.

## Troubleshooting

On Windows, the export cleanup test initially failed because a SQLite file remained open: a sqlite3 connection context manages transactions but does not close the connection. The correction uses contextlib.closing around both writer and reader while retaining transaction handling. The export and cleanup test then passed.

## Limits

Synthetic prototype, not live clearing or production operations. No cancel/correct lifecycle, expiration/assignment/exercise, corporate actions, FX, settlement calendars, broker symbol normalization, realtime feeds, opening position imports, or mark-to-market/unrealized P&L. Options labels are synthetic. Missing records are provisional breaks; no late-arrival window is modeled. Dataset size shows reproducibility, not institutional scale.
