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
* The following tables are used to store demographic and identity details.

***
## Patient
# Patient Table

| Field Name      | Data Type      | Description                | 
|-----------------|----------------|----------------------------|
| patient_id      | INT (PK)       | Unique patient identifier  | 
| full_name       | VARCHAR(100)   | Patient full name          | 
| gender          | VARCHAR(10)    | Gender                     | 
| date_of_birth   | DATE           | Date of birth              | 
| phone           | VARCHAR(15)    | Contact number             | 
| created_at      | TIMESTAMP      | Record creation date       | 



