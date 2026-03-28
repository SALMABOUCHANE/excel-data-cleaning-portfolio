# 🧹 Excel Data Cleaning — Portfolio Project

A real-world data cleaning project showing how messy sales data is transformed into a clean, analysis-ready spreadsheet.

---

## 📁 Files

| File | Description |
|------|-------------|
| `sales_data_BEFORE_cleaning.xlsx` | Raw data with errors, duplicates, and inconsistencies |
| `sales_data_AFTER_cleaning.xlsx` | Cleaned, formatted, and ready-to-use data |

---

## 🔍 Problems Found in Raw Data

| # | Issue | Example |
|---|-------|---------|
| 1 | **Duplicate rows** | Row 4 was identical to Row 1 |
| 2 | **Inconsistent date formats** | `15/01/2024`, `Jan 17 2024`, `20-01-2024` |
| 3 | **Mixed case names & emails** | `fatima el idrissi`, `FATIMA@YAHOO.COM` |
| 4 | **Invalid email** | `sara.b@gmail` → missing `.com` |
| 5 | **Missing values** | Empty email, empty quantity |
| 6 | **Typo in status** | `Compelted` → `Completed` |
| 7 | **Inconsistent phone format** | `212-661234567`, `661-987654` |
| 8 | **Missing Total column** | No formula linking Qty × Price |

---

## ✅ Actions Taken

- Removed 1 duplicate row
- Standardized all dates to `YYYY-MM-DD`
- Applied proper case to all names and emails
- Fixed invalid and missing emails
- Filled missing quantity with minimum value (1)
- Corrected all status typos → consistent values: `Completed / Pending / Cancelled`
- Standardized phone numbers to 10-digit local format
- Added `Total` column with formula `= Quantity × Unit Price`
- Added color-coded formatting for readability
- Added Summary sheet documenting all changes

---

## 🛠 Tools Used

- Microsoft Excel
- Google Sheets (compatible)

---

## 💼 Need your data cleaned?

I offer fast and accurate Excel / Google Sheets data cleaning services on Fiverr.

👉 [View my Fiverr profile](#) *(link coming soon)*

---

*This project is part of my data cleaning portfolio.*
