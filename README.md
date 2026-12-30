# Statlab — Interactive Statistical Analysis

A browser-based statistical analysis workspace developed as part of my Statistical Software coursework with iterative AI-assisted implementation and testing. Import a tabular dataset, inspect and clean it, explore charts, fit statistical models, and perform introductory hypothesis tests. The interface also includes a guided, rule-based Egyptian Arabic data-question panel.


## Run it
Open `index.html` in a modern desktop browser. No package install, account, backend, or API key is required for the default offline workflow. Import your own CSV, TSV, TXT or XLSX file. Each column needs a unique first-row header. For a demonstration, import `examples/synthetic_sales.csv`; it contains fictional records only.

## Key features
- Spreadsheet import, missing-value handling, duplicate removal and preview
- Descriptive statistics and chart studio
- Sampling, variable comparison, statistical models and hypothesis-testing tools
- Guided questions in Egyptian Arabic, using rules rather than a general language model
- Responsive interface; chart settings can be expanded as needed

## Local verification
All four embedded JavaScript blocks passed Node syntax checks. The exact CSV parser passed sample rows, missing values, quoted fields, duplicate-header rejection and malformed-row rejection. Full browser UI execution was not repeated in this packaging environment because the headless browser executable was unavailable.

## Scope and limitations
This is an educational prototype, not a validated statistical package. The source is preserved from the latest available project HTML. It contains bundled charting and XML-parsing dependencies; the original inline notices are retained. See `THIRD_PARTY_NOTICES.md` before external redistribution. Validate outputs independently for high-stakes work. Known edge cases to address before a public production release: goodness-of-fit tests with expected categories that have zero observed count, and p-values rounded close to a decision threshold. A dataset with 250,000 rows was used in earlier performance testing; this is not a universal performance guarantee.

## Repository layout
- `index.html` — self-contained application
- `examples/synthetic_sales.csv` — fictional sample dataset
- `examples/` — fictional import example
- `THIRD_PARTY_NOTICES.md` — dependency review and release checklist
