# Measuring wellbeing: Macroeconomics group project

This repository is for IE University's Macroeconomics group project on **how to measure wellbeing**. We will use real country data to examine what GDP and its components show about material wellbeing, compare this with the Human Development Index (HDI), and consider how alternative health and education measures change country rankings. Our final policy recommendation should follow from our own results.

**Project website:** [CORE Econ — Empirical Project 4: Measuring wellbeing](https://books.core-econ.org/doing-economics/book/text/04-01.html). The [Python walkthrough](https://books.core-econ.org/doing-economics/book/text/04-06.html) explains the code used as a starting point here.

## What we need to produce

1. A completed Python notebook with our data work, answers, figures, interpretation, and a policy recommendation supported by the findings.
2. A **15-minute, in-person group presentation**. Every member presents, and the group must teach the class how to do the assignment, including the method behind the results.

The course brief says to submit the data-work file through BBUltra before Session 26. The notebook counts for 30% of the project grade and the presentation for 70%. Check BBUltra for the actual submission date and any instructor updates.

## What's in the repository

- `notebooks/empirical_project_4.ipynb` — CORE Econ Python walkthrough. It demonstrates data preparation, GDP-component charts, HDI calculation, and an alternative HDI. It is **starter code**, not our finished group analysis.
- `data/Download-GDPconstant-USD-countries.xlsx` — UN GDP data currently available in the repo.
- `requirements.txt` — Python packages for the notebook.

## Set up and run

Use Python 3.13. From the repository's top-level folder, create a virtual environment and install the packages:

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**macOS or Linux**

```bash
python3 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
```

Open `notebooks/empirical_project_4.ipynb` in VS Code and select the Python interpreter inside `.venv` as the notebook kernel. If VS Code asks for its Python or Jupyter extension, install it there. Open the repository's top-level folder in VS Code because the notebook uses paths such as `data/...` relative to that folder. Each teammate creates their own `.venv`; it is ignored by Git.

## Before the notebook can run from start to finish

The notebook was copied from the walkthrough and still expects three data files. At present, only the GDP workbook is here, under a **different filename**:

| Notebook expects | Current status |
| --- | --- |
| `data/Download-GDPconstant-USD-all.xlsx` | `data/Download-GDPconstant-USD-countries.xlsx` exists; update the notebook path to match it. The workbook also uses `CountryID` and `Country` where the notebook expects `Area/CountryID` and `Area/Country`, so those column references need updating too. |
| `data/2020_Statistical_Annex_Table_1.xlsx` | Missing; download the HDI statistical annex used by the walkthrough. |
| `data/world_bank_data.csv` | Missing; download the chosen World Development Indicators for the alternative HDI. |

The notebook uses **2018 HDI data** and example countries and indicators, while the current CORE Python page shows a newer HDI example. Before treating its results as ours, agree on the data year, countries, and alternative indicators; check missing values and whether the source files have changed. For the GDP completeness table, count non-missing data values, not year labels: in the workbook currently here, 179 of 220 countries/areas have data for all 55 years. Then answer the exercise questions in our own words and make the policy conclusion reflect the evidence. The notebook has not yet been run successfully with this repo's current data files.
