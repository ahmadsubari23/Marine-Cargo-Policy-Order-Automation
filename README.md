# Marine Cargo Policy Order Process Automation Using Microsoft Excel

> Business Process Automation for Marine Cargo Insurance

---

# Project Summary

This project was developed in 2016 during my employment at **PT Asuransi Central Asia (ACA)** as part of the **Innovation Fiesta Contest (InFi Contest) 2016**.

The project automates the preparation of Marine Cargo Policy Orders using Microsoft Excel logical functions.

Instead of processing shipment data manually, the developed system automatically groups shipment records, calculates the Sum Insured, calculates premiums, and generates policy item numbers before the data are entered into the company's insurance administration system (AS400).

---

# Business Background

Marine Open Policy (MOP) customers generated a large number of shipment orders every month.

Each shipment had to be manually processed before issuing the insurance policy.

On average,

- 1,776 shipment records
- approximately 4 working days were required
- processing required high concentration and accuracy.

---

# Business Problem

The manual process involved:

- Grouping shipment records
- Calculating Sum Insured
- Calculating Premium
- Assigning Item Numbers
- Preparing data before entering into AS400

This process was repetitive, slow, and prone to human error.

---

# Proposed Solution

The solution was developed using Microsoft Excel logical functions.

Instead of manually processing every shipment, the system automatically performs:

- Shipment grouping
- Sum Insured calculation
- Premium calculation
- Item Number generation

The processed data are then ready to be entered into the AS400 Insurance Policy Administration System.

---

# Input Variables

The automation uses the following shipment information:

| Input | Description |
|--------|-------------|
| Origin | Shipment Origin |
| Destination | Shipment Destination |
| Vehicle | Transport Vehicle |
| Shipment Value | Cargo Value |

![Raw Shipment Data](raw-data.png)

---

# Automation Logic

The system groups shipment records when they have:

- Same Origin
- Same Destination
- Same Vehicle

Excel logical functions are then used to:

- Generate grouping
- Calculate Sum Insured
- Calculate Premium
- Generate Item Numbers

![Order Processing](order-processing.png)

---

# Outputs

The system automatically generates:

- Policy Item Number
- Sum Insured 
- Premium

The output is ready for entry into the AS400 system.

![System Output](output.png)

---

# Workflow

```text
Shipment Orders

↓

Excel Automation

↓

Automatic Grouping

↓

Automatic Sum Insured

↓

Automatic Premium

↓

Automatic Item Number

↓

Prepare Policy Transaction Data

↓

AS400

↓

Marine Cargo Policy
```

---

# About AS400

AS400 was the Insurance Policy Administration System used by PT Asuransi Central Asia (ACA).

This project automated the preparation and validation of policy transaction data before it was entered into AS400.

The system did not replace AS400 but significantly reduced manual preparation work.

---

# Business Impact

| Indicator | Result |
|-----------|--------|
| Average Shipment Records | 1,776 / Month |
| Manual Processing Time | 15.26 Hours |
| Excel Processing Time | 1.95 Hours |
| Manual Productivity | 1.93 Records / Minute |
| Excel Productivity | 15.09 Records / Minute |
| Productivity Improvement | **87.21%** |

![Performance Comparison](performance-comparison.png)

---

# Technologies

- Microsoft Excel
- Excel Logical Functions
- IF
- AND
- SUM
- COUNT

---

# Skills Demonstrated

- Business Process Analysis
- Business Process Automation
- Microsoft Excel
- Process Improvement
- Operational Analysis
- Marine Cargo Insurance
- Data Validation
- Problem Solving

---

# Future Development

This project represents Version 1 of my automation journey.

Future improvements include migrating the system to:

- Python
- SQL
- Pandas
- Power BI
- Streamlit

The future system will support data analytics and business intelligence for Marine Cargo operations.

---

# Author

**Ahmad Subari**

Marine Cargo Surveyor & Adjuster

Bachelor of Marine Transportation Engineering

Institut Teknologi Sepuluh Nopember (ITS)

Interested in:

- Data Analytics
- Data Science
- Marine Insurance
- Business Intelligence
