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

## The four unknowns — three now answered

@Lazyjimpressions opened **two real Bank of America detail exports** (one checking, one savings) and reported what
they contain. That is what moved this from "guessed" to "checked", and it corrected one of our guesses outright.

| # | Unknown | Answer from two real exports |
|---|---|---|
| 1 | `(250.00)` or `-250.00`? | **Minus sign.** Both of our fixtures had guessed parentheses. This one fact would have inverted every debit, silently. Both forms are parsed, so the code was safe either way — but neither of us knew that until someone looked. |
| 2 | Does the balance row carry an amount? | **Blank `Amount`.** Confirmed. The description-based drop makes it safe regardless. |
| 3 | How long is the preamble? | **Exactly six rows** — five populated summary rows plus one blank. Comfortably inside the 25-line scan bound, and the blank row is skipped cleanly. |
| 4 | Is there a check-number column? | **Not in either export**, and he was careful to say two files cannot rule out other variants. Still open. |

Also confirmed from the real files: `MM/DD/YYYY` dates, the exact transaction header
`Date,Description,Amount,Running Bal.`, four fields per transaction row, and **CRLF** line endings.

### Verified against the parser here

Four shapes, including two nobody had asked about:

| Shape | Result |
|---|---|
| The reported layout, CRLF, six-row preamble | detected; 2 transactions, `+125.00` and `-250.00` |
| Same content, LF only | identical |
| A description containing a comma — `"ACME SUPPLY CO, LLC PAYMENT"` | parsed whole, row intact |
| A variant carrying an extra `Check Number` column | still detected, amounts correct |

The comma case matters because real merchant names are full of them and no fixture either of us wrote had one.
The extra-column case is unknown #4: an unexpected column breaks neither detection nor the amounts — **the check
number is simply not read**. That is a missing field rather than a wrong number, which is a bounded gap worth
carrying and noting rather than guessing a column name for.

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

1. **Outstanding:** @Lazyjimpressions' scrubbed fixture as a commit on this
   branch — the layout with CRLF preserved, one description containing a
   comma, and an amount over 1,000 so the thousands separator is covered by
   something from a real file. Offered on PR #130 and accepted.
2. Point the tests at it instead of the hand-written constant.
3. Rebase this branch on `main`, run the suite, and take it through the
   normal three-platform gate.

Unknown #4 (a check-number variant) stays open and is closed by a user
report, not in advance. Its failure mode is a dropped field, not a wrong
number.

## This is now a general policy, not a one-off

Discussion #133 asks users for redacted exports from any bank, on the same
terms: keep the headers, the preamble, one debit, one credit, an amount over
1,000 and a description with a comma; replace every real value. This branch
is the worked example of why that ask exists — and of what it buys, since
the "parentheses" guess was wrong and only a real file could have said so.
