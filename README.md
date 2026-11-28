# Python Fundamentals Capstone Project — Employee & Project Data Pipeline

## Project Overview & Contribution
- **Exercise Context:** End-to-end data wrangling and relational analysis capstone completed as part of the **SkilloVilla Data Analytics with Python Career Track**.
- **Assigned Tasks & Contribution:** Built a multi-step programmatic data pipeline in Python that generates raw operational tables, imputes missing financial records using a sequential running average, parses employee text fields, merges relational datasets (`Project`, `Employee`, and `Seniority Level`), and applies conditional business rules for bonuses, performance-based demotions, age-based promotions, and cost aggregations.
- **What [`skillovilla_capstone.ipynb`](https://github.com/vpsingh18/Python_Capstone_Project/blob/main/skillovilla_capstone.ipynb) Demonstrates:** Practical mastery of `pandas` and `numpy` for DataFrame creation, CSV I/O, iterative `NaN` imputation, string splitting, multi-table inner joins, vectorized conditional logic (`np.where`), row-wise `.apply()` transformations, and `.groupby()` aggregations.

## Repository Contents
- **Jupyter Notebook:** [`skillovilla_capstone.ipynb`](https://github.com/vpsingh18/Python_Capstone_Project/blob/main/skillovilla_capstone.ipynb) — Complete, sequentially executed code and outputs for all capstone tasks.
- **Assignment Specification:** [`Capstone project - Python Fundamentals.pdf`](https://github.com/vpsingh18/Python_Capstone_Project/blob/main/Capstone%20project%20-%20Python%20Fundamentals.pdf) — Original exercise prompt and task requirements.

## Setup, Dependencies & Execution Order

### 1. Required Dependencies
- **Python:** 3.9+
- **Libraries:** `pandas`, `numpy`, `jupyter`
  ```bash
  pip install pandas numpy jupyter
  ```

### 2. Input Data Access & Generation
- **No external download required:** Task 1 in [`skillovilla_capstone.ipynb`](https://github.com/vpsingh18/Python_Capstone_Project/blob/main/skillovilla_capstone.ipynb) programmatically constructs the three source datasets from dictionaries and exports them locally to the working directory:
  - `project.csv` (14 project records across 5 employees, including missing `Cost` values represented as `np.nan`)
  - `employee.csv` (5 employee demographic records)
  - `seniority_level.csv` (5 employee designation levels)

### 3. Execution Order
1. Open [`skillovilla_capstone.ipynb`](https://github.com/vpsingh18/Python_Capstone_Project/blob/main/skillovilla_capstone.ipynb) in Jupyter Notebook or VS Code.
2. Select **Kernel > Restart Kernel and Run All Cells** to execute all tasks sequentially from top to bottom (`In [1]` through the final cell).

## Supported Results & Output Preview

### Key Pipeline Outputs
- **Missing Value Imputation (Task 2):** Replaced missing project costs (`Project 5` and `Project 9`) with sequential running averages (`3,250,500.0` and `2,210,312.5`, respectively).
- **Relational Integration & Filtering (Tasks 3–6):** Split full names into `First Name` and `LastName`, merged all three tables into a 14-row master `Final` DataFrame, computed a **5% bonus** on `Finished` projects, and removed 1 record (`A003` on `Project 8`) after demoting failed-project designation levels past threshold `4` (leaving 13 active records).
- **Rule-Based Transformations & Aggregation (Tasks 7–10):** Standardized salutations (`Mr.` / `Mrs.`), promoted designation levels by 1 tier for employees aged `> 29` (`Nina Adgra`, `Amy Johny`), and aggregated total project costs per employee.

### Short Output Preview (`Final` Master Table — Tasks 4–5)
```text
Task 5 Complete: 5% 'Bonus' column added for 'Finished' projects.
      ID First Name       Cost    Status     Bonus
0   A001       John  1002000.0  Finished   50100.0
1   A002      Alice  2000000.0   Ongoing       0.0
2   A003        Tom  4500000.0  Finished  225000.0
3   A004       Nina  5500000.0   Ongoing       0.0
4   A005        Amy  3250500.0  Finished  162525.0
```

### Instructional Outcomes vs. Business Impact
- **Instructional Outcomes:** Demonstrates clean, reproducible Python data engineering fundamentals—handling missing numerical data without leakage, enforcing schema joins, and implementing multi-step rule engines in Pandas/NumPy.
- **Business Impact Distinction:** Because the datasets (`project.csv`, `employee.csv`, `seniority_level.csv`) are synthetic training tables created for a controlled course exercise, all financial figures, bonuses, and HR status changes represent **instructional verification outputs** rather than live organizational metrics or production business impact.
