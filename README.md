# 🎬 Netflix Content Strategy — EDA Business Case

> **Objective:** Identify what type of content Netflix should produce and how the platform can grow across countries.

---

## 📁 Project Structure

```
netflix-business-case/
│
├── README.md                          ← You are here
├── Netflix_Business_Case_Report.pdf   ← Full analysis report (Scaler rubric aligned)
├── netflix_eda.ipynb                  ← Jupyter Notebook (EDA + visualizations)
└── netflix_titles.csv                 ← Dataset (8,807 titles)
```

---

## 📊 Dataset Overview

| Metric | Value |
|---|---|
| Total Titles | 8,807 |
| Movies | 6,131 (69.6%) |
| TV Shows | 2,676 (30.4%) |
| Unique Countries | 127 |
| Unique Genres | 42 |
| Unique Directors | 4,993 |
| Unique Actors | 36,439 |
| Release Year Range | 1925 – 2021 |
| Year Added Range | 2008 – 2021 |

---

## 🔍 Analysis Sections

### 1. Problem Statement
Use the Netflix catalog to determine the best content mix and country-level growth strategy — focusing on content type, release timing, duration, countries, genres, ratings, and recurring talent.

### 2. Data Preprocessing
- Shape, data types, categorical conversion
- Missing value detection and treatment
- Derived features: `year_added`, `month_added`, `duration_value`, `duration_unit`
- Split-and-explode logic for multi-valued columns (country, cast, director, genres)

### 3. Non-Graphical Analysis
- Value counts and unique attributes (after unnesting)
- Top countries, genres, ratings, directors, and actors

### 4. Visual Analysis
| Figure | Chart Type | Key Finding |
|---|---|---|
| Movies vs TV Shows | Bar chart | ~70% of catalog is movies |
| Titles by Release Year | Histogram | Strong concentration post-2015 |
| Movie Duration | Histogram | Right-skewed, median ~98 min |
| Duration by Rating | Boxplot | Medians fairly similar across ratings |
| Content Added by Year & Type | Line chart | Rapid expansion post-2015 |
| Top 10 Countries | Bar chart | US dominates; India is #2 |
| Movies vs TV Shows by Country | Stacked bar | India = movie-heavy; Korea/Japan = TV-heavy |
| Top 10 Genres | Bar chart | Intl Movies, Dramas, Comedies lead |
| Monthly Additions | Bar chart | July & December are peak months |
| Top Ratings | Bar chart | TV-MA and TV-14 dominate |
| Top Directors | Bar chart | Small recurring creator pool |
| Top Actors | Bar chart | India-linked stars appear most |

### 5. Outlier Analysis
- Movie duration: median 98 min, 450 IQR outliers (genuine long films)
- TV Shows: median 1 season, 259 IQR outliers (long-running series)

---

## 💡 Key Insights

- **Movies are the scale engine** — ~70% of catalog; cheaper to acquire, faster to scale
- **TV Shows drive retention** — serialized content supports binge behavior and subscription stickiness
- **India is the #2 market** — strongly movie-skewed; drama, comedy, romance, and star-driven formats dominate
- **Japan & South Korea lean TV** — exportable series formats have strong global potential
- **Genre concentration** — International Movies, Dramas, and Comedies dominate; broad-reach, globally portable formats
- **Peak addition months** — July and December are historically the strongest for content additions
- **Adult content dominates** — TV-MA + TV-14 account for 60%+ of titles; family segment is underserved

---

## 📌 Business Recommendations

| Priority Area | Recommended Action | Priority |
|---|---|---|
| Content Mix | Maintain strong movie pipeline; selectively fund binge-worthy TV Shows | 🔴 High |
| India Strategy | Produce mid-budget, star-led movies in drama, comedy, romance, thriller | 🔴 High |
| Japan / South Korea | Invest in exportable TV Show formats and short-series originals | 🔴 High |
| Genre Strategy | Double down on Drama, Comedy, Action & Adventure, Documentaries | 🟡 Medium |
| Launch Timing | Plan major content drops around July and December | 🟡 Medium |
| Talent Strategy | Build long-term creator relationships; mix in new talent to reduce concentration risk | 🟡 Medium |

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook
- **Report Format:** PDF (Scaler rubric aligned)

---

## 📂 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/netflix-business-case.git
cd netflix-business-case

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 3. Launch the notebook
jupyter notebook netflix_eda.ipynb
```

---

## 👤 Author

**[Tera Naam Yahan]**  
Data Science Student | Scaler Academy  

---

## 📄 License

This project is for educational purposes only. Netflix dataset is publicly available on [Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows).
