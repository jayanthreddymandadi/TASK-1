# Medical Appointment No Shows – Data Cleaning & Analysis

## 📌 Project Overview
This project works with the **Medical Appointment No Shows** dataset from Kaggle.  
The goal was to **clean the dataset, create useful features, and prepare it for analysis or predictive modeling**.

---

## 🛠️ Steps Completed

### 1. Data Loading & Inspection
- Loaded the raw CSV file into pandas.
- Inspected structure, missing values, and datatypes.

### 2. Column Name Normalization
- Converted all column names to **lowercase + snake_case**.
- Example: `ScheduledDay` → `scheduled_day`.

### 3. Duplicate Removal
- Removed duplicate rows to ensure unique records.

### 4. Date Handling
- Converted `scheduled_day` and `appointment_day` into proper **datetime** format.
- Created a new feature:  
  `waiting_days = appointment_day - scheduled_day`
- Invalid negative waiting days were flagged and set to `NaN`.

### 5. Target Variable Standardization
- Standardized `no_show` column:
  - `"No"` → `0` (patient showed up)  
  - `"Yes"` → `1` (patient did not show up)

### 6. Invalid Age Handling
- Replaced invalid ages (`<0` or `>120`) with `NaN`.
- Imputed missing ages with the median age.

### 7. Missing Neighbourhood Handling
- Filled missing neighbourhood values with the **most frequent neighbourhood**.

### 8. Feature Engineering
- **scheduled_hour**: Hour when appointment was scheduled.  
- **scheduled_weekday**: Day of the week when scheduled.  
- **appointment_weekday**: Day of the week of appointment.  
- **is_weekend**: Flag if scheduled on weekend.  
- **same_day**: Flag if scheduled and appointment on the same day.  

### 9. Save Cleaned Dataset
- Exported final dataset to:  
  `cleaned/medical_appointments_clean.csv`

---

## 📊 Key Learnings
- Many no-shows correlate with **long waiting times**.  
- **SMS reminders** are important predictors of attendance.  
- **Age, neighbourhood, and weekday** also influence no-shows.

---

## 📂 Deliverables
- `cleaned/medical_appointments_clean.csv` – cleaned dataset  
- `notebook.ipynb` or `run_clean.py` – code used for cleaning  
- `README.md` – this documentation  

---

## 🔗 Dataset Source
- Kaggle: [Medical Appointment No Shows](https://www.kaggle.com/datasets/joniarroba/noshowappointments)
