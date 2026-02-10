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
##  Patient 

| Field Name      | Data Type      | Description                | 
|-----------------|----------------|----------------------------|
| patient_id      | INT (PK)       | Unique patient identifier  | 
| full_name       | VARCHAR(100)   | Patient full name          | 
| gender          | VARCHAR(10)    | Gender                     | 
| date_of_birth   | DATE           | Date of birth              | 
| phone           | VARCHAR(15)    | Contact number             | 
| created_at      | TIMESTAMP      | Record creation date       | 

***
##  Visit 

* The following table is used to Tracks each hospital or clinic visit.

| Field Name    | Data Type        | Description              |
|---------------|------------------|--------------------------|
| visit_id      | INT (PK)         | Unique visit identifier  | 
| patient_id    | INT (FK)         | Linked patient           | 
| visit_date    | DATE             | Date of visit            | 
| doctor_name   | VARCHAR(100)     | Consulting doctor        | 
| visit_reason  | VARCHAR(255)     | Reason for visit         | 
| notes         | TEXT             | Doctor notes             | 


***

##  Clinical_Record 

* The following table is used to Stores diagnoses, prescriptions, allergies, and test results (time-based).

| Field Name    | Data Type        | Description               | 
|---------------|------------------|---------------------------|
| record_id     | INT (PK)         | Clinical record ID        | 
| visit_id      | INT (FK)         | Associated visit          | 
| diagnosis     | VARCHAR(255)     | Diagnosed condition       | 
| prescription  | TEXT             | Prescribed medicines      | 
| allergies     | VARCHAR(255)     | Known allergies           | 
| test_results  | TEXT             | Lab results summary       | 
| record_date   | TIMESTAMP        | Entry date                | 

***
## Sample data:

***


##   Patient Table 

| patient_id | full_name  | gender | date_of_birth | phone       | created_at           |
|------------|------------|--------|---------------|-------------|----------------------|
| 101        | Ajitha T   | Female | 2000-08-12    | 9876543210  | 2024-01-10 09:30     |
| 102        | Rahul K    | Male   | 1990-03-25    | 9123456789  | 2024-02-05 14:20     |

***
##  Visit Table 

| visit_id | patient_id | visit_date | doctor_name | visit_reason        | notes                       |
|----------|------------|------------|-------------|---------------------|-----------------------------|
| 5001     | 101        | 2024-12-15 | Dr. Sathya  | Fever & headache    | Suspected viral infection   |
| 5002     | 102        | 2024-12-20 | Dr. Madhu   | Routine check-up    | Patient stable and healthy  |

***
##  Clinical_Record Table

| record_id | visit_id | diagnosis     | prescription        | allergies    | test_results     | record_date           |
|-----------|----------|---------------|---------------------|--------------|------------------|-----------------------|
| 9001      | 5001     | Viral Fever   | Paracetamol 500mg   | Penicillin   | CBC – Normal     | 2024-12-15 11:45      |
| 9002      | 5002     | General Check | Multivitamins       | None         | BP – Normal      | 2024-12-20 10:30      |

***
