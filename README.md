ADaM Dataset Creation Project 
(Hypertension Study — Training Purpose)




OVERVIEW:
This project demonstrates the creation of ADaM (Analysis Data Model) datasets for a training-based clinical study in the hypertension therapeutic area.
The objective was to convert SDTM data into analysis-ready datasets using SAS and CDISC ADaM standards.
(The study drug name, dose levels, and protocol information are masked to maintain confidentiality)

PROJECT OBJECTIVES:
o	Understand Adam Rules, Dataset Structure, And Metadata Requirements
o	Convert SDTM Datasets Into Analysis-Ready Adam Datasets
o	Derive Key Variables Required For Clinical Analysis
o	Handle Baseline Logic, Visit Rules, And Treatment Flags
o	Ensure Traceability From SDTM → Adam

ADAM DATASETS CREATED:
o	ADSL – Subject-Level Analysis Dataset
o	ADAE – Adverse Events
o	ADCM – Concomitant Medications
o	ADVS – Vital Signs
o	ADDV – Device Use
o	ADEG – ECG Measurements
MY ROLE:
•	Performed SDTM-to-adam mapping
•	Applied Adam IG structures (BDS & ADSL)
•	Created derivation rules for baseline and change-from-baseline
•	Implemented treatment-emergent logic
•	Created population flags
•	Ensured variable naming conventions and labels matched Adam standards
•	Documented assumptions and derivations clearly

TOOLS & TECHNOLOGIES:
•	SAS base-programming (V. 9.4).
•	Cdisc Adam Implementation Guide (adam ig).
•	Sdtm datasets as inputs..
•	Excel for specifications

DATASET-WISE SUMMARY:
1.	ADSL — Subject-Level Analysis Dataset
Work Done:
•	Created one record per subject
•	Mapped key variables from DM, EX, SV, DS
•	Derived population flags:
o	ITTFL (Intent-to-Treat Flag)
o	SAFFL (Safety Flag)
o	EFFFL (Efficacy Flag)
•	Treatment start and end dates
•	Age, age group, sex, race, BMI
       Challenges:
•	Handling incomplete dates
•	Choosing rules for population flags
•	Aligning treatment dates with exposure records
Solutions:
•	Applied date imputation rules (YYYY-MM-01 etc.)
•	Used logical conditions to define flags
•	Ensured consistency using PROC SORT + BY merges

2.	ADAE — Adverse Events Dataset
Work Done:
•	Mapped events from SDTM AE
•	Standardised severity, causality, and seriousness
•	Applied TEAE (Treatment-Emergent AE) logic:
o	AE start date ≥ treatment start date
Challenges:
•	Missing AE start/stop dates
•	Overlaps with the exposure period
Solutions:
•	Used ADSL TRTSDT & TRTEDT as reference
•	Created standard deviation conditions

3.	ADCM — Concomitant Medications
Work Done:
•	Mapped CM terms and coded variables
•	Derived categories
•	Merged treatment period to identify on-treatment medications
4.	ADVS — Vital Signs
Work Done:
•	Mapped VS parameters (SBP, DBP, HR)
•	Created baseline values
•	Derived:
o	CHG (change from baseline)
o	PCHG (percent change)
Challenges:
•	Identifying the correct baseline record
•	Handling multiple visits on the same day
Solutions:
•	Applied VISITNUM rules
•	Used FIRST. logic in SAS for baseline picking

5.	ADDV — Device Use
Work Done:
•	Mapped device usage data
•	Derived duration variables

6.	ADEG — ECG Dataset
Work Done:
•	Mapped ECG measurements
•	Derived abnormality indicators
•	Created visit-level structure


GENERAL DERIVATIONS & LOGIC USED
1.	Baseline Derivation
•	First non-missing measurement before treatment start
•	SAS FIRST. technique + sorting by date
Change-from-Baseline (CHG)
CHG = AVAL – BASE

2.	Percent Change-from-Baseline (PCHG)

PCHG = (AVAL - BASE) / BASE * 100

3.	Treatment-Emergent Flag

If AE start date >= treatment start date then TEAE = 'Y';
else TEAE = 'N';
4.	Date Imputations
•	Used partial date handling
•	Used the minimum logical date when the day/month is missing

5.	Visit Windowing
•	Used VISITNUM to assign planned visits

KEY SKILLS DEMONSTRATED
•	Adam dataset creation using SAS
•	Derivations for baseline, change, flags
•	SDTM → adam mapping
•	Understanding clinical analysis requirements
•	Working with BDS structure
•	Applying adam metadata and naming conventions
•	Handling real-world issues like missing dates
WHAT I LEARNED
•	How Adam datasets support statistical analysis
•	How to use SAS for merging, sorting, and transposing
•	How to handle missing or partial dates
•	How to build traceability from SDTM to Adam
•	How clinical datasets are structured in real studies












