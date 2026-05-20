# 🎬 Horror Movies — The Best Hollywood Investments?
> Data Analysis Assignment | Nguyen Hong Dang | MSSV: 240112

---

## 📌 Overview

This project analyzes **3,401 horror films** spanning over **70 years** (1946–2016) to evaluate the profitability and investment potential of the horror film genre.

> **Key finding:** Horror films are low-cost, high-return investments with stable growth across both domestic and international markets — making them one of Hollywood's safest bets.

---

## 📁 Project Structure

```
movie-profit-analysis/
│
├── 📓 240112-assignment1-notebook.ipynb   # Main analysis notebook (Google Colab)
├── 📄 240112-assignment1-report.docx      # Full written report
├── 📊 datamovie_profit.csv               # Dataset (3,401 movies)
└── 📖 README.md
```

---

## 📊 Dataset

| Column | Description |
|---|---|
| `release_date` | Release date (MM/DD/YYYY) |
| `movie` | Movie title |
| `production_budget` | Budget to produce the film (USD) |
| `domestic_gross` | Revenue from the US market (USD) |
| `worldwide_gross` | Global revenue (USD) |
| `distributor` | Distribution company |
| `mpaa_rating` | Age rating (G / PG / PG-13 / R / NC-17) |
| `genre` | Film genre/category |

**Source:** [the-numbers.com](https://www.the-numbers.com/) — operated by Nash Information Services, LLC

---

## 🔍 Methodology

### 1. Data Cleaning
- Filled missing `mpaa_rating` values using **mode per genre** (e.g., Horror → R, Adventure → PG)
- Dropped rows with missing `distributor` values (non-replaceable unique values)
- Confirmed **no outliers** detected via distribution charts

### 2. Exploratory Data Analysis (EDA)
- Descriptive statistics: mean, median, mode, standard deviation
- Visualizations: column chart, histogram, line chart, clustered/stacked column, scatter plot, pie chart

---

## 📈 Key Findings

- 📉 **Production cost is low** — Most horror films budgeted under **$50M USD**
- 💰 **ROI is high** — Films under $50M budget can generate ~$250M in revenue
- 🌍 **International > Domestic revenue** consistently across all years
- 📊 **Stable growth** in sales from 1980–2016 despite decreasing number of films
- 🏆 **MPAA Rating 'G'** yields the highest average profit per film
- ⚖️ **Fair competition** — Small distributors like DreamWorks SKG outperform large market share holders in revenue per film

---

## 🛠️ Tools Used

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat&logo=googlecolab&logoColor=white)

---

## 🚀 How to Run

1. Open `240112-assignment1-notebook.ipynb` in [Google Colab](https://colab.research.google.com/)
2. Upload `datamovie_profit.csv` to your Google Drive
3. Update the file path in cell 1:
   ```python
   df = pd.read_csv('/content/drive/MyDrive/datamovie_profit.csv')
   ```
4. Run all cells (`Runtime` → `Run all`)

---

## 📝 Conclusion

The horror film industry presents a **stable and profitable investment opportunity**:
- Low production costs with high revenue potential
- Cultural-barrier-resistant — performs well in both domestic and international markets
- Consistent growth trajectory despite genre saturation post-2015

---

## 👤 Author

**Nguyen Hong Dang** | MSSV: 240112  
Data Analysis Course — Assignment 1
# horror-movie-profit-analysis
