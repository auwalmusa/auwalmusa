# Auwal Musa, PhD

**Research Scientist · Electrochemistry, Battery Diagnostics & Scientific Computing**

I’m a Chartered Chemist (CChem, MRSC). I design electrochemical experiments and write Python tools to investigate why battery and sensor readings change.

[Battery Diagnostics](https://github.com/auwalmusa/battery-diagnostics) · [Publications](#selected-publications) · [Data analytics](#data-analytics-projects) · [LinkedIn](https://www.linkedin.com/in/auwal-musa/)

## Battery Diagnostics

[![Did Cell 1 really fall to 0.649 V? Open the five-page field investigation.](https://raw.githubusercontent.com/auwalmusa/battery-diagnostics/main/assets/battery-diagnostics.png)](https://github.com/auwalmusa/battery-diagnostics/blob/main/docs/cell-1.pdf)

The battery management system logged **0.649 V** for Cell 1. The pack and the other seven cells implied **3.325 V**, assuming those channels were accurate and synchronised. I wrote a Python check to compare the readings across 17,281 records and proposed an independent terminal measurement to distinguish genuine undervoltage from a sensing fault.

[Read the report](https://github.com/auwalmusa/battery-diagnostics/blob/main/docs/cell-1.pdf) · [Run the analysis](https://github.com/auwalmusa/battery-diagnostics#quick-start) · [Inspect the tests](https://github.com/auwalmusa/battery-diagnostics/blob/main/tests/test_voltage.py) · [Review the proposed checks](https://github.com/auwalmusa/battery-diagnostics/blob/main/docs/investigation.md#proposed-laboratory-checks)

### In development

- **SimpleDiag** is a private research prototype for investigating battery behaviour. I’m evaluating the assumptions behind its diagnostic outputs.
- **Battery Diagnostics with PyBaMM** is a series of modelling studies. In Episode 01, I use the same cell model at two discharge currents to ask how much charge it delivers before reaching the voltage limit.

## Research software

- [Digital Battery Passport framework](https://github.com/auwalmusa/dbp-maturity-framework) · Python checks for data readiness and a JSON-LD reference schema.
- [PetroVault-QA](https://github.com/auwalmusa/petrovault-qa) · Well-log quality checks and model evaluation on previously unseen wells.
- [Freshwater monitoring](https://github.com/auwalmusa/pesticide-data-analysis) · Analysis of neonicotinoid concentrations using LC-MS records and Monte Carlo simulation.

## Selected publications

My doctoral research at UWE Bristol explored how electrode materials and fabrication affect the detection of estradiol in water.

- [Screen-printed gold and carbon composite sensors for estradiol](https://doi.org/10.3390/bios13040491) · *Biosensors*, 2023
- [Graphene-based electrodes for monitoring estradiol](https://doi.org/10.3390/chemosensors11060337) · *Chemosensors*, 2023
- [Screen-printed electrochemical sensors and biosensors for oestrogens](https://doi.org/10.1016/j.trac.2021.116254) · *TrAC Trends in Analytical Chemistry*, 2021

## Data analytics projects

I use Python, SQL and Power BI to explore public service performance and research funding. [View my data analytics portfolio](https://auwalmusa.github.io/).

- [NHS A&E performance](https://github.com/auwalmusa/nhs-ae-performance-analysis) · Which NHS trusts saw the sharpest decline in four-hour performance over winter, and which recovered fastest?
- [UKRI research funding](https://github.com/auwalmusa/ukri-research-output-dynamics) · How did applications and awards vary across research councils?
- [ODA research funding](https://github.com/auwalmusa/oda-research-funding-dashboard) · How was UK development research funding distributed across regions, funders and themes?

<details>
<summary>Analytics tools and professional development</summary>

I work with PostgreSQL, Python (pandas and scikit-learn), Power BI, Excel and KNIME. I build reproducible workflows to check data quality and communicate findings through dashboards and reports.

- **GSK DIGDATA Step Up Career Challenge, 2024** · Clinical trial data analysis and treatment response prediction.
- **Forage data science simulations, 2024** · British Airways, Boston Consulting Group, Cognizant and Commonwealth Bank.

</details>

[All repositories](https://github.com/auwalmusa?tab=repositories) · [LinkedIn](https://www.linkedin.com/in/auwal-musa/)
