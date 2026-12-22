# Procure to Pay from Scratch

By Amit Shukla

> **About this edition (version 2.0)**
>
> This book is a revised edition of my earlier procure to pay book, Billion $ Toilet Paper, which was written in Julia in 2022. The original book and code are at https://github.com/AmitXShukla/P2P/tree/v1-julia.
>
> Version 2.0 is rewritten in Python and posts every purchase into the general ledger from book 1. It keeps the first edition's story and questions, and adds new topics such as the three-way match, supplier networks in Neo4j, invoice OCR and machine learning on purchasing data.

Part of the **ERP from Scratch** series ([General ledger](https://amitxshukla.github.io/GeneralLedger/), [Procure to pay](https://amitxshukla.github.io/P2P/), [E-commerce](https://amitxshukla.github.io/ecommerce/), [AI agents](https://amitxshukla.github.io/erpagents/)): build a working procure to pay module in Python,
post every purchase into the general ledger from book 1, then use the data to see,
predict and prevent supply shortages. It starts from one question: in 2020, why did
hospitals run out of masks, disinfectant and toilet paper when they had years of data
about them?

The book is written in simple English for developers who know basic Python
and have no accounting or supply chain background. Every chapter is also a YouTube episode.

## What is in this repository

| Folder / file | What it holds |
|---------------|---------------|
| `book/` | The chapters, as Quarto files (`.qmd`): text, math, diagrams and Python code |
| `book/_quarto.yml` | Book settings: title, chapter list, website theme |
| `book/custom.scss` | The website theme: white pages with blue and teal accents |
| `book/STYLE.md` | Writing style guide for the chapters |
| `src/erp_gl/` | The general ledger from book 1 (General Ledger from Scratch), copied here unchanged |
| `src/erp_p2p/` | The procure to pay module we build in this book (items, suppliers, requisitions, purchase orders, receipts, invoices, three-way match, payments, inventory, statements, and a 2019 to 2022 simulator for sample data) |
| `tests/` | Automatic checks for both packages (run with `pytest`) |
| `pyproject.toml` | Package name and dependencies |
| `requirements.txt` | Tools for running the chapters (Jupyter, pytest) |
| `.github/workflows/publish-book.yml` | Builds the book website and publishes it to the `gh-pages` branch |

All company data in the book (Cedar Valley Health and its suppliers) is sample data,
generated with Python. It is not a real organization. UNSPSC codes and titles are real,
from the public code list.

## Run it on your computer

You need Python 3.10 or newer and [Quarto](https://quarto.org/docs/get-started/) 1.6 or newer.

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -e .
pip install -r requirements.txt

pytest -q                          # check the packages
quarto preview book                # open the book in your browser, live reload
quarto render book --to html       # or build the website into book/_book/
```

## Publish the website with GitHub Pages

The workflow in `.github/workflows/publish-book.yml` runs on every push to
`main`. It installs the packages, runs the tests, starts a Postgres server for the
database chapters, renders the book and pushes the website to the `gh-pages` branch.

One-time setup in the GitHub repository:

1. **Settings > Actions > General > Workflow permissions**: choose
   "Read and write permissions" and save.
2. Push to `main` (or run the workflow by hand from the **Actions** tab).
   The first run creates the `gh-pages` branch.
3. **Settings > Pages > Build and deployment**: Source "Deploy from a branch",
   branch `gh-pages`, folder `/ (root)`. Save.

The site then appears at https://amitxshukla.github.io/P2P/.

## Contents

**Part 1: The story and the process**

1. The billion dollar toilet paper
2. How did we get here: a first graph
3. What is procure to pay
4. Setting up Python and the two packages
5. The procure to pay data model
6. The item master: UNSPSC, GTIN, GUDID and GMDN

**Part 2: Buying and paying**

7. Suppliers
8. Requisitions, material service requests and approvals
9. Purchase orders
10. Goods receipts and GR/IR
11. Supplier invoices (vouchers)
12. Three-way match and match exceptions
13. Payments and payment runs
14. Payables aging, accruals and statements

**Part 3: Inventory and supply**

15. Inventory, par levels and doctor carts
16. Auto-replenishment
17. Sample data for the pandemic years

**Part 4: Analytics**

18. Postgres and sixteen business questions
19. Spend analytics
20. Delays, backlogs and the procurement pipeline
21. Supplier and item networks in Neo4j
22. Dashboards for buyers

**Part 5: ML for procure to pay**

23. Predicting item surges
24. Items bought together
25. Predicting late deliveries
26. Forecasting material requests by region
27. Predicting lead times
28. Forecasting expenses and budget variance
29. Duplicate invoices and invoice OCR
30. A REST API for procure to pay

**Appendix:** the same module in Julia
