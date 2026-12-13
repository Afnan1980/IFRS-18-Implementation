# IFRS 18 Implementation and Transition Paper — SDL

| | |
|---|---|
| **Prepared for** | Chief Financial Officer and Financial Reporting Team, SDL |
| **Status** | DRAFT v0.5.1 for internal review. Not approved. |
| **Date** | 13 December 2026 |
| **Company data** | SDL financial information and reporting profile for the year ended 30 June 2026 (supplied by SDL, file `SDL_financials_summary.doc`), referred to as **[SDL-FI]** |
| **Convention** | **[M]** = mandatory requirement of a standard or law. **[R]** = recommendation of this paper. All amounts are in Rs million. |

---

## 1. Executive summary

IFRS 18 *Presentation and Disclosure in Financial Statements* replaces IAS 1 ([IASB project page](https://www.ifrs.org/content/ifrs/home/projects/work-plan/primary-financial-statements.html)). The IASB issued it on 9 April 2024 ([IFRS 18 support page](https://www.ifrs.org/content/ifrs/home/supporting-implementation/supporting-materials-by-ifrs-standards/ifrs-18.html)). It applies to annual reporting periods beginning on or after 1 January 2027 ([IFRS 18.C1](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ifrs18.html)). In Pakistan, SECP has notified it through S.R.O. 2444(I)/2025 for the same periods ([SECP S.R.O. 2444(I)/2025](https://www.secp.gov.pk/document/sro-2444-of-2025-adoption-of-ifrs-18-and-ifrs-19/)).

**What this means for SDL**

- **First IFRS 18 year:** SDL's year-end is 30 June [SDL-FI §1]. Its first IFRS 18 annual statements will cover the year ending **30 June 2028**, and its first IFRS 18 interim report will be the quarter ending **30 September 2027**.
- **Comparative year already started:** The comparative year (1 July 2026 – 30 June 2027) began on 1 July 2026 and must be restated. Data for that year must therefore be captured now.
- **Operating profit falls by Rs 180 million:** On the FY2026 figures, operating profit moves from 1,845 to **1,665**. This is because profit on bank deposits and T-bills (140) and dividends (40) move to the investing category.
- **Bottom line unchanged:** Profit before tax (1,510) and profit for the year (1,060) do not change.
- **Cash flow reclassification:** Interest and dividends move between cash flow categories (operating +220, investing +175, financing −395). Net cash movement does not change.
- **EBITDA:** On the standard definition (IFRS 18 operating profit plus depreciation and amortisation), EBITDA is **1,965**. That is an IFRS 18.118(b) subtotal, not a management-defined performance measure (MPM). Adjusted profit after tax remains an MPM (draft note in 5.5).
- **Covenant:** Coverage is **4.79×** against the 4.00× minimum, down from 5.23× on the old definition.

**Decisions needed now:** (i) Confirm the proposed classifications (Section 5). (ii) Supply the missing data listed in Section 9. (iii) Build the expenses-by-nature analysis by functional line (Phase 2).

---

## 2. Regulatory background

### 2.1 IASB position

| Item | Requirement | Source |
|---|---|---|
| Issue date | 9 April 2024 | [IFRS 18 support page](https://www.ifrs.org/content/ifrs/home/supporting-implementation/supporting-materials-by-ifrs-standards/ifrs-18.html) |
| Effective date **[M]** | Annual periods beginning on or after 1 January 2027 | [IFRS 18.C1](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ifrs18.html) |
| Early application | Permitted, but the fact must be disclosed | [IFRS 18.C1](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ifrs18.html) |
| Transition **[M]** | Retrospective under IAS 8; IAS 8.28(f) quantitative information not required | [IFRS 18.C2](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ifrs18.html) |
| Before adoption **[M]** | Disclose information to assess the possible impact of an issued standard not yet applied | IAS 8.30, per [IFRS Foundation, *Changes in this edition 2026*, p. 2](https://www.ifrs.org/content/dam/ifrs/shop/bb2026-changesinthisedition.pdf) |

### 2.2 Pakistan: ICAP and SECP

In Pakistan, ICAP's Accounting Standards Board evaluates each standard and the ICAP Council recommends it to SECP; SECP decides whether to adopt it ([IFRS Foundation, Pakistan jurisdictional profile](https://www.ifrs.org/content/ifrs/home/use-around-the-world/use-of-ifrs-standards-by-jurisdiction/view-jurisdiction.html/pakistan)). The ICAP Council approved a recommendation to adopt IFRS 18 from 1 January 2027 in August 2025, following consultations in Karachi, Lahore and Islamabad ([ICAP, *Reports of the Boards 2025*, pp. 162–163](https://icap.org.pk/view/?add=per%2Ficap%2Fannualreports%2F&file=Reports-of-the-Boards-2025.pdf)).

SECP then issued **S.R.O. 2444(I)/2025 dated 12 December 2025** under section 510 read with section 225(1) of the Companies Act, 2017. It amends S.R.O. 633(I)/2014 by replacing IAS 1 with IFRS 18, effective for annual periods beginning on or after 1 January 2027 ([SECP S.R.O. 2444(I)/2025](https://www.secp.gov.pk/document/sro-2444-of-2025-adoption-of-ifrs-18-and-ifrs-19/); summarised in [KPMG Pakistan, *Accounting Newsletter Q4 2025*, p. 12](https://assets.kpmg.com/content/dam/kpmg/pk/pdf/2026/Pakistan_MESAC_Accounting_Newsletter_Q4_2025.pdf)). The same S.R.O. lets only unlisted subsidiaries without public accountability use IFRS 19, so IFRS 19 is not available to SDL as a listed company.

| Matter | Position | Status |
|---|---|---|
| Mandatory for SDL **[M]** | Year beginning 1 July 2027 (FY2028) | Verified, S.R.O. 2444(I)/2025 |
| Early adoption in Pakistan | The S.R.O. says nothing on early adoption, and IFRS 18.C1 permits it. Per the engagement lead, SECP, ICAP and SDL's lenders have expressed no preference | Not prohibited; decision for SDL (see Section 8) |
| ICAP adoption-status web page | Still showed IFRS 18 as "not yet notified" (as at 31 July 2024) ([ICAP adoption status](https://temp.icap.org.pk/standards/ifrsadoption)) | Outdated: the S.R.O. above supersedes it |

---

## 3. Key changes from IAS 1

### 3.1 Five categories and two new subtotals [M]

IFRS 18 requires income and expenses in the statement of profit or loss to be classified into five categories: operating, investing, financing, income taxes and discontinued operations ([IFRS 18.47](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ifrs18.html)). The **operating** category is the residual: it holds everything not classified in the other categories (IFRS 18.52). The **investing** category includes income and expenses from:

- associates, joint ventures and unconsolidated subsidiaries;
- cash and cash equivalents; and
- other assets that generate a return individually and largely independently of the entity's other resources (IFRS 18.53).

The **financing** category covers liabilities from transactions that involve only raising finance. For other liabilities, it includes only interest and the effects of interest-rate changes (IFRS 18.59–61). Interest on lease liabilities is one of IFRS 18's examples of financing expenses (IFRS 18.B54). The **income taxes** category is limited to tax expense recognised under IAS 12 (IFRS 18.67).

Entities must present **operating profit or loss**, **profit or loss before financing and income taxes**, and **profit or loss** (IFRS 18.69).

### 3.2 IAS 1 compared with IFRS 18

| Area | IAS 1 (current SDL practice) | IFRS 18 | Reference |
|---|---|---|---|
| Operating profit | Not defined; SDL uses its own definition [SDL-FI §2] | Defined; mandatory subtotal | IFRS 18.52, 69(a) |
| Investment income | In "other income" within SDL's operating profit | Investing category, below operating profit | IFRS 18.53 |
| Profit before financing and income taxes | Not required | Mandatory subtotal | IFRS 18.69(b) |
| Foreign exchange differences | No category rule | Same category as the item that gave rise to them | IFRS 18.B65–B66 |
| Function-method expenses | Additional nature information | One note with five specified expenses by nature, analysed by line item | IFRS 18.83 |
| Non-GAAP measures (e.g. EBITDA) | Outside the financial statements | MPMs disclosed in one audited note | IFRS 18.117, 122–123 |
| Aggregation | General materiality principles | Explicit aggregation and disaggregation principles | IFRS 18.41–43 |

### 3.3 Aggregation and disaggregation [M]

Items are grouped by shared characteristics and separated where characteristics differ, and aggregation must not obscure material information (IFRS 18.41–43). SDL's "Other income" (four dissimilar items) and "Other expenses" (two dissimilar items) must therefore be reassessed. **[R]** Replace them with descriptive captions, as illustrated in Section 5.

### 3.4 Expenses by nature when presenting by function [M]

SDL presents expenses by function [SDL-FI §1]. It must therefore disclose, in a single note, totals for depreciation, amortisation, employee benefits, impairment losses and inventory write-downs. It must also show the amount of each included in each operating line item (IFRS 18.83). SDL has the totals [SDL-FI Note 4], but not the split by line item (see Section 9).

### 3.5 Management-defined performance measures [M]

An MPM is a subtotal of income and expenses that:

- is used in public communications outside the financial statements;
- communicates management's view of the entity's financial performance; and
- is not a subtotal that IFRS 18 itself specifies (IFRS 18.117).

Some subtotals are excluded from the definition. One of them is *operating profit or loss before depreciation, amortisation and impairments within the scope of IAS 36* (IFRS 18.118(b)).

All MPMs must be disclosed in one note, with a statement that they may not be comparable with other entities' measures. For each MPM, the note must give:

- a description and how it is calculated;
- a reconciliation to the most directly comparable IFRS subtotal; and
- the income tax and non-controlling-interest effect of each reconciling item, and how the tax effect was determined (IFRS 18.122–123).

The tax effect may be based on statutory rates, a reasonable pro-rata allocation, or another more appropriate method (IFRS 18.B141).

### 3.6 Other primary statements and the notes [M]

The statement of financial position, other comprehensive income (OCI) and the statement of changes in equity are largely carried forward from IAS 1. The IASB kept some IAS 1 paragraphs in IFRS 18 and moved others to IAS 8, renamed *Basis of Preparation of Financial Statements*, and to IFRS 7 ([IASB, IFRS 18 standard page](https://www.ifrs.org/content/ifrs/home/issued-standards/list-of-standards/ifrs-18-presentation-and-disclosure-in-financial-statements.html)). The requirements moved to IAS 8 include the statement of compliance and going concern ([BDO, *IFR Bulletin 2024/04*, section 2](https://www.bdo.global/getmedia/3a3d934d-280d-4477-a281-4a7c9af65dcb/IFRB-2024_04_IFRS-18-Presentation-and-Disclosure-in-Financial-Statements.pdf)).

| Area | Requirement | Reference | SDL relevance |
|---|---|---|---|
| Statement of financial position | Minimum line items; goodwill and equity-accounted investments are separate line items | [IFRS 18.103](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ifrs18.html) | Associate shown separately (see 5.3B) |
| OCI | Two categories: items that will be reclassified to profit or loss and items that will not; separate line for share of associates' OCI | IFRS 18.88–89 | Confirm whether the associate has OCI |
| Changes in equity | Total comprehensive income, effects of restatement, reconciliation of each component of equity | IFRS 18.107 | Presentation only |
| Notes | Basis of preparation, accounting policies and information not presented in the primary statements | IFRS 18.113 | Restructure the notes index |

---

## 4. Consequential amendments to other standards [M]

| Standard | Change | Reference |
|---|---|---|
| IAS 7 | Indirect method starts from operating profit or loss | [IAS 7.18(b), 20](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ias7.html) |
| IAS 7 | Interest and dividends received and paid each shown separately | IAS 7.31 |
| IAS 7 | Dividends paid → financing | IAS 7.33A |
| IAS 7 | Interest paid → financing; interest and dividends received → investing (entities not covered by 34B) | IAS 7.34A |
| IAS 7 | Entities with specified main business activities follow their IFRS 18 classification | IAS 7.34B–34D |
| IAS 7 | Bank overdrafts repayable on demand may form part of cash and cash equivalents (unchanged) | IAS 7.8 |
| IAS 7 | Amendments apply when IFRS 18 is applied | IAS 7.64 |
| IAS 34 | MPM disclosures in interim reports | [IAS 34.16A(m)](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ias34.html) |
| IAS 34 | First-year interims follow IFRS 18.C4–C6 | IAS 34.61; see also IAS 34.10 |
| IAS 33 | Additional EPS only in the notes; numerator must be an IFRS 18 total/subtotal (paras 69, 86, 118) or an MPM; basic and diluted with equal prominence | [IAS 33.73B–73C](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ias33.html) |
| IFRS 8 | Segment disclosure of material items now refers to IFRS 18.42 (relevant only if SDL reports segments) | [IFRS 8.23(f), 36D](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ifrs8.html) |

---

## 5. Practical application to SDL

### 5.1 Proposed classification

SDL distributes packaged food and personal care products [SDL-FI §2]. Nothing supplied suggests that investing in assets or providing financing to customers is a main business activity. The proposed classifications below assume this (**for CFO confirmation**). Under that assumption, the general rules in IFRS 18.53 and IAS 7.34A apply.

| SDL item [SDL-FI] | Amount | Current | IFRS 18 category | Basis |
|---|---:|---|---|---|
| Profit on bank deposits and T-bills | 140 | Other income (operating) | **Investing** | IFRS 18.53(b)–(c), B39 [^1] |
| Dividends from listed shares | 40 | Other income (operating) | **Investing** | IFRS 18.53(c) |
| Gain on disposal of delivery vehicles | 30 | Other income | Operating | IFRS 18.52 [^2] |
| Scrap sales | 100 | Other income | Operating | IFRS 18.52 |
| WPPF (5%) | (39.8) | Other expenses | Operating; employee benefit | IFRS 18.52; [IAS 19.9(c)](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ias19.html) [^3] |
| WWF (2%) | (30.2) | Other expenses | Operating (provisional) | IFRS 18.52, 67 [^3] |
| Exchange loss on supplier payable | (25) | Other expenses | Operating | IFRS 18.B65–B66 [^4] |
| Interest on running finance and term loan | (350) | Finance costs | Financing | IFRS 18.59–60 |
| Interest on lease liabilities | (60) | Finance costs | Financing | IFRS 18.61, B54 |
| Share of profit of associate | 75 | Below finance costs | **Investing** | IFRS 18.53(a) |
| Taxation, including minimum tax | (450) | Taxation | Income taxes for the IAS 12 portion only; any minimum-tax levy goes outside this category | IFRS 18.67 [^5] |

### 5.2 Illustrative IFRS 18 statement of profit or loss — year ended 30 June 2026 (dry run)

| Line item | IAS 1 as reported [SDL-FI §2] | Reclassification | IFRS 18 illustrative | Category |
|---|---:|---:|---:|---|
| Revenue | 18,000 | – | 18,000 | Operating |
| Cost of sales | (14,400) | – | (14,400) | Operating |
| **Gross profit** | **3,600** | – | **3,600** | |
| Distribution costs | (1,350) | – | (1,350) | Operating |
| Administrative expenses | (620) | – | (620) | Operating |
| Other income | 310 | (310) | – | |
| Other operating income (scrap sales, gain on vehicle disposal) [^6] | – | 130 | 130 | Operating |
| Other expenses / Other operating expenses (WPPF 39.8, WWF 30.2, exchange loss 25) [^6] | (95) | – | (95) | Operating |
| **Operating profit** | **1,845** | **(180)** | **1,665** | Subtotal [M] |
| Share of profit of associate | 75 | – | 75 | Investing |
| Investment income (bank deposits and T-bills 140; dividends 40) | – | 180 | 180 | Investing |
| **Profit before financing and income taxes** | – | – | **1,920** | Subtotal [M] |
| Finance costs (borrowings 350; leases 60) | (410) | – | (410) | Financing |
| **Profit before taxation** | **1,510** | – | **1,510** | |
| Taxation | (450) | – | (450) | Income taxes |
| **Profit for the year** | **1,060** | – | **1,060** | Subtotal [M] |

**Reconciliation check:** Operating profit 1,845 − 180 = 1,665. Then 1,665 + 75 + 180 = 1,920, and 1,920 − 410 = 1,510, which equals the original profit before taxation. Profit for the year is 1,060 in both columns. All original figures are preserved; only presentation changes.

This table is a **dry run** on FY2026. The comparative period that must be restated and reconciled under IFRS 18.C3 is **FY2027** (year ending 30 June 2027), whose figures are not yet available.

### 5.3 Statement of cash flows

| Cash flow [SDL-FI §4] | Amount | Current | IFRS 18 / IAS 7 | Operating | Investing | Financing |
|---|---:|---|---|---:|---:|---:|
| Interest paid | (395) | Operating | Financing (IAS 7.34A) | +395 | – | (395) |
| Interest received | 135 | Operating | Investing (IAS 7.34A) | (135) | +135 | – |
| Dividends received | 40 | Operating | Investing (IAS 7.34A) | (40) | +40 | – |
| Dividends paid | (300) | Financing | Financing (IAS 7.33A) | – | – | – |
| **Net change by category** | | | | **+220** | **+175** | **(395)** |
| **Net cash movement** | | | | | | **Nil** |

**Change to the indirect-method starting point:**

| | Amount |
|---|---:|
| Profit before taxation (current starting point) | 1,510 |
| Add: finance costs (financing) | 410 |
| Less: share of profit of associate (investing) | (75) |
| Less: investment income (investing) | (180) |
| **Operating profit (IFRS 18 starting point, IAS 7.18(b))** | **1,665** |

### 5.3A Illustrative balance-sheet assumptions (per SDL instruction; confirmed 14 Dec 2026)

| # | Assumption | Basis | Result |
|---|---|---|---|
| A1 | First year of operations; no opening balances | SDL instruction | Working capital movements = closing balances |
| A2 | Inventories = 60 days of cost of sales | SDL instruction (cost basis assumed) | 14,400 × 60/365 = **2,367.1** |
| A3 | Trade debts = 30 days of sales | SDL instruction | 18,000 × 30/365 = **1,479.5** |
| A4 | Creditors and other payables = 35 days of sales | SDL instruction | 18,000 × 35/365 = **1,726.0** |
| A5 | Accrued profit and accrued mark-up = income/expense less cash received/paid | [SDL-FI §3–4] | 140 − 135 = **5.0**; 410 − 395 = **15.0** |
| A6 | Taxation of 450 unpaid at year-end (no advance-tax data) | Assumption | Liability **450.0** |
| A7 | All other assets, liabilities and funding (PP&E, associate, investments, borrowings, leases, share capital) are charged to equity/reserves | SDL instruction | Balancing figure **223.5** |
| A8 | One delivery vehicle: cost 7.5, bought on day 1, depreciated at 20% (1.5) to a carrying amount of 6.0, sold at year-end for a gain of 30 | SDL data [SDL-FI Note 1] | Proceeds **36.0** [^11] |

### 5.3B Illustrative statement of cash flows — year ended 30 June 2026

| | IAS 1 basis (current) [^8] | IFRS 18 basis | Reference |
|---|---:|---:|---|
| **Operating activities** | | | |
| Profit before taxation / Operating profit | 1,510.0 | 1,665.0 | IAS 7.18(b) |
| Depreciation and amortisation | 300.0 | 300.0 | Note 4 |
| Gain on disposal of delivery vehicles | (30.0) | (30.0) | Note 1 |
| Finance costs | 410.0 | – | Note 3 |
| Investment income (140 + 40) | (180.0) | – | Note 1 |
| Share of profit of associate | (75.0) | – | §2 |
| **Cash flow before working capital changes** | **1,935.0** | **1,935.0** | |
| Increase in inventories (A2) | (2,367.1) | (2,367.1) | [^9] |
| Increase in trade debts (A3) | (1,479.5) | (1,479.5) | |
| Increase in creditors and other payables (A4) | 1,726.0 | 1,726.0 | |
| **Cash used in operations** | **(185.6)** | **(185.6)** | |
| Interest paid | (395.0) | – | §4 |
| Interest received | 135.0 | – | §4 |
| Dividends received | 40.0 | – | §4 |
| Income tax paid (A6) | – | – | |
| **Net cash used in operating activities** | **(405.6)** | **(185.6)** | |
| **Investing activities** | | | |
| Interest received | – | 135.0 | IAS 7.34A |
| Dividends received | – | 40.0 | IAS 7.34A |
| Purchase of delivery vehicle (A8) | (7.5) | (7.5) | |
| Proceeds from disposal of delivery vehicle (A8) | 36.0 | 36.0 | |
| **Net cash from investing activities** | **28.5** | **203.5** | |
| **Financing activities** | | | |
| Interest paid | – | (395.0) | IAS 7.34A |
| Dividends paid | (300.0) | (300.0) | IAS 7.33A |
| **Net cash used in financing activities** | **(300.0)** | **(695.0)** | |
| **Net decrease in cash and cash equivalents** | **(677.1)** | **(677.1)** | Reconciles |
| Opening / closing cash and cash equivalents | – / (677.1) | – / (677.1) | IAS 7.8 [^10] |

### 5.3C Illustrative statement of financial position and changes in equity — 30 June 2026

| Statement of financial position | Rs m | | Changes in equity | Rs m |
|---|---:|---|---|---:|
| Inventories | 2,367.1 | | Opening balance (A1) | – |
| Trade debts | 1,479.5 | | Balancing equity/reserves (A7) | 223.5 |
| Accrued profit on deposits | 5.0 | | Profit for the year | 1,060.0 |
| **Total assets** | **3,851.6** | | Dividends paid | (300.0) |
| Creditors and other payables | 1,726.0 | | **Closing equity** | **983.5** |
| Accrued mark-up | 15.0 | | | |
| Taxation | 450.0 | | | |
| Running finance (cash and cash equivalents) | 677.1 | | | |
| **Total liabilities** | **2,868.1** | | | |
| **Net assets = equity** | **983.5** | | | |

The cash flow statement gives the same net cash movement (677.1) on both bases. It ties to the balance sheet, and the balance sheet balances. Because A7 places all unsupplied items in equity, the balance sheet is a working-capital illustration, not SDL's actual position.

### 5.4 Expenses by nature note (IFRS 18.83) — draft template

| Expense [SDL-FI Note 4] | Total | Cost of sales | Distribution | Administrative | Other operating expenses |
|---|---:|---:|---:|---:|---:|
| Depreciation (incl. delivery vehicles in distribution) | 280 | n.a. | n.a. | n.a. | – |
| Amortisation (software, in administration) | 20 | – | – | n.a. | – |
| Employee benefits | 1,189.8 | n.a. | n.a. | n.a. | 39.8 (WPPF) |
| Impairment losses (IAS 36) | Nil reported | – | – | – | – |
| Inventory write-downs | 45 | 45 [^7] | – | – | – |

Employee benefits of 1,189.8 comprise 1,150 within the functional lines [SDL-FI Note 4] and WPPF of 39.8 within other operating expenses. *n.a.* means SDL has not analysed the amount by functional line. IFRS 18.83 **[M]** requires that analysis, so building it is an implementation action (Phase 2). These amounts are not added again to the functional totals.

### 5.5 EBITDA, MPM note and covenant

**EBITDA (standard definition, per SDL instruction).** EBITDA is IFRS 18 operating profit before depreciation, amortisation and IAS 36 impairments: 1,665 + 280 + 20 = **1,965**. This is a subtotal listed in IFRS 18.118(b), so it is **not an MPM**, provided there are no IAS 36 impairments (none are reported in [SDL-FI]). It replaces the 2,145 previously quoted in investor briefings, which included investment income of 180 [SDL-FI §5].

**Covenant** (minimum 4.00×) [SDL-FI §6]: 1,965 ÷ 410 = **4.79×**, a headroom of **0.79×**. On this basis SDL is compliant, subject to the loan agreement's definition of EBITDA.

**Draft MPM note — adjusted profit after tax (IFRS 18.122–123)**

> *SDL uses the measure below in public communications. It is not specified by IFRS Accounting Standards and may not be comparable with similarly titled measures used by other entities.*
> **Adjusted profit after tax**: profit for the year excluding the gain on disposal of delivery vehicles, net of tax. Management uses it to show profit from recurring operations.

| Reconciliation | Amount | Income tax effect | NCI effect |
|---|---:|---:|---:|
| Profit for the year (IFRS 18.69(c)) | 1,060.0 | | |
| Less: gain on disposal of delivery vehicles | (30.0) | 8.9 | – |
| **Adjusted profit after tax** | **1,038.9** | | |

The tax effect is calculated using a reasonable pro-rata allocation of SDL's tax charge (IFRS 18.B141(b)): 450 ÷ 1,510 = 29.80%, applied to a taxable gain of 30 [^11]. SDL reports no non-controlling interests.

### 5.6 What changes in SDL's performance story

- **Operating margin:** On the FY2026 dry run, it falls from 10.25% (1,845 ÷ 18,000) to 9.25% (1,665 ÷ 18,000). Gross profit, profit before taxation, profit for the year and the EPS numerator are unchanged.
- **Operating cash flow:** It looks stronger by 220 because interest and dividend cash flows move out of operating (IAS 7.34A).

**[R]** Explain both effects in the FY2027 annual report and investor briefings, so that the market doesn't read the lower operating profit as weaker trading.

### 5.7 Data and controls implications

1. **Category tags:** Tag each income and expense account by category, and split mixed accounts such as "other income".
2. **Expenses by nature:** Map fixed-asset and payroll sub-ledgers to functional lines for IFRS 18.83.
3. **MPM controls:** The MPM note is audited (IFRS 18.122–123), so it needs the same review controls as other notes. **[R]** The Audit Committee should approve the MPM definitions, because later changes trigger additional disclosures (IFRS 18.124).

---

## 6. Transitional provisions [M]

| Requirement | SDL application | Reference |
|---|---|---|
| Retrospective application | Restate FY2027 comparatives in the FY2028 annual statements | IFRS 18.C2 |
| Line-by-line reconciliation | For each profit-or-loss line item: FY2027 as restated vs as previously reported under IAS 1 | IFRS 18.C3 |
| First-year interims | Q1–Q3 FY2028 condensed statements present the expected headings and the IFRS 18.69–74 subtotals | IFRS 18.C4 |
| Interim comparative reconciliations | Reconcile each comparative-quarter line item and the cumulative period | IFRS 18.C5; IAS 34.16A(a) |
| Optional reconciliations | Current-period reconciliations are permitted, not required | IFRS 18.C6 |
| FY2027 annual statements (still IAS 1) | Disclose the expected effect of IFRS 18 | IAS 8.30 |

### 6.1 What the transition means in practice

The quarter ending 30 September 2027 must present the new headings and subtotals and reconcile the comparative quarter ending 30 September 2026 (IFRS 18.C4–C5). The half-year and third quarter follow the same rules. SDL therefore needs IFRS 18-format data for every FY2027 quarter before its first FY2028 interim. **[R]** Update the Section 5 dry run for FY2027 figures and use it as the basis for the IAS 8.30 disclosure.

---

## 7. Implementation roadmap

| Phase | Timing | Key actions | Owner |
|---|---|---|---|
| 1. Governance and diagnosis | Dec 2026 – Jan 2027 | Approve this paper. Confirm classifications. Fill the data gaps (Section 9). Raise the early-adoption question with SECP/ICAP. | CFO |
| 2. Data and systems | Jan – Mar 2027 | Tag the chart of accounts by IFRS 18 category. Capture expenses by nature for each functional line. Map interest and dividend cash flows. Back-fill tagging for Q1–Q3 FY2027. | Financial reporting / IT |
| 3. MPMs and stakeholders | Jan – Apr 2027 | List every public measure. Redefine or reconcile EBITDA. Agree the covenant definition with the lender. Brief the Audit Committee. | CFO / Investor relations / Treasury |
| 4. Dry runs | Apr – Jun 2027 | Restate Q1–Q3 FY2027. Draft IFRS 18 accounting policies and MPM note. Agree the approach with the external auditor. | Financial reporting |
| 5. FY2027 close | Jul – Sep 2027 | Issue IAS 1 statements with the IAS 8.30 disclosure. Finalise the restated FY2027 comparatives and C3 reconciliation. | Financial reporting |
| 6. Go-live | Q1 FY2028 (to 30 Sep 2027) | First IAS 34 interim under IFRS 18.C4–C5, including MPM disclosures (IAS 34.16A(m)). | CFO |

Big-4 guidance also stresses preparing early, because comparatives must be restated ([Deloitte UK](https://www.deloitte.com/uk/en/services/consulting/blogs/2024/get-ready-for-ifrs18.html); [BDO Australia](https://www.bdo.com.au/en-au/blogs/corporate-reporting/ifrs-18-is-here); [PwC Viewpoint](https://viewpoint.pwc.com/gx/en/IFRS_18_Presentation.html)).

The comparative year is already running. Phases 1 and 2 should therefore finish before the FY2027 half-year close, and the first two quarters will need re-tagging from existing ledgers. Phase 3 involves investor relations and treasury, and a covenant amendment can take time. **[R]** In Phase 4, run at least one full quarter end to end, appoint a single project owner, and keep a decision log for each classification judgement.

### 7.1 Readiness checklist

- [ ] CFO confirms that SDL has no specified main business activity of investing or customer financing
- [ ] Classification of the 140 (cash and cash equivalents vs other investments) documented
- [x] WPPF/WWF rates obtained (5% / 2%); confirm calculation base; WWF IAS 12 status open
- [x] Taxation includes minimum tax; tax/levy split out of scope for this paper
- [ ] Expenses by nature split by functional line (IFRS 18.83). Totals only for this paper; build in Phase 2
- [x] IAS 36 impairments: nil reported
- [ ] Inventory of public performance measures completed
- [x] EBITDA definition decided (standard, 1,965); tax-effect method B141(b) chosen
- [x] Lender EBITDA confirmation out of scope for this paper
- [ ] FY2027 IFRS 18 tagging operational for all quarters
- [x] SECP/ICAP/lender view on early adoption: no stated preference
- [ ] External auditor consulted on classifications and the MPM note

---

## 8. Recommendations [R]

1. **Do not adopt early.** It is not prohibited, but SDL's FY2027 data is not yet in IFRS 18 format.
2. **Use descriptive captions** in place of "Other income" and "Other expenses", consistent with IFRS 18.41–43.
3. **Use standard EBITDA (1,965) consistently** in investor briefings from FY2027, and explain the change from 2,145.
4. **Agree the EBITDA definition with the lender now.** Headroom on the standard basis is 0.79×.
5. **Start capturing FY2027 data in IFRS 18 format immediately**, as the comparative year is already under way.
6. **Split the 450 between IAS 12 tax and minimum-tax levy** under ICAP's guidance, and monitor the IASB's work on non-income taxes before finalising where the levy and WWF are presented.

---

## 9. Exceptions, limitations and unverified matters

| # | Matter | Effect | Action |
|---|---|---|---|
| 1 | SDL's statement of profit or loss data covers FY2026 only; FY2027 comparatives are not yet available | Section 5 is a dry run, not the C3 reconciliation | Repeat at FY2027 close |
| 2 | Balance sheet built on SDL's instructed assumptions A1–A7 (working-capital days, first year of operations, balancing figure to equity) | Statements in 5.3B–5.3C are illustrative; the negative cash (705.6) reflects unsupplied funding inflows | Assumptions **confirmed by engagement lead, 14 Dec 2026**; replace with actual balances when available |
| 3 | Expenses by nature not split by functional line (SDL supplied totals only; accepted for this paper) | IFRS 18.83 analysis to be built in Phase 2 | Implementation action |
| 4 | WPPF/WWF worked back from 70: WWF 2% × 1,510 = 30.2; WPPF = residual 39.8 (base 796, after excluding non-operating items) | Allocation indicative; presentation unaffected | Confirmed by engagement lead, 14 Dec 2026 |
| 5 | The 450 includes minimum tax (confirmed). The split between IAS 12 tax and levy is not supplied | Income taxes category and MPM tax rate (B141(b)) may change | **Out of scope** per engagement lead, 14 Dec 2026 (less significant than presentation and disclosure changes) |
| 6 | The IASB had not finalised its approach to non-income taxes as at its June 2026 meeting; later developments not verified | WWF and levy presentation uncertain | Monitor ([IASB AP12, June 2026, paras 1–2](https://www.ifrs.org/content/dam/ifrs/meetings/2026/june/iasb/ap12-background-effects-analysis-questions-for-iasb.pdf)) |
| 7 | Vehicle gain tax effect (8.9): each vehicle cost Rs 7.5m, bought on day 1, so the cap equals cost and does not bind [^11] | Taxable gain 30 per SDL instruction; s.22(8) point remains | Confirmed by engagement lead, 14 Dec 2026 |
| 7A | Inventory days applied to cost of sales and creditor days to sales (as instructed); tax assumed unpaid | Working-capital figures would change on other bases | **Confirmed by engagement lead, 14 Dec 2026** |
| 8 | Loan agreement EBITDA definition not supplied; standard definition applied per SDL instruction | Covenant result (4.79×) is indicative | **Out of scope** per engagement lead, 14 Dec 2026 |
| 9 | S.R.O. 2444(I)/2025 silent on early adoption; SECP, ICAP and lenders have no stated preference (per engagement lead) | Early adoption not prohibited | Resolved, 14 Dec 2026 |
| 10 | Main-business-activity assessment and T-bill classification assumed (see 5.1) | Classification would change if the assumption is wrong | CFO confirmation |
| 11 | ICAP adoption-status web page outdated | Conflicts with SECP S.R.O. | S.R.O. treated as authoritative |
| 12 | All citations and paragraph references checked against primary sources by the engagement lead | Resolved | Verified 14 Dec 2026 |
| 13 | ICAP report pp. 162–163 and S.R.O. 2444(I)/2025 checked against the originals by the engagement lead | Resolved | Verified 14 Dec 2026 |
| 14 | Big-4 sources are web pages without paragraph numbering | Used only for supplementary guidance | – |

---

## Footnotes

[^1]: Income from cash and cash equivalents is investing (IFRS 18.B39). T-bills that are not cash equivalents fall under 53(c). Document the split.
[^2]: The vehicles are used in operations and do not earn an independent return.
[^3]: Worked back from SDL's 70: WWF = 2% of profit before tax (30.2); WPPF = 39.8, the residual, because its base excludes non-operating gains and losses. WPPF is a profit-sharing cost and therefore an employee benefit (IAS 19.9(c)). Whether WWF is an IAS 12 income tax is unresolved, so it stays in operating.
[^4]: IFRS 18.B65–B66, applied by analogy to the receivable example.
[^5]: ICAP's guidance (Circular 7, 15 May 2024) treats minimum tax as a hybrid: tax on taxable profit at the normal rate is IAS 12 current tax, and any excess is a levy under IFRIC 21/IAS 37 ([ICAP guidance](http://www.icap.net.pk/wp-content/uploads/2024/05/IAS-12-Application-Guidance-on-Accounting-for-Minimum-Taxes-and-Final-Taxes.pdf)). IFRS 18.67 keeps the levy out of the income taxes category. Until the split is known, the 450 is shown as one line.
[^6]: Amounts unchanged [SDL-FI Notes 1–2]: 130 = 100 + 30; 95 = 39.8 + 30.2 + 25.
[^7]: Included in cost of sales [SDL-FI §2].
[^8]: Starts from profit before taxation, as SDL does now [SDL-FI §1]. The rest of the current layout is assumed.
[^9]: The inventory write-down and WPPF/WWF and exchange accruals fall within working capital movements, so they are not adjusted separately.
[^10]: IAS 7.8 permits bank overdrafts repayable on demand within cash and cash equivalents. The negative balance is shown as running finance because the funding inflows were not supplied (A7).
[^11]: Cost Rs 7.5 million equals the cap in ITO 2001 s.22(13)(a), so the deduction is not restricted ([pkrevenue, 2026](https://pkrevenue.com/fbr-depreciation-rules-tax-year-2027/)). Per SDL instruction, the gain is taxed after allowing depreciation at 20%: taxable gain = 36.0 − 6.0 = 30, the same as the accounting gain. If s.22(8) applies (no depreciation in the year of disposal), the tax WDV stays at 7.5, giving a taxable gain of 28.5 and a tax effect of 8.5 instead of 8.9; flagged for tax review. Proceeds of 36.0 on a 7.5 vehicle are unusually high and should be confirmed.

---

## Appendix A — Consolidated source register

| # | Source | Type | Used for | Link |
|---|---|---|---|---|
| S1 | IFRS 18 *Presentation and Disclosure in Financial Statements* (IFRS Foundation, issued standards 2026) — paras 41–43, 47, 52–53, 59–61, 67, 69, 83, 117–118, 122–124, B39, B54, B65–B66, B82, B141, C1–C6; also 88–89, 103, 107, 113 | IASB standard | Technical requirements | [ifrs.org](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ifrs18.html) |
| S2 | IAS 7 *Statement of Cash Flows* as amended by IFRS 18 — paras 18(b), 20, 31, 33A, 34A–34D, 64 | IASB standard | Cash flow amendments | [ifrs.org](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ias7.html) |
| S2A | IAS 33 *Earnings per Share* paras 73B–73C; IFRS 8 *Operating Segments* paras 23(f), 36D (as amended by IFRS 18) | IASB standards | Related amendments | [IAS 33](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ias33.html); [IFRS 8](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ifrs8.html) |
| S2B | IAS 34 *Interim Financial Reporting* paras 10, 16A(a), 16A(m), 61 | IASB standard | Interim requirements | [ifrs.org](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ias34.html) |
| S2C | IASB, IFRS 18 standard page; BDO *IFR Bulletin 2024/04*, section 2 | IASB / accounting firm | IAS 1 requirements moved to IAS 8 and IFRS 7 | [ifrs.org](https://www.ifrs.org/content/ifrs/home/issued-standards/list-of-standards/ifrs-18-presentation-and-disclosure-in-financial-statements.html); [BDO](https://www.bdo.global/getmedia/3a3d934d-280d-4477-a281-4a7c9af65dcb/IFRB-2024_04_IFRS-18-Presentation-and-Disclosure-in-Financial-Statements.pdf) |
| S2D | Income Tax Ordinance, 2001, s.22(8), (10), (13)(a), as summarised by pkrevenue (2026) | Pakistani legislation (secondary) | Vehicle gain tax | [pkrevenue](https://pkrevenue.com/fbr-depreciation-rules-tax-year-2027/) |
| S2E | IAS 19 *Employee Benefits* para 9(c) | IASB standard | WPPF as employee benefit | [ifrs.org](https://www.ifrs.org/content/dam/ifrs/publications/html-standards/english/2026/issued/ias19.html) |
| S2F | ICAP, *IAS 12 Application Guidance on Accounting for Minimum Taxes and Final Taxes*, Circular 7, 15 May 2024 | ICAP guidance | Minimum tax / levy split | [icap.net.pk](http://www.icap.net.pk/wp-content/uploads/2024/05/IAS-12-Application-Guidance-on-Accounting-for-Minimum-Taxes-and-Final-Taxes.pdf) |
| S3 | Commission Regulation (EU) 2026/338, Annex (IFRS 18, IAS 7, IAS 34 amendments) | Official adopted text | Cross-check; IAS 34.16A(m), 61; IAS 7.64 | [EUR-Lex](https://eur-lex.europa.eu/eli/reg/2026/338/oj) |
| S4 | IASB, IFRS 18 supporting materials page | IASB | Issue date | [ifrs.org](https://www.ifrs.org/content/ifrs/home/supporting-implementation/supporting-materials-by-ifrs-standards/ifrs-18.html) |
| S5 | IASB, Primary Financial Statements project page | IASB | Replacement of IAS 1 | [ifrs.org](https://www.ifrs.org/content/ifrs/home/projects/work-plan/primary-financial-statements.html) |
| S6 | IFRS Foundation, *Changes in this edition 2026*, p. 2 | IFRS Foundation | IAS 8.30 | [PDF](https://www.ifrs.org/content/dam/ifrs/shop/bb2026-changesinthisedition.pdf) |
| S7 | IASB Agenda Paper 12, June 2026, paras 1–2 | IASB staff paper | Non-income taxes status | [PDF](https://www.ifrs.org/content/dam/ifrs/meetings/2026/june/iasb/ap12-background-effects-analysis-questions-for-iasb.pdf) |
| S8 | SECP S.R.O. 2444(I)/2025 dated 12 December 2025 | Pakistani notification | Local applicability | [secp.gov.pk](https://www.secp.gov.pk/document/sro-2444-of-2025-adoption-of-ifrs-18-and-ifrs-19/) |
| S9 | Companies Act, 2017 — ss. 225(1), 510 (as cited in S8) | Pakistani legislation | Legal basis | Via S8 |
| S10 | ICAP, *Reports of the Boards 2025*, pp. 162–163 | ICAP publication | ICAP recommendation | [icap.org.pk](https://icap.org.pk/view/?add=per%2Ficap%2Fannualreports%2F&file=Reports-of-the-Boards-2025.pdf) |
| S11 | ICAP, IFRS/IAS adoption status (as at 31 July 2024) | ICAP web page | Outdated status (limitation) | [icap.org.pk](https://temp.icap.org.pk/standards/ifrsadoption) |
| S12 | IFRS Foundation, Pakistan jurisdictional profile | IFRS Foundation | Adoption process | [ifrs.org](https://www.ifrs.org/content/ifrs/home/use-around-the-world/use-of-ifrs-standards-by-jurisdiction/view-jurisdiction.html/pakistan) |
| S13 | KPMG Pakistan, *Accounting Newsletter Q4 2025*, p. 12 | Accounting firm | S.R.O. summary | [PDF](https://assets.kpmg.com/content/dam/kpmg/pk/pdf/2026/Pakistan_MESAC_Accounting_Newsletter_Q4_2025.pdf) |
| S14 | Deloitte UK, *Get ready for IFRS 18* | Accounting firm | Supplementary | [deloitte.com](https://www.deloitte.com/uk/en/services/consulting/blogs/2024/get-ready-for-ifrs18.html) |
| S15 | BDO Australia, *IFRS 18 is here* | Accounting firm | Supplementary | [bdo.com.au](https://www.bdo.com.au/en-au/blogs/corporate-reporting/ifrs-18-is-here) |
| S16 | PwC Viewpoint, IFRS 18 | Accounting firm | Supplementary (interims) | [viewpoint.pwc.com](https://viewpoint.pwc.com/gx/en/IFRS_18_Presentation.html) |
| S17 | SDL, *Financial information and reporting profile*, FY ended 30 June 2026 [SDL-FI] | Company data | All SDL figures | Internal (not published) |

## Appendix B — Arithmetic checks

All figures recalculated from [SDL-FI] by script: gross profit 3,600; IFRS 18 operating profit 1,665; profit before financing and income taxes 1,920; profit before taxation 1,510 (= original); profit for the year 1,060 (= original); cash reclassification net nil; net cash movement (677.1) identical on both bases and tied to the balance sheet; balance sheet balances at 3,851.6 (equity 983.5); WWF 30.2 + WPPF 39.8 = 70; standard EBITDA 1,965; adjusted PAT 1,038.9; coverage 5.23× and 4.79×.
