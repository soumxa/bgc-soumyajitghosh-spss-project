#  Prediction Using IBM SPSS Modeler

## Overview
This project focuses on cleaning and enriching a hotel customer dataset using IBM SPSS Modeler. It involves identifying data quality issues, transforming existing attributes, and creating new variables to improve the dataset's usability for further analysis and predictive modelling.

## Problem Statement
Raw datasets often contain duplicate records, invalid values, inconsistent field names, and incomplete information. These issues can affect the accuracy and reliability of further analysis.

This project addresses these challenges by applying data cleaning and enrichment techniques to the Four Seasons Hotel customer dataset.

## Objective
To clean and enrich the hotel customer dataset by:
- Improving data consistency and accuracy.
- Identifying and handling invalid values.
- Detecting duplicate records.
- Validating customer email information.
- Creating new attributes for customer and revenue analysis.

## Dataset
**Source:** [ChatGPT – Four Seasons Hotel Customer Data]

**Key Attributes:**
- Customer Information: Customer ID, Name, Age, Email.
- Booking Information: Check-in Date, Checkout Date.
- Revenue Information: Room Revenue, Other Revenue.

## Tools and Technologies
- IBM SPSS Modeler – Data cleaning and enrichment. 
- CSV – Input dataset.
- Derive Node – Creating new attributes.
- Filter Node – Renaming fields.
- Distinct Node – Duplicate detection.
- Filler Node – Handling invalid values.	

## Methodology
1. **Data Import:** Imported the Four Seasons Hotel dataset using the Var File node.
2. **Feature Creation:** Created a new attribute called Total Stay.
3. **Field Renaming:** Renamed selected columns using the Filter node.  
4. **E-mail Validation:** Created an E-mail_ok field to check email addresses.
5. **Revenue Calculation:** Calculated total customer spending using Total Spent.
6. **Stay Status:** Identified records with missing checkout dates.
7. **Duplicate Detection:** Used the Distinct node to identify duplicate records.
8. **Age Cleaning:** Replaced invalid age values with undefined values using the Filler node.
9. **Year Extraction:** Extracted the check-in year into a new attribute.

## Results
- Successfully processed 600 hotel customer records.
- Improved dataset structure and field readability.
- Identified invalid age values and handled them.
- Checked for duplicate records; no completely identical records were found.
- Enriched the dataset for further analysis.

## Conclusion
The project successfully demonstrates data cleaning and enrichment using IBM SPSS Modeler. The resulting dataset is more structured and suitable for further analysis, customer segmentation, revenue analysis, and predictive modelling.

![IBM SPSS Modeler Stream Preview](asset/stream preview.png)

### IBM SPSS Modeler Stream Preview

The workflow illustrates the different data preparation and enrichment operations performed on the Four Seasons Hotel dataset, including data import, field transformation, validation, duplicate detection, and feature creation.


## Future Work
- Perform customer segmentation.
- Integrate results into a real-time churn prediction dashboard.
- Analyse hotel revenue and customer spending patterns.
- Identify booking trends.
- Apply predictive modelling techniques.
- Develop visual dashboards for business insights.

## Project Structure
```
bgc-soumyajitghosh-spss-project/
│
├── Assets/
│   └── Stream Preview.png             # Stream Preview
├── Data Enrichment and Cleaning.pdf   # Detailed Workflow and Results
├── Problem Statement.pdf              # Problem Background
├── Dataset.csv                        # Input Dataset (from ChatGPT)
├── Stream.str                         # IBM SPSS Modeler Stream
└── Readme.md                          # Project Documentation
```

## Author
**Soumyajit Ghosh**  
*Bhawanipur Global Campus (Formerly NSHM Kolkata)*  
