# Trends-in-Chronic-Disease-Management-Visits-Medications-Procedures-and-Demographics
This repository contains materials for the project "Trends in Chronic Disease Management: Visits, Medications, Procedures, and Demographics", which investigates patterns in chronic disease care focusing on hypertension and asthma management. Using database design and comprehensive data analysis, the project identifies key trends in medication prescriptions, patient demographics, and healthcare utilization patterns.
This study investigates chronic disease management patterns through analysis of patient visits, prescriptions, procedures, and demographic factors in healthcare delivery.

## Project Overview

- **Objective**: Design a specialized database for chronic condition follow-up patterns and analyze prescription trends, demographic factors, and healthcare utilization for hypertension and asthma patients.
- **Data Source**: OpenEMR database - electronic health record system containing patient data, encounters, prescriptions, procedures, and facility information.
- **Database Tables**: 5 primary tables (patient_data, form_encounter, prescriptions, procedure_order, facility) with comprehensive patient care information.
- **Focus Conditions**: Hypertension and asthma as primary chronic diseases for analysis.
- **Approach**:
  - Database design with Entity Relationship Diagram (ERD) development
  - Comprehensive data cleaning and preprocessing pipeline
  - SQL queries for demographic and clinical pattern analysis
  - Visualization of medication trends and patient visit patterns
  - Geographic and facility utilization analysis

## Key Findings

- **Demographic Patterns**
  - 61.1% of chronic disease patients were female vs. 38.9% male
  - All patients were above 30 years of age
  - Hypertension most common in 30-60 age group; asthma predominantly affects patients over 60

- **Clinical Encounter Analysis**
  - Hypertension follow-ups constituted the majority of chronic disease encounters
  - Asthma follow-ups were second most frequent
  - Emergency asthma visits were minimal, suggesting stable chronic care management

- **Medication Prescription Patterns**
  - Lisinopril was most prescribed medication for both hypertension and asthma
  - Hypertension: Amlodipine and Hydrochlorothiazide frequently prescribed
  - Asthma: Naproxen and Fluticasone commonly used alongside Lisinopril

## Files in the Repository

- **chronic-disease-analysis.ipynb**: Jupyter Notebook containing complete database analysis pipeline including SQL queries and data visualization
- **chronic-disease-presentation.pptx**: Slide deck summarizing key findings, database design, and healthcare insights

## Methodology

- **Database Design and Development**
  - ERD Development: Created tailored Entity Relationship Diagram linking patient data, prescriptions, encounters, procedures, and facilities
  - Schema Implementation: Designed specialized database focused on chronic condition follow-up patterns
  - Primary/Foreign Key Relationships: Established data integrity through proper key constraints
  - Table Optimization: Structured tables for efficient querying and analysis

- **Data Preprocessing Pipeline**
  - Missing Data Assessment: Identified and removed columns with complete null values (ethnoracial, encounter, state)
  - Column Standardization: Renamed columns for consistency (id → patient_id, pid → patient_id, etc.)
  - Data Quality Control: Performed comprehensive null value checks across all tables
  - CSV Export/Import: Seamless data transfer between database and analysis environment

- **Statistical Analysis Framework**
  - Demographic Analysis: SQL queries grouping patient records by sex, age, and city
  - Condition Distribution: Joined tables to analyze hypertension and asthma distribution by demographics
  - Encounter Frequency: Analyzed follow-up visit patterns for chronic disease management
  - Prescription Pattern Analysis: Grouped medication data to identify most commonly prescribed drugs

- **Visualization and Reporting**
  - Sex Distribution Charts: Gender breakdown across hypertension and asthma patients
  - Age Group Analysis: Distribution patterns across chronic conditions
  - Medication Trends: Prescription frequency analysis for target conditions
  - Geographic Mapping: City-wise chronic disease visit analysis
  - Facility Utilization: Healthcare facility visit pattern analysis

- **Key Analysis Areas**
  - Medication Assessment: Prescription patterns for hypertension and asthma conditions
  - Follow-up Care Analysis: Frequency of chronic condition follow-up visits
  - Demographic Assessment: Age, gender, and geographic trends in chronic diseases
  - Procedural Order Analysis: Frequency of procedure orders for chronic disease patients
  - Facility Utilization: Healthcare facility usage patterns for chronic care

  - **Database Schema Results**

| Table           | Primary Key         | Foreign Keys                | Purpose                               |
|-----------------|---------------------|-----------------------------|---------------------------------------|
| patient_data    | patient_id          | None                        | Demographics and patient information  |
| form_encounter  | encounter_id        | patient_id, facility_id     | Patient visit records                 |
| prescriptions   | prescription_id     | patient_id                  | Medication prescriptions              |
| procedure_order | procedure_order_id  | patient_id, encounter_id    | Medical procedures                    |
| facility        | facility_id         | None                        | Healthcare facility information       |

## Clinical Applications

- **Medication Optimization**: Identified most effective drug protocols for hypertension and asthma management
- **Resource Allocation**: Geographic analysis informs targeted healthcare resource distribution
- **Care Coordination**: Facility utilization patterns guide chronic disease care delivery improvements
- **Population Health**: Demographic insights support targeted prevention and screening programs
- **Quality Improvement**: Encounter patterns inform chronic disease management protocols

## Geographic and Facility Insights

- **City Distribution**: Most cities had patients with hypertension only
- **Specialized Locations**: Winchendon, Charlton, and Dudley had exclusively asthma patients
- **Mixed Populations**: Few cities had both conditions, with hypertension remaining more prevalent
- **Facility Pattern**: All chronic condition patients recorded under Obstetrics and Gynecology unit (potential data classification issue)

## Limitations and Challenges

- **Limited Data Availability**: Small dataset size after cleaning reduced analysis scope and reliability
- **High Null Values**: Multiple columns contained only null values, requiring removal of entire rows/columns
- **Technical Issues**: Python/Jupyter Notebook errors required restarting analysis process
- **Data Inconsistencies**: Discrepancies between database schema documentation and actual content
- **Scope Reduction**: Removal of crucial columns compromised some original project objectives

## Contributors

- **Sri Jahnavi Adusumilli**
- **Yasaswi Pasam**

## Contact

For questions or suggestions, please contact:  
Sri Jahnavi Adusumilli - [srijadus@iu.edu](mailto:srijadus@iu.edu)
