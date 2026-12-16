# Hospital Operations Dashboard (Power BI)
 
An interactive Power BI dashboard that analyzes about 35,000 hospital encounters from 1,049 patients (2011-2021): who is being treated, where, at what cost, and how often inpatients return.
 
![Executive Summary](screenshots/executive-summary.png)
 
> **Note:** The data is synthetic (generated with Synthea). No real patients are involved, and the findings describe this dataset, not real hospitals.
 
---
 
## Problem statement
 
Hospital administrators need one view of patient activity and cost. Without it, it is hard to see where visits and spending concentrate, which facilities are busiest, and which patients return repeatedly. This project builds a dashboard that answers:
 
1. How much care is delivered, and how has volume changed over time?
2. Which types of care drive cost?
3. Who are the patients (age, gender, location)?
4. Which hospitals see the most activity?
5. How common are 30-day inpatient readmissions?
 
## Dataset
 
- **Source:** [Synthea](https://synthea.mitre.org/downloads) synthetic patient data (Massachusetts, 1,000-patient CSV sample). The dataset is **not included in this repository**; it is free to download from the link above.
- **Contents:** 18 linked CSV files. 7 were used in the model; the rest (claims, observations, imaging, and others) were left out to keep the report fast.
- **Scope after filtering to 2011 onward:** 34,640 encounters, 1,049 patients, 1,127 organizations, 5,056 providers, 10 payers.
 
| Table | Rows used | Role |
|---|---|---|
| encounters | 34,640 | Fact table (one row per visit or stay) |
| patients | 1,163 | Dimension |
| organizations | 1,127 | Dimension |
| providers | 5,056 | Dimension |
| payers | 10 | Dimension |
| conditions | 17,932 | Secondary table (linked by encounter); in the model for further analysis |
| procedures | 70,251 | Secondary table (linked by encounter); in the model for further analysis |
| Date | 2011-2021 | Calendar table built in DAX |
 
### Key terms
 
- **Encounter:** any patient interaction with the healthcare system. Encounter classes are wellness, ambulatory, outpatient, urgent care, emergency, and inpatient.
- **Inpatient:** the patient is admitted to the hospital. Other classes are treated and sent home.
- **Length of stay (LOS):** time between an encounter's start and stop.
- **Claim cost / payer coverage / out-of-pocket:** total bill, the share paid by the insurer, and the remainder paid by the patient.
- **30-day readmission:** an inpatient admission that starts within 30 days of the same patient's previous inpatient discharge.
 
## Data model
 
A star schema with `encounters` as the fact table.
 
![Data model](screenshots/data-model.png)
 
| From (one) | To (many) |
|---|---|
| Patients[Patient ID] | Encounters[Patient ID] |
| Organizations[Organization ID] | Encounters[Organization ID] |
| Providers[Provider ID] | Encounters[Provider ID] |
| Payers[Payer ID] | Encounters[Payer ID] |
| Date[Date] | Encounters[Encounter Date] |
| Encounters[Encounter ID] | Conditions[Encounter ID] |
| Encounters[Encounter ID] | Procedures[Encounter ID] |
 
All relationships are one-to-many with single-direction filters. The patient column was dropped from Conditions and Procedures so each reaches Patients through Encounters only, which avoids ambiguous filter paths.
 
## Data preparation (Power Query)
 
- Removed identifiers: SSN, driver's license, passport, address, coordinates, and name parts.
- Set data types; converted timestamps (removed the time zone suffix) and filtered all event tables to **2011 onward**.
- Created `Age`, `Age Group`, `Is Deceased`, `Length of Stay (Days)`, `Patient Out-of-Pocket`, and `Condition Type`.
- Cleaned text: proper-cased organization names and cities, removed trailing dashes and extra spaces, stripped digits from patient and provider names, and relabeled Race, Ethnicity, and Marital Status.
- **Data quality checks:** 0 duplicate records, 0 negative costs, and 0 stop times before start times. Blank values were labeled instead of deleted ("Not recorded", "Ongoing", "Unknown"), since they carry meaning (for example, a blank death date means the patient is alive).
 
## DAX highlights
 
```DAX
Total Encounters = COUNTROWS(encounters)
 
Avg Cost per Encounter = DIVIDE([Total Claim Cost], [Total Encounters])
 
Avg Length of Stay (Inpatient) =
CALCULATE(
    AVERAGE(encounters[Length of Stay (Days)]),
    encounters[Encounter Class] = "Inpatient"
)
 
Patients Readmitted =
CALCULATE(DISTINCTCOUNT(encounters[Patient ID]), encounters[Is 30-Day Readmission] = 1)
```
 
Readmissions use three calculated columns on `encounters`: the previous inpatient discharge for the same patient, the days since that discharge, and a 1/0 flag when the gap is 0 to 30 days.
 
## Dashboard
 
A single-page **Executive Summary** that gives the full picture at a glance:
 
- **KPI cards:** Total Patients, Avg Cost per Encounter, Total Claim Cost, Total Encounters, Avg Length of Stay (Inpatient), and Patients Readmitted
- **Encounters by Year:** volume trend, 2011-2021
- **Top 5 Organizations by Encounters:** where activity is concentrated
- **Gender Distribution:** patient split by gender
- **Patients by Age Group:** 0-17, 18-34, 35-49, 50-64, 65+
- **Claim Cost by Encounter Class:** which types of care drive spending
- **Inpatient Patients Readmitted within 30 Days:** readmitted vs. not readmitted patients
- **Slicers:** Year, Gender, Encounter Class
 
## Key insights
 
- **Ambulatory care drives cost.** It is about 38% of encounters but about **60% of total claim cost** ($101.6M of $169.6M).
- **Inpatient care is rare.** 943 encounters (2.7%) and about 4% of cost, with an average stay of **1.69 days**.
- **A small share of patients are readmitted.** 18 of 178 inpatient patients (**10.1%**) were readmitted within 30 days, and most readmission events come from a small group of repeat patients.
- **Activity is spread across many facilities.** The top 5 organizations account for only about 13% of encounters.
- **Patients are 54% female and 46% male,** with the largest age group at 18-34 (241 patients).
 
## Limitations
 
- The data is **synthetic**, so results should not be read as real-world clinical or business conclusions.
- Spikes in encounters in 2014 and 2021 come from how the data was generated, not real events.
- **Age Group** is fixed per patient (as of death or the end of the data), not the age at each visit.
- Readmission figures are descriptive, depend on the 30-day definition, and do not explain why patients returned.
- Organization names are not unique (143 repeats), so relationships use IDs.
 
## How to open this project
 
1. Download `Hospital_Operations_Dashboard.pbix` from this repository and open it in **Power BI Desktop**.
2. The report contains the imported data, so you can explore every chart and slicer **without downloading the source files**.
3. To refresh the data or inspect the Power Query steps, download the 1,000-patient **CSV** sample from [synthea.mitre.org/downloads](https://synthea.mitre.org/downloads), unzip it anywhere, and update the file locations in **Home > Transform data > Data source settings**. Then click **Refresh**.
 
The source CSV files are not stored here (some are very large, for example `claims_transactions.csv` at about 310 MB).
 
## Repository structure
 
```
├── Hospital_Operations_Dashboard.pbix
├── README.md
└── screenshots/
    ├── executive-summary.png
    └── data-model.png
```
 
## Possible next steps
 
- Add a patient demographics page (county, race, average cost by age group).
- Add a cost and utilization page using the payers, conditions, and procedures tables already in the model (encounters by payer, top diagnosed disorders).
- Add a drill-through page listing the patients with repeated inpatient stays.
 
## Tools
 
Power BI Desktop, Power Query (M), DAX, Synthea synthetic data.
 
## Author
 
**Tanusri Bokka**
LinkedIn: [https://www.linkedin.com/in/tanusri-bokka-777624250/] | GitHub: [(https://github.com/tanusribokka2004-code)]
 
