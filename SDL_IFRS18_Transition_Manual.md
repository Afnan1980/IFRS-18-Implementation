# IFRS 18 Implementation and Transition Manual — SDL Finance Team

| | |
|---|---|
| **For** | SDL finance and financial reporting team |
| **Version** | 2.0, 14 December 2026. Revised after independent review (Section 10.4) |
| **Technical source** | `SDL_IFRS18_Transition_Paper.md` **v1.1**, repository commit `986e612` ("the Paper"). The review compared Draft v0.5, which v1.1 supersedes |
| **Company data** | SDL financial profile, year ended 30 June 2026 **[SDL-FI]**, plus illustrative assumptions **IA1–IA6** (Section 0.2) |
| **Conventions** | **[M]** mandatory · **[R]** recommended · **[P]** proposal, not in force · **IA** illustrative assumption · Rs million |

---

## 0. How to use this manual

Work through Sections 1–8 in order. Sections 2–6 contain steps, templates and worked examples; Sections 1, 7 and 8 contain steps and checklists. SDL figures are illustrative, and the method applies to any financial statements.

### 0.1 Reconciliation rules

IFRS 18 changes presentation, not recognition or measurement. On restatement:

1. **Profit for the year, total comprehensive income and net cash movement must not change.** Any difference is an error.
2. **Intermediate subtotals may change** when an item changes category; e.g. a minimum-tax levy moved out of taxation changes profit before taxation, not profit for the year.
3. **Reconcile and explain every subtotal change**; investigate before concluding it is an error.

### 0.2 Illustrative assumptions (IA)

Replace these with actual analysis when applying the manual.

| Ref | Assumption | Affects |
|---|---|---|
| IA1 | The 450 taxation charge (which includes minimum tax) is treated entirely as IAS 12 income tax. Any levy portion would move outside the income taxes category | Profit before taxation, operating profit, EBITDA, MPM tax rate |
| IA2 | WWF 30.2 (2% of profit before tax); WPPF 39.8 (the residual of the combined 70) | Employee benefits, nature note |
| IA3 | The taxable gain on vehicle disposal equals the accounting gain (30) | Adjusted profit after tax |
| IA4 | No IAS 36 impairments | 18.118(b) EBITDA of 1,965 |
| IA5 | No specified main business activity | All classifications |
| IA6 | WWF is not an IAS 12 income tax | Operating profit |

---

## 1. Transition timetable, milestones and responsibilities

### 1.1 Key dates [M]

IFRS 18 applies to annual periods beginning on or after 1 January 2027 ([IFRS 18.C1][i18]), and was notified in Pakistan by [S.R.O. 2444(I)/2025][sro]. SDL's financial year ends on 30 June [SDL-FI §1].

| Milestone | Date | Basis |
|---|---|---|
| FY2027 half-year close (comparative year, still IAS 1) | 31 Dec 2026 | Preserve data for restatement |
| FY2027 annual statements with pre-adoption disclosure | Year ending 30 Jun 2027 | [IAS 8.30–31][i8] |
| First IFRS 18 interim | Quarter ending 30 Sep 2027 | [IFRS 18.C4–C5][i18]; [IAS 34.61][i34] |
| Half-year interim | 31 Dec 2027 | As above |
| Third-quarter interim | 31 Mar 2028 | As above |
| First IFRS 18 annual statements (FY2027 restated) | Year ending 30 Jun 2028 | [IFRS 18.C2–C3][i18] |

### 1.2 Statutory reporting process [M]

| Requirement | Detail | Reference |
|---|---|---|
| Quarterly transmission | Within 30 days of the end of Q1 and Q3; within 60 days of the end of Q2 | s.237, [SECP guidance][secpq] |
| Half-year review | Cumulative half-year figures are subject to a limited-scope review by the statutory auditors | s.237, [SECP guidance][secpq] |
| Approval and signing | Board approval; signed for the Board by the chief executive, at least one director and the CFO (two directors if the chief executive is not in Pakistan) | ss.232, 237, [SECP guidance][secpq] |
| Filing | Electronic transmission to SECP, posting on the company website, and filing with the Registrar | [SECP guidance][secpq] |
| Annual statements | Prepared under s.225; approved and authenticated under s.232 | [Companies Act, 2017][ca] |

### 1.3 Roles

| Role | Responsibilities |
|---|---|
| CFO | Owner; approves policies and MPMs; signs |
| Financial Reporting Manager (FRM) | Lead; restatement, notes, interims |
| Management Accountant (MA) | Expenses by nature; cost centres |
| Tax Manager (TM) | Taxes, levies, WPPF/WWF, MPM tax |
| IT/ERP lead | Account tagging and reports |
| Treasury (TR) | Interest and dividend cash flows; covenants |
| Investor Relations (IR) | Written public communications |
| Company Secretary (CS) | Board papers; filing evidence |
| Audit Committee (AC) | Reviews and recommends; approves MPM changes |
| Board | Approves the statements |
| External auditor (EA) | Approach; half-year review; audit |

### 1.4 Phase plan

| Phase | Timing | Tasks | Lead |
|---|---|---|---|
| 0 Data preservation | Now – 31 Dec 2026 | Keep account-level detail for Q1–Q2 FY2027 | FRM |
| 1 Governance | Jan 2027 | Assess the main business activity and expense presentation; replace IA1–IA6 with actual analysis | CFO / TM |
| 2 Data and systems | Jan – Mar 2027 | Tag the chart of accounts; tag Q3 FY2027 onwards and re-tag Q1–Q2; capture nature-by-function data; map cash flows | FRM / MA / IT |
| 3 MPMs and stakeholders | Jan – Apr 2027 | Set up the MPM register; settle the EBITDA definition; review the loan agreement; brief the AC | CFO / IR / TR |
| 4 Dry runs | Apr – Jun 2027 | Restate Q1–Q3 FY2027 end to end; draft notes; agree with the EA | FRM |
| 5 FY2027 close | Jul – Sep 2027 | IAS 1 statements with the IAS 8.30–31 disclosure; final restatement and C3 reconciliation | FRM |
| 6 Go-live | Q1 FY2028 | First IFRS 18 interim, transmitted within 30 days | CFO / CS |

---

## 2. Line-by-line mapping from IAS 1 to IFRS 18 categories

### 2.1 Rules [M]

- **Five categories:** operating, investing, financing, income taxes and discontinued operations ([IFRS 18.47][i18]). Assess first whether the entity has a specified main business activity ([18.49][i18]).
- **Operating:** the residual category ([18.52][i18]).
- **Investing:** income and expenses from associates, joint ventures and unconsolidated subsidiaries; from cash and cash equivalents; and from other assets that generate a largely independent return ([18.53][i18]). Income from cash and cash equivalents is investing without further assessment, **subject to 18.56(a)–(b)** ([18.B39][i18]).
- **Financing:** income and expenses on liabilities that only raise finance. For other liabilities, only interest and the effects of interest-rate changes ([18.59–61][i18]). Lease interest is financing ([18.B54][i18]).
- **Income taxes:** IAS 12 tax expense or tax income, and the related foreign exchange differences ([18.67][i18]).
- **Foreign exchange differences:** classified in the category of the underlying item; operating if tracing the item would involve undue cost or effort ([18.B65–B68][i18]).
- **Subtotals:** operating profit; profit before financing and income taxes (not presented by an entity that applies [18.73][i18]); profit or loss ([18.69][i18]).

### 2.2 SDL mapping — statement of profit or loss

| # | SDL line [SDL-FI] | Rs m | IAS 1 line now | IFRS 18 category | Detailed caption | Reference |
|---|---|---:|---|---|---|---|
| 1 | Revenue | 18,000 | Revenue | Operating | Revenue | [18.52][i18] |
| 2 | Cost of sales (incl. write-downs of 45) | (14,400) | Cost of sales | Operating | Cost of sales | [18.52, 82][i18] |
| 3 | Distribution costs | (1,350) | Same | Operating | Distribution costs | [18.52][i18] |
| 4 | Administrative expenses | (620) | Same | Operating | Administrative expenses | [18.52][i18] |
| 5 | Profit on deposits and T-bills | 140 | Other income | **Investing** | Profit on deposits and T-bills | [18.53(b)–(c), B39][i18] |
| 6 | Dividends from listed shares | 40 | Other income | **Investing** | Dividend income | [18.53(c)][i18] |
| 7 | Gain on disposal of vehicles | 30 | Other income | Operating | Gain on disposal of vehicles | [18.52][i18] |
| 8 | Scrap sales | 100 | Other income | Operating | Scrap sales | [18.52][i18] |
| 9 | WPPF (IA2) | (39.8) | Other expenses | Operating | WPPF | [18.52][i18]; [IAS 19.9(c)][i19] |
| 10 | WWF (IA2, IA6) | (30.2) | Other expenses | Operating | WWF | [18.52, 67][i18] |
| 11 | Exchange loss on supplier payable | (25) | Other expenses | Operating | Exchange loss | [18.B65–B66][i18] |
| 12 | Interest on running finance and term loan | (350) | Finance costs | Financing | Interest on borrowings | [18.59–60][i18] |
| 13 | Interest on lease liabilities | (60) | Finance costs | Financing | Lease interest | [18.61, B54][i18] |
| 14 | Share of profit of associate | 75 | Below finance costs | **Investing** | Share of profit of associate | [18.53(a), 75(a)(iii)][i18] |
| 15 | Taxation, incl. minimum tax (IA1) | (450) | Taxation | Income taxes (IAS 12 portion only) | Taxation | [18.67][i18]; [ICAP guidance, §C1 p.5][icapg] |

**Checks:** lines 5–8 total 310; lines 9–10 total 70; lines 9–11 total 95; lines 12–13 total 410.

**From mapping to the face of the statement.** Aggregate detailed captions where the items share characteristics and separate presentation is not material ([18.19, 41–43][i18]). Section 3.3 does this as follows:

- lines 7 and 8 are combined;
- lines 9 to 11 are combined;
- lines 5 and 6 form one investing line.

Document the materiality judgement, and disclose the components in the notes.

### 2.3 Statement of financial position — mapping template

SDL's balance sheet was not supplied, so apply this template to the actual trial balance:

| SDL account group | IFRS 18 line item (18.103–104) | Current / non-current (18.96–102) | Material? (18.19) | Note reference |
|---|---|---|---|---|
| *e.g. investment in associate* | Equity-accounted investments | Non-current | | |

- **Required line items:** those in [18.103–104][i18], unless the information is immaterial ([18.19][i18]).
- **Additional line items:** add them where needed ([18.105, B109–B111][i18]).
- **Deferred tax:** never classified as current ([18.98][i18]).

Paper Appendix D contains an illustrative balance sheet.

### 2.4 Ledger tagging steps

1. **Export** every income statement account (IT).
2. **Add** the attributes `IFRS18_Category` and `IFRS18_Caption`.
3. **Tag** each account using Section 2.2, and split any mixed accounts (MA).
4. **Review** all the tags (FRM); the CFO signs off.
5. **Lock** the attributes, so that untagged accounts cannot be posted.
6. **Test** the IFRS 18 report on FY2026 against Section 3.3.

### 2.5 Special situations and specialised entities

| Situation | Requirement [M] | Reference |
|---|---|---|
| Derivatives and hedges | Hedging instrument follows hedged item (operating if grossing up); other derivatives financing if finance-only, else operating | [18.B70–B76][i18] |
| Hyperinflation | Net monetary position with related items, else operating | [18.B69][i18] |
| Discontinued operations | As IFRS 5 requires; single total | [18.47(e), 68, 75(a)(v)][i18] |
| Equity-method investees | Separate line; optional 118(c) subtotal (not an MPM) | [18.75(a)(iii), 118(c)][i18] |
| Groups | Profit allocated to owners and NCI, outside the categories | [18.76][i18] |
| Main-business-activity assessment | Evidence-based (e.g. gross-profit-like KPI, single-activity segment); entity as a whole; changes prospective | [18.49–51, B30–B41][i18] |
| Investment entities, property companies | Main-activity investment income → operating | [18.55–58][i18] |
| Insurers | Insurance finance income/expense → operating | [18.64][i18] |
| Banks, lenders, finance lessors | Customer financing → operating; policy choices; 18.73 | [18.56, 65–66, 73][i18]; [IAS 7.34B–34D][i7] |

---

## 3. Step-by-step restatement of the comparative year

### 3.1 Requirements [M]

Apply IFRS 18 retrospectively under IAS 8; the IAS 8.28(f) quantitative information is not required ([IFRS 18.C2][i18]). For the immediately preceding period, reconcile each profit or loss line item as restated to the amount previously presented ([18.C3][i18]). For SDL, that period is FY2027.

### 3.2 Steps

1. **Freeze** the FY2027 IAS 1 statements as issued.
2. **Run** the FY2027 trial balance by category.
3. **Rebuild** the statement of profit or loss, using the aggregation in Section 2.2.
4. **Reconcile** every line using template 3.4.
5. **Apply** the reconciliation rules in Section 0.1.
6. **Repeat** for each FY2027 quarter and each cumulative period (Section 7).
7. **Review** (FRM, then CFO, then EA) and archive the workings.

### 3.3 Worked example — FY2026 (illustrative; IA1–IA6)

| Line item | IAS 1 [SDL-FI §2] | Reclassification | IFRS 18 | Category |
|---|---:|---:|---:|---|
| Revenue | 18,000 | – | 18,000 | Operating |
| Cost of sales | (14,400) | – | (14,400) | Operating |
| **Gross profit** | **3,600** | – | **3,600** | |
| Distribution costs | (1,350) | – | (1,350) | Operating |
| Administrative expenses | (620) | – | (620) | Operating |
| Other income | 310 | (310) | – | |
| Scrap sales and gain on disposal of vehicles | – | 130 | 130 | Operating |
| WPPF, WWF and exchange loss | (95) | – | (95) | Operating |
| **Operating profit** | **1,845** | **(180)** | **1,665** | Subtotal |
| Share of profit of associate | 75 | – | 75 | Investing |
| Profit on deposits and T-bills, and dividends | – | 180 | 180 | Investing |
| **Profit before financing and income taxes** | – | – | **1,920** | Subtotal |
| Finance costs | (410) | – | (410) | Financing |
| **Profit before taxation** | **1,510** | – | **1,510** | |
| Taxation (IA1) | (450) | – | (450) | Income taxes |
| **Profit for the year** | **1,060** | – | **1,060** | Subtotal |

**Proof:**
- 3,600 − 1,350 − 620 + 130 − 95 = 1,665
- 1,665 + 75 + 180 = 1,920
- 1,920 − 410 = 1,510
- 1,510 − 450 = 1,060

The reclassification column nets to nil.

### 3.4 Template — C3 reconciliation (FY2027)

| IFRS 18 line | As previously presented (IAS 1) | Reclassification | As restated | Explanation |
|---|---:|---:|---:|---|
| Revenue | | – | | No change |
| Cost of sales | | – | | No change |
| Distribution costs | | – | | No change |
| Administrative expenses | | – | | No change |
| Other income | | (total) | – | Split into the lines below |
| Scrap sales and gain on disposal of vehicles | – | | | From other income; operating (18.52) |
| WPPF, WWF and exchange loss | | – | | Caption change only (18.43) |
| **Operating profit** | | | | Investing items removed |
| Share of profit of associate | | – | | Now investing (18.53(a)) |
| Profit on deposits and T-bills, and dividends | – | | | From other income (18.53) |
| **Profit before financing and income taxes** | – | | | New subtotal (18.69(b)) |
| Finance costs | | – | | Financing (18.59–61) |
| **Profit before taxation** | | | | Changes only if a levy is reclassified (IA1) |
| Taxation | | | | IAS 12 portion only (18.67) |
| **Profit for the year** | | **nil** | | Must not change |

---

## 4. New disclosures and notes

### 4.1 Expense presentation [M]

Present operating expenses in the way that provides the most useful structured summary: by nature, by function, or both. Each line item uses only one characteristic ([18.78–79][i18]). Presenting by function requires a cost of sales line and a description of the expenses in each functional line ([18.82][i18]).

**Steps:**

1. FRM documents why function presentation is most useful (SDL's management reporting follows the functions).
2. Describe each line [SDL-FI §2]: cost of sales (purchases, freight-in, warehousing, write-downs); distribution (fleet, sales staff, vehicle depreciation); administration (head office, rent, IT, software amortisation).
3. CFO approves.

### 4.2 Expenses-by-nature note [M]

The note discloses totals for each of the following ([18.83][i18]):

- depreciation;
- amortisation;
- employee benefits: both IAS 19 benefits **and** IFRS 2 employee services;
- impairment losses and their reversals;
- inventory write-downs and their reversals.

For each total, it shows the amount in each operating line item, and names any non-operating line items that include part of it.

**Steps:**

1. MA maps depreciation and payroll to the functional lines by cost centre, including WPPF and any share-based payments.
2. FRM identifies impairments, reversals and any amounts in non-operating lines.
3. Complete the template and reconcile it to the source totals.

| Expense | Total | Cost of sales | Distribution | Admin | Other operating | Non-operating lines |
|---|---:|---:|---:|---:|---:|---|
| Depreciation | 280 | [allocate] | [allocate] | [allocate] | – | None |
| Amortisation | 20 | – | – | [allocate] | – | None |
| Employee benefits, IAS 19 (1,150 + WPPF 39.8, IA2) | 1,189.8 | [allocate] | [allocate] | [allocate] | 39.8 | None |
| Employee benefits, IFRS 2 | None reported | | | | | |
| Impairment losses / reversals (IAS 36) | None (IA4) / none | | | | | |
| Inventory write-downs / reversals | 45 / none | 45 | – | – | – | None |

**Reconciliation to [SDL-FI Note 4]:** identified expenses of 1,495, plus WPPF of 39.8 (in other expenses, IA2), give 1,534.8. Nothing is double-counted: the 1,495 sits within the functional lines and the 39.8 within other operating expenses.

### 4.3 Labelling, aggregation and offsetting [M]

- **Labels:** must faithfully represent the items ([18.43, B24][i18]).
- **"Other":** use it only if no more informative label exists ([18.B25–B26][i18]).
- **Offsetting:** not permitted unless a standard requires or permits it ([18.44, B27–B28][i18]).

**Step:** replace SDL's "Other income" and "Other expenses" captions with those in Section 2.2.

### 4.4 Other statements and notes [M]

| Item | Requirement | Reference |
|---|---|---|
| Statement of financial position | Use the template in Section 2.3 | [18.96–106][i18] |
| OCI | Two categories: items that will be reclassified and items that will not; separate line for the share of associates' OCI | [18.88–89][i18] |
| Changes in equity | Total comprehensive income, restatement effects, and a reconciliation of each component | [18.107][i18] |
| Notes | Basis of preparation, accounting policies, and information not presented in the primary statements | [18.113][i18] |
| Compliance statement | Explicit and unreserved | [IAS 8.6B][i8] |
| Going concern | Assessment covering at least 12 months; disclose any material uncertainties | [IAS 8.6K–6L][i8] |
| Additional EPS | In the notes only. The numerator must be an IFRS 18 total or subtotal (paras 69, 86, 118) or an MPM, attributable to ordinary equity holders of the parent. Use IAS 33 weighted-average shares; give basic and diluted with equal prominence; the MPM disclosures apply | [IAS 33.73B–73C][i33] |
| Segments | SDL is in scope as a listed company; material items now refer to IFRS 18.42 | [IFRS 8.2, 23(f), 36D][if8] |

### 4.5 Pre-adoption disclosure (FY2027) [M]

Disclose that IFRS 18 has not been applied, together with any known or reasonably estimable impact ([IAS 8.30][i8]). Consider including ([IAS 8.31][i8]):

- the title;
- the nature of the change;
- the mandatory date and the planned date of adoption;
- the expected impact, or a statement that it cannot be estimated.

> *Template:* IFRS 18, notified by SECP through S.R.O. 2444(I)/2025, is effective for annual periods beginning on or after 1 January 2027. SDL will apply it from 1 July 2027. It introduces operating, investing and financing categories and defined subtotals, without changing recognition or measurement. On the FY2027 figures, operating profit is expected to change by [amount], mainly because [items] will move to investing. Profit for the year is not affected.

### 4.6 First-application disclosure checklist (FY2028) [M]

- [ ] Title, transitional provisions and nature of the change ([IAS 8.28(a)–(e)][i8])
- [ ] Line-item adjustments: **not required** ([IFRS 18.C2][i18] relief from IAS 8.28(f))
- [ ] Earlier-period adjustments and any impracticability ([IAS 8.28(g)–(h)][i8])
- [ ] C3 line-by-line reconciliation for FY2027 ([18.C3][i18])
- [ ] Interim reconciliations ([18.C4–C6][i18])

---

## 5. Management-defined performance measures

### 5.1 Requirements [M]

**Definition.** An MPM is a subtotal of income and expenses that ([18.117][i18]):

- is used in public communications outside the financial statements;
- communicates management's view of an aspect of the performance of the entity **as a whole**;
- is not listed in 18.118, and is not specifically required by IFRS Accounting Standards.

**Presumption.** A subtotal used in public communications is presumed to communicate management's view. The presumption can be rebutted only with reasonable and supportable information ([18.119–120][i18]).

**What counts as a public communication.** Oral communications, their transcripts and social media posts are excluded ([18.B119][i18]). Look at communications for the current period. If the entity routinely issues communications after its financial statements, consider the preceding period's communications too ([18.B120–B122][i18]).

**Disclosure.** All MPMs go in a single note, which must include ([18.122–123][i18]):

- a statement that the measures may not be comparable with other entities' measures;
- a description and calculation of each MPM;
- a reconciliation to the most directly comparable subtotal;
- the tax and NCI effect of each reconciling item, and how the tax effect was determined.

The tax effect may be based on statutory rates, a reasonable pro rata allocation, or another more appropriate method ([18.B141][i18]).

**Changes.** If a previously disclosed MPM changes or ceases, explain why, and restate comparatives unless impracticable ([18.124–125][i18]).

**Interim reports.** The same disclosures are required ([IAS 34.16A(m)][i34]).

### 5.2 Decision tree

| # | Question | Yes | No |
|---|---|---|---|
| 1 | Is it a subtotal of income and expenses? | Go to 2 | Not an MPM |
| 2 | Is it in a written public communication for the relevant period (B119–B122)? | Go to 3 | Not an MPM |
| 3 | Is it listed in 18.118, or required by any IFRS Accounting Standard? | Not an MPM | Go to 4 |
| 4 | Does it relate to the entity as a whole, rather than a segment only? | Go to 5 | Not an MPM; consider IFRS 8 |
| 5 | Is there reasonable and supportable evidence that it is not management's view? | Not an MPM; keep the evidence | **MPM: disclose it** |

**Steps:**

1. IR collects the period's written communications.
2. FRM lists every subtotal that appears in them.
3. Apply the decision tree to each subtotal.
4. Record the result in the MPM register (template 5.4).
5. The CFO approves, and the AC is informed.

### 5.3 SDL measures (illustrative)

| Measure | Amount | Specified? | Status |
|---|---:|---|---|
| Operating profit, SDL's old definition | 1,845 | No | MPM if published after adoption |
| Historical EBITDA (1,845 + 280 + 20) | 2,145 | No | MPM if published after adoption |
| EBITDA aligned to 18.118(b) (1,665 + 280 + 20; IA4) | 1,965 | Yes | Not an MPM |
| Adjusted profit after tax | 1,038.9 | No | MPM if published in writing |

Retiring the historical measures before adoption is a change in investor communications, not a change under 18.124. That paragraph applies only once a measure has been disclosed as an MPM.

### 5.4 Template — MPM register

| Measure | Where published | Definition | Nearest subtotal | Tax method | Approved by | Date |
|---|---|---|---|---|---|---|

### 5.5 Worked example — MPM note (IA1, IA3)

> *SDL uses the measure below in written public communications. It is not specified by IFRS Accounting Standards and may not be comparable with similarly titled measures used by other entities.* **Adjusted profit after tax** is profit for the year excluding the gain on disposal of vehicles, net of tax.

| Reconciliation ([18.123][i18]) | Amount | Tax effect | NCI |
|---|---:|---:|---:|
| Profit for the year | 1,060.0 | | |
| Less: gain on disposal of vehicles | (30.0) | 8.9 | – |
| **Adjusted profit after tax** | **1,038.9** | | |

**Tax effect:** 30 × (450 ÷ 1,510) = 8.9, using a pro rata allocation (B141(b)). If part of the 450 is a levy (IA1), use only the IAS 12 portion as the base. Use the actual taxable gain (IA3), and recalculate.

### 5.6 Covenant monitoring

| Basis | EBITDA | Finance costs | Cover | Minimum | Headroom |
|---|---:|---:|---:|---:|---:|
| Historical | 2,145 | 410 | 5.23× | 4.00× | 1.23× |
| Aligned to 18.118(b) | 1,965 | 410 | 4.79× | 4.00× | 0.79× |

IFRS 18 does not amend loan agreements.

**Treasury checklist:**

- [ ] Obtain the signed agreement, with its EBITDA and finance-cost definitions and any frozen-GAAP clause
- [ ] List permitted adjustments and testing dates
- [ ] Recalculate cover each quarter on the contractual definition
- [ ] Seek lender confirmation where the definition is ambiguous

---

## 6. Statement of cash flows under IAS 7

### 6.1 Requirements [M]

| Change | Reference |
|---|---|
| The indirect method starts from operating profit | [IAS 7.18(b), 20][i7] |
| Interest and dividends received and paid are each presented separately | [IAS 7.31][i7] |
| Dividends paid → financing | [IAS 7.33A][i7] |
| Without a specified main business activity: interest paid → financing; interest and dividends received → investing | [IAS 7.34A][i7] |
| With one: follow the IFRS 18 classification, with a policy choice where a total is split across categories | [IAS 7.34B–34D][i7] |
| Overdrafts are cash equivalents only if repayable on demand and integral to cash management | [IAS 7.8][i7] |
| Effective when IFRS 18 is applied | [IAS 7.64][i7] |

### 6.2 Indirect-method conversion checklist

| Adjustment in the current model | Under amended IAS 7 |
|---|---|
| Starting point: profit before taxation | **Replace** with operating profit |
| Add-back of finance costs | **Remove**: already below operating profit |
| Deduction of investment income | **Remove**: in the investing category |
| Deduction of share of associate | **Remove**: in the investing category |
| Depreciation and amortisation | **Retain** |
| Gain or loss on disposal of operating assets | **Retain**; proceeds stay in investing |
| Working capital movements | **Retain** |
| Income tax paid | **Retain** in operating; the tax expense is outside operating profit ([IAS 7.20][i7]) |
| Interest paid / interest and dividends received | **Move** to financing / investing |
| **Control** | Net cash movement unchanged |

### 6.3 Worked example — FY2026 (supplied lines)

| Cash flow [SDL-FI §4] | Amount | Existing IAS 7 classification | Amended IAS 7 | Δ Operating | Δ Investing | Δ Financing |
|---|---:|---|---|---:|---:|---:|
| Interest paid | (395) | Operating | Financing | +395 | – | (395) |
| Interest received | 135 | Operating | Investing | (135) | +135 | – |
| Dividends received | 40 | Operating | Investing | (40) | +40 | – |
| Dividends paid | (300) | Financing | Financing | – | – | – |
| **Net** | | | | **+220** | **+175** | **(395)** |

Net nil. Bridge: 1,510 + 410 − 75 − 180 = 1,665. Paper Appendix D has an illustrative full statement.

---

## 7. Quarterly reporting under IAS 34

### 7.1 Requirements [M]

| Requirement | Reference |
|---|---|
| In the first year, interims present the expected annual headings and the 18.69–74 subtotals, despite IAS 34.10 | [IFRS 18.C4][i18]; [IAS 34.10][i34] |
| Reconcile each profit or loss line item for the comparative periods, current and cumulative | [IFRS 18.C5][i18] |
| Current-period reconciliations are optional | [IFRS 18.C6][i18] |
| MPM disclosures | [IAS 34.16A(m)][i34] |
| Interim transition follows IFRS 18.C4–C6 | [IAS 34.61][i34] |
| Periods to present, statement by statement | [IAS 34.20][i34] |

### 7.2 FY2028 comparative calendar (IAS 34.20)

| Interim | Financial position | Profit or loss (restated comparatives) | Changes in equity / cash flows (year to date) |
|---|---|---|---|
| Q1, to 30 Sep 2027 | 30 Sep 2027 vs 30 Jun 2027 | Q1 FY2027 | 3 months to 30 Sep 2026 |
| H1, to 31 Dec 2027 | 31 Dec 2027 vs 30 Jun 2027 | Q2 FY2027 and 6 months to 31 Dec 2026 | 6 months to 31 Dec 2026 |
| Q3, to 31 Mar 2028 | 31 Mar 2028 vs 30 Jun 2027 | Q3 FY2027 and 9 months to 31 Mar 2027 | 9 months to 31 Mar 2027 |

### 7.3 Steps for each interim

1. **Restate** the 7.2 comparatives from the tagged ledger.
2. **Present** categories and subtotals; prepare C5 reconciliations (template 3.4).
3. **Disclose** the period's MPMs; restate cash flow comparatives.
4. **Review:** FRM prepares and the CFO reviews. At the half-year only, the EA performs a limited-scope review.
5. **Approve:** the AC reviews and recommends, the Board approves, and the chief executive, a director and the CFO sign.
6. **File:** CS transmits to SECP within 30 days (Q1, Q3) or 60 days (Q2), posts the statements on the website, files with the Registrar and keeps the evidence ([SECP guidance][secpq]).

---

## 8. Implementation and compliance checklist

### 8.1 Project

- [ ] Phases 0–6 (1.4) completed and evidenced
- [ ] IA1–IA6 replaced by actual analysis (10.3)
- [ ] Main-business-activity, expense-presentation and aggregation memos ([18.49, 78–82, 19, 41–43][i18])
- [ ] Nature-by-function data, including IFRS 2 and reversals ([18.83][i18])
- [ ] MPM register; loan definitions (5.6); cash flow model (6.2)
- [ ] IAS 8.30–31 disclosure; C3 reconciliation; first-application checklist (4.6)

### 8.2 Every set of financial statements

| # | Check | Reference | ☐ |
|---|---|---|---|
| 1 | Five categories and three subtotals | [18.47, 69][i18] | ☐ |
| 2 | Labels faithful; "other" justified; no offsetting | [18.43–44, B24–B26][i18] | ☐ |
| 3 | Functional lines described; nature note complete | [18.82–83][i18] | ☐ |
| 4 | MPM note complete; changes explained | [18.122–125][i18] | ☐ |
| 5 | Balance sheet line items and classification | [18.96–104][i18] | ☐ |
| 6 | OCI in two categories | [18.88–89][i18] | ☐ |
| 7 | Cash flows start from operating profit; interest and dividends correctly classified | [IAS 7.18(b), 33A, 34A][i7] | ☐ |
| 8 | Compliance and going-concern statements | [IAS 8.6B, 6K–6L][i8] | ☐ |
| 9 | First year: C3, C5 and IAS 8.28 disclosures | [18.C2–C5][i18]; [IAS 8.28][i8] | ☐ |
| 10 | Reconciliation rules (Section 0.1) met | Manual 0.1 | ☐ |
| 11 | Board approval, signing and transmission | ss.232, 237 | ☐ |

---

## 9. Glossary

| Term | Meaning | Reference |
|---|---|---|
| CCE | Cash and cash equivalents | [IAS 7.8][i7] |
| C3 / C5 | First-year line-item reconciliations (annual / interim) | [18.C3, C5][i18] |
| EBITDA | SDL's measure: operating profit plus depreciation and amortisation. Not an MPM if it equals the 18.118(b) subtotal | [18.118(b)][i18] |
| ED/2026/2 | IASB proposal on tax charges that substitute for income taxes [P] | [IASB ED][ed] |
| Levy | A tax charge outside IAS 12, e.g. minimum tax in excess of the IAS 12 amount | [ICAP guidance][icapg] |
| MPM | Management-defined performance measure | [18.117][i18] |
| NCI | Non-controlling interests | [18.76][i18] |
| OCI | Other comprehensive income | [18.88][i18] |
| Operating profit | Defined subtotal: the total of the operating category | [18.69(a)][i18] |
| Public communications | Written communications outside the financial statements; excludes oral communications, transcripts and social media | [18.B119][i18] |
| Retrospective application | Restating comparatives as if IFRS 18 had always applied | [18.C2][i18] |
| Specified main business activity | Investing in assets, or financing customers, as a main business activity | [18.49][i18] |
| WPPF | Workers' Profit Participation Fund: a profit-sharing employee benefit | [IAS 19.9(c)][i19] |
| WWF | Workers' Welfare Fund: a statutory contribution, classified as operating (IA6) | [18.52][i18] |

---

## 10. References, limitations and unresolved matters

**Word count:** 4,454 (all text after the header, including tables; excludes link definitions).

### 10.1 Consistency with the Paper (v1.1, commit 986e612)

All figures (1,665; 1,920; 1,510; 1,060; 39.8/30.2; 1,189.8; 2,145/1,965; 1,038.9; +220/+175/(395); 5.23×/4.79×), classifications and dates agree with the Paper.

| # | Difference from the Paper | Resolution |
|---|---|---|
| 1 | The manual's reconciliation rules allow profit before taxation to change if a levy is reclassified; the Paper's executive summary says it does not change | The manual is more precise under IA1. Update the Paper |
| 2 | The manual adds IAS 8.6B/6K–6L, IAS 8.28, IAS 34.20 and the s.232/237 procedures | Additions only; no conflict |
| 3 | ICAP guidance §C1, p.5 (two accounting approaches) is cited from the independent review; the preparer could not open the PDF | Verify before approval |

### 10.2 Proposals not yet in force

IASB ED/2026/2 (December 2026; comments due by 9 April 2027) would classify in the income taxes category any tax charges that directly substitute for income taxes ([IASB ED][ed]; [IASB news][edn]). IFRS 18.67 applies unchanged until any amendment is finalised.

### 10.3 Outstanding matters register

| # | Matter | Impact | Evidence needed | Owner | Target | Status |
|---|---|---|---|---|---|---|
| 1 | FY2027 actual figures | Restatement | FY2027 ledger | FRM | Sep 2027 | Pending (FY2027 not yet closed) |
| 2 | Minimum tax / levy split (IA1) | Profit before taxation, operating profit, EBITDA, MPM tax effect | Tax computation; ICAP §C1 policy | TM | Phase 1 | Illustrative; scoped out of the Paper |
| 3 | WPPF/WWF computations; WWF's IAS 12 status (IA2, IA6) | Employee benefits; operating profit | Statutory computations | TM | Phase 1 | Treated as final by the engagement lead |
| 4 | Taxable vehicle gain (IA3) | Adjusted profit after tax | Tax fixed-asset register | TM | Phase 3 | Treated as final by the engagement lead |
| 5 | IAS 36 impairments (IA4) | EBITDA of 1,965 | Impairment review | FRM | Phase 5 | Illustrative |
| 6 | Main business activity; composition of T-bills (IA5) | Classification | Assessment memo | CFO | Phase 1 | Illustrative |
| 7 | Functional allocation of expenses by nature | IFRS 18.83 note | Cost-centre data | MA | Phase 2 | Pending |
| 8 | Written investor communications | MPM identification | IR materials | IR | Phase 3 | Timing matter |
| 9 | Contractual EBITDA definition | Covenant | Loan agreement | TR | Phase 3 | Scoped out of the Paper; checklist in 5.6 |
| 10 | Full balance sheet and cash flow statement | Full comparative reconciliation | FY2027 statements | FRM | Sep 2027 | Pending |
| 11 | ED/2026/2 [P] | Income taxes category | IASB final amendments | TM | Ongoing | Monitor |

### 10.4 Response to the independent review

- **Adopted:** findings 1, 3, 6–11, 13, 15–17, 19–22 and 24–26, and the citation corrections.
- **Partly adopted:** 2, 4 and 5 (labelled IA1–IA3; finalised by the engagement lead for illustration); 12 (template only; no SDL balances); 18 (generic checklist; SDL lender confirmation out of scope); 23 (condensed, retained on instruction).
- **Not adopted:** 14 (capitalised amounts; not supported by a verified IFRS 18 paragraph).

[i18]: https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ifrs18.html
[i7]: https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ias7.html
[i8]: https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ias8.html
[i19]: https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ias19.html
[i33]: https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ias33.html
[i34]: https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ias34.html
[if8]: https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ifrs8.html
[ed]: https://www.ifrs.org/content/dam/ifrs/project/presentation-of-tax-charges-that-substitute-for-income-taxes/ed-iasb-2026-2-presentation-tax-charges.pdf
[edn]: https://www.ifrs.org/news-and-events/news/2026/12/iasb-proposes-amendments-ifrs-18-presentation-tax-charges/
[sro]: https://www.secp.gov.pk/document/sro-2444-of-2025-adoption-of-ifrs-18-and-ifrs-19/
[ca]: https://download1.fbr.gov.pk/Docs/202010512102039492CompaniesAct,2017.pdf
[secpq]: https://www.secp.gov.pk/company-formation/running-a-company/accounts/
[icapg]: http://www.icap.net.pk/wp-content/uploads/2024/05/IAS-12-Application-Guidance-on-Accounting-for-Minimum-Taxes-and-Final-Taxes.pdf
