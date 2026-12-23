# 📊 Telecom Customer Churn Analysis (GCI World 2026)

## 📌 Project Overview
This project is the final assignment for the **GCI World 2026** program (hosted by the Matsuo & Iwasawa Laboratory at the University of Tokyo). It performs a comprehensive **Exploratory Data Analysis (EDA)**, **Data Preprocessing**, and **Business Insight Generation** on historical telecom data from **Company A** (`Client.csv` and `Record.csv`, ~100,000 customer records)[cite: 1, 2, 3, 4].

The goal is to uncover key drivers behind customer churn (defined as churn between 31–60 days after the observation date) and provide data-driven insights for customer retention strategies[cite: 2, 4].

---

## 📁 Repository Structure
* **`Final_Assigment.ipynb`** – Main analysis notebook containing full EDA, data cleaning, merging, feature encoding, and visualizations answering 7 core business questions.
* **`tutorial.ipynb`** – Official reference walkthrough covering market context, data loading, preprocessing, baseline `XGBClassifier` modeling, and evaluation.
* **`ENG_Company _A_ Dataset Overview.docx`** – Complete data dictionary and column descriptions for `Client.csv` and `Record.csv`.
* **`README.docx`** – Original assignment brief, scenario, requirements, and grading guidelines.
* **`README.md`** – Project documentation and summary of key findings[cite: 1, 2, 3, 4].

---

## 📂 Dataset Description
The project merges two datasets using `Customer_ID`:
* **`Client.csv`**: `100,000 rows × 50 columns` (customer demographics, account status, handset age/details, and historical usage).
* **`Record.csv`**: `100,000 rows × 51 columns` (monthly revenue/usage averages, call quality metrics, customer care interactions, and `churn` target)[cite: 1, 2].

After cleaning, merging (`100,000 × 85`), and encoding, the final dataset contains **`100,000 rows × 163 columns`** with **zero missing values**.

> **Dataset Note:** Due to GitHub file size limits and data protection policies, the raw dataset files (`Client.csv` and `Record.csv`) are not included in this repository. To reproduce the analysis, obtain the files from the GCI World course portal on Omnicampus and place them in the same directory as the notebook[cite: 2, 3].

---

## 🛠️ Technologies & Libraries Used
* **Python 3**
* **Pandas** & **NumPy** – Data loading, merging, cleaning, and statistical aggregations
* **Matplotlib** & **Seaborn** – Exploratory and business visualizations
* **Scikit-learn** – Feature encoding (`LabelEncoder`) & train/test splitting
* **XGBoost** – Baseline classification model (covered in `tutorial.ipynb`)[cite: 1, 4]

---

## ⚙️ Workflow & Methodology
1. **Data Importing & Exploration (EDA)**: Inspected shapes, data types, descriptive statistics, and missing value distributions.
2. **Data Cleaning & Merging**:
   * Dropped sparse/low-utility columns (`numbcars`, `dwllsize`, `HHstatin`, `ownrent`, `dwlltype`, `hnd_webcap`, `lor`, `infobase`, `truck`, `rv`, and `kid*`).
   * Inner-merged `Client.csv` and `Record.csv` on `Customer_ID`.
   * Imputed numerical missing values with the **median**, key categorical fields (`area`, `dualband`, `refurb_new`) with the **mode**, and remaining fields (`marital`, `ethnic`, `creditcd`, `prizm_social_one`) with `'missing'`.
3. **Feature Preprocessing**:
   * Applied **Label Encoding** to `refurb_new`, `asl_flag`, and `area`.
   * Applied **One-Hot Encoding (`pd.get_dummies`)** to `dualband`, `crclscod`, `marital`, `ethnic`, and `prizm_social_one`.
4. **Business Analysis & Visualization**: Answered 7 core business questions with aggregations and charts[cite: 1].

---

## 📈 Key Business Insights
Based on the analysis of 100,000 customers:
1. **Overall Churn Rate**: Nearly balanced — **50.4% retained (50,438)** vs. **49.6% churned (49,562)**.
2. **Equipment Age (`eqpdays`)**: Churned customers have older devices on average (**421.1 days**, median **366**) vs. retained (**363.3 days**, median **310**).
3. **Customer Care Calls (`custcare_Mean`)**: Retained customers made slightly more calls on average (**1.98**) than churned (**1.60**).
4. **Change in Minutes of Use (`change_mou`)**: Customers with a **decline (>100 mins)** in usage show the **highest churn rate**, serving as a clear early warning signal.
5. **Network Service Quality (`drop_vce_Mean` & `blck_vce_Mean`)**: Very similar between groups (Churned: **5.82** dropped, **3.93** blocked vs. Retained: **6.09** dropped, **4.12** blocked).
6. **Overage Revenue (`ovrrev_Mean`)**: Churned customers incurred higher average overage charges (**$14.23**, median **$1.14**) vs. retained (**$12.82**, median **$0.88**).
7. **Geographic Churn (`area`)**: Varies from **45.90%** (lowest, encoded Area `9`) to **56.91%** (highest, encoded Area `13`)[cite: 1].

---

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone [https://github.com/moatazgamal23/telecom-churn-analysis-gci-world.git](https://github.com/moatazgamal23/telecom-churn-analysis-gci-world.git)
