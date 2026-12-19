# Hotel booking cancellation prediction

**Python · scikit-learn · Team project**

Can a hotel estimate cancellation risk more accurately for individual bookings than it can from historical cancellation rates alone?

A decision tree reduced the **Brier score by 32%** against the historical baseline on 17,701 held-out bookings.

## Validation design

Identical booking profiles can occur more than once. If a profile appears in both training and evaluation data, performance on familiar cases can obscure how well the model handles new ones.

I designed grouped cross-validation for 87,787 bookings and checked that the development and test sets shared no identical booking profiles.

## Reading the result

The Brier score measures the mean squared difference between a predicted probability and the actual binary outcome. Lower scores are better. The 32% improvement describes the quality of the probability estimates. It does not measure a change in the number of cancellations.

## Operational recommendation

I recommended a pilot. A useful next check would be to compare predicted and observed cancellation rates across risk bands on new bookings before using the estimates for inventory decisions.

---

[More projects by Vedang Goyal](https://github.com/weydoo)
