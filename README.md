# StayNest – Azure Data Engineering Project

## Project Overview

This project demonstrates an automated data ingestion workflow using Azure Data Factory (ADF) and Azure Data Lake Storage Gen2 (ADLS Gen2).

The objective is to automate the movement of source data from the Raw layer to the Bronze layer, following a layered data engineering architecture.

## Technologies Used

- Microsoft Azure
- Azure Data Factory (ADF)
- Azure Data Lake Storage Gen2 (ADLS Gen2)
- CSV Files
- GitHub

## Source Datasets

- Bookings
- Customers
- Hotels

## Data Architecture

```text
Source CSV Files
       ↓
ADLS Gen2 – Raw Layer
       ↓
Azure Data Factory Pipelines
       ↓
ADLS Gen2 – Bronze Layer
```

## Azure Resource Configuration

| Resource | Configuration |
|---|---|
| Resource Group | rg-staynest-dev |
| Data Factory | adf-staynest-dev |
| Region | Australia East |
| Linked Service | ls_staynest_adls |
| Storage | ADLS Gen2 |

## Implementation Steps

1. Created an Azure Resource Group.
2. Configured an Azure Storage Account with Hierarchical Namespace enabled.
3. Created Raw and Bronze folders.
4. Uploaded source CSV files to the Raw folder.
5. Created an Azure Data Factory instance.
6. Configured the ADLS Gen2 linked service.
7. Developed data ingestion pipelines.
8. Successfully executed and validated both pipelines.

## Pipeline Execution and Validation

Both Azure Data Factory pipelines were executed successfully. The execution results were verified, demonstrating the successful implementation of the automated data ingestion workflow.

## Repository Contents

- Azure Data Factory configuration files
- ARM templates
- Project implementation screenshots
- README documentation

## Screenshots

The screenshots are available in the root directory of this repository and provide visual evidence of the Azure resource configuration, pipeline implementation, and successful pipeline execution.

## Key Learning Outcomes

- Azure cloud resource configuration
- Azure Data Lake Storage Gen2
- Linked services and storage connectivity
- Azure Data Factory pipeline development
- Automated data ingestion
- Raw and Bronze layer architecture
- Pipeline execution, monitoring, and validation

## Project Status

**Completed – Both pipelines executed successfully.**

## Author

Bhavisha Merchant

Data Engineering Learning Project
