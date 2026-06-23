# Task 2 - Customer Churn Analysis

## 📌 Internship
VirtualWorks Lab by Emogi — Data Analytics Internship

## 📝 Task Overview
Analyzed customer data to identify patterns behind subscription cancellations.
Evaluated user activity, engagement levels, and behavioral trends to determine
key factors that lead to churn and suggested improvements for retention.

## 🛠️ Tools & Libraries Used
| Tool | Purpose |
|---|---|
| Python 3 | Core programming |
| Pandas | Data manipulation & analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical charts |
| Jupyter Notebook | Development environment |

## 📂 Dataset
- 200 customers, 11 features
- Target column: `Churned` (Yes / No)
- 89 churned (44.5%) vs 111 active (55.5%)

## 🔍 Analysis Performed
1. Loaded and inspected dataset (200 rows, 11 columns)
2. Handled missing values in Age, Monthly_Charges, Login_Frequency
3. Churn distribution visualization
4. Login frequency vs churn analysis
5. Last login days vs churn analysis
6. Subscription plan vs churn breakdown
7. Payment delay vs churn breakdown
8. Average behaviour comparison: churned vs active customers

## 📊 Key Findings

### 1. Payment Delay = #1 Churn Driver
| Payment Delay | Churn Rate |
|---|---|
| Yes | 86.8% 🔴 |
| No | 25.9% 🟢 |

### 2. Subscription Plan vs Churn
| Plan | Churn Rate |
|---|---|
| Basic | 56.4% 🔴 |
| Premium | 41.8% 🟡 |
| Standard | 32.8% 🟢 |

### 3. Behavioural Differences
| Metric | Churned | Active |
|---|---|---|
| Login Frequency/Month | 11.96 | 17.42 |
| Last Login (days ago) | 49.66 | 41.16 |
| Tenure (months) | 26.62 | 29.93 |
| Support Contacts | 4.48 | 4.14 |

## 💡 Retention Recommendations
1. **Target Basic plan users** with upgrade offers or loyalty discounts
2. **Flag customers with no login for 14+ days** for re-engagement emails
3. **Strict payment reminders** — payment delay customers have 86.8% churn risk
4. **Reward long-tenure customers** to reduce churn among newer users

## 📂 Files
| File | Description |
|---|---|
| `churn_dataset.csv` | Raw customer dataset |
| `churn_analysis_final.csv` | Analyzed final dataset |
| `churn_analysis.ipynb` | Jupyter Notebook with full code |
| `churn_distribution.png` | Churn distribution chart |
| `login_vs_churn.png` | Login frequency vs churn |
| `plan_vs_churn.png` | Subscription plan vs churn |

## 📈 Results Summary
- Identified **3 major churn risk factors**: payment delay, low login frequency, Basic plan
- Churn rate: **44.5%** — actionable insights provided for retention strategy
