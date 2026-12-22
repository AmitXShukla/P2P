# Writing style for Procure to Pay from Scratch

This file is for anyone who writes or edits a chapter. Readers never see it.

## Who we write for
- Developers who know basic Python (variables, functions, lists, dicts, loops).
- No accounting or supply chain background.
- Many readers speak English as a second language.
- Every chapter will later become a YouTube episode, so each chapter tells one clear story.
- Readers may or may not have read book 1 (General Ledger from Scratch). Explain GL ideas again briefly
  (one or two sentences) when you need them, and point to book 1 for the full story.

## Language
- Short sentences. One idea per sentence. Aim for 15 words or fewer.
- Common words. "use" not "utilize", "start" not "commence", "show" not "demonstrate".
- Explain every accounting, supply chain or technical word the first time it appears, in plain words,
  and put the word in **bold** once.
- No idioms or slang. No sarcasm.
- Use "we" for things we build together and "you" for the reader's actions.
- Active voice. No em-dashes (use a full stop or a comma).
- Prefer a small table or a list to a long paragraph when comparing things.

## Voice
- Write like a practitioner who knows large ERP systems (Oracle, PeopleSoft, SAP) and small ones.
  Share real-world notes in neutral words ("Many hospitals...", "In a large ERP...").
- NEVER invent personal stories or first-person experience claims ("In my experience", "I once...").
  The only first-person text in the book is the author's own story from the first edition, quoted in chapter 1.
- Keep the first edition's ideas: the "billion dollar toilet paper" question (why did essentials run out
  when we had the data and the technology?), read, write and understand the data, graphs of items,
  suppliers and locations, and prediction to prevent shortages.

## The sample company
- All examples use **Cedar Valley Health**, a made-up hospital network in California's Central Valley.
  It is NOT a real organization. Business unit CVH01, currency USD.
- Locations: FRE Cedar Valley Medical Center (Fresno, 320-bed hospital), SAC North Ridge Hospital
  (Sacramento, 180 beds), BAK Kern Family Clinic (Bakersfield), MOD Stanislaus Clinic (Modesto),
  DC1 Central Distribution Center (Fresno warehouse).
- Departments: D110 Emergency, D120 Surgery, D130 Intensive Care, D140 Inpatient Nursing,
  D150 Outpatient Clinics, D210 Pharmacy, D310 Environmental Services, D410 Supply Chain, D900 Administration.
- Chart of accounts, suppliers, items and sample data come from `erp_p2p.sample_data`. Use them;
  do not invent a different chart, supplier or item list.
- Every time a chapter generates or loads sample data, include this callout (adapt the details):

  ::: {.callout-note title="This is sample data"}
  Cedar Valley Health and its suppliers are not real. We generate these numbers with Python so they look
  like the supply data of a real hospital group: ... Real ERP data has the same shape, so everything you
  learn here works on real data too.
  :::

  Say *how* it mimics the real world.
- UNSPSC codes and titles are real (from the public code list). GTINs use the 02 internal-use prefix,
  so they never match a real product.

## Code
- Two packages: `erp_gl` (the general ledger from book 1, unchanged) and `erp_p2p` (this book).
  Every money step posts a journal entry into an `erp_gl.Ledger`.
- Code should look like it was written for a real business problem. Use real ERP names:
  `po_id`, `voucher_id`, `supplier_id`, `receipt_date`, numbers like `PO-100231`, `VCH-20451`.
- Keep each code cell short (under ~25 lines). Explain it before or after in plain words.
- Every cell must run top to bottom with `quarto render`. Use fixed random seeds.
- pandas for tables, matplotlib for charts. Label axes, add a title, money with thousands separators.
- Chart colours: use `from erp_p2p.charts import use_book_style, BLUE, TEAL, NAVY, AMBER, RED, GREY`
  and call `use_book_style()` once at the top of the chapter.
- Every figure gets `#| label: fig-...` and `#| fig-cap:`.
- Do not print huge tables. Use `.head()` or pick rows.

## Math
- LaTeX for every formula: inline `$...$`, display `$$ ... $$`.
- After every formula, explain each symbol in a short list, then show the same formula in Python.

## Diagrams
- Mermaid (```{mermaid}) for flows, entity diagrams, sequences and state diagrams.
- Start every flowchart with `%%{init: {"flowchart": {"htmlLabels": false}}}%%` on its own first line.
- No HTML tags (<b>, <br>) inside Mermaid labels.

## Chapter shape
1. Title (`# Title {#sec-chNN}`), then a short "In this chapter" list of 3-5 things the reader will learn.
2. A real-world story or problem to start (what happens at a hospital's supply chain).
3. The concept in plain words, with a diagram.
4. Math (if any) with LaTeX.
5. Code with sample data, charts.
6. A "Common mistakes" or "In the real world" callout where useful.
7. "Summary" (bullets) and "Try it yourself" (2-4 small exercises).
8. Optional "Words to remember" table (word | meaning).

Length: about 2,000 to 3,500 words of prose per chapter, plus code.
Cross references: `@sec-chNN` for chapters of this book, "book 1, chapter N" for the general ledger book.
