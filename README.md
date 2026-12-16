# 📞 SyriaTel Customer Churn Prediction

![Python](https://img.shields.io/badge/Python-272D78?style=flat-square&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-272D78?style=flat-square&logo=scikitlearn&logoColor=white)
![Random Forest](https://img.shields.io/badge/Random_Forest-3386C7?style=flat-square)
![Classification](https://img.shields.io/badge/Classification-2EC4B6?style=flat-square)

**3,333 telecom customers, 14.5% churn. Customers who call customer service four or more times churn at 52%, and international plan holders at 42%. A tuned Random Forest predicts churn with 96.7% accuracy.**

![SyriaTel](https://user-images.githubusercontent.com/116062465/218259787-663028fe-fecb-4461-a472-08971c85394f.png)

---

## 📌 Business Problem

Keeping a customer is far cheaper than winning a new one, and telecom customers can switch providers easily. SyriaTel wants to:

1. Predict which customers are likely to leave.
2. Understand what drives churn.
3. Act early to keep customers at risk.

---

## 📁 Data

| Item | Detail |
|:--|:--|
| Source | [Churn in Telecoms dataset (Kaggle)](https://www.kaggle.com/datasets/becksddf/churn-in-telecoms-dataset) |
| Customers | 3,333 |
| Features | 20, covering account length, plans, call minutes, calls and charges by time of day, and customer service calls |
| Target | Churn (483 customers, 14.5%) |

No missing values or duplicates were found. Outliers were kept because they carry real customer behaviour.

---

## 🧠 Approach

1. **Data cleaning:** checked data types, missing values, duplicates and outliers.
2. **Exploratory analysis:** churn by plan type, call usage, charges and customer service contact.
3. **Feature preparation:** label-encoded the plan fields, dropped identifiers (phone number, state, area code) and account length, and scaled features.
4. **Modelling:** compared five classifiers (Random Forest, Decision Tree, KNN, Logistic Regression and Naive Bayes), then tuned the strongest with randomised and grid search.
5. **Evaluation:** accuracy, log loss and feature importance on a held-out test set.

---

## 📊 Key Findings

### Churn drivers

| Customer group | Churn rate |
|:--|--:|
| All customers | 14.5% |
| 4 or more customer service calls | **51.7%** (vs 11.3% for 3 or fewer) |
| International plan | **42.4%** (vs 11.5% without) |
| Over 250 day-time minutes | **47.0%** (vs 10.3% at 200 or fewer) |
| Voice mail plan | 8.7% (vs 16.7% without) |

Customers who churn also pay more on average: $65.36 in total charges, against $58.45 for those who stay.

### Model performance

| Model | Test accuracy |
|:--|--:|
| **Random Forest (final, tuned)** | **96.7%** |
| Decision Tree (tuned) | 92.2% |
| KNN (k = 5) | 90.6% |
| Naive Bayes | 87% |
| Logistic Regression | 85% |
| Baseline (predict no one churns) | 85.5% |

The final Random Forest beats the baseline by more than 11 points, with a log loss of 0.34.

---

## 💡 Recommendations

1. **Treat the third service call as an alarm.** Route customers with three or more calls to a retention team with a targeted offer, such as a free month.
2. **Reprice the international plan.** Plan holders churn almost four times as often as everyone else, which points to poor value for money.
3. **Reward heavy daytime users.** Customers with high day-time usage pay the most and churn the most, so loyalty pricing for them protects high-value revenue.
4. **Promote the voice mail plan.** Customers with it churn at half the rate of those without.
5. **Invest in customer service training** to fix problems on the first call.

---

## ⚠️ Limitations & Next Steps

- With only 14.5% of customers churning, accuracy alone flatters the model. Next steps are to report recall and precision for churners and tune the decision threshold to the cost of a missed churner.
- The dataset is a single snapshot, with no contract, tenure history or pricing change data.

---

## 📂 Repository Contents

| File | Description |
|:--|:--|
| `SyriaTel Customer Churn.ipynb` | Full analysis and modelling notebook |
| `bigml_59c28831336c6604c800002a.csv` | Dataset |
| `SyriaTel Customer Churn Data Report.pdf` | Written data report |
| `SyriaTel Customer Churn.pdf` | Presentation slides |

---

## 🛠️ Tools

- **Python (Pandas, NumPy, Matplotlib, Seaborn)**
- **Scikit-learn** for modelling and hyperparameter tuning
- **Jupyter Notebook**

---

<sub>Part of Patience Anono's analytics portfolio. See more at [padataanalytics.com](https://www.padataanalytics.com) and [github.com/PatienceAnono](https://github.com/PatienceAnono).</sub>
