# econ5200-lab12-instrumental-variables
Instrumental Variables: Weak Instruments, Compliers and the Exclusion Restriction

Objective

I examined how instrument strength and violations of the exclusion restriction affect the reliability of instrumental variable estimates.

Methodology

Simulated instrumental variable models with varying instrument strengths and a true causal effect of 1.0.

Compared OLS and 2SLS estimates across 500 simulations at each instrument strength.

Replicated Card's (1995) college-proximity instrument to estimate the returns to schooling.

Tested sensitivity to violations of the exclusion restriction by introducing a direct effect of the instrument on the outcome.

Wrote my own 2SLS function using two OLS regressions and used the linearmodels package as a benchmark.

Used an iv_tools.py module to estimate instrumental variable models and conduct exclusion restriction sensitivity analysis.

Key Findings

With a weak instrument and a first-stage F-statistic of 0.9, I obtained a 2SLS estimate of 1.974 and an OLS estimate of 2.018, against a true effect of 1.0.

At an instrument strength of 0.01, 98.1% of statistically significant 2SLS estimates differed from the true effect by more than 0.5.

In Card's replication, I obtained a first-stage F-statistic of 16.7, an OLS return to schooling of 0.0740, and a 2SLS return of 0.1323.

Introducing a direct instrument effect of 0.25 increased the 2SLS estimate from 0.838 to 1.395, demonstrating the consequences of violating the exclusion restriction.

I found that statistical significance and instrument strength alone do not guarantee a credible causal estimate.
