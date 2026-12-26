# Hey, I'm Shawn.

**For leaders of growing companies or departments.**

Some companies grow faster than their data hygiene and process hygiene can keep up. I apply over
25 years of experience to get the work running on time, the records correct and the steps written
down, so you can plan your next stage of growth on numbers you trust.

I don't hand you a report and leave. I find where your operations pipeline is breaking, clean up
the data it has damaged, and recommend the changes that lock the fix in, written down so any team
can repeat it. Then I turn that clean data into answers you can plan on.

| Step | What I do | What it means for you |
|---|---|---|
| **Find** | Where the operations pipeline is breaking | You stop guessing where the problem is. |
| **Clean** | The data it has already damaged | The records you already have become usable. |
| **Lock In** | The fix, written down so any team can repeat it | It stays fixed after I leave, and when your team changes. |
| **Answer** | Your tough business questions, from clean data | You plan the next stage of growth on numbers you trust. |

I'm the Principal Consultant at **[Lailara LLC](https://lailarallc.com)**, which works in three
areas: data operations, data and process hygiene, and business intelligence.

I'm not a software engineer by training. I build the tool when the thing I need doesn't exist, and
I publish it so other people can use it. The tools here are free worked examples of the method.
What you buy is the work itself, done on your data.

> **On the data:** every company in these tools is fictional and every figure is synthetic.
> Cinderhaven Provisions, Galewick Climate Systems and Quellwood Provisions do not exist. None of
> it is client data. The methods are real.

---

# Data Operations

**Where does the work go wrong, and what catches it?** Five worked examples on sample data.

| Example | What it shows | Live |
|---|---|---|
| **The reviewer audit** | Six simulated reviewers graded 240 answers. 97 of their 498 disagreements were over one unclear rule. The fault was in the rule, so the fix was to the rule. | [grading.lailarallc.com](https://grading.lailarallc.com) |
| **The review operation** | A one-page weekly check catches a late review stage, tests three rival causes and measures how much of the recovery the fix can claim. | [operations.lailarallc.com](https://operations.lailarallc.com) |
| **Three Audits, One Batch** | I audited one synthetic batch of 1,200 supplier invoices before, during and after the work. 52 of its 96 errors came in from the suppliers, before anyone at the desk touched it. | [threeaudits.lailarallc.com](https://threeaudits.lailarallc.com) |
| **Where Errors Get Caught** | All fifteen ways to place one or two checkpoints in a five-step invoice process, compared in hours. One checkpoint after match costs an estimated 89 hours a batch (80 to 97), against 165 for the end check it replaces. | [errorscaught.lailarallc.com](https://errorscaught.lailarallc.com) |
| **Review Sample Size** | Check 50 paid invoices at random, miss nothing, find nothing wrong, and about 6% could still be wrong. The sampling plan reviews 310 of 1,200 and cuts the errors left from an estimated 11 a batch (8 to 15) to 4 (2 to 6). | [samplesize.lailarallc.com](https://samplesize.lailarallc.com) |

The rest of this page is open-source tools and worked examples, grouped by the problem each one
solves. Most run in your browser. No login, no gate.

---

# Data & Process Hygiene

### Data hygiene

**Is the data right?** Audits, profilers, and validators that tell you what's actually in the file.

| Tool | What it does | Live / install |
|---|---|---|
| **[data-hygiene-auditor](https://github.com/lailarallc/data-hygiene-auditor)** | A linter for your data — mixed formats, misused fields, placeholder floods, phantom duplicates. HTML, Excel, and PDF reports. | `pip install data-hygiene-auditor` · [PyPI](https://pypi.org/project/data-hygiene-auditor/) |
| **[datascope](https://github.com/lailarallc/datascope)** | Profiles every column in a spreadsheet and explains the data-quality problems in plain English. Catches mixed-type columns pandas silently coerces. | `pip install datascope-dq` · [PyPI](https://pypi.org/project/datascope-dq/) |
| **[GTIN Validator](https://github.com/lailarallc/gtin-validator)** | Product data checked against GS1 standards with retailer-specific context. Branded PDF with a fix roadmap. | [gtin.lailarallc.com](https://gtin.lailarallc.com) |
| **[Product Data Health Audit](https://github.com/lailarallc/product-data-health-audit)** | Five artifacts from one R + Quarto pipeline: HTML report, executive tearsheet, dashboard, workbook, Shiny calculator. | [audit.lailarallc.com](https://audit.lailarallc.com) |
| **[Data Differences Tool](https://github.com/lailarallc/data-differences-tool)** | Compare two tabular files: rows added, removed, modified, with before/after values. | [diff.lailarallc.com](https://diff.lailarallc.com) |
| **[Dimension & Weight Integrity](https://github.com/lailarallc/dimension-weight-integrity)** | Catches the dim-weight defects behind freight chargebacks and compliance fines. | [dimensions.lailarallc.com](https://dimensions.lailarallc.com) |
| **[Data Standards Cheat Sheet](https://github.com/lailarallc/data-standards-cheat-sheet)** | One-page reference on GTIN, GDSN, item-setup, and freight-class rules. Downloadable PDF. | [lailarallc.com/standards](https://lailarallc.com/standards) |
| **[Internal Data Anonymizer](https://github.com/lailarallc/internal-data-anonymizer)** | Column-by-column anonymization with deterministic mappings, format-preserving fakes, and reverse lookup. | — |

### Process hygiene

**Will it still be right next quarter?** Catch it before it ships, reconcile what actually happened,
and hold the standard so the same defect doesn't come back.

| Tool | What it does | Live / install |
|---|---|---|
| **[EDI Preflight](https://github.com/lailarallc/edi-preflight)** | Parses 850s and validates 856s against Walmart, Amazon, UNFI, KeHE, and Costco specs. | [edi.lailarallc.com](https://edi.lailarallc.com) |
| **[Item Setup Form Preflight](https://github.com/lailarallc/item-setup-form-preflight)** | Typed validation against codified retailer schemas. Catches new-item rejections before you submit. | [preflight.lailarallc.com](https://preflight.lailarallc.com) |
| **[EDI Reconciliation Tool](https://github.com/lailarallc/edi-reconciliation-tool)** | Content-level reconciliation across the full PO lifecycle. Every mismatch, dollar-ranked. | [reconcile.lailarallc.com](https://reconcile.lailarallc.com) |
| **[OTIF Blind Spot](https://github.com/lailarallc/otif-blind-spot)** | Reconciles internal fill rate against what retailers actually received and quantifies the gap. | [otif.lailarallc.com](https://otif.lailarallc.com) |
| **[Retail Readiness Scorecard](https://github.com/lailarallc/retail-readiness-scorecard)** | 12–18 adaptive questions across eight dimensions. Downloadable PDF verdict on launch readiness. | [lailarallc.com/scorecard](https://lailarallc.com/scorecard) |
| **[Recall Blast Radius](https://github.com/lailarallc/recall-blast-radius)** | Lot-genealogy tracer that answers "how big is our recall?" in seconds. | [recall.lailarallc.com](https://recall.lailarallc.com) |
| **[Product Master Data Model](https://github.com/lailarallc/product-master-data-model)** | The data model a product master should have — documented, contracted, running on Postgres + dbt. | [master.lailarallc.com](https://master.lailarallc.com) |
| **[Cinderhaven Data Platform](https://github.com/lailarallc/cinderhaven-data-platform)** | The platform underneath it all — source-to-mart pipelines, quality testing, orchestration, lineage. Python · Postgres · dbt · Dagster. | — |

---

# Business Intelligence

**What should we do about it?** Once the data is right and stays right, these are the questions worth
asking of it.

### Where the money leaks

Deductions, trade spend, and the gap between invoiced and collected.

| Tool | What it does | Live / install |
|---|---|---|
| **[Retailer Deduction Recovery](https://github.com/lailarallc/retailer-deduction-recovery)** | 16,917 deductions traced through five compounding failures. ~42% win rate per disputed dollar — but two-thirds are never filed. | [deductions.lailarallc.com](https://deductions.lailarallc.com) |
| **[Chargeback Prediction Model](https://github.com/lailarallc/chargeback-prediction-model)** | Predicts which retailer deductions escalate and which are recoverable. Python + scikit-learn. | [chargeback.lailarallc.com](https://chargeback.lailarallc.com) |
| **[Trade Spend Leakage](https://github.com/lailarallc/trade-spend-leakage)** | Forensic detection of double-funded promos, phantom promos, and rate discrepancies. Reranks retailers by net revenue. | [trade-spend.lailarallc.com](https://trade-spend.lailarallc.com) |
| **[Lift Math](https://github.com/lailarallc/cinderhaven-promo-incrementality)** | Trade-promotion incrementality with the receipts: two blind baselines scored against quarantined ground truth — the error shown by regime, including where it's large. | [liftmath.lailarallc.com](https://liftmath.lailarallc.com) |
| **[Contract to Cash](https://github.com/lailarallc/contract-to-cash)** | Traces where money leaks between invoice and cash receipt. For every dollar invoiced, 87 cents arrived. | [cash.lailarallc.com](https://cash.lailarallc.com) |
| **[Channel Profitability Analysis](https://github.com/lailarallc/channel-profitability-analysis)** | Five-layer cost waterfall. Contribution margin across 10 retail, distributor, and DTC channels. | [channels.lailarallc.com](https://channels.lailarallc.com) |
| **[Where the Money Comes From](https://github.com/lailarallc/where-the-money-comes-from)** | Which channel actually pays after all deductions — and is the capital allocation wrong? React + D3. | [capital.lailarallc.com](https://capital.lailarallc.com) |
| **[Remittance Stub Parsing](https://github.com/lailarallc/remittance-stub-parsing)** | Parses Walmart, Costco, UNFI, and KeHE remittance PDFs into a reconciled deduction ledger, flagging what to dispute before the window closes. | [remittance.lailarallc.com](https://remittance.lailarallc.com) |
| **[Trade Spend Data Diagnostic](https://github.com/lailarallc/trade-spend-data-diagnostic)** | 7-tab workbook: executive pulse, leak diagnostic, promo ROI, retailer risk, deduction ledger. | — |

### Sales penetration

Six ways to answer the same question: is growth real, or are we buying it?

| Tool | What it does | Live / install |
|---|---|---|
| **[SpinRate](https://github.com/lailarallc/spinrate-sales-penetration)** | Separates distribution gains from velocity gains. SPPD, ACV%, door counts. | [spinrate.lailarallc.com](https://spinrate.lailarallc.com) |
| **[Void Finder](https://github.com/lailarallc/voidfinder-sales-penetration)** | Authorized but not scanning. Every void dollarized from comparable-store median velocity and ranked into a broker work list. | [voidfinder.lailarallc.com](https://voidfinder.lailarallc.com) |
| **[Slot Math](https://github.com/lailarallc/slotmath-fair-share)** | Within-footprint fair share: authorized-slot share vs scan-dollar share per retailer × region — the over-shelved cells priced first, because the buyer finds them first. | [slotmath.lailarallc.com](https://slotmath.lailarallc.com) |
| **[DoorMath](https://github.com/lailarallc/doormath-sales-penetration)** | Door counts, ACV%, TDP trends, and authorization gap analysis. | [doormath.lailarallc.com](https://doormath.lailarallc.com) |
| **[Decompose](https://github.com/lailarallc/decompose-sales-penetration)** | Splits period-over-period sales change into households × frequency × spend per trip, reconciled to the exact delta with a Shapley allocation. | [decompose.lailarallc.com](https://decompose.lailarallc.com) |
| **[Trial vs. Repeat](https://github.com/lailarallc/trial-vs-repeat)** | How many triers came back — and whether penetration growth is adoption or expensive sampling. | [leakybucket.lailarallc.com](https://leakybucket.lailarallc.com) |

### Decision tools

The calls that cost real money when made by reflex instead of analysis.

| Tool | What it does | Live / install |
|---|---|---|
| **[The Ten Decisions](https://github.com/lailarallc/the-ten-decisions)** | The framework: ten operating decisions a growing brand makes blind; at Cinderhaven, a fictional brand, the three its data can price cost $508K-$674K a year. | [lailarallc.com/the-ten-decisions](https://lailarallc.com/the-ten-decisions) |
| **[The Question Engine](https://github.com/lailarallc/the-question-engine)** | The questions every specialty-food CEO asks, each answered in 30 seconds with a verdict, one chart, three numbers. | [ask.lailarallc.com](https://ask.lailarallc.com) |
| **[Retail Velocity Decision Tool](https://github.com/lailarallc/retail-velocity-decision-tool)** | Eight decisions — shelf defense, production planning, promo ROI, expansion, pricing power — on a 1.3M-row dataset. | [velocity.lailarallc.com](https://velocity.lailarallc.com) |
| **[The Cost of Saying Yes](https://github.com/lailarallc/cost-of-saying-yes)** | First-year economics of a major retailer launch. Cash trough, break-even month, CFO-grade export. | [launch-cost.lailarallc.com](https://launch-cost.lailarallc.com) |
| **[Short Ship Cost](https://github.com/lailarallc/short-ship-cost)** | Four cost dimensions of short-shipping, with buffer simulation and exportable PDF. | [shortships.lailarallc.com](https://shortships.lailarallc.com) |
| **[Retailer Scorecard Renegotiation Simulator](https://github.com/lailarallc/retailer-scorecard-renegotiation-simulator)** | Cost-to-serve model you can renegotiate against. React + Python. | [retailer-scorecard.lailarallc.com](https://retailer-scorecard.lailarallc.com) |
| **[SKU Rationalization Framework](https://github.com/lailarallc/sku-rationalization-framework)** | Five scoring dimensions, four action buckets, interactive portfolio view. | [sku.lailarallc.com](https://sku.lailarallc.com) |
| **[Production Demand Forecast](https://github.com/lailarallc/production-demand-forecast)** | S&OP planning: demand signals, capacity constraints, seasonal patterns. | [forecast.lailarallc.com](https://forecast.lailarallc.com) |
| **[Competitive Shelf Intelligence](https://github.com/lailarallc/competitive-shelf-intelligence)** | Pricing, placement, and assortment tracked across retailers. | [competitive.lailarallc.com](https://competitive.lailarallc.com) |
| **[Monday Morning Report](https://github.com/lailarallc/monday-morning-report)** | Three critical Monday numbers, tiered by growth stage. Python + openpyxl. | — |

### Rebate & incentive payouts

**Did we pay what the rules say?** Incentive programs pay against rules, and almost nobody re-derives the
payouts from them.

| Tool | What it does | Live / install |
|---|---|---|
| **[Payout Math](https://github.com/lailarallc/rebate-payout-validator)** | Every payout re-derived from the program's own published rules — $17,597 approved that never should have been, $7,336 earned and never paid, each line reproducible by hand. | [payoutmath.lailarallc.com](https://payoutmath.lailarallc.com) |
| **[Reserve Math](https://github.com/lailarallc/rebate-accrual-audit)** | The rebate reserve finance booked, re-derived every quarter from the program's own published rules: $554,294 booked against $511,634 earned, $42,660 over-reserved at the year-end close, each gap traced to one driver. [Case study](https://lailarallc.com/work/reserve-math) | [reservemath.lailarallc.com](https://reservemath.lailarallc.com) |
| **[Threshold Math](https://github.com/lailarallc/rebate-tier-simulator)** | Drag a rebate program's thresholds and rates. Watch what it pays, and who sits one quarter short of the next tier: $396,508.76 under Galewick's published rules, matched to the cent by Payout Math and Reserve Math. [Case study](https://lailarallc.com/work/threshold-math) | [thresholdmath.lailarallc.com](https://thresholdmath.lailarallc.com) |

### Campaign & web analytics

**Which campaigns actually worked?** Every return-on-spend figure rests on an attribution rule and on
tracking data; these tools show both.

| Tool | What it does | Live / install |
|---|---|---|
| **[Campaign Math](https://github.com/lailarallc/campaign-attribution-audit)** | Four transparent attribution rules on one synthetic GA4 quarter — 9 of 12 campaigns change rank with the rule, ROAS shown as a range, and the tracking-defect audit beside it, every number reproducible by hand. | [campaignmath.lailarallc.com](https://campaignmath.lailarallc.com) |
| **[UTM Check](https://github.com/lailarallc/utm-tracking-preflight)** | Paste your campaign links before launch. See which ones GA4 will lose, and the one fix for each. | [utmcheck.lailarallc.com](https://utmcheck.lailarallc.com) |

---

## How I build

| Repo | What it does |
|---|---|
| **[claude-solo-dev-workflow](https://github.com/MsShawnP/claude-solo-dev-workflow)** | Templates, slash commands, and reference material for running portfolio projects solo. |
| **[claude-solo-dev-project-improvement-workflow](https://github.com/MsShawnP/claude-solo-dev-project-improvement-workflow)** | Phase-gated improvement workflow — audit, plan, code review, dependency audit, README refresh. |

---

I do this work myself, remotely, on contract or by the project. Describe the problem in writing at
**[lailarallc.com/contact](https://lailarallc.com/contact)**. I reply within one business day.
More on how it works: **[Ways to work with me](https://lailarallc.com/ways-to-work-with-me)**.

**[lailarallc.com](https://lailarallc.com)** · [Selected work](https://lailarallc.com/work) ·
[LinkedIn](https://www.linkedin.com/in/shawnphillipsdata) · shawn@lailarallc.com
