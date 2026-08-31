# Job Market Benchmark — Junior Data Analyst

> Turning a subjective career decision into an objective, data-driven analysis.

A Power BI portfolio project that compares the skill profile of real junior data analyst candidates against the requirements of real job postings — and positions my own profile inside that distribution.

**Last update:** August 2026
**Author:** Ana Ferreira Barbosa

---

## The Question

> "How do I really stand relative to the junior data analyst job market?"

This project started as a career-transition question (from e-commerce operations into data analysis) and became a full benchmarking study: instead of guessing whether my profile was competitive, I measured it against real market data.

## What the dashboard does

- Consolidates skill data from real candidate resumes into standardized categories, so profiles with different terminology can be fairly compared
- Compares those categories against the requirements listed in real junior data analyst job postings
- Places my own self-assessed profile inside both distributions, using the exact same categorization criteria applied to everyone else
- **Key finding:** the market average sits at ~3.1 technical skill categories mastered per candidate — my profile reaches 16

## Data Sources

| Source | Description |
|---|---|
| [Kaggle — Resume Dataset (Structured)](https://www.kaggle.com/datasets/suriyaganesh/resume-dataset-structured) | Real candidate resumes, used as the market comparison group |
| LinkedIn / job platforms | Manually collected real junior data analyst job postings, used as the market requirement benchmark |
| Self-assessment | My own profile, categorized with the same criteria applied to the resumes, for an apples-to-apples comparison |

> ⚠️ The raw Kaggle dataset is **not redistributed** in this repository — only the aggregated/transformed data lives inside the `.pbix` file. Check the [dataset's Kaggle license](https://www.kaggle.com/datasets/suriyaganesh/resume-dataset-structured) before reusing the source data elsewhere.

## Data Model

Built as a **Star Schema**, with unstructured data consolidation (852 raw skill columns from resumes reduced to standardized skill categories) and DAX-driven competitiveness indicators.

**Tables:**
- `d_candidatos` — candidate dimension
- `f_experiencias` — candidate work-experience fact table
- `f_educacao` — candidate education fact table
- `f_competencias_comigo` — candidate skills fact table, including my own profile for direct comparison
- `dispersao_competencias_comigo` — supporting table for the scatter-plot distribution
- `Tabela_Densidade_Skills` — skill density/frequency table
- `Habilidades_Requeridas_Vagas` — skills required, extracted from real job postings
- `Minhas_Habilidades` — my own skills, with required level vs. current level, and % adherence to job requirements
- `_Medidas` — dedicated table holding all DAX measures (e.g. `Total_Categorias_Limpas`, `% Aderência Vagas`)

## Report Pages

1. **Help & Guidelines** — objective, data sources, business definitions, and how to navigate the report (read this first)
2. **Overview** — headline KPIs and the ranking of most common skills among competing resumes
3. **Distribution** — scatter plot positioning every candidate (including me) by number of skill categories mastered vs. education level
4. **Competencies** — market vs. my profile, side by side
5. **My skills x Jobs** — direct comparison between real job requirements and my own skill profile, filterable by company

## Tech Stack

- **Power BI Desktop** — data modeling, report design
- **Power Query (M)** — data cleaning and the 852-column → skill-category consolidation
- **DAX** — competitiveness measures and KPIs
- **Star Schema** modeling

## How to open this project

Power BI Desktop is **Windows-only**. If you're on Mac/Linux or just want a quick look without installing anything, see the note at the end of this section.

1. Install **Power BI Desktop** (free) from the official Microsoft page:
   👉 https://www.microsoft.com/en-us/power-platform/products/power-bi/downloads
2. Clone or download this repository
3. Open `Benchmark_Analista_Dados_Junior_v1.pbix` with Power BI Desktop
4. All data is already embedded in the file — no external connection or refresh is needed to browse the report
5. Use the page tabs at the bottom to navigate between **Help & Guidelines → Overview → Distribution → Competencies → My skills x Jobs**

> 💡 **No Windows machine?** The easiest fix is to publish this report to the **Power BI Service** (Power BI Desktop → *Publish*) and drop the shareable link at the top of this README — anyone can then view it from a browser, no install required. I'd recommend doing this before sharing the repo with recruiters.

## Screenshots

### Overview
The market benchmark dashboard analyzing 115 candidates across 10 companies, with 509 unique skills identified.

![Market Benchmark - Overview](overview.jpg)

### Jobs vs. My Skills
Direct comparison of job requirements vs. your skill profile, showing 50% match rate across analyzed positions.

![Job Openings vs. My Skills Analysis](jobs_x_me.jpg)

### Distribution
Scatter plot positioning candidates by technical skills mastered and education level to identify market positioning.

![Distribution of Candidates by Skills and Education](distribution.jpg)

### Competencies
Side-by-side comparison of market competency distribution vs. personal profile across skill categories.

![Distribution of Competencies - Market vs. Profile](competencies.jpg)

### Help & Guidelines
Dashboard documentation, navigation guide, data sources, and business definitions.

![Help and Guidelines](help_and_guidelines.jpg)


## Author

**Ana Ferreira Barbosa**
Data modeling, DAX, Power Query transformations, and visual design all developed by me.
🔗 [LinkedIn](https://www.linkedin.com/in/ana-ferreira-barbosa)

## License

This project is licensed under **CC BY-NC-ND 4.0** (Attribution-NonCommercial-NoDerivatives). You're welcome to view and share it with credit — just not to copy, adapt, or reuse it commercially. See [`LICENSE`](./LICENSE) for full terms.

> The Kaggle resume dataset used as a data source has its own, separate license and is not covered by this repository's license.
