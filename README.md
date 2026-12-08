# 🏠 Real-Estate Analytics Dashboard

An interactive Power BI dashboard that explores house sale prices in King County (Seattle area), USA. It lets you see how price changes with bedrooms, bathrooms, waterfront location and build quality (grade), within a chosen sale-date range.

---

## 📌 Overview

The dashboard answers questions such as:

- What is the average and maximum house price?
- How many properties were sold in a period?
- How does price vary with the number of bedrooms and bathrooms?
- How much does a waterfront location add to the price?

---

## 📊 Key Metrics (no filters applied)

| Metric | Value |
|--------|-------|
| Average House Price | **540.30K** |
| Total Properties | **22K** (21,613 records) |
| Maximum House Price | **7.70M** |
| Average Living Area | **2.08K sq ft** |

---

## 🖼️ Dashboard Contents

### KPI Cards
- Average House Price
- Total Properties
- Maximum House Price
- Average Living Area

### Charts
| Chart | Description |
|-------|-------------|
| **Average price by bedrooms** | Column chart showing average price for each bedroom count (1–11 and 33) |
| **Average price by bathrooms** | Column chart showing average price rising with bathroom count (0–8) |
| **Average price by waterfront** | Compares non-waterfront (0) vs waterfront (1) properties |

### Slicers
| Slicer | Description |
|--------|-------------|
| **SaleDate** | Range slider (02-05-2014 to 27-05-2015) |
| **Bedrooms** | Tile buttons: 1–11 and 33 |
| **Grade** | Tile buttons: 3–13 (King County building grade) |

---

## 🔍 Sample Insights

- Average price generally **increases with the number of bedrooms** up to around 8–10, then varies.
- **Bathrooms** show a clear upward trend: more bathrooms, higher average price.
- **Waterfront properties** sell for roughly three times the average of non-waterfront ones.
- The **33-bedroom** record is an outlier and likely a data-entry error worth reviewing.

---

## 🗂️ Dataset

**File:** `kc_house_data.csv` (21,613 rows, 21 columns)

| Column | Description |
|--------|-------------|
| `id` | Unique sale identifier |
| `date` | Date of sale |
| `price` | Sale price (USD) |
| `bedrooms` / `bathrooms` | Number of bedrooms / bathrooms |
| `sqft_living` / `sqft_lot` | Interior living area / lot size (sq ft) |
| `floors` | Number of floors |
| `waterfront` | 1 if the property overlooks the waterfront, else 0 |
| `view` | View quality rating |
| `condition` | Overall condition rating |
| `grade` | Construction and design quality grade |
| `sqft_above` / `sqft_basement` | Area above ground / basement area |
| `yr_built` / `yr_renovated` | Year built / year renovated |
| `zipcode`, `lat`, `long` | Location details |
| `sqft_living15` / `sqft_lot15` | Living / lot area of the 15 nearest neighbours |

---

## 🧮 Measures Used (DAX)

```DAX
Average House Price = AVERAGE(HouseData[price])
Total Properties    = COUNTROWS(HouseData)
Maximum House Price = MAX(HouseData[price])
Average Living Area = AVERAGE(HouseData[sqft_living])
```

---

## 🛠️ Tools & Technologies

- **Microsoft Power BI Desktop**: data cleaning (Power Query), modelling, DAX and visuals
- **Dataset:** King County House Sales (Kaggle)

---

## ▶️ How to Use

1. Open the `.pbix` file in **Power BI Desktop**.
2. Drag the **SaleDate** slider to choose a sale period.
3. Click **Bedrooms** or **Grade** tiles to filter (Ctrl + click for multiple).
4. Watch the KPI cards and the three charts update together.

---

## 📁 Project Structure

```
Real-Estate-Dashboard/
├── RealEstate_Dashboard.pbix
├── kc_house_data.csv
├── screenshots/
│   └── dashboard.png
└── README.md
```

---

<img width="1328" height="751" alt="Screenshot 2026-12-08 222152" src="https://github.com/user-attachments/assets/d2bdd61f-e415-4ee7-8e09-4e745726f15a" />

