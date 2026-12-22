# Dataset Documentation

## 1. Dataset Source

- **Dataset** — Food Demand Forecasting
- **Platform** — Kaggle
- **Link** — https://www.kaggle.com/datasets/kannanaikkal/food-demand-forecasting
- **Purpose** — Weekly demand forecasting

## 2. Dataset Files

| File | Description |

| train.csv | Historical orders, prices and promotions |
| test.csv | Future records for generating predictions |
| meal_info.csv | Meal categories and cuisines |
| fulfilment_center_info.csv | Fulfilment-centre characteristics |

## 3. Important Columns

| Column | Meaning |

| id | Unique record identifier |
| week | Week number |
| center_id | Fulfilment-centre identifier |
| meal_id | Meal identifier |
| checkout_price | Final checkout price |
| base_price | Base price |
| emailer_for_promotion | Email promotion indicator |
| homepage_featured | Homepage promotion indicator |
| num_orders | Target number of orders |
| category | Meal category |
| cuisine | Cuisine type |
| city_code | Anonymous city identifier |
| region_code | Anonymous region identifier |
| center_type | Fulfilment-centre type |
| op_area | Operating area |

## 4. Data Preprocessing

The notebook includes the following steps.

- Checked missing values and duplicate records.
- Checked identifiers and invalid values.
- Merged meal and centre information.
- Calculated discount percentages.
- Created historical demand features.
- Encoded categorical variables.
- Used chronological training, validation and holdout periods.

## 5. Limitations

The dataset represents meal-delivery demand.

It contains no actual Flipkart Minutes operational records or identifiable city tiers. Centre counts were used as a limited proxy for comparing geographic footprints.
