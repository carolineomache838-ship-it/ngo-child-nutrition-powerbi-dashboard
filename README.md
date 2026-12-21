
NGO Community Health & Child Nutrition Dashboard

An interactive, 3-page Monitoring & Evaluation (M&E) Power BI dashboard designed to track child malnutrition screening, Mid-Upper Arm Circumference (MUAC) measurements, immunization coverage, and age-group risk trends across outreach clinics in Kangundo and Matungulu sub-counties.

Dashboard Pages & Key Insights


1. Page 1 — Executive Program Overview

• Total Children Screened: 10 community screenings across 4 outreach clinics (Kangundo Mobile Unit, Tala Outreach Clinic, Malaa Health Post, and Nguluni Community Clinic).
• Average MUAC (cm): 12.55 cm overall (12.43 cm in Kangundo vs. 12.60 cm in Matungulu).
• Nutrition Status Distribution: 30% Severe Malnutrition (3 cases flagged for immediate therapeutic intervention), 30% Moderate Risk, and 40% Healthy.
• Child Vaccination Coverage: 70% vaccinated (7 of 10 children), highlighting a 30% immunization gap for community health worker follow-up.

2. Page 2 — Clinic & Rate Analysis

• Built custom DAX percentage measures (Vaccination Rate% and Severe Malnutrition%) to compare performance across clinics of varying sizes.
• Designed an interactive Clinic Comparison Table with conditional background formatting to automatically highlight high-risk facilities (such as Nguluni Community Clinic at 50.0% Severe Malnutrition).

3. Page 3 — Clinic Patient Details (Age-Group & Drillthrough Analysis)

• Created a calculated clinical Age Group column (0–11 Months (Infants), 12–23 Months (Toddlers), and 24+ Months) using nested IF DAX logic to identify malnutrition distribution by age bracket.
• Configured interactive Drillthrough on clinic_name, allowing M&E managers to right-click any clinic on Page 2 and inspect individual child-level screening records (screening_id, child_age_months, muac_cm, nutrition_status, and vaccinated).

Tools & Technical Skills Demonstrated

• Power BI Desktop: Multi-page report architecture, executive KPI cards, stacked column/bar/donut visuals, slicers, conditional formatting, and clinic-level Drillthrough navigation.
• DAX (Data Analysis Expressions): Custom percentage measures (DIVIDE, CALCULATE, COUNT) and calculated demographic columns (IF).
• Data Modeling & SQL: Structured relational health screening dataset (NGO_health_data).

How to Explore This Project

1. Download the .pbix file from this repository and open it in Power BI Desktop to interact with the sub_county slicer and right-click any clinic on Page 2 to test Drillthrough to Page 3.
2. View dashboard_preview.png, page2_clinic_analysis.png, and page3_patient_details.png directly in this repository for full snapshots of every report page.
