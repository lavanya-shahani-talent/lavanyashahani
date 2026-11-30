# Talent Intelligence Dashboard

[Live demo](https://lavanya-shahani-talent.github.io/lavanyashahani/talent-analytics/)

Original AI-assisted portfolio prototype for Lavanya Shahani. All data is synthetic. Open index.html locally or use GitHub Pages. No dependencies or backend.

## Metrics
Hires and targets are summed. Attainment = hires / target. Offer acceptance = hires / offers (simplified closed-cohort assumption that all accepted offers become hires). Stage conversion = current / previous stage. Time to fill is weighted by hires. Function and month filters affect KPIs, funnel, trend and CSV; comparison retains both functions and honors month only.

## Capacity
Recruiters × hires per recruiter per month × months × productive capacity. Required recruiters = ceiling(target / individual effective capacity). These are scenario assumptions, not forecasts based on actual employee performance.

## Validation
Browser testing pending. Check filters, CSV export, zero capacity, invalid inputs and mobile layout. Default scenario: 4 × 3 × 3 × 0.85 = 30.6 hires, gap 14.4 against 45, 6 recruiters required.
