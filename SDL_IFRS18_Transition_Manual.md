# IFRS 18 Implementation and Transition Manual — SDL Finance Team

| | |
|---|---|
| **For** | SDL finance and financial reporting team |
| **Version** | 1.2, 14 December 2026 |
| **Based on** | *IFRS 18 Implementation and Transition Paper — SDL*, v1.1 ("the Paper") |
| **Company data** | SDL financial profile for the year ended 30 June 2026 **[SDL-FI]**, plus illustrative assumptions marked **(IA)** |
| **Conventions** | **[M]** mandatory requirement · **[R]** recommended practice · **[P]** proposal, not yet in force · ⚠ item for review. Amounts in Rs million |

---

## How to use this manual

Work through Sections 1 to 8 in order. Each section gives the requirement, numbered steps, a template and a worked example.

**Illustrative figures.** All SDL figures in this manual are illustrative. They are there to explain IFRS 18 presentation and disclosure, and the steps, templates and checklists can be applied to any set of financial statements. For SDL, the comparative year to restate is **FY2027** (1 July 2026 – 30 June 2027).

Where the Paper and an authoritative source disagree, the authoritative source prevails, and the difference is flagged with ⚠ in Section 10.

**Golden rule.** IFRS 18 changes presentation, not recognition or measurement. Profit before taxation (1,510), profit for the year (1,060) and net cash movement must be the same before and after restatement. If they are not, stop and investigate.

---

## 1. Transition timetable, milestones and responsibilities

### 1.1 Key dates [M]

SDL's financial year ends on 30 June [SDL-FI §1]. IFRS 18 applies to annual periods beginning on or after 1 January 2027 ([IFRS 18.C1][i18]), and SECP has notified it in Pakistan for the same periods ([S.R.O. 2444(I)/2025][sro]). This gives:

| Milestone | Date | Basis |
|---|---|---|
| FY2027 half-year close (comparative year, still IAS 1) | 31 Dec 2026 | Comparative data must be preserved |
| FY2027 annual statements (IAS 1) with IAS 8.30–31 disclosure | Year ending 30 Jun 2027 | [IAS 8.30–31][i8] |
| First IFRS 18 interim report | Quarter ending 30 Sep 2027 | [IFRS 18.C4–C5][i18]; [IAS 34.61][i34] |
| First IFRS 18 half-year report | 31 Dec 2027 | As above |
| Third-quarter IFRS 18 interim | 31 Mar 2028 | As above |
| First IFRS 18 annual statements, FY2027 restated | Year ending 30 Jun 2028 | [IFRS 18.C2–C3][i18] |

SDL must transmit quarterly financial statements under section 237 of the Companies Act, 2017 ([SECP guidance][secpq]), and prepare annual statements under section 225 ([Companies Act, 2017][ca]). Statutory deadlines are not changed by IFRS 18.

### 1.2 Roles

| Role | Abbreviation | Main responsibilities |
|---|---|---|
| Chief Financial Officer | CFO | Owner; approves policies and MPMs |
| Financial Reporting Manager | FRM | Project lead; restatement, notes, interims |
| Management Accountant | MA | Expenses by nature; cost centres |
| Tax Manager | TM | Income tax category; MPM tax effects |
| ERP / IT lead | IT | Account tagging; reports |
| Treasury | TR | Interest and dividend cash flows; covenants |
| Investor Relations | IR | Published measures |
| Audit Committee | AC | Approves policies, MPM changes |
| External auditor | EA | Agrees approach before first interim |

### 1.3 Phase plan (consistent with Paper Section 7)

| Phase | Timing | Tasks | Lead | Output |
|---|---|---|---|---|
| 0. Data preservation | Now – 31 Dec 2026 | Keep account-level detail for Q1–Q2 FY2027 | FRM | Archived trial balances |
| 1. Governance | Jan 2027 | Confirm classifications and main business activity; document the expense-presentation assessment | CFO | Signed policy memo |
| 2. Data and systems | Jan – Mar 2027 | Tag the chart of accounts; tag Q3 FY2027 from day one; re-tag Q1–Q2; capture expenses by nature by functional line; map interest and dividend cash flows | FRM / MA / IT | Tagged ledger, mapping file |
| 3. MPMs and stakeholders | Jan – Apr 2027 | Inventory of published measures; EBITDA definition; investor and AC briefings | CFO / IR | MPM register |
| 4. Dry runs | Apr – Jun 2027 | Restate Q1–Q3 FY2027 end to end; draft notes; agree the approach with the EA | FRM | Dry-run pack |
| 5. FY2027 close | Jul – Sep 2027 | IAS 1 statements with the IAS 8.30–31 disclosure; final FY2027 restatement and C3 reconciliation | FRM | Restated FY2027 |
| 6. Go-live | Quarter to 30 Sep 2027 | First IFRS 18 interim | CFO | Q1 FY2028 interim |

**[R]** Hold a project check-in every two weeks, and log every classification judgement.

---

## 2. Line-by-line mapping from IAS 1 to IFRS 18 categories

### 2.1 The rules you are applying [M]

- **Five categories.** Every income and expense item goes into one of: operating, investing, financing, income taxes, discontinued operations ([IFRS 18.47][i18]).
- **Main business activity first.** Assess whether SDL has a specified main business activity, such as investing in particular types of assets or providing financing to customers ([IFRS 18.49][i18]). For the illustration, SDL has none.
- **Operating** is the residual category ([IFRS 18.52][i18]).
- **Investing** covers income and expenses from:
  - associates, joint ventures and unconsolidated subsidiaries;
  - cash and cash equivalents;
  - other assets that generate a return largely independently of SDL's other resources ([IFRS 18.53][i18]).
  
  Income from cash and cash equivalents is investing without any further assessment ([IFRS 18.B39][i18]).
- **Financing** covers income and expenses from liabilities that only raise finance. For other liabilities, it includes only interest and the effects of interest-rate changes ([IFRS 18.59–61][i18]). Interest on lease liabilities is financing ([IFRS 18.B54][i18]).
- **Income taxes** holds only tax expense under IAS 12 ([IFRS 18.67][i18]).
- **Foreign exchange differences** follow the item that gave rise to them ([IFRS 18.B65–B66][i18]). Use operating if tracing the item would involve undue cost or effort ([IFRS 18.B68][i18]).
- **Required subtotals:** operating profit or loss; profit or loss before financing and income taxes; profit or loss ([IFRS 18.69][i18]).

### 2.2 SDL mapping table — statement of profit or loss

Every line and sub-line in [SDL-FI] is mapped below.

| # | SDL line or sub-line [SDL-FI] | Rs m | IAS 1 line now | IFRS 18 category | IFRS 18 caption (proposed) | Why | Reference |
|---|---|---:|---|---|---|---|---|
| 1 | Revenue | 18,000 | Revenue | Operating | Revenue | Main activity | [18.52][i18] |
| 2 | Cost of sales (incl. inventory write-downs 45) | (14,400) | Cost of sales | Operating | Cost of sales | Function line; required when presenting by function | [18.52, 82][i18] |
| 3 | Distribution costs | (1,350) | Distribution costs | Operating | Distribution costs | Function line | [18.52][i18] |
| 4 | Administrative expenses | (620) | Administrative expenses | Operating | Administrative expenses | Function line | [18.52][i18] |
| 5 | Profit on bank deposits and T-bills | 140 | Other income | **Investing** | Profit on deposits and T-bills | Cash and cash equivalents or independent-return assets | [18.53(b)–(c), B39][i18] |
| 6 | Dividends from listed shares | 40 | Other income | **Investing** | Dividend income | Independent-return asset | [18.53(c)][i18] |
| 7 | Gain on disposal of delivery vehicles | 30 | Other income | Operating | Gain on disposal of vehicles | Operating assets | [18.52][i18] |
| 8 | Scrap sales | 100 | Other income | Operating | Scrap sales | Arises from operations | [18.52][i18] |
| 9 | WPPF | (39.8) | Other expenses | Operating | WPPF (employee benefit) | Profit-sharing | [18.52][i18]; [IAS 19.9(c)][i19] |
| 10 | WWF | (30.2) | Other expenses | Operating | WWF | Not treated as IAS 12 tax | [18.52, 67][i18] |
| 11 | Exchange loss on supplier payable | (25) | Other expenses | Operating | Exchange loss | Follows the operating payable | [18.B65–B66][i18] |
| 12 | Interest on running finance and term loan | (350) | Finance costs | Financing | Interest on borrowings | Finance-only liabilities | [18.59–60][i18] |
| 13 | Interest on lease liabilities | (60) | Finance costs | Financing | Interest on lease liabilities | Specified financing expense | [18.61, B54][i18] |
| 14 | Share of profit of associate | 75 | Below finance costs | **Investing** | Share of profit of associate | Equity-accounted | [18.53(a)][i18] |
| 15 | Taxation (includes minimum tax (IA)) | (450) | Taxation | Income taxes | Taxation | Only IAS 12 tax goes in this category; any levy portion is classified outside it | [18.67][i18]; [ICAP guidance][icapg] |

**Check:** items 9 and 10 total 70 [SDL-FI Note 2], and items 9–11 total 95. Items 5–8 total 310 [SDL-FI Note 1]. Items 12–13 total 410 [SDL-FI Note 3].

### 2.3 Statement of financial position headings

Check every balance sheet line against the minimum line items in [IFRS 18.103][i18]. The illustrative balance sheet in Paper Appendix D is for illustration only. In particular, goodwill (if any) and the equity-accounted associate must each be a separate line.

### 2.4 Steps — building the mapping in the ledger

1. **Export** every income statement account (IT).
2. **Add the attributes.** Create two attributes on each account: `IFRS18_Category` (OPR / INV / FIN / TAX / DISC) and `IFRS18_Caption`.
3. **Tag each account.** MA tags each account using the table in 2.2. Split mixed accounts so that each account has only one category. For example, separate profit on deposits from scrap sales if both sit in one "other income" account.
4. **Review** 100% of the tags (FRM); CFO signs off.
5. **Lock** the attribute so untagged accounts cannot be posted (IT).
6. **Test** the IFRS 18 report on FY2026 against Section 3.3.

### 2.5 Special situations (not present in SDL's illustration)

Use this when an entity's facts differ from SDL's.

| Situation | Requirement [M] | Reference | What to do |
|---|---|---|---|
| **Specified main business activity** (e.g. investing in particular assets or providing financing to customers) | Assess whether one exists. Disclose the outcome, and any change in the outcome with its date and effects | [18.49–51][i18] | Document the assessment each year before tagging |
| Investments held as a main activity | Equity-accounted associates and joint ventures → investing; others → operating. Cash and cash equivalents → operating, or a policy choice for customer financiers. Other independent-return assets → operating | [18.55–58][i18] | Re-tag the investing accounts accordingly |
| Entities that provide financing to customers | Customer-financing amounts → operating. Policy choice for other liabilities; if they cannot be distinguished, operating. Applying this policy removes the "profit before financing and income taxes" subtotal | [18.64–66, 73][i18] | Record the policy choice; align cash flows ([IAS 7.34B–34D][i7]) |
| **Derivatives and hedges** | Designated hedging instrument → category of the hedged item; operating if that would require grossing up. Undesignated risk-management derivative → same rule, or operating if grossing up or undue cost would result. Other derivatives → financing if they relate to a finance-only transaction, otherwise operating. Grossing up is prohibited | [18.B70–B76][i18] | Tag derivative gain/loss accounts by the risk each instrument manages |
| Hyperinflation | Net monetary position gain or loss may sit with related items (such as interest and FX differences), otherwise operating | [18.B69][i18] | Apply only if IAS 29 applies |
| **Discontinued operations** | Separate category, classified as IFRS 5 requires; single total in profit or loss | [18.47(e), 68, 75(a)(v)][i18] | Exclude from the operating, investing and financing tags |
| **Equity-method investees** | Separate line for the share of profit. A subtotal of operating profit plus all equity-method income is permitted and is not an MPM | [18.75(a)(iii), 118(c)][i18] | Decide whether to show the 118(c) subtotal; if so, use it consistently |
| **Groups** | Present the split of profit or loss between owners of the parent and non-controlling interests, outside the five categories | [18.76][i18] | Tag consolidation adjustments by category; give MPM NCI effects ([18.123][i18]) |
| **"Other" labels and offsetting** | Use "other" only if no more informative label exists. Offsetting is not allowed unless a standard requires or permits it | [18.B25–B28][i18] | Review every "other" line and every netted line |
| **Where information goes** | The primary statements give structured summaries; the notes give material supporting information. Aggregate or disaggregate based on shared characteristics | [18.16–17, B16–B24][i18] | Decide whether each item goes on the face of the statements or in the notes |
| **Balance sheet classification** | Current/non-current split, unless liquidity order is more useful. Current-asset and current-liability criteria apply; deferred tax is never current | [18.96–102][i18] | Check the classification for every balance sheet account |

---

## 3. Step-by-step restatement of the comparative year

### 3.1 Requirements [M]

- **Retrospective application.** Apply IFRS 18 retrospectively under IAS 8. The quantitative information in IAS 8.28(f) is not required ([IFRS 18.C2][i18]).
- **Annual reconciliation.** For the comparative period immediately before first application, disclose a reconciliation for each profit or loss line item, showing the restated amount against the amount previously presented under IAS 1 ([IFRS 18.C3][i18]).
- **SDL application.** The first annual statements are for FY2028, so the comparative year to restate and reconcile is FY2027.

### 3.2 Steps

1. **Freeze the source.** Lock the FY2027 IAS 1 statements as issued. These are the "previously presented" amounts.
2. **Run the tagged trial balance.** Generate FY2027 by `IFRS18_Category`.
3. **Rebuild the statement of profit or loss.** Use the IFRS 18 captions and the three required subtotals.
4. **Reconcile each line.** Prepare the C3 reconciliation (template 3.4).
5. **Apply the golden rule.** Restated profit before taxation and profit for the year must equal the IAS 1 figures. Any difference is a tagging error.
6. **Repeat for each quarter.** Restate each FY2027 quarter and the cumulative periods, which the FY2028 interims need (Section 7).
7. **Review.** FRM prepares, CFO reviews, EA agrees.
8. **File.** Archive the workings with the decision log.

### 3.3 Worked example — FY2026 dry run

| Line item | IAS 1 as reported [SDL-FI §2] | Reclassification | IFRS 18 | Category |
|---|---:|---:|---:|---|
| Revenue | 18,000 | – | 18,000 | Operating |
| Cost of sales | (14,400) | – | (14,400) | Operating |
| **Gross profit** | **3,600** | – | **3,600** | |
| Distribution costs | (1,350) | – | (1,350) | Operating |
| Administrative expenses | (620) | – | (620) | Operating |
| Other income | 310 | (310) | – | |
| Scrap sales and gain on disposal of vehicles | – | 130 | 130 | Operating |
| WPPF (39.8), WWF (30.2) and exchange loss (25) (IA split) | (95) | – | (95) | Operating |
| **Operating profit** | **1,845** | **(180)** | **1,665** | Subtotal |
| Share of profit of associate | 75 | – | 75 | Investing |
| Profit on deposits and T-bills, and dividends | – | 180 | 180 | Investing |
| **Profit before financing and income taxes** | – | – | **1,920** | Subtotal |
| Finance costs (borrowings 350; leases 60) | (410) | – | (410) | Financing |
| **Profit before taxation** | **1,510** | – | **1,510** | |
| Taxation | (450) | – | (450) | Income taxes |
| **Profit for the year** | **1,060** | – | **1,060** | Subtotal |

**Proof:** 3,600 − 1,350 − 620 + 130 − 95 = 1,665. Then 1,665 + 75 + 180 = 1,920, and 1,920 − 410 = 1,510. Finally, 1,510 − 450 = 1,060. The reclassification column nets to nil: −310 + 130 + 180 = 0.

### 3.4 Template — C3 reconciliation note (FY2027)

| Line item | As previously presented (IAS 1) | Reclassification | As restated (IFRS 18) | Explanation |
|---|---:|---:|---:|---|
| *(each line as issued)* | | | | *Category moved from/to, with IFRS 18 paragraph* |
| **Profit before taxation** | *must equal* | **nil** | *must equal* | |
| **Profit for the year** | *must equal* | **nil** | *must equal* | |

**[R]** Take explanations from Section 2.2, which gives each reclassification its paragraph reference.

---

## 4. Preparing the new disclosures and notes

### 4.1 Expense presentation assessment [M]

Present operating expenses as the most useful structured summary, by nature, function or both. Each line must aggregate expenses on only one characteristic ([IFRS 18.78–79][i18]). Function presentation needs a cost of sales line and a description of the expenses in each function line ([IFRS 18.82][i18]).

**Steps**

1. FRM documents why function presentation stays the most useful for SDL. The Paper's view: SDL's management reporting is organised by cost of sales, distribution and administration.
2. Draft the descriptions for each function line. A starting point from [SDL-FI §2]:
   - **Cost of sales:** purchases, freight-in, warehouse costs and inventory write-downs.
   - **Distribution:** delivery fleet, sales staff and vehicle depreciation.
   - **Administration:** head office staff, rent, IT and software amortisation.
3. CFO approves; the description goes into the accounting policy note.

### 4.2 Expenses-by-nature note [M]

When expenses are presented by function, disclose in a single note:

- totals for depreciation, amortisation, employee benefits, impairment losses and their reversals, and inventory write-downs and their reversals;
- for each total, the amount included in each operating line item;
- any non-operating line items that also include part of it ([IFRS 18.83][i18]).

**Steps**

1. MA maps fixed-asset sub-ledger depreciation by cost centre to the functional lines.
2. MA maps payroll, including WPPF, by cost centre.
3. FRM confirms with the CFO whether there are any IAS 36 impairments or reversals, and any inventory write-down reversals.
4. Complete the template. These amounts are already in the functional lines, so do not add them again.

**Template with illustrative SDL totals** (allocate each total to the functional lines from the cost-centre data):

| Expense | Total | Cost of sales | Distribution | Administrative | Other operating expenses |
|---|---:|---:|---:|---:|---:|
| Depreciation | 280 | [allocate] | [allocate] | [allocate] | – |
| Amortisation (software) | 20 | – | – | [allocate] | – |
| Employee benefits (1,150 + WPPF 39.8) | 1,189.8 | [allocate] | [allocate] | [allocate] | 39.8 |
| Impairment losses and reversals (IAS 36) | None reported | | | | |
| Inventory write-downs and reversals | 45 | 45 | – | – | – |

### 4.3 Aggregation and labelling [M]

Group items with shared characteristics, separate dissimilar ones, and do not obscure material information ([IFRS 18.41–43][i18]). Labels must clearly identify what each line contains ([IFRS 18.B82][i18]).

**Step:** Replace SDL's "Other income" and "Other expenses" with the descriptive captions in Section 2.2. FRM keeps a materiality memo for any remaining aggregated line.

### 4.4 Other primary statements and notes [M]

| Item | What to do | Reference |
|---|---|---|
| Statement of financial position | Check the minimum line items; present the associate separately | [IFRS 18.103][i18] |
| Other comprehensive income | Split into items that will be reclassified to profit or loss and items that will not; give the share of associates' OCI its own line | [IFRS 18.88–89][i18] |
| Changes in equity | Total comprehensive income, restatement effects and a reconciliation for each equity component | [IFRS 18.107][i18] |
| Notes | Basis of preparation, accounting policies, and information not presented in the primary statements | [IFRS 18.113][i18] |
| Compliance and going concern statements | Now required by IAS 8, renamed *Basis of Preparation of Financial Statements* | [IASB, IFRS 18 page][stdpage]; [BDO *IFR Bulletin 2024/04*, section 2][bdo] |
| Additional EPS (if used) | Notes only; numerator must be an IFRS 18 subtotal or an MPM; basic and diluted with equal prominence | [IAS 33.73B–73C][i33] |
| Segment note | SDL is in scope as a listed company; material items now refer to IFRS 18.42 | [IFRS 8.2, 23(f), 36D][if8] |

### 4.5 Pre-adoption disclosure in the FY2027 statements [M]

Disclose that IFRS 18 has not been applied, together with any known or reasonably estimable information about its possible impact ([IAS 8.30][i8]). Consider including:

- the standard's title;
- the nature of the change;
- the mandatory date;
- SDL's planned date of first application;
- either the expected impact or a statement that it cannot be reasonably estimated ([IAS 8.31][i8]).

**Template wording** (to be updated with FY2027 figures):

> *IFRS 18 Presentation and Disclosure in Financial Statements, notified by SECP through S.R.O. 2444(I)/2025, is effective for annual periods beginning on or after 1 January 2027 and has not been early adopted. SDL will apply it from the year beginning 1 July 2027. IFRS 18 introduces operating, investing and financing categories and defined subtotals, without changing recognition or measurement. Based on the FY2027 figures, operating profit is expected to change by [amount], mainly because [profit on deposits, T-bills and dividends] will move to the investing category. Profit before taxation and profit for the year are not affected.*

---

## 5. Management-defined performance measures

### 5.1 Requirements [M]

**What counts as an MPM.** A subtotal of income and expenses that:

- is used in public communications outside the financial statements;
- communicates management's view of an aspect of performance;
- is not specified by IFRS 18 ([IFRS 18.117][i18]).

**The presumption.** A subtotal used in public communications is presumed to communicate management's view ([IFRS 18.119][i18]). This can be rebutted only with reasonable and supportable information ([IFRS 18.120][i18]).

**What doesn't count as a public communication.** Oral communications, written transcripts of them and social media posts ([IFRS 18.B119][i18]). Only communications relating to the reporting period count ([IFRS 18.B120–B122][i18]).

**Excluded subtotals.** These include gross profit, and operating profit before depreciation, amortisation and IAS 36 impairments ([IFRS 18.118][i18]).

**Disclosure.** Disclose all MPMs in one note, including:

- a statement that they may not be comparable with other entities' measures;
- a description and calculation for each MPM;
- a reconciliation to the most directly comparable specified subtotal;
- the tax and non-controlling-interest effects of each reconciling item, and how the tax effect was determined ([IFRS 18.122–123][i18]).

The tax effect may use statutory rates, a reasonable pro rata allocation, or another more appropriate method ([IFRS 18.B141][i18]).

**Changes.** Any change to an MPM requires an explanation and, unless impracticable, restated comparatives ([IFRS 18.124–125][i18]).

**Interim reports.** MPM disclosures are also required in interim reports ([IAS 34.16A(m)][i34]).

### 5.2 Steps — identifying MPMs each reporting period

1. **Collect.** IR collects every written public communication for the period: results announcements, published presentations, the annual report narrative and the website.
2. **List.** FRM lists every subtotal of income and expenses that appears in them.
3. **Test each one** with the decision tree below.
4. **Record.** Record the results in the MPM register (template 5.4). CFO approves; AC is informed.

**Decision tree**

| Question | If yes | If no |
|---|---|---|
| Is it a subtotal of income and expenses? | Next question | Not an MPM |
| Is it in a written public communication for the period? | Next question | Not an MPM (B119) |
| Is it specified by IFRS 18 or listed in 18.118? | Not an MPM | Next question |
| Is there reasonable and supportable evidence that it doesn't reflect management's view? | Not an MPM (record the evidence) | **MPM: disclose it** |

### 5.3 Application to SDL's measures

| Measure | Amount (FY2026) | Specified subtotal? | Status |
|---|---:|---|---|
| Operating profit on SDL's old definition | 1,845 | No | MPM if SDL keeps publishing it |
| Historical EBITDA (1,845 + 280 + 20) [SDL-FI §5] | 2,145 | No | MPM if published; retiring it is an MPM change under [18.124][i18] |
| EBITDA aligned to 18.118(b) (1,665 + 280 + 20) (IA) | 1,965 | Yes, if no IAS 36 impairments | Not an MPM |
| Adjusted profit after tax | 1,038.9 | No | MPM if published in writing |

Complete the MPM assessment on the written investor materials for each period (Phase 3).

### 5.4 Template — MPM register

| Measure | Where published | Definition | Nearest specified subtotal | Tax method (B141) | Approved by | Date |
|---|---|---|---|---|---|---|
| | | | | | | |

### 5.5 Worked example — MPM note for adjusted profit after tax

> *SDL uses the measure below in its written public communications. It is not specified by IFRS Accounting Standards and may not be comparable with similarly titled measures used by other entities.* **Adjusted profit after tax** is profit for the year excluding the gain on disposal of delivery vehicles, net of tax. Management uses it to show profit from recurring operations.

| Reconciliation ([IFRS 18.123][i18]) | Amount | Income tax effect | NCI effect |
|---|---:|---:|---:|
| Profit for the year | 1,060.0 | | |
| Less: gain on disposal of delivery vehicles | (30.0) | 8.9 | – |
| **Adjusted profit after tax** | **1,038.9** | | |

**Tax effect:** 30 × (450 ÷ 1,510) = 8.9, a reasonable pro rata allocation under IFRS 18.B141(b). The taxable gain is assumed to equal the accounting gain (IA). SDL has no non-controlling interests.

### 5.6 Covenant monitoring (Treasury)

| Basis | EBITDA | Finance costs | Cover | Minimum | Headroom |
|---|---:|---:|---:|---:|---:|
| Historical definition | 2,145 | 410 | 5.23× | 4.00× | 1.23× |
| Aligned to 18.118(b) | 1,965 | 410 | 4.79× | 4.00× | 0.79× |

This is a sensitivity only. IFRS 18 does not change the loan agreement, so always recalculate cover on the contractual definition. **[R]** TR should recalculate cover every quarter on the contractual definition.

---

## 6. Statement of cash flows under IAS 7

### 6.1 Requirements [M]

| Change | Reference |
|---|---|
| The indirect method starts from operating profit or loss | [IAS 7.18(b), 20][i7] |
| Interest and dividends received and paid are each presented separately | [IAS 7.31][i7] |
| Dividends paid are financing | [IAS 7.33A][i7] |
| Without a specified main business activity: interest paid is financing; interest and dividends received are investing | [IAS 7.34A][i7] |
| With one: cash flows follow the IFRS 18 classification of the related income or expense, with a policy choice where a total is split across categories | [IAS 7.34B–34D][i7] |
| Overdrafts are cash equivalents only if repayable on demand and an integral part of cash management | [IAS 7.8][i7] |
| These amendments apply when IFRS 18 is applied | [IAS 7.64][i7] |

### 6.2 Steps

1. **Change the starting line.** In the cash flow model, replace profit before taxation with operating profit.
2. **Remove the non-operating adjustments.** Delete the add-back of finance costs and the deduction of investment income and share of associate. These items are now below operating profit.
3. **Move the cash lines.** Move interest paid to financing, and interest and dividends received to investing.
4. **Check** that net cash movement is unchanged.
5. **Restate FY2027.** Restate the FY2027 statement of cash flows and each FY2027 interim period on the same basis.

### 6.3 Worked example — FY2026 (supplied lines only)

| Cash flow [SDL-FI §4] | Amount | IAS 1 (SDL now) | IFRS 18 | Δ Operating | Δ Investing | Δ Financing |
|---|---:|---|---|---:|---:|---:|
| Interest paid | (395) | Operating | Financing | +395 | – | (395) |
| Interest received | 135 | Operating | Investing | (135) | +135 | – |
| Dividends received | 40 | Operating | Investing | (40) | +40 | – |
| Dividends paid | (300) | Financing | Financing | – | – | – |
| **Net change** | | | | **+220** | **+175** | **(395)** |

The changes net to nil. **Starting-point bridge:** 1,510 + 410 − 75 − 180 = 1,665.

The example uses only the cash flow lines that change category. A full illustrative statement of cash flows and balance sheet is given in Paper Appendix D, for illustration only.

---

## 7. Quarterly reporting under IAS 34

### 7.1 Requirements [M]

| Requirement | Reference |
|---|---|
| In the first year, condensed interims present each heading expected in the annual statements and the subtotals required by IFRS 18.69–74, despite IAS 34.10 | [IFRS 18.C4][i18]; [IAS 34.10][i34] |
| Reconcile each profit or loss line item for the comparative periods, current and cumulative, as part of IAS 34.16A(a) | [IFRS 18.C5][i18] |
| Current-period reconciliations are optional | [IFRS 18.C6][i18] |
| MPM disclosures in interims | [IAS 34.16A(m)][i34] |
| Interim transition follows IFRS 18.C4–C6 | [IAS 34.61][i34] |

### 7.2 FY2028 interim calendar

| Interim report | Comparative periods to reconcile (restated FY2027) |
|---|---|
| Quarter to 30 Sep 2027 | Quarter to 30 Sep 2026 |
| Half-year to 31 Dec 2027 | Quarter to 31 Dec 2026, and six months to 31 Dec 2026 |
| Quarter to 31 Mar 2028 | Quarter to 31 Mar 2027, and nine months to 31 Mar 2027 |

### 7.3 Steps for each interim

1. **Restate the comparatives:** the comparative quarter and the cumulative period, from the tagged FY2027 ledger.
2. **Present the new format:** the categories and the three subtotals.
3. **Reconcile** under C5 (template 3.4, per period).
4. **Disclose MPMs** published for the period (Section 5).
5. **Restate cash flow comparatives** (Section 6).
6. **Review and approve.** FRM prepares, CFO reviews, AC approves. Transmit under section 237.

---

## 8. Implementation and compliance checklist

### 8.1 Project checklist

- [ ] Q1–Q2 FY2027 account-level data archived before 31 Dec 2026
- [ ] Specified main business activity assessed and documented ([18.49][i18])
- [ ] The 140 split between cash and cash equivalents and other investments documented ([18.53, B39][i18])
- [ ] Expense-presentation assessment signed off ([18.78–82][i18])
- [ ] Chart of accounts tagged, split and locked
- [ ] Expenses by nature captured by functional line ([18.83][i18])
- [ ] IAS 36 impairments and any reversals identified
- [ ] MPM register set up; decision tree applied ([18.117–120, B119][i18])
- [ ] EBITDA definition approved; investors briefed (2,145 → 1,965)
- [ ] Cash flow model starts from operating profit ([IAS 7.18(b)][i7])
- [ ] Q1–Q3 FY2027 dry runs completed and agreed with the EA
- [ ] IAS 8.30–31 disclosure in the FY2027 statements
- [ ] FY2027 restated; C3 reconciliation prepared
- [ ] Interim comparatives restated for all three FY2028 interims

### 8.2 Compliance checklist for each set of financial statements

| # | Check | Reference | Done |
|---|---|---|---|
| 1 | Five categories applied | [18.47][i18] | ☐ |
| 2 | Three subtotals presented | [18.69][i18] | ☐ |
| 3 | No "other" labels that obscure material items | [18.41–43, B82][i18] | ☐ |
| 4 | Function lines described; cost of sales presented | [18.82][i18] | ☐ |
| 5 | Expenses-by-nature note complete, including reversals and non-operating lines | [18.83][i18] | ☐ |
| 6 | MPM note complete, with the comparability statement | [18.122–123][i18] | ☐ |
| 7 | MPM changes explained and comparatives restated | [18.124–125][i18] | ☐ |
| 8 | Minimum balance sheet line items presented | [18.103][i18] | ☐ |
| 9 | OCI in two categories | [18.88–89][i18] | ☐ |
| 10 | Cash flow starts from operating profit; interest and dividends classified correctly | [IAS 7.18(b), 33A, 34A][i7] | ☐ |
| 11 | First year only: C3 / C5 reconciliations | [18.C3, C5][i18] | ☐ |
| 12 | Golden rule: profit before taxation, profit for the year and net cash unchanged on restatement | Manual §3 | ☐ |

---

## 9. Glossary

| Term | Meaning | Reference |
|---|---|---|
| Operating profit | Defined subtotal: total of the operating category | [18.69(a)][i18] |
| Profit before financing and income taxes | Defined subtotal after the investing category | [18.69(b), 73][i18] |
| MPM | Management-defined performance measure | [18.117][i18] |
| Public communications | Written communications outside the financial statements; excludes oral communications, their transcripts and social media posts | [18.B119][i18] |
| C3 / C5 reconciliations | First-year line-item reconciliations (annual / interim) | [18.C3, C5][i18] |
| Levy | Non-income tax charge, e.g. minimum tax above the normal rate, under ICAP guidance | [ICAP guidance][icapg] |
| ED/2026/2 | IASB proposal on tax charges that substitute for income taxes [P] | [IASB ED/2026/2][ed] |
| (IA) | Illustrative assumption used in the worked examples | Paper Appendix C |

---

## 10. References, limitations and unresolved matters

### 10.1 Consistency with the Paper

Figures, classifications, terms and dates agree with Paper v1.1: operating profit 1,665; profit before financing and income taxes 1,920; profit before taxation 1,510; profit for the year 1,060; WPPF 39.8 and WWF 30.2; employee benefits 1,189.8; EBITDA 2,145 and 1,965; adjusted profit after tax 1,038.9; cash reclassification +220 / +175 / (395); covenant cover 5.23× and 4.79×.

**Discrepancies flagged for review:** None. The WWF base was checked against the law by the engagement lead, and the Appendix D scenario figures are for illustration only.

### 10.2 Limitations and unresolved matters

| # | Matter | Effect |
|---|---|---|
| 1 | All SDL figures are illustrative | They explain presentation and disclosure; replace them with actual figures when applying the manual |
| 2 | IASB ED/2026/2 on tax charges that substitute for income taxes is a proposal [P] | May change where levies such as minimum tax are presented; IFRS 18.67 applies until it is finalised |
| 3 | Links open each standard rather than the exact paragraph | Paragraph numbers are given with every link |
| 4 | ICAP minimum-tax guidance cited by circular number and date; its PDF could not be opened to give a page reference | Check the page reference when the PDF is accessible |

### 10.3 References

| Source | Paragraphs / pages | Link |
|---|---|---|
| IFRS 18 (2026 issued text) | 16–17, 41–43, 47, 49–53, 55–61, 64–69, 73, 75–83, 88–89, 96–103, 107, 113, 117–125, B16–B28, B39, B54, B65–B76, B82, B119–B122, B141, C1–C6 | [ifrs.org][i18] |
| IAS 7 | 8, 18(b), 20, 31, 33A, 34A–34D, 64 | [ifrs.org][i7] |
| IAS 8 | 28(f), 30–31 | [ifrs.org][i8] |
| IAS 19 | 9(c) | [ifrs.org][i19] |
| IAS 33 | 73B–73C | [ifrs.org][i33] |
| IAS 34 | 10, 16A(a), 16A(m), 61 | [ifrs.org][i34] |
| IFRS 8 | 2, 23(f), 36D | [ifrs.org][if8] |
| IASB IFRS 18 standard page | IAS 1 paragraphs relocated | [ifrs.org][stdpage] |
| BDO *IFR Bulletin 2024/04* | Section 2 | [bdo.global][bdo] |
| SECP S.R.O. 2444(I)/2025, 12 Dec 2025 | Whole notification | [secp.gov.pk][sro] |
| Companies Act, 2017 | ss. 225, 237 | [Act][ca]; [SECP guidance][secpq] |
| ICAP, *Reports of the Boards 2025* | pp. 162–163 | [icap.org.pk][icapr] |
| ICAP IAS 12 guidance on minimum and final taxes | Circular 7, 15 May 2024 | [icap.net.pk][icapg] |
| IASB ED/2026/2 [P] | December 2026; comments due 9 Apr 2027 | [IASB ED (PDF)][ed]; [IASB news][edn] |
| SDL technical paper v1.1 | All sections | Repository file `SDL_IFRS18_Transition_Paper.md` |

**Word count: 4,498 words.** Method: all instructional text, including tables, templates and checklists. Excludes the document header, this reference list and link definitions.

[i18]: https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ifrs18.html
[i7]: https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ias7.html
[i8]: https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ias8.html
[i19]: https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ias19.html
[i33]: https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ias33.html
[i34]: https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ias34.html
[if8]: https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ifrs8.html
[stdpage]: https://www.ifrs.org/content/ifrs/home/issued-standards/list-of-standards/ifrs-18-presentation-and-disclosure-in-financial-statements.html
[ed]: https://www.ifrs.org/content/dam/ifrs/project/presentation-of-tax-charges-that-substitute-for-income-taxes/ed-iasb-2026-2-presentation-tax-charges.pdf
[edn]: https://www.ifrs.org/news-and-events/news/2026/12/iasb-proposes-amendments-ifrs-18-presentation-tax-charges/
[sro]: https://www.secp.gov.pk/document/sro-2444-of-2025-adoption-of-ifrs-18-and-ifrs-19/
[ca]: https://download1.fbr.gov.pk/Docs/202010512102039492CompaniesAct,2017.pdf
[secpq]: https://www.secp.gov.pk/company-formation/running-a-company/accounts/
[icapr]: https://icap.org.pk/view/?add=per%2Ficap%2Fannualreports%2F&file=Reports-of-the-Boards-2025.pdf
[icapg]: http://www.icap.net.pk/wp-content/uploads/2024/05/IAS-12-Application-Guidance-on-Accounting-for-Minimum-Taxes-and-Final-Taxes.pdf
[bdo]: https://www.bdo.global/getmedia/3a3d934d-280d-4477-a281-4a7c9af65dcb/IFRB-2024_04_IFRS-18-Presentation-and-Disclosure-in-Financial-Statements.pdf
