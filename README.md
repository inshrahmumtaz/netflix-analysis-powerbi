# 🎬 Netflix Data Analysis Dashboard  
A mini Data Analyst project using **Excel**, **SQL**, and **Power BI**.

This project explores insights from the **Netflix Titles Dataset** sourced from Kaggle.  
It includes data cleaning, analysis, and an interactive Power BI dashboard.

---

## 📌 Project Overview
The goal of this project is to analyze Netflix content and uncover trends about:

- Types of content (Movies vs TV Shows)
- Ratings distribution
- Content availability across countries
- Titles released over time

---

## 📊 Tools Used
| Tool | Purpose |
|------|---------|
| **Excel** | Data cleaning & preprocessing |
| **SQL** | Exploratory data analysis |
| **Power BI** | Visualization & dashboard creation |
| **Kaggle** | Dataset source |

---

## 📁 Dataset
**Source:** Kaggle – Netflix Movies and TV Shows dataset  
Contains details such as:

- Title  
- Type (Movie/TV Show)  
- Rating  
- Country  
- Release year  
- Date added  
- Duration  
- Description  

---

## 🛠 Workflow

### ✅ **Step 1 — Choose Dataset**
Selected the Netflix Titles dataset from Kaggle.

### 🔧 **Step 2 — Data Cleaning in Excel**
- Removed duplicates  
- Filled missing values where needed  
- Standardized text formatting  
- Checked column data types  

### 📘 **Step 3 — Explore Data Using SQL**
Performed SQL queries to answer:

- Number of movies vs TV shows  
- Most common ratings  
- Top content-producing countries  
- Trend of releases over years  

### 🔍 SQL Queries Used

#### 1️⃣ Total number of titles (overall count)
```sql
SELECT COUNT(*) AS total_titles
FROM netflix_titles;
```

#### 2️⃣ Movies vs TV Shows
```sql
SELECT type, COUNT(*) AS total
FROM netflix_titles
GROUP BY type;
```

#### 3️⃣ Most common ratings
```sql
SELECT rating, COUNT(*) AS total
FROM netflix_titles
GROUP BY rating
ORDER BY total DESC;
```

#### 4️⃣ Top 10 countries producing most content
```sql
SELECT country, COUNT(*) AS total
FROM netflix_titles
WHERE country IS NOT NULL
GROUP BY country
ORDER BY total DESC
LIMIT 10;
```

#### 5️⃣ Number of titles released per year
```sql
SELECT release_year, COUNT(*) AS total
FROM netflix_titles
GROUP BY release_year
ORDER BY release_year;
```

#### 6️⃣ Top 10 directors with the most titles
```sql
SELECT director, COUNT(*) AS total
FROM netflix_titles
WHERE director IS NOT NULL
GROUP BY director
ORDER BY total DESC
LIMIT 10;
```

#### 7️⃣ Most common genres (listed_in column)
```sql
SELECT listed_in, COUNT(*) AS total
FROM netflix_titles
GROUP BY listed_in
ORDER BY total DESC;
```

#### 8️⃣ Distribution of duration (Movies: minutes, TV Shows: seasons)
```sql
SELECT duration, COUNT(*) AS total
FROM netflix_titles
GROUP BY duration
ORDER BY total DESC;
```

#### 9️⃣ Yearly added titles (based on “date_added”)
```sql
SELECT YEAR(date_added) AS year_added,
       COUNT(*) AS total
FROM netflix_titles
WHERE date_added IS NOT NULL
GROUP BY YEAR(date_added)
ORDER BY year_added;
```

#### 🔟 Most frequent words in descriptions (optional, if needed)
```sql
SELECT description
FROM netflix_titles;
```



### 📈 **Step 4 — Visualize in Power BI**
Created the following visuals:

- Bar chart: Movies vs TV Shows  
- Horizontal bar chart: Count of rating by title  
- Horizontal bar chart: Count of country by title  
- Line chart: Number of titles released each year  

### 🧩 **Step 5 — Final Dashboard**
Designed a clean and interactive dashboard with:

- Slicers (Type, Release Year)  
- Organized layout  
- Professional color theme  
- Clear labeling and chart titles  

---

## 📸 Dashboard Preview
 <img width="1912" height="1014" alt="Screenshot 2026-02-07 034507" src="https://github.com/user-attachments/assets/8975d593-1592-44a3-be4c-6653edea0d5b" />

---

## 🚀 Key Insights
- Netflix has more **Movies than TV Shows**.  
- Certain ratings like **TV-MA** and **TV-14** appear most frequently.  
- Content production increased sharply after **2000**.  
- Top contributing countries include **United States**, **India**, and **United Kingdom**.  

---

## 💡 What I Learned
- How to clean data efficiently  
- Writing SQL queries for EDA  
- Designing interactive dashboards in Power BI  
- Improving layout, storytelling, and visual clarity  

---

## 📥 How to Use
1. Clone the repository  
2. Open the `.pbix` file to view the dashboard  
3. Download the dataset from Kaggle if needed  

---

## 🙌 Acknowledgements
Dataset by **Kaggle**  
Visualization using **Power BI**

---

## 📬 Contact
If you want to connect or collaborate:  
**LinkedIn:** *www.linkedin.com/in/inshrahmumtaz*
**GitHub:** *https://github.com/inshrahmumtaz/netflix-analysis-powerbi*

