
# Customer Sentiment Analysis – Amazon Reviews

This project analyzes Amazon product reviews to understand customer sentiment (Positive, Negative, Neutral). Python is used to clean and process the data, and Power BI is used to create a visual dashboard with charts and product images.

---

## Project Goal

- Understand what customers feel about products
- Classify reviews into sentiment categories
- Show results in a dashboard with images

---

## Dataset Info

**File:** Datafiniti_Amazon_Consumer_Reviews_of_Amazon_Products.csv  
**Key Columns:**
- `name` → Product name  
- `reviews.text` → Review text  
- `reviews.rating` → Rating from 1 to 5  
- `imageURLs` → Product image link  
- `reviews.date` → Review date  

---

## Tools Used

- **Python** – Data cleaning, sentiment tagging
- **TextBlob** – Used to calculate sentiment
- **Pandas** – Data handling
- **Power BI** – Dashboard creation

---

## What Was Done in Python

1. Loaded and cleaned the dataset
2. Removed missing values
3. Used TextBlob to find sentiment:
   - Positive if polarity > 0
   - Negative if polarity < 0
   - Neutral if polarity = 0
4. Saved cleaned data to `cleaned_amazon_reviews.csv`

---

## Power BI Dashboard

### KPIs (Cards):
- Total Reviews  
- Average Rating  
- % Positive Reviews  
- % Negative Reviews  
- Unique Products  

### Charts:
| Chart Name             | X-Axis         | Y-Axis                |
|------------------------|----------------|------------------------|
| Sentiment Count        | Sentiment      | Count of reviews      |
| Avg Rating by Sentiment| Sentiment      | Average of rating     |
| Reviews by Product     | Product Name   | Count of reviews      |
| Review Trend           | Review Date    | Count of reviews      |
| Rating Distribution    | Rating (1–5)   | Count of reviews      |
| Product Images Table   | Product Name   | Review, Rating, Image |

---

## How to Show Images in Power BI

1. Click on the `imageURLs` column  
2. Go to "Column Tools" → Set "Data Category" to **Image URL**  
3. Use this in a table to show product images

---

## Folder Files

```
Customer_Sentiment_Analysis/
├── cleaned_amazon_reviews.csv   → Cleaned data for Power BI
├── sentiment_analysis.ipynb     → Python code
├── README.md                    → Project summary
```

---

## Result

- Found insights on how customers feel about products
- Created visuals and KPIs in Power BI
- Displayed images, ratings, and sentiment clearly

---

## Created By

**Dev Prashaant M R**  
Role: Data Analyst  
