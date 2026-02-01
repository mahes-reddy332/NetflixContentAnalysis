# 🎬 Netflix Content Analysis using SQL
### Data-Driven Insights on Bollywood & Regional Cinema

A data analysis project focused on extracting meaningful insights from Netflix’s Indian content library using advanced SQL techniques.

This project analyzes movies and TV shows to understand content trends, popular artists, and thematic patterns in Bollywood and regional cinema.

---

## 📌 Project Overview

With the rapid growth of OTT platforms, understanding content trends is essential.  
This project performs an in-depth analysis of Netflix’s Indian catalog to identify:

- Popular actors and directors  
- Genre and content trends  
- Presence of violent themes  
- Regional content patterns  

The analysis is conducted using structured queries on large datasets.

---

## ✨ Key Features

✅ Analysis of 2,500+ Indian movies and shows  
✅ Actor and director performance evaluation  
✅ Identification of Top 20 most-featured artists  
✅ Keyword-based content classification  
✅ Detection of violent and sensitive themes  
✅ Region-wise and genre-wise insights  
✅ Cleaned and optimized SQL queries  

---

## 📊 Dataset Information

- Source: Public Netflix dataset  
- Records: 2,500+ Indian titles  
- Attributes:
  - Title
  - Cast
  - Director
  - Genre
  - Country
  - Description
  - Release Year
  - Rating

---

## 🛠️ Tech Stack

- **Language:** SQL  
- **Database:** MySQL / PostgreSQL  
- **Tools:** VS Code, MySQL Workbench, GitHub  
- **Analysis:** Data Cleaning, Aggregation, Filtering  

---

## 🔍 Methodology

### 1️⃣ Data Cleaning
- Removed missing and duplicate values  
- Standardized text formats  
- Filtered Indian and regional content  

### 2️⃣ Exploratory Data Analysis
- Counted movies vs TV shows  
- Analyzed yearly releases  
- Studied genre distributions  

### 3️⃣ Artist Performance Analysis
- Identified most-featured actors and directors  
- Analyzed appearance frequency  
- Ranked top performers  

Example Insight:
> Shah Rukh Khan appeared in 45+ titles, making him one of the most featured actors.

### 4️⃣ Keyword-Based Content Classification
- Analyzed descriptions using keywords:
- Classified titles into violent / non-violent categories  
- Measured thematic patterns  

### 5️⃣ Trend Analysis
- Studied growth of regional cinema  
- Compared Bollywood vs regional content  
- Evaluated genre popularity  

---

## 📈 Key Insights

📌 Analyzed over **2,500+ titles**  
📌 Evaluated **1,000+ artists**  
📌 Identified **Top 20 most-featured actors & directors**  
📌 Found that **38% of Indian thriller content contains violent themes**  
📌 Observed increasing trend in regional cinema content  
📌 Action and drama dominate Indian Netflix library  

---

## 📸 Sample Queries

```sql
-- Top 10 Most Featured Actors
SELECT actor, COUNT(*) AS appearances
FROM netflix_data
GROUP BY actor
ORDER BY appearances DESC
LIMIT 10;


-- Detecting Violent Content
SELECT title, description
FROM netflix_data
WHERE description REGEXP 'kill|murder|violence|crime';


```

## How to Run the Project

Step 1: Clone Repository

### Step 1: Clone the Repository
```bash
**git clone https://github.com/mahes-reddy332/Newsapp.git**
```

Step 2: Import Dataset
Import the CSV file into MySQL / PostgreSQL
Create required table

Step 3: Run SQL Scripts
Execute queries from /sql_scripts folder
Analyze outputs


🚀 Results & Impact
This project demonstrates:

✔ Strong SQL querying skills
✔ Data cleaning and preprocessing ability
✔ Business-oriented analysis
✔ Real-world OTT analytics experience
✔ Insight generation from raw data


