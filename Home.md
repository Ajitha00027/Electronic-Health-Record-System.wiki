# Electronic Health Record (EHR) System

***

## Overview:
***

* The Electronic Health Record (EHR) system stores a patient's complete lifetime medical history.
It supports time-based clinical data, enabling doctors to track conditions, treatments and outcomes across visits.

***


## Business Rules:
***


* Each patient has a unique lifelong medical record.
* A patient can have multiple visits, and each visit belongs to one patient.
* All diagnoses, prescriptions, notes, and test results must be linked to a specific visit.

***

## Database Schema: 
***
* The following table is used to store demographic and identity details.

***
# Patient 

| Field Name      | Data Type      | Description                | 
|-----------------|----------------|----------------------------|
| patient_id      | INT (PK)       | Unique patient identifier  | 
| full_name       | VARCHAR(100)   | Patient full name          | 
| gender          | VARCHAR(10)    | Gender                     | 
| date_of_birth   | DATE           | Date of birth              | 
| phone           | VARCHAR(15)    | Contact number             | 
| created_at      | TIMESTAMP      | Record creation date       | 

***
# Visit 

* The following table is used to Tracks each hospital or clinic visit.

| Field Name    | Data Type        | Description              | Sample Data               |
|---------------|------------------|--------------------------|---------------------------|
| visit_id      | INT (PK)         | Unique visit identifier  | 5001                      |
| patient_id    | INT (FK)         | Linked patient           | 101                       |
| visit_date    | DATE             | Date of visit            | 2024-12-15                |
| doctor_name   | VARCHAR(100)     | Consulting doctor        | Dr. Sharma                |
| visit_reason  | VARCHAR(255)     | Reason for visit         | Fever & headache          |
| notes         | TEXT             | Doctor notes             | Suspected viral infection |


***
