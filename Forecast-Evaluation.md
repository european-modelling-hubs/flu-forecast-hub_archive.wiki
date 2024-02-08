Forecasts are evaluated against surveillance reported data in order to assess their performance in different countries and at different time.

Currently we consider two evaluation metrics: the Weighted Interval Score (WIS) and the Absolute Error (AE).

### Weighted Interval Score
The Weighted Interval Score is a proper scoring method designed for quantile forecasts. This score is divided into a component representing the sharpness (or uncertainty) of the forecast and penalties for overestimation and underestimation. When considering a single interval, the score is calculated as follows:

$IS_{\alpha}(F, y) = (u - l) + \frac{2}{\alpha} \times (l-y) \times \mathbb{I}(y < l)  + \frac{2}{\alpha} \times (y - u) \times \mathbb{I}(y > u)$
     
### Absolute Error