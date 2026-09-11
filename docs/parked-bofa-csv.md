# Parked: Bank of America detail CSV

**Branch:** `parked/bofa-detail-csv` · **Source:** PR #130, @Lazyjimpressions
· **Status:** not on `main`, not in any release.

## Why it is parked

The parser is sound and the contribution is a good one. What is missing is a
file. The test fixture is synthetic — the contributor said so plainly in the
pull request — and SlowBooks builds importers against real exports, because
a bank statement layout is not something you can reason your way to.

An importer that is simply absent fails loudly: the user gets "Unknown CSV
format" and the header names, and nothing reaches the books. An importer that
is present and wrong is silent, and the numbers land in someone's accounts.
That asymmetry is the whole argument.

## The four unknowns

| # | Unknown | If we guessed wrong |
|---|---|---|
| 1 | Whether a debit arrives as `(250.00)` or `-250.00` | **Covered.** Both forms are parsed, so this one is safe either way. |
| 2 | Whether the beginning-balance row carries an amount or leaves the column blank | The statement's opening figure imports as a deposit and overstates the account by that amount. Mitigated: the row is now dropped by description as well as by a blank amount. |
| 3 | How long the statement-summary preamble is, and whether it is always present | The header is found in the wrong place, or not at all, and the import truncates. Mitigated: the scan is bounded to 25 lines and works with the preamble and without it. |
| 4 | Whether some variants carry a check-number column | Check numbers are dropped silently. Not handled either way. |

## What is on the branch

- @Lazyjimpressions' commit, unmodified, with his authorship.
- **The header scan is bounded.** A format signature is a set-subset test, so
  a data row whose values spell a signature's column names is
  indistinguishable from a header — and the row that gets picked is the one
  that truncates the import. The further into a file we look, the more rows
  get that chance.
- **The balance row is dropped by description**, not only because its Amount
  happens to be blank in the fixture we have.
- **A test that walks the ledger.** Every test on this path was a parser
  test, which is the shape of issue #119: a sign inversion would have passed
  all of them. The new one imports an export, adds both rows from the review
  queue, and asserts that `+4.90` debits checking and `-250.00` credits it.

## How to un-park it

1. Get a real detail export — the amounts and descriptions can be scrubbed.
   The header rows, the preamble, and the shape of one debit and one credit
   are what matter. Asked for on PR #130.
2. Check the four rows above against it.
3. Add it under `tests/fixtures/` and point the tests at it.
4. Rebase this branch on `main`, run the suite, and take it through the
   normal three-platform gate.

Until step 1 happens, this branch does not move.
