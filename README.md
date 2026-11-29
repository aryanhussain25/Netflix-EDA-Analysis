# 🎬 Netflix Movies & TV Shows - EDA Project

Exploratory Data Analysis (EDA) of Netflix's titles dataset using Python, to uncover trends in **genres, countries, release years and content ratings**.

## 📌 Project Overview

Netflix is one of the world's largest entertainment platforms, offering thousands of movies and TV shows. Understanding its content trends can help producers, marketers and strategists make data-driven decisions. In this project, I explore the Netflix titles dataset to answer key questions about its content and visualize the results.

- **Notebook:** `Netflix.ipynb` (built in Google Colab)
- **Focus areas:** Movies vs TV Shows, countries, genres, release years, content ratings, directors

## 📂 Dataset

- **File:** `netflix_titles.csv`
- **Source:** [Netflix Movies and TV Shows (Kaggle)](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Size:** 8,807 rows and 12 columns
- **Columns:** `show_id`, `type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in`, `description`
- **Release years:** 1925 to 2021 (median: 2017)

## 🛠️ Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

## 🧹 Data Cleaning

- Loaded the dataset with Pandas (`latin-1` encoding) and checked its structure using `head()`, `info()`, `describe()` and `columns`.
- Checked missing values with `isnull().sum()`. Columns with missing values: `director` (2,634), `cast` (825), `country` (831), `date_added` (10), `rating` (4) and `duration` (3).
- Explored **backward fill** (`fillna(method='bfill')`) to fill null values with the next value.
- Dropped rows with missing `country` or `listed_in` values before building the country vs genre heatmap.
- Split multi-value genres in `listed_in` into separate genres for counting and analysis.

## 🔍 EDA Questions Answered

1. How many movies vs TV shows are in the dataset?
2. Which are the top 10 countries producing Netflix content?
3. What is the most common genre on Netflix?
4. Which years saw the highest number of releases?
5. What is the distribution of content ratings (PG-13, TV-MA, etc.)?
6. Which directors have the most titles on Netflix?

## 📊 Visualizations

- Bar chart: Movies vs TV Shows count
- Horizontal bar chart: Top 10 countries by content count
- Pie charts: Rating distribution for Movies and TV Shows
- Line plot: Number of releases per year
- Heatmap: Country vs genre frequency

## 💡 Key Findings

- The dataset has **8,807 titles**: **6,131 movies (about 70%)** and **2,676 TV shows**.
- The **United States** produces the most content with **2,818 titles**, followed by **India (972)** and the **United Kingdom (419)**.
- **International Movies** is the most common genre, with **2,752** titles.
- **TV-MA** is the most common content rating, with **3,207** titles.
- **Rajiv Chilaka** has the most titles of any director in the dataset (**19**).
- [The year (**2018**) had the highest number of content releases in the dataset.]
- [The (**United States**) dominates across multiple genres in the country vs. genre heatmap, highlighting its strong contribution to Netflix's content library.]

## ▶️ How to Run

1. Clone this repository:
   ```
   git clone https://github.com/aryanhussain25/Netflix-EDA-Analysis.git
   ```
2. Install the required libraries:
   ```
   pip install pandas numpy matplotlib seaborn
   ```
3. Download the dataset from Kaggle and keep `netflix_titles.csv.zip` in the same folder as the notebook.
4. Open `Netflix.ipynb` in Jupyter Notebook or Google Colab and run all cells.

## 👤 Author

**[Aryan Hussain]**
- GitHub: [@aryanhussain25](https://github.com/aryanhussain25)
- LinkedIn: [linkedin.com/in/aryanhussainedu/]
- Email: [aryanhussain.edu@gmail.com]

---

⭐ If you found this project useful, feel free to star the repository!
