# Zomato Exploratory Data Analysis (EDA) 🍽️📊

## Overview
This project performs an in-depth Exploratory Data Analysis (EDA) on Zomato restaurant data. The objective is to uncover actionable business insights regarding customer preferences, restaurant ratings, pricing, and ordering behaviors. By analyzing this dataset, we can understand the factors that contribute to a restaurant's success and popularity.

## 🛠️ Tech Stack
*   **Language:** Python
*   **Data Manipulation:** Pandas, NumPy
*   **Data Visualization:** Matplotlib, Seaborn
*   **Environment:** Jupyter Notebook

## 📂 Dataset Information
The analysis is based on a sample Zomato dataset (`zomato_data.csv`) containing 148 restaurant records. 
*   **Features:** `Restaurant Name`, `Online_Order`, `Book_Table`, `Rate`, `Votes`, `Approx_Cost(For Two People)`, `Listed_In(Type)`
*   **Data Quality:** The dataset was thoroughly cleaned, handling string manipulations for ratings and ensuring zero missing values or duplicate rows prior to analysis.

## 🔍 Key Business Questions Answered
This project explores the dataset to answer 10 critical questions:
1.  How many customer votes has each restaurant type received?
2.  What percentage of restaurants offer table booking?
3.  Which five restaurants have the highest number of customer votes?
4.  Is there a relationship between restaurant ratings and customer votes?
5.  What is the average rating for each restaurant type?
6.  What type of restaurant do the majority of customers order from?
7.  What ratings do restaurants most commonly receive?
8.  Which restaurant type has the highest average cost for two people?
9.  Which order mode (online vs. offline) receives better ratings?
10. Which restaurant types have the highest volume of offline-ordering records?

## 📈 Key Insights & Findings
*   **Popularity by Category:** `Dining` restaurants receive the vast majority of customer votes and are the most common restaurant type in the dataset.
*   **Table Booking:** A striking majority of restaurants (approx. 94%) do **not** offer table booking services.
*   **Top Performers:** *Empire Restaurant* and *Meghana Foods* lead the pack with the highest number of customer votes.
*   **Cost Analysis:** `Buffet` and `Other` categories are the most expensive dining options on average (~₹670 for two), while `Dining` is the most economical (~₹357 for two).
*   **Ratings:** The 'Other' and 'Buffet' categories maintain the highest average customer ratings.

## 🚀 How to Run the Project
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/zomato-eda-project.git
   ```
2. Install the required dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn
   ```
3. Open the Jupyter Notebook:
   ```bash
   jupyter notebook "Zomato EDA.ipynb"
   ```
4. Run the cells sequentially to view the data cleaning process and generated visualizations.

## 👨‍💻 Author
**[Yojit Punyani]**
*   **LinkedIn:** [www.linkedin.com/in/YojitPunyani]

*   **Email:** [YojitPny@gmail.com]

*If you are a recruiter or hiring manager looking for a data analyst who can translate raw data into clear business insights, feel free to reach out!*
