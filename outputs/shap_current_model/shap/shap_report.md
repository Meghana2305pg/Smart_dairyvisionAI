# SHAP Explainability Report

This report explains model predictions for milk yield using SHAP values computed on the final trained model.

## Top features (by mean absolute SHAP)

1. **weight** — mean |SHAP|=0.8049, mean SHAP=0.0159 (positive)

2. **age** — mean |SHAP|=0.3205, mean SHAP=-0.0025 (negative)

3. **age_weight_ratio** — mean |SHAP|=0.1137, mean SHAP=-0.0091 (negative)

4. **feed_thi_interaction** — mean |SHAP|=0.0373, mean SHAP=-0.0004 (negative)

5. **feed** — mean |SHAP|=0.0210, mean SHAP=-0.0005 (negative)

6. **feed_weight_ratio** — mean |SHAP|=0.0152, mean SHAP=-0.0046 (negative)

7. **humidity** — mean |SHAP|=0.0114, mean SHAP=0.0001 (positive)

8. **temperature** — mean |SHAP|=0.0110, mean SHAP=0.0001 (positive)

9. **temp_humidity** — mean |SHAP|=0.0082, mean SHAP=-0.0001 (negative)

10. **thi** — mean |SHAP|=0.0048, mean SHAP=0.0007 (positive)

11. **health_status** — mean |SHAP|=0.0008, mean SHAP=0.0000 (positive)

12. **thi_squared** — mean |SHAP|=0.0000, mean SHAP=0.0000 (neutral)

## Focused feature explanations

### thi
- Importance (mean |SHAP|): 0.0048
- Average contribution: 0.0007 (positive)
- Explanation: Temperature-Humidity Index captures combined heat stress — higher THI typically reduces milk yield; SHAP shows how THI shifts predictions for individual cows.

### age
- Importance (mean |SHAP|): 0.3205
- Average contribution: -0.0025 (negative)
- Explanation: Age affects production lifecycle; depending on parity/lactation stage, age can increase or decrease yield.

### weight
- Importance (mean |SHAP|): 0.8049
- Average contribution: 0.0159 (positive)
- Explanation: Body weight correlates with metabolic capacity and milk production; heavier cows often produce more, reflected in a positive SHAP sign when present.

### feed
- Importance (mean |SHAP|): 0.0210
- Average contribution: -0.0005 (negative)
- Explanation: Feed intake is a direct input; more feed generally supports higher yield, so SHAP often shows positive contributions for higher feed values.

## Engineered features

- **age_weight_ratio** — mean |SHAP|=0.1137, mean SHAP=-0.0091
- **feed_thi_interaction** — mean |SHAP|=0.0373, mean SHAP=-0.0004
- **feed_weight_ratio** — mean |SHAP|=0.0152, mean SHAP=-0.0046
- **thi** — mean |SHAP|=0.0048, mean SHAP=0.0007
- **thi_squared** — mean |SHAP|=0.0000, mean SHAP=0.0000

## How to read these results
- Mean |SHAP| indicates feature importance averaged across the dataset.
- Mean SHAP (signed) indicates whether a feature tends to push predictions up (positive) or down (negative).

Generated files:
- shap\shap_summary.png
- shap\shap_bar.png
- shap\shap_feature_importance.csv
