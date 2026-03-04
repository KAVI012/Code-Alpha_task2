# 📊 CodeAlpha Internship – Task 2  
## Exploratory Data Analysis (EDA) Using MySQL & Python

### 📌 Project Overview
This project was completed as part of my **CodeAlpha Internship – Task 2**.

In this task, I performed **Exploratory Data Analysis (EDA)** on a Books dataset stored in a MySQL database.

The dataset contains the following columns:
- 📖 title  
- 💰 price_inr  
- ⭐ rating  
- 📦 availability  

The database used:
- Database Name: `ca_eda_task2`
- Table Name: `books`

---

### 🛠️ Technologies Used
- MySQL  
- SQL  
- Python  
- Jupyter Notebook  
- mysql-connector  

---

### ⚙️ Steps Performed

1. Connected MySQL database using:
   ```
   %sql mysql+mysqlconnector://root:****@localhost/ca_eda_task2
   ```

2. Retrieved sample data:
   ```sql
   SELECT * FROM books LIMIT 5;
   ```

3. Performed data analysis using SQL queries:
   - Count total books
   - Analyze price distribution
   - Group books by rating
   - Check availability status
   - Calculate average price
   - Find highest and lowest priced books

4. Generated insights based on query results.

---

### 📊 Sample Query

```sql
SELECT * FROM books LIMIT 5;
```

---

### 📂 Project File
- `EDAtask_2.ipynb` – Jupyter Notebook containing SQL queries and analysis

---

### 🎯 Key Analysis Performed
- Descriptive statistics using SQL  
- Aggregation using `COUNT()`, `AVG()`, `MAX()`, `MIN()`  
- Grouping using `GROUP BY`  
- Filtering using `WHERE`  
- Data inspection using `LIMIT`  

---

### ▶️ How to Run

1. Install required libraries:

```bash
pip install mysql-connector-python sqlalchemy ipython-sql
```

2. Start MySQL server and create database:
   ```
   CREATE DATABASE ca_eda_task2;
   ```

3. Import dataset into `books` table.

4. Open Jupyter Notebook and run `EDAtask_2.ipynb`

---

### 🎯 Learning Outcomes
- Learned how to connect MySQL with Jupyter Notebook  
- Performed data analysis using SQL queries  
- Understood aggregation and grouping techniques  
- Extracted meaningful insights from structured data  

---

✅ Successfully completed Task 2 – Exploratory Data Analysis as part of CodeAlpha Internship.
