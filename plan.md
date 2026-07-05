# Clear-Ledger — COBOL→Java Migration Demo — Build Plan

> **Purpose of this repo**: A deliberately *legacy-styled* COBOL batch application used as a
> **demo target** for the ModernizeX **COBOL→Java migration** engine. It models a bank's nightly
> back-office **settlement & clearing ledger** — the canonical mainframe batch job — so the
> migration demo (audience: Goldman Sachs) is instantly recognizable and exercises the *hard*
> parts of COBOL→Java conversion (fixed-decimal money, `EVALUATE`, `OCCURS`/`SEARCH`, file
> `READ` loops, `CALL` subprograms).
>
> This is NOT a production system. It pairs with the front-office **trade-management-system**
> (Java/Spring) demo: TMS books trades, clear-ledger settles them.

---

## 0. Hard constraint: syntax must come only from the test suite

Every COBOL construct used here **must already exist** in
`modernizex-cobol-test-suite` (GnuCOBOL 3.2, `-free` format). This guarantees each program
compiles under `cobc` and that the migration engine has been exercised on the construct.
§7 cross-references every construct to the suite program that proves it.

**Do not introduce IBM-mainframe-only extensions or any construct not in the suite.**

---

## 1. Business Domain

A **Settlement & Clearing Ledger** batch. After market close, the day's executed trades are
*settled*: fees are computed, cash and position balances are debited/credited, each trade is
flagged SETTLED or FAILED, and a settled ledger + an exceptions report are written.

Core batch workflow:
1. **Read** the day's executed-trades file, record by record.
2. **Validate** each trade (known account, side B/S, quantity > 0). Bad trades → exceptions report.
3. **Compute** gross = qty × price; **fee** (15 bps) via a called subprogram; net = gross ± fee.
4. **Post** to per-account running balances (BUY debits cash, SELL credits cash).
5. **Flag** settlement status and stamp the settlement date.
6. **Write** the settled ledger + exceptions report, then print **control totals**.

Business logic stays shallow — the star of the demo is the **generated Java**, not the features.

---

## 2. Architecture (batch flow)

```
   trades.dat ─▶ ┌─────────────────────────────┐ ─▶ ledger.dat      (settled records)
 (executed      │  SETTLE  (main driver)       │ ─▶ exceptions.dat  (rejected trades)
  trades,       │   reads, validates, posts    │ ─▶ DISPLAY          (control totals)
  fixed-width)  │   balances, writes output    │
                │        │  CALL USING          │
                │        ▼                      │
                │   FEECALC (subprogram)        │
                │   fee = gross × 0.0015 ROUNDED│
                └─────────────────────────────┘
```

Two programs, mirroring how the suite keeps each program tight and compilable:
- **`settle.cbl`** — `PROGRAM-ID. SETTLE` — the settlement driver.
- **`feecalc.cbl`** — `PROGRAM-ID. FEECALC` — a `CALL`ed subprogram that computes the fee.

---

## 3. Repo layout

```
clear-ledger/
├── plan.md
├── README.md
├── src/
│   ├── settle.cbl        # main settlement driver
│   └── feecalc.cbl       # CALLed fee subprogram (LINKAGE SECTION)
└── data/
    └── trades.dat        # sample input (fixed-width, LINE SEQUENTIAL)
```

`ledger.dat` and `exceptions.dat` are produced at run time (not committed).

---

## 4. File & record formats

### 4a. Input — `data/trades.dat` (fixed-width, LINE SEQUENTIAL)

One trade per line, fixed columns (implied decimals stored as raw digits, mainframe-style):

```
FD  TRADE-FILE.
01  TRADE-REC.
    05 TR-ID       PIC X(6).       cols 1-6    e.g. TRD001
    05 TR-ACCT     PIC X(4).       cols 7-10   e.g. AC01
    05 TR-SIDE     PIC X(1).       col  11     B (buy) | S (sell)
    05 TR-QTY      PIC 9(5).       cols 12-16  e.g. 00100
    05 TR-PRICE    PIC 9(4)V99.    cols 17-22  6 digits, /100 → e.g. 019250 = 192.50
```

Example line for BUY 100 @ 192.50 on account AC01:
```
TRD001AC01B0010001 9250
```
(rendered without the space: `TRD001AC01B0010001 9250` → `TR-QTY=00100`, `TR-PRICE=019250`)

### 4b. Output — `ledger.dat` (settled records, LINE SEQUENTIAL)

```
FD  LEDGER-FILE.
01  LEDGER-REC     PIC X(80).      formatted line built with MOVE / STRING
```
Each settled trade writes: id, account, side, net amount, status, settlement date.

### 4c. Output — `exceptions.dat` (rejected trades)

```
FD  EXCEPT-FILE.
01  EXCEPT-REC     PIC X(80).      id + reason (e.g. "TRD007 UNKNOWN ACCOUNT")
```

---

## 5. Program specs

### 5a. `settle.cbl` — settlement driver

**WORKING-STORAGE (key items):**
```
01 WS-EOF            PIC 9(1) VALUE 0.
   88 END-OF-FILE    VALUE 1.
01 WS-STATUS         PIC 9(1).
   88 SETTLED        VALUE 1.
   88 FAILED         VALUE 0.
01 WS-GROSS          PIC 9(9)V99.
01 WS-FEE            PIC 9(7)V99.
01 WS-NET            PIC S9(9)V99.
01 WS-SETTLE-DATE    PIC 9(8).                     from FUNCTION CURRENT-DATE
* control totals
01 WS-CNT-SETTLED    PIC 9(5) VALUE 0.
01 WS-CNT-FAILED     PIC 9(5) VALUE 0.
01 WS-TOT-NET        PIC S9(11)V99 VALUE 0.
01 WS-TOT-FEE        PIC 9(9)V99 VALUE 0.
* account balances table (pre-loaded, looked up with SEARCH)
01 WS-ACCTS.
   05 WS-ACCT-ENTRY OCCURS 5 TIMES INDEXED BY AX.
      10 WS-ACCT-ID   PIC X(4).
      10 WS-ACCT-BAL  PIC S9(11)V99.
```

**PROCEDURE DIVISION (paragraph structure):**
1. `MAIN` — `PERFORM INIT`, `PERFORM PROCESS-FILE`, `PERFORM WRAP-UP`, `STOP RUN`.
2. `INIT` — `OPEN INPUT TRADE-FILE`, `OPEN OUTPUT LEDGER-FILE EXCEPT-FILE`; pre-load the
   accounts table (AC01…AC05, zero balances); `MOVE FUNCTION CURRENT-DATE (1:8) TO WS-SETTLE-DATE`.
3. `PROCESS-FILE` — `PERFORM UNTIL END-OF-FILE` → `READ TRADE-FILE AT END SET END-OF-FILE …
   NOT AT END PERFORM PROCESS-TRADE END-READ`.
4. `PROCESS-TRADE`:
   - `PERFORM FIND-ACCT` (SEARCH the table for `TR-ACCT`).
   - Validate with `IF` / `EVALUATE`: unknown account, `TR-QTY = 0`, or side not `B`/`S`
     → build reason, `WRITE EXCEPT-REC`, `ADD 1 TO WS-CNT-FAILED`, exit.
   - `COMPUTE WS-GROSS = TR-QTY * TR-PRICE ON SIZE ERROR …`
   - `CALL "FEECALC" USING WS-GROSS WS-FEE`.
   - `EVALUATE TR-SIDE WHEN "B" COMPUTE WS-NET = WS-GROSS + WS-FEE  WHEN "S" COMPUTE WS-NET = WS-GROSS - WS-FEE END-EVALUATE`.
   - Update the matched account balance (`SUBTRACT`/`ADD … TO WS-ACCT-BAL(AX)`).
   - `SET SETTLED TO TRUE`; accumulate control totals; build `LEDGER-REC`; `WRITE LEDGER-REC`.
5. `FIND-ACCT` — `SET AX TO 1`, `SEARCH WS-ACCT-ENTRY … WHEN WS-ACCT-ID(AX) = TR-ACCT …`.
6. `WRAP-UP` — `CLOSE` all files; `DISPLAY` control totals (settled count, failed count,
   total net, total fee).

### 5b. `feecalc.cbl` — CALLed fee subprogram

```
IDENTIFICATION DIVISION.
PROGRAM-ID. FEECALC.
DATA DIVISION.
LINKAGE SECTION.
01 LK-GROSS PIC 9(9)V99.
01 LK-FEE   PIC 9(7)V99.
PROCEDURE DIVISION USING LK-GROSS LK-FEE.
    COMPUTE LK-FEE ROUNDED = LK-GROSS * 0.0015     * 15 basis points
    GOBACK.
```

---

## 6. Sample input (`data/trades.dat`)

| Trade | Acct | Side | Qty | Price | Expected |
|---|---|---|---|---|---|
| TRD001 | AC01 | B | 100 | 192.50 | settled |
| TRD002 | AC02 | S | 050 | 305.00 | settled |
| TRD003 | AC01 | S | 025 | 192.50 | settled |
| TRD004 | AC09 | B | 010 | 100.00 | **failed** — unknown account |
| TRD005 | AC03 | B | 000 | 050.00 | **failed** — zero quantity |
| TRD006 | AC02 | X | 010 | 010.00 | **failed** — bad side |

Gives a clean mix of settled + all three exception paths for the demo.

---

## 7. COBOL constructs → proof they're supported (test-suite cross-reference)

| Construct used | Suite program that proves it |
|---|---|
| `SELECT … ASSIGN … ORGANIZATION IS LINE SEQUENTIAL`, `FD`, `01` record | 073-fd-record, 076-read-sum |
| `OPEN INPUT/OUTPUT`, `CLOSE` | 071-open-output, 072-read-loop |
| `READ … AT END / NOT AT END … END-READ` loop | 074-read-at-end, 076-read-sum |
| `WRITE` (record + `AFTER ADVANCING`) | 075-write-advancing |
| `PIC 9(n)`, `9(n)V99`, `S9(n)`, `X(n)`, `VALUE` | 012/013/014/011 |
| group items / `01`…`05`…`10` | 019-group-item, 073-fd-record |
| `MOVE`, `STRING` (build output lines) | 015/016, 051-string-concat |
| `COMPUTE`, `ROUNDED`, `ON SIZE ERROR` | 026/029/030 |
| `ADD` / `SUBTRACT … TO/FROM` | 021/023 |
| `IF/ELSE/END-IF`, nested `IF`, `AND`/`OR` | 034/035/036/037 |
| `EVALUATE … WHEN … END-EVALUATE` | 038-evaluate |
| level-88 conditions, `SET … TO TRUE` | 061-level-88, 062-set-condition |
| `PERFORM` paragraph, `PERFORM UNTIL` | 041/043 |
| `OCCURS … INDEXED BY`, `SET` index, `SEARCH … WHEN` | 063/067/068/069 |
| `CALL "sub" USING …`, `LINKAGE SECTION`, `GOBACK` | 087-linkage, 088-call-multi-param, 009-goback |
| `FUNCTION CURRENT-DATE`, reference modification `(1:8)` | 095-current-date, 060-ref-modification |
| `DISPLAY` | 001–004 |

Nothing outside this set. If a program needs a construct not listed, add a matching example to
the test suite first (and confirm it compiles) before using it here.

---

## 8. Build & run locally (GnuCOBOL 3.2)

```bash
# Compile the subprogram + main (free format, matching the suite Makefile)
cobc -free -x -o settle src/settle.cbl src/feecalc.cbl

# Run from a dir containing data/trades.dat (adjust ASSIGN paths as needed)
./settle
# → writes ledger.dat + exceptions.dat, prints control totals

# Syntax-check only
cobc -free -fsyntax-only src/settle.cbl
cobc -free -fsyntax-only src/feecalc.cbl
```

Always syntax-check before committing — a `.cbl` that doesn't compile is useless for migration.

---

## 9. Run through the ModernizeX migration engine

1. Push this repo to GitHub (e.g. `omkarbhedercc/clear-ledger`).
2. From the ModernizeX project directory:
   ```bash
   /usr/local/go/bin/go run ./cmd/migration-testing/cobol-java-migration.go \
     -repo https://github.com/omkarbhedercc/clear-ledger \
     -branch main \
     -framework spring_boot \
     -java 17
   ```
3. The engine parses the COBOL (Phase 2 needs the `cobol-parser` sidecar on :8090), builds the
   IR, and generates Java. Expected mapping to demonstrate:
   - fixed-decimal money (`9(n)V99`, `S9`) → `BigDecimal`
   - `EVALUATE` → `switch`
   - `OCCURS` / `SEARCH` → array/`List` + lookup
   - `READ … AT END` loop → streaming file read
   - `CALL "FEECALC" USING` → a method/service call
   - level-88 flags → enums/booleans

---

## 10. Build order (suggested)

1. Write `feecalc.cbl`; `cobc -free -fsyntax-only` it.
2. Write `settle.cbl`; syntax-check; compile both together and run against `data/trades.dat`.
3. Verify output: 3 settled in `ledger.dat`, 3 rejected in `exceptions.dat`, correct control totals.
4. Keep each construct within §7 — do not reach for unsupported syntax.
5. Push to GitHub; run the ModernizeX migration and capture the generated Java for the demo.
