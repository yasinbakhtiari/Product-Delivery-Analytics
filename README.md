# Product Delivery Analytics

## Project Goals
- Investigate the factors influencing on-time delivery.
- Build and compare multiple machine learning models for prediction.
- Perform clustering to identify patterns in the data.
- Visualize relationships and model performance for better insights.

## Dataset
The dataset (`e_commerce.csv`) contains 10,999 records with the following features:
- `Warehouse_block`: Warehouse region (A, B, C, D, F).
- `Mode_of_Shipment`: Shipment method (Flight, Ship, Road).
- `Customer_care_calls`: Number of customer care calls.
- `Customer_rating`: Customer satisfaction rating (1-5).
- `Cost_of_the_Product`: Product cost.
- `Prior_purchases`: Number of prior purchases by the customer.
- `Product_importance`: Importance level (low, medium, high).
- `Gender`: Customer gender(F, M).
- `Discount_offered`: Discount percentage.
- `Weight_in_gms`: Product weight in grams.
- `Reached.on.Time_Y.N`: Target variable (0: on-time, 1: late).

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/VahidFatemi/Product-Delivery-Analytics.git
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the notebook
