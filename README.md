# 🔍 Restaurant Data Exploratory Analysis & Feature Engineering
---
Understanding data is not just about visualizing numbers — it’s about interpreting behavior, context, and hidden relationships.
This project is a deep Exploratory Data Analysis (EDA) of a restaurant dataset, focused on uncovering how pricing, ratings, cuisines, delivery options, and table booking features interact across cities and countries.
I started this restaurant EDA assuming simple relationships:
higher price → higher rating → higher cost.

After cleaning and restructuring the data, I analyzed 10,000+ restaurant records across multiple countries — and the numbers told a very different story.

Rather than treating EDA as a checklist, I approached this project with an analytical mindset, questioning assumptions and validating patterns against real-world logic.

---
## 🧠 Analytical Approach & Mindset
---
The core objective was not just to analyze the data, but to:

Ask why patterns exist

Challenge misleading correlations

Transform raw attributes into meaningful features

Derive business-relevant insights from descriptive analysis

Each step was designed to move from raw data → structured information → actionable insight.

## 🛠️ Key Work Done
---
1. Data Cleaning & Validation

Corrected spelling inconsistencies

Handled missing values with logical decision-making (dropping where imputation would distort insights)

Addressed invalid values (e.g., average cost = 0)

Removed non-informative columns

2. Feature Engineering

Converted country codes into readable country names

Standardized currency values for consistent cost comparison

Created new features such as:

Number of cuisines offered

Price range categorization

Transformed categorical indicators (online delivery, table booking) for analysis

3. Exploratory Data Analysis

Relationship between price range and average cost

Correlation analysis between price range and other variables

Trends in:

Number of cuisines

Restaurant distribution across countries and cities

Online delivery vs table booking preferences

Comparison of:

Average ratings with and without online delivery

Average cost with and without table booking

Franchise-level and cuisine-level behavior analysis

## 📊 Key Insights & Learnings
---
Price range is not a direct proxy for cost or ratings — context matters

Restaurants with online delivery and table booking show distinct pricing and rating behavior

Higher ratings do not always correspond to higher price ranges

Feature engineering significantly improves interpretability of raw data

EDA is most powerful when guided by questions, not assumptions

## 🎯 Takeaway
---
This project reinforced a crucial lesson:

Good analysis starts with good questions.

Charts and correlations can highlight patterns, but analytical thinking and domain reasoning turn those patterns into insights.

## 🚀 Skills Demonstrated
---
Exploratory Data Analysis (EDA)

Feature Engineering

Data Cleaning & Transformation

Analytical Thinking & Problem Framing

Insight-driven Visualization

Python (Pandas, NumPy, Matplotlib/Seaborn)

