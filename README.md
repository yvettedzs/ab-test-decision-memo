## Recommendation

**Roll out Promotion 1.** It's the only campaign with both statistical significance and adequate statistical power behind its advantage. It's worth an estimated **$43k more in sales per location** over a 4-week window compared to Promotion 2.

Promotion 3 should **not** be ruled out yet.  

## The Setup

A fast-food chain trialed three promotional campaigns for a new menu item across 137 store locations (one promotion per location, 4 weeks of sales data each).  
The question: which campaign should the chain commit to chain-wide?

| Promotion | Locations | Mean sales/location (4 wks) |
|---|---|---|
| 1 | 43 | $232.4k |
| 2 | 47 | $189.3k |
| 3 | 47 | $221.5k |

## Why Promotion 1

- An ANOVA across all three groups confirms real differences exist (F=5.85, p=0.004). This isn't just sampling noise.  
- In a pairwise test **Promotion 1 beats Promotion 2** decisively: p=0.0013 at a 99% confidence threshold, with a large practical effect size (Cohen's d=0.71). This isn't just statistically real. It's also large enough in dollar terms to matter for the business.  
- We used a 99% confidence threshold (rather than the usual 95%) throughout, specifically because we're running three separate pairwise comparisons. Testing three pairs at once inflates the odds that one comparison looks significant purely by chance. Raising the bar to 99% keeps that risk in check.
- Before trusting any of this we checked whether the uneven group sizes (43 vs 47 vs 47) signaled a broken randomisation process. They didn't: a formal test on the allocation itself came back clean (p=0.89) so the imbalance is just normal noise, not a red flag.
</br>  

## What the Experiment Cannot Yet Confirm

Promotion 1 also outsold Promotion 3 by about $11k/location, and Promotion 3 outsold Promotion 2 by about $32k/location. However, **neither difference reached statistical significance** at our threshold.

The naive reading is "no real difference."  
The more accurate reading, backed by a power analysis: **the trial simply wasn't big enough to tell.** The Promotion-1-vs-3 test had only a ~4% chance of detecting the effect size it actually observed; the Promotion-2-vs-3 test had ~45%, which is closer to a coin flip than a confident "no." Both fall well short of the 80% power convention.  
In plain terms: absence of proof is not proof of absence here, and Promotion 3 could plausibly still be a contender.  

## Recommendations for a Future Experiment Design

- **Size the trial before running it**, using a target minimum detectable effect (MDE) and power calculation, rather than an ad hoc split. The notebook's power analysis (Section 9) shows what sample sizes would have been needed to confidently resolve the Promotion 1 vs 3 question.
- **Fix the sample imbalance intentionally.** Not because it broke anything here but because equal allocation maximises the power of every pairwise comparison for a given total sample size.
- **Run a focused follow-up** comparing Promotion 1 vs Promotion 3 only, sized to the MDE from this analysis before finalising the decision to discard Promotion 3.

## Method summary

Sample Ratio Mismatch (SRM) check, normality (Shapiro-Wilk) and equal-variance (Levene's) assumption checks, one-way ANOVA, Tukey HSD + Welch's pairwise t-tests, Cohen's d effect sizes, and retrospective power/MDE analysis — all reproducible in [fast_food_campaign_ab_testing.ipynb](./fast_food_campaign_ab_testing.ipynb). Originally scoped with SQL against a warehouse table; queries preserved in the [Appendix](#appendix-original-sql) below for reference.  

## Appendix: SQL Queries


-- Total revenue for the 4-week trial period, per location  
SELECT  
  promotion,  
  location_id,  
  ROUND(SUM(sales_in_thousands), 2) AS total_sales  
FROM `wa_marketing_campaign`  
GROUP BY promotion, location_id  
ORDER BY promotion, location_id;   


-- Aggregate stats per promotion (mean, median, stddev, min, max, range)  
WITH location_total_sales AS (  
  SELECT promotion, location_id, SUM(sales_in_thousands) AS total_sales  
  FROM `wa_marketing_campaign`  
  GROUP BY promotion, location_id  
),  
medians AS (  
  SELECT promotion, location_id, total_sales,   
    PERCENTILE_CONT(total_sales, 0.5) OVER (PARTITION BY promotion) AS median_sales  
  FROM location_total_sales  
)  
SELECT  
  promotion,  
  COUNT(location_id) AS num_locations,  
  ROUND(AVG(total_sales), 2) AS avg_sales,  
  ROUND(median_sales, 2) AS median_sales,  
  ROUND(STDDEV_SAMP(total_sales), 2) AS stddev_sales,  
  ROUND(MAX(total_sales), 2) AS max_sales,  
  ROUND(MIN(total_sales), 2) AS min_sales,  
  ROUND(MAX(total_sales) - MIN(total_sales), 2) AS range_sales  
FROM location_total_sales  
JOIN medians USING (promotion, location_id, total_sales)  
GROUP BY promotion, median_sales  
ORDER BY promotion;  
​