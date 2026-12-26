# Erfan Karimi

**Empirical Management Researcher | MSc Business Administration (110/110), University of Rome "Tor Vergata"**

I study how firms evaluate, govern, and capture operational value from generative AI, unstructured customer text, and cost-sensitive decision models. My work sits at the intersection of reverse logistics, quantitative marketing, and information systems.

---

### Research Interests

- **Applied Generative AI & Information Systems:** Zero-shot LLM evaluation, human-in-the-loop (HITL) risk routing, and SME AI adoption.
- **Reverse Logistics & Circular Operations:** Pre-arrival product return disposition, asymmetric error costs, and circular value recovery.
- **Quantitative Marketing & Decision Analytics:** Voice-of-Customer (VoC) text mining, CRM outcomes, and discrete-choice modeling.

---

### Featured Replication Package

[![Replication & Statistical Tests](https://github.com/karimi-erfan/ecommerce-return-disposition-genai/actions/workflows/ci.yml/badge.svg)](https://github.com/karimi-erfan/ecommerce-return-disposition-genai/actions/workflows/ci.yml)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/karimi-erfan/ecommerce-return-disposition-genai/blob/main/notebooks/01_thesis_replication_walkthrough.ipynb)
**[`ecommerce-return-disposition-genai`](https://github.com/karimi-erfan/ecommerce-return-disposition-genai)** · *MSc Thesis (Tor Vergata, 2026 · Supervisor: Prof. Corrado Cerruti)*

Benchmarked stateless zero-shot LLM classification (OpenAI GPT-6 Luna) against blind two-coder human annotation and a rule-based keyword baseline on 23,486 e-commerce apparel reviews (360 annotated into `Resellable`, `Minor Damage`, and `Severe Damage`).

| Metric (N = 340 Main Set) | Zero-Shot GenAI | Human Inter-Coder | Legacy Keyword NLP |
| :--- | :---: | :---: | :---: |
| **Cohen's κ (95% Bootstrap CI)** | **0.79** `[0.69, 0.88]` | **0.69** `[0.58, 0.79]` | **0.48** `[0.32, 0.62]` |
| **Missed-Damage Errors** *(n = 36)* | **0 / 36 (0.0%)** | — | **18 / 36 (50.0%)** |
| **Avoidable Repeat-Return Floor** | **$0.00** | — | **$238.50** *(≥ $13.25/item)* |

*Key tests:* McNemar χ² = 5.63 (p = 0.018); Fisher's exact p = 4.38 × 10⁻⁷; exact paired binomial p = 7.63 × 10⁻⁶. Includes verbatim prompt, pre-compiled Appendix D baseline (variants A–E), retry-enabled CLI, deterministic SVG charts, pure-Python & NumPy/SciPy parity tests, and CI verification.

---

### Academic Background

- **MSc in Business Administration (Management)**, *University of Rome "Tor Vergata"*, School of Economics (`2023 – Oct 2026`)
  - Final Grade: **110/110** (Weighted GPA: `28.21/30`; 100% English-taught and defended).
  - Key Courses: *Business Analytics* (`30L`, SAS lab credit), *Entrepreneurial Finance* (`30L`), *Economic Choice Modelling* (`30`), *Regulation & Competition Policies* (`30`), *International Marketing* (`30`), *Organisational Dynamics* (`30`), *Marketing Analytics* (`29`), *ERP with SAP S/4HANA* (`Pass`).
- **BSc in Business Administration (State-Funded)**, *University of Tehran*, Faculty of Management (`2018 – Aug 2022`)
  - GPA: **17.62/20** (Final 6 semesters: `18.85 – 19.00/20`; Top 3% of 570,103 candidates in the National Entrance Exam).
  - Teaching Assistant (Exercise Sessions, `2020 – 2022`): *Management Information Systems* (`20/20`) and *Operations Research* (`19/20`).
  - Selected graduate & industry projects are documented at [karimi-erfan.github.io/projects](https://karimi-erfan.github.io/projects/).

---

### Methods & Tools

- **Statistical Methods:** OLS regression, Logit/Probit, ANOVA, PCA, clustering and forecasting; non-parametric testing (McNemar, Fisher's exact, exact paired binomial, Clopper–Pearson CIs), inter-rater reliability (Cohen's κ, percentile bootstrap), cost-sensitive modeling, discrete-choice analysis.
- **Technical Stack:** Python (empirical pipelines, web scraping, data cleaning/enrichment, statistical testing, LLM APIs), SAS, STATA & R (applied lab & coursework), SAP S/4HANA (ERPsim) & BPMN process modeling, Typst / LaTeX, Git & GitHub Actions.

---

### Contact

- **Website:** [karimi-erfan.github.io](https://karimi-erfan.github.io)
- **Email:** [erfank13777@gmail.com](mailto:erfank13777@gmail.com)
- **ORCID:** [0009-0009-6802-087X](https://orcid.org/0009-0009-6802-087X)
- **Location:** Rome, Italy
