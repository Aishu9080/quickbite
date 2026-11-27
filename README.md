
# QuickBite Data Analyst Assessment

## 1. Project Overview
This project uses Python to clean QuickBite data, combine six tables, and perform business analysis.

## 2. Business Problem
QuickBite operates in Bengaluru, Hyderabad, Chennai, and Mumbai. This project helps management understand sales, popular cuisines, and delivery performance.

## 3. Dataset Description
The Excel workbook contains six tables:
- Orders
- Customers
- Restaurants
- Areas
- Delivery Partners
- Feedback

## 4. Data Cleaning
The `cleaning.py` script performs the following tasks:
- Checks missing values and duplicates.
- Removes duplicate records.
- Fixes inconsistent text and IDs.
- Handles date and numeric formats.
- Validates primary and foreign keys.
- Cleans all six tables.

## 5. Data Integration
All six tables are joined using their ID columns to create one combined dataset with one row per order.

## 6. Business Analysis
The `analysis.py` script performs three analyses:

1. **Area Performance:** Compares revenue and delivery performance across areas.
2. **Top Cuisine by Day:** Identifies the most popular cuisine for each weekday.
3. **Vehicle Performance:** Compares delivery performance across vehicle types.

Only delivered orders are considered for these analyses.

## 7. Project Folder Structure

```text
quickbite/
├── data/
│   └── QuickBite_Assessment.xlsx
├── scripts/
│   ├── cleaning.py
│   └── analysis.py
├── cleaned_data/
├── analysis/
├── requirements.txt
└── README.md
```

## 8. Technologies Used
- Python
- Pandas
- NumPy
- OpenPyXL

## 9. Install Dependencies

```bash
pip install -r requirements.txt
```

## 10. How to Run

```bash
python scripts/cleaning.py
python scripts/analysis.py
```

## 11. Output Files
- `Quick_Bite_Data_Cleaning.xlsx` – Cleaned data.
- `Quick_Bite_Combined_Data.xlsx` – Combined dataset.
- `Quick_Bite_Analysis.xlsx` – Final business analysis with three worksheets.
