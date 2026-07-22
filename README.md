# clear-ledger

A legacy-styled **COBOL settlement & clearing ledger** batch — a demo target for the
[ModernizeX](https://github.com/omkarbhedercc/moderize-x) **COBOL→Java migration** engine.

It models a bank's nightly back-office job: read the day's executed trades, validate them,
compute fees, post cash/position balances, flag settlement status, and write a settled ledger
plus an exceptions report. Pairs with the front-office `trade-management-system` demo.

## Programs

| File | Role |
|---|---|
| `src/settle.cbl` | Settlement driver — reads trades, validates, posts balances, writes output |
| `src/feecalc.cbl` | `CALL`ed subprogram — computes the 15-bps fee via `LINKAGE SECTION` |

## Data

- `data/trades.dat` — fixed-width input (id, account, side, qty, price). See `plan.md` §4.
- `ledger.dat`, `exceptions.dat` — generated at run time (git-ignored).

## Build & run (GnuCOBOL 3.2)

```bash
cobc -free -x -o settle src/settle.cbl src/feecalc.cbl
./settle          # reads data/trades.dat → writes ledger.dat + exceptions.dat, prints totals

# syntax check only
cobc -free -fsyntax-only src/settle.cbl
```

## Migrate to Java (ModernizeX)

```bash
# from the ModernizeX project directory
/usr/local/go/bin/go run ./cmd/migration-testing/cobol-java-migration.go \
  -repo https://github.com/omkarbhedercc/clear-ledger \
  -branch main -framework spring_boot -java 17
```

See `plan.md` for the full design and the syntax cross-reference to the test suite.

test rerun apps
