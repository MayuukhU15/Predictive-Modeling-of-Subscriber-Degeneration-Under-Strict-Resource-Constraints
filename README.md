
# 🔬 Predictive Modeling of Subscriber Degeneration Under Strict Resource Constraints

This repository contains a reproducible research framework designed to
evaluate machine learning methodologies for predicting subscriber churn
in telecommunications networks and optimizing retention interventions
under strict budget limitations.
 
Rather than framing the problem as a generic classification task, this
research investigates the mathematical and economic trade-offs of
targeting high-yield sub-populations under a finite resource allocation cap.

  

## 📝 Research Objectives and Methodology

  

 - ### Experimental Cohort

The study isolates **High-Value Customers (HVC)**, defined as
subscribers with monthly recurring charges above the sample median:
$$\text{Monthly Recurring Charges}> 48.20$$
This cohort is selected to study patterns of high-yield attrition.

  

 - ### Feature Synthesis
	 - We design and evaluate custom physical and behavioral interaction terms.
 - #### Equipment-to-Tenure Ratio

$$\text{eqp\\_tenure\\_ratio}=\frac{\text{Handset Age}}{\text{Subscription Tenure}}$$


This feature captures technological obsolescence relative to the subscriber's relationship lifetime.

  

 - #### Behavioral Drop-Off Ratios

$$\text{mou\\_drop\\_ratio} , \text{rev\\_drop\\_ratio}$$

These features normalize short-term behavioral drop-offs against historical baselines.

  

 - ### Algorithmic Framework

 We implement and compare tree-based boosting architectures, utilizing an optimized **HistGradientBoostingClassifier** integrated into a standardized preprocessing pipeline.

  

 - ### Constrained Optimization Simulation
 
We formulate the retention campaign as a constrained resource-allocation problem in which intervention capacity is strictly capped at:

  
$$\text{Intervention Capacity}\leq 15\times\text{N}$$
  
Where (N) is the size of the high-value customer cohort.
The empirical yield of targeted retention is evaluated under this capacity constraint.

  

## 📊 Empirical Findings

  

 - ### Model Discriminative Capacity
The gradient-boosted model achieves an **Area Under the ROC Curve (AUC)
of 0.6917** on the high-value test segment.
$$\text{AUC} = 0.6917 $$
 - ### Targeting Precision

At the strict **15% resource-capacity threshold**, with a cutoff score
of: $$\text{Churn Score}\geq 0.6362$$
the classification model achieves a targeting precision of **76.1%**, successfully isolating true-positive churners from false alarms.

  

 - ### Quantified Yield Analysis

  

Out of **4,864 active churners** in the validation set, the constrained model successfully intercepts **1,138 churn events**.

  

Under a controlled sensitivity model consisting of a **25% intervention
success rate** and a **66-month customer lifetime valuation**, the optimization yields a net economic return of:
$121,371.82
over baseline costs.


## Summary
 
This research evaluates subscriber churn prediction as a budget-constrained retention targeting problem. By focusing on high-value customers, synthesizing equipment and behavioral features, and limiting intervention capacity to 15% of the cohort, the framework quantifies both model performance and estimated economic impact.


## Dataset url
https://www.kaggle.com/datasets/mayuukhupadhyay/telecom-churn-dataset
