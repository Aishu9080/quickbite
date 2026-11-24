# QuickBite Data Analyst Assessment

## 1. Project Overview

This project cleans QuickBite's source workbook, combines its six related tables
into one row per order, and produces three management-focused analyses using
Python.

## 2. Business Problem

QuickBite operates in Bengaluru, Hyderabad, Chennai, and Mumbai. The analysis is
designed to help management compare area revenue and delivery performance,
identify popular cuisines by weekday, and compare delivery performance by
vehicle type.

## 3. Dataset Description

The source file is `data/QuickBite_Assessment.xlsx`. It contains these tables:

| Worksheet | Columns inspected in the source workbook |
|---|---|
| `orders` | `order_id`, `customer_id`, `restaurant_id`, `partner_id`, `order_datetime`, `order_amount`, `payment_mode`, `order_status`, `delivery_minutes`, `coupon_code` |
| `customers` | `customer_id`, `customer_name`, `phone`, `email`, `area_id`, `signup_date` |
| `restaurants` | `restaurant_id`, `restaurant_name`, `area_id`, `cuisine`, `rating`, `onboard_date` |
| `areas` | `area_id`, `area_name`, `city`, `zone` |
| `delivery_partners` | `partner_id`, `partner_name`, `phone`, `vehicle_type`, `join_date` |
| `feedback` | `feedback_id`, `order_id`, `rating`, `comment`, `feedback_date` |

The scripts print each source table's sample rows, data types, descriptive
statistics, missing-value counts, and exact duplicate count when cleaning runs.

### Data observations to complete

- **Additional observations from my review:** [Add your own notes.]
- **Business findings from the generated analysis:** [Add findings only after
  reviewing `analysis/Quick_Bite_Analysis.xlsx`.]

## 4. Data Cleaning Process

Run `scripts/cleaning.py` to:

1. Inspect all six source worksheets.
2. Trim text, standardize ID casing, normalize known city/category variants,
   parse mixed date formats, and convert order amounts and delivery durations
   to numeric values.
3. Remove exact duplicates and reduce repeated primary keys to one
   most-complete record. If duplicate records have equally complete details,
   the first source record is retained.
4. Remove rows missing essential order fields (`order_id`, `order_datetime`,
   `order_amount`, or `order_status`) while retaining orders with missing
   optional customer, partner, delivery-time, coupon, or feedback details.
5. Validate primary and foreign keys before joining.
6. Save the six cleaned tables and integrated order-level data.

Known input formatting issues observed during inspection include inconsistent
capitalization and spelling in IDs/categories, mixed date formats, currency
text in order amounts, duration suffixes, and optional missing values. Refer to
the cleaning run's before-and-after summary for the exact results on the
workbook present at runtime.

## 5. Data Integration Process

The cleaning script joins orders to customers, restaurants, areas,
delivery partners, and feedback using their ID columns. It checks key
uniqueness, uses validated merge cardinalities, and raises an error if a merge
changes the order count. The final master file contains one unique `order_id`
per row and the requested 19 columns.

`order_day` is derived from `order_datetime`. The workbook does not provide a
separate delivery timestamp, so `delivery_minutes` is taken from the existing
duration field after numeric cleanup. `is_late` is true only when the duration
is greater than 45 minutes; missing durations are preserved and do not count as
late.

## 6. Business Analysis

Run `scripts/analysis.py` after the cleaning script. It reads only
`cleaned_data/Quick_Bite_Combined_Data.xlsx` and filters to delivered orders for
all three analyses.

- **Area Performance:** revenue, order value, delivery speed, late delivery
  rate, and customer rating by area and city; sorted by revenue.
- **Top Cuisine by Day:** highest-order cuisine for each weekday. Ties are
  resolved alphabetically by cuisine name, so results are repeatable.
- **Vehicle Performance:** revenue, delivery speed, late delivery rate, and
  customer rating by vehicle type.

Average delivery times and ratings ignore missing values. Late delivery
percentages use only delivered orders with a known delivery duration as the
denominator, avoiding treating missing durations as on-time deliveries. The
top-cuisine share uses all delivered orders for the weekday as the denominator;
orders with missing cuisine remain in the daily total.

### Interview notes to complete

- **Why I chose these cleaning rules:** [Explain the rules you would retain or
  change for a production pipeline.]
- **Area performance observations:** [Add your findings.]
- **Top cuisine observations:** [Add your findings.]
- **Vehicle performance observations:** [Add your findings.]
- **Limitations and next steps:** [Add your own assessment.]

## 7. Project Folder Structure

```text
quickbite/
├── data/
│   └── QuickBite_Assessment.xlsx
├── scripts/
│   ├── cleaning.py
│   └── analysis.py
├── cleaned_data/
│   ├── Quick_Bite_Data_Cleaning.xlsx
│   └── Quick_Bite_Combined_Data.xlsx
├── analysis/
│   └── Quick_Bite_Analysis.xlsx
├── requirements.txt
└── README.md
```

The `cleaned_data/` and `analysis/` output folders are created automatically
when the scripts run.

## 8. Technologies Used

- Python 3.10 or newer
- pandas
- NumPy
- openpyxl
- pathlib (Python standard library)

## 9. How to Install Dependencies

From the project root, create and activate a virtual environment if desired,
then run:

```bash
python -m pip install -r requirements.txt
```

## 10. How to Run the Project

From the project root, run the scripts in order:

```bash
python scripts/cleaning.py
python scripts/analysis.py
```

On Windows, use the Python executable for the environment where the dependencies
were installed if `python` is not on `PATH`.

## 11. Output Files

- `cleaned_data/Quick_Bite_Data_Cleaning.xlsx` — six cleaned source tables,
  each in its own worksheet.
- `cleaned_data/Quick_Bite_Combined_Data.xlsx` — the integrated order-level
  master dataset.
- `analysis/Quick_Bite_Analysis.xlsx` — exactly three formatted worksheets:
  `Area Performance`, `Top Cuisine by Day`, and `Vehicle Performance`.
