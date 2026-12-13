# econ5200-lab18-model-evaluation

# Model Evaluation: A Metric That Chose Itself

## Objective
I compared three classifiers to see how the choice of metric, including
one based on the cost of mistakes, changes which model comes out best.

## Methodology
- I scored logistic regression, random forest and gradient boosting on
  the same test set of 3,000 rows.
- I measured each model four ways: accuracy, average precision, ROC AUC
  and expected cost, with a missed case costing 10 times a false alarm.
- I put a bootstrap interval on every score.
- I used decision curve analysis at a threshold of 1/11, which stands
  for the 10 : 1 cost ratio.
- I wrote my own paired bootstrap to put an interval on the gap between
  two models.
- I shipped a module in which every comparison of two models comes with
  a paired interval.

## Key Findings
- Three different models came out best, depending on the metric:
  - Gradient boosting on accuracy (0.8923) and average precision
    (0.6966)
  - Random forest on ROC AUC (0.8981, interval 0.8837, 0.9121)
  - Logistic regression on expected cost (0.4347)
- At the 1/11 threshold, net benefit was 0.1339 for logistic
  regression and 0.0954 for treating everyone.
- The random forest's ROC AUC lead over gradient boosting was
  0.0078, with a paired interval of 0.0020 to 0.0135.
