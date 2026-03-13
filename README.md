
# 🎬 # Viewer-Retention-Churn-Analysis-for-OTT-Streaming-Platforms

## 📌 Project Overview

This project analyzes **viewer engagement and drop-off behavior in OTT streaming platforms** at the **episode level**.

Streaming platforms rely heavily on **viewer retention** to maintain subscriptions and reduce churn. This analysis explores how episode characteristics such as **pacing, duration, cognitive load, and viewer behavior signals** influence the likelihood of viewers dropping off.

The goal is to identify **patterns that lead to viewer disengagement** and provide **data-driven recommendations** for improving content design and platform strategies.

---

# 📊 Dataset Overview

The dataset contains **episode-level behavioral and engagement signals** collected for OTT TV shows available on US streaming platforms.

**Dataset Characteristics**

* 📺 **450+ TV Shows**
* 🎞 **Episode-level granularity**
* 📊 **33,171 observations**
* 🧾 **23 features**
* 🚫 **No missing values**
* 📅 Shows ranging from **1952 – 2025**

Each row represents **one episode**, enabling detailed analysis across seasons and episode progression.

---

# 🧾 Key Features

| Feature              | Description               |
| -------------------- | ------------------------- |
| show_id              | TMDB TV show identifier   |
| title                | Show title                |
| platform             | Streaming platform        |
| genre                | Primary genre             |
| release_year         | First release year        |
| season_number        | Season index              |
| episode_number       | Episode index             |
| episode_duration_min | Runtime of episode        |
| pacing_score         | Narrative pacing (1–10)   |
| hook_strength        | Viewer hook strength      |
| dialogue_density     | Dialogue intensity        |
| visual_intensity     | Visual stimulation        |
| avg_watch_percentage | Completion rate           |
| pause_count          | Viewer pauses             |
| rewind_count         | Viewer rewinds            |
| skip_intro           | Intro skipped indicator   |
| cognitive_load       | Mental effort required    |
| attention_required   | Viewer attention level    |
| night_watch_safe     | Suitable for late-night   |
| drop_off             | Viewer drop-off indicator |
| drop_off_probability | Probability of churn      |
| retention_risk       | Risk category             |
| dataset_version      | Dataset version           |

---

# 🔎 Analysis Workflow

The project follows a structured **data analytics pipeline**:

### 1️⃣ Data Inspection

* Checked dataset structure and data types
* Verified **no missing values**
* Confirmed dataset integrity

### 2️⃣ Episode Progression Analysis

Measured how **drop-off probability changes as episode numbers increase**.

Key observation:

* Viewer churn **gradually increases with episode progression**

---

### 3️⃣ Episode Duration Analysis

Episodes were grouped into duration buckets:

* <30 minutes
* 30–45 minutes
* 45–60 minutes
* 60–90 minutes
* 90+ minutes

Key observation:

* Episodes **longer than 45 minutes show higher drop-off probability**

---

### 4️⃣ Cognitive Load Impact

Analyzed how mentally demanding episodes affect viewer engagement.

Key observation:

* **Higher cognitive load increases viewer drop-off risk**

---

### 5️⃣ Pacing vs Drop-Off

Measured the relationship between narrative pacing and retention.

Key observation:

* **Higher pacing scores reduce drop-off probability**

---

### 6️⃣ Behavioral Signal Analysis

Correlation analysis was performed between:

* Pause count
* Rewind count
* Drop-off probability

Key insight:

* Frequent **pauses and rewinds indicate confusion or friction**, which increases churn risk.

---

### 7️⃣ Episode Segmentation (Clustering)

Episodes were segmented using **K-Means clustering** based on:

* Episode duration
* Pacing score
* Pause count
* Rewind count

Three episode segments were identified:

| Segment   | Avg Drop-Off | Characteristics                  |
| --------- | ------------ | -------------------------------- |
| Segment 0 | Low          | Higher pacing, fewer pauses      |
| Segment 1 | High         | Low pacing, frequent pauses      |
| Segment 2 | Medium       | Balanced episode characteristics |

High-risk segments often combine:

* Lower pacing
* Longer runtime
* Higher pause activity

---

# 📈 Key Insights

🔹 Viewer drop-off increases as episode numbers progress
🔹 Episodes longer than **45 minutes** increase churn risk
🔹 High **cognitive load** causes disengagement
🔹 **Strong pacing reduces drop-off probability**
🔹 Viewer behaviors like **pauses and rewinds indicate confusion**

---

# 💡 Business Recommendations

Streaming platforms can improve retention by:

✔ Strengthening narrative hooks in early episodes
✔ Maintaining strong pacing throughout seasons
✔ Limiting long episode durations unless engagement is high
✔ Monitoring pause/rewind behavior as early churn indicators
✔ Reducing cognitive load in later episodes
✔ Using clustering to identify high-risk content segments

---

# 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---



# 📑 Project Report

Detailed analysis and visualizations are available in the project report:

📄 **Viewer Retention & Churn Analysis Report**

---




# ⭐ Acknowledgment

TV show metadata sourced from **TMDB (The Movie Database)** API.

---



**Data Analytics Project – OTT Viewer Retention Analysis**

If you found this project useful, consider ⭐ starring the repository!
