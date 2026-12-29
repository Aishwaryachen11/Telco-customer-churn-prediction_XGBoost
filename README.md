# Who is about to leave?

About 1 in 4 customers in this telecom dataset cancelled. I trained models to spot them early, and checked whether the fancy one was worth it.

[**Open the notebook**](Customer_churn_XGBoost%2C_Random_Forest.ipynb)

## What it's good for

If you can only phone some of your customers, start with the riskiest:

| Call the riskiest... | Reach this many of the leavers |
|---|---|
| 10% | 29% |
| 20% | 51% |
| 30% | 67% |

## The race

Tested on 1,409 customers the models had never seen:

| Model | Leavers caught | Right when it says "leaving" | ROC AUC |
|---|---|---|---|
| Logistic regression | 56% | 66% | 0.842 |
| Logistic regression, weighted | 78% | 50% | 0.842 |
| Random forest | 50% | 62% | 0.816 |
| XGBoost, default | 51% | 60% | 0.822 |
| **XGBoost, weighted and tuned** | **80%** | **52%** | **0.848** |

"Weighted" means telling the model that missing a leaver is worse than a false alarm.

**The fancy model wins, but only just.** Most of the jump in leavers caught comes from the weighting, which works on the simple model too. The gap between the top two is 0.007, with a 95% range of 0.000 to 0.013.

## Why do people leave?

![Contract type and tenure matter most](what-drives-churn.png)

Contract type matters most. On monthly contracts, 43% left. On two-year contracts, 3% did. New customers are also the most at risk: 47% left within their first year.

These are patterns, not causes. Moving someone to a long contract might not change their mind.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook
```

## What to keep in mind

- It's a sample dataset from IBM, about a made-up company.
- An earlier version of this project compared a weighted XGBoost with unweighted rivals, which made it look better than it was. This version fixes that.

Data: [IBM's Telco Customer Churn sample](https://github.com/IBM/telco-customer-churn-on-icp4d).
