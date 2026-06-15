# DE Week 4 - Azure Data Factory Mini Project

## Project Overview

This project demonstrates the implementation of an Azure Data Factory (ADF) pipeline that copies a CSV file from a source Azure Blob Storage container to a destination Azure Blob Storage container.

The project covers the complete workflow of:

- Creating Azure resources
- Configuring Azure Blob Storage
- Creating Linked Services
- Creating Source and Destination Datasets
- Using Get Metadata Activity
- Designing a Copy Data Pipeline
- Executing and Monitoring the Pipeline
- Verifying Output Data

---

## Architecture Diagram

![Architecture Diagram](docs/Architecture.png)

---

## Technologies Used

- Microsoft Azure
- Azure Data Factory (ADF)
- Azure Blob Storage
- Azure Storage Account
- Linked Services
- Datasets
- Get Metadata Activity
- Copy Data Activity

---

## Project Workflow

### Step 1: Resource Group Creation

Created a dedicated Azure Resource Group to organize all project resources.

![Resource Group](screenshots/01_Resource_Group.png)

---

### Step 2: Storage Account Creation

Created an Azure Storage Account for storing source and destination data.

![Storage Account](screenshots/02_storage_account.png)

---

### Step 3: Storage Account Overview

Verified storage account configuration and deployment.

![Storage Overview](screenshots/03_storageoverview.png)

---

### Step 4: Blob Container Creation

Created the source container for storing the input CSV file.

![Blob Container](screenshots/04_BlobContainerCreated.png)

---

### Step 5: Upload Source CSV File

Uploaded the Sample Superstore CSV file into Azure Blob Storage.

![CSV Upload](screenshots/05_CSVUploadedToBlob.png)

---

### Step 6: Azure Data Factory Deployment

Successfully deployed Azure Data Factory.

![ADF Deployment](screenshots/ADFDeploymentSuccess.png)

---

### Step 7: Azure Data Factory Studio

Opened Azure Data Factory Studio and accessed the Author workspace.

![ADF Studio](screenshots/ADF_UI_Overview.png)

---

### Step 8: Linked Service Configuration

Created a Linked Service to connect Azure Data Factory with Azure Blob Storage.

![Linked Service](screenshots/LinkedService.png)

---

### Step 9: Dataset Creation

Created source and destination datasets for CSV files.

![Dataset Creation](screenshots/Task3_Dataset.png)

---

### Step 10: Get Metadata Activity

Configured the Get Metadata activity to retrieve information about the source file.

![Get Metadata](screenshots/Task3_GetMetadata.png)

---

### Step 11: Pipeline Design

Designed the pipeline using Get Metadata and Copy Data activities.

![Pipeline Design](screenshots/Task4_PipelineDesign.png)

---

### Step 12: Pipeline Execution

Executed the pipeline successfully.

![Pipeline Success](screenshots/Task5_PipelineSucceeded.png)

---

### Step 13: Output Verification

Verified that the output CSV file was successfully copied to the destination container.

![Output CSV](screenshots/MiniProject_OutputCSV.png)

---

### Step 14: Role Assignments

Verified storage account access permissions.

![Role Assignments](screenshots/Task6_RoleAssignments.png)

---

## Pipeline Flow

1. Source CSV file is stored in Azure Blob Storage.
2. Azure Data Factory connects to Blob Storage through a Linked Service.
3. Get Metadata activity validates and retrieves source file information.
4. Copy Data activity copies the source file to the destination container.
5. Output CSV file is generated in the destination container.
6. Pipeline execution status is monitored and validated.

---

## Final Output

Source Container:

- source-data

Destination Container:

- destination-data

Output File:

- output.csv

Pipeline Status:

- Succeeded

---

## Learning Outcomes

Through this project, the following Azure Data Engineering concepts were practiced:

- Azure Resource Management
- Azure Blob Storage
- Azure Data Factory
- Linked Services
- Datasets
- Metadata Activities
- Data Movement Pipelines
- Pipeline Monitoring
- Access Control (IAM)

---

## Author

**Mohit Poonia**

B.Tech CSE (AI & ML)

Azure Data Engineering Mini Project - Week 4
