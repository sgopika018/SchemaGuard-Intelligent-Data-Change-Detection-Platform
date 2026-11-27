# SchemaGuard
### Intelligent Data Schema Validation & Change Detection Platform

<p align="center">
  <strong>Automated Schema Analysis • Data Integrity • Change Detection</strong>
</p>

---

## Overview

**SchemaGuard** is an intelligent data schema validation and change detection platform designed to identify, analyze, and manage structural changes in structured datasets.

In modern data-driven applications, schema inconsistencies can cause data integration failures, processing errors, and unexpected application behavior. SchemaGuard addresses these challenges by automating schema comparison, detecting structural modifications, and validating datasets against expected schema definitions.

The platform aims to improve data reliability, maintain structural consistency, and simplify schema management across data workflows.

## Problem Statement

Data structures frequently evolve as applications and business requirements change. Manually identifying these changes is time-consuming and error-prone.

Common challenges include:

- Unexpected addition or removal of dataset columns.
- Changes in column names and data types.
- Schema inconsistencies between dataset versions.
- Data validation failures during integration.
- Difficulty tracking and analyzing schema modifications.

## Proposed Solution

SchemaGuard provides an automated approach to schema analysis and validation.

The platform compares dataset structures, identifies schema-level differences, validates structural consistency, and presents detected changes in an understandable format.

## Core Capabilities

| Feature | Description |
|---|---|
| Schema Detection | Identifies the structural definition of datasets. |
| Column Analysis | Detects added and removed columns. |
| Data Type Validation | Identifies incompatible data type modifications. |
| Schema Comparison | Compares different dataset versions. |
| Change Identification | Highlights structural differences. |
| Data Validation | Checks datasets against expected schema definitions. |
| Change Reporting | Provides a structured summary of detected modifications. |

## Technology Stack

**Backend**
- Python
- FastAPI

**Frontend**
- React

**Database**
- PostgreSQL

**Data Processing**
- Pandas

**Development Tools**
- Visual Studio Code
- Git
- GitHub

## System Workflow

1. **Dataset Input:** Upload or provide structured datasets.
2. **Schema Extraction:** Extract column names and associated data types.
3. **Schema Comparison:** Compare the existing schema with the updated schema.
4. **Change Detection:** Identify added, removed, renamed, or modified fields.
5. **Validation:** Evaluate schema consistency against defined rules.
6. **Result Generation:** Present detected changes and validation results.

## Example

**Original Schema**

| Column | Data Type |
|---|---|
| Name | String |
| Age | Integer |
| Email | String |

**Updated Schema**

| Column | Data Type |
|---|---|
| Name | String |
| Age | String |
| Email | String |
| Phone | String |

**Detected Changes**

- Added Column: `Phone`
- Modified Data Type: `Age` (Integer → String)
- Removed Columns: None

## Project Architecture

The platform follows a modular architecture consisting of:

- **Presentation Layer:** React-based user interface.
- **Processing Layer:** Python-based schema analysis and validation.
- **API Layer:** FastAPI for communication between frontend and backend.
- **Data Layer:** PostgreSQL for persistent storage, where required.

## Installation & Execution

Installation instructions will depend on the final project implementation.

### Clone Repository

```bash
git clone https://github.com/sgopika018/SchemaGuard-Intelligent-Data-Change-Detection-Platform.git
```

### Navigate to Project

```bash
cd SchemaGuard-Intelligent-Data-Change-Detection-Platform
```

### Backend Setup

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

### Frontend Setup

Open a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

> Ensure the folder names, entry-point files, and dependencies match the actual implementation before running these commands.

## Future Enhancements

- Machine learning-based schema change prediction.
- Intelligent schema migration recommendations.
- Real-time schema monitoring.
- Advanced data quality assessment.
- Cloud-based dataset integration.
- Automated schema version management.

## Project Information

| Attribute | Details |
|---|---|
| Project Name | SchemaGuard |
| Domain | Data Engineering / Intelligent Data Validation |
| Backend | Python – FastAPI |
| Frontend | React |
| Database | PostgreSQL |
| Developer | Gopika S |
| Institution | KIT – Kalaignarkarunanidhi Institute of Technology |

## Author

**Gopika S**  
CSE – Artificial Intelligence and Machine Learning

[GitHub Profile](https://github.com/sgopika018)

---

<p align="center">
  <strong>SchemaGuard – Ensuring Data Consistency Through Intelligent Schema Validation.</strong>
</p>
