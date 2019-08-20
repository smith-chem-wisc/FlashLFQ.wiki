The Bayesian protein fold-change analysis is a new feature of FlashLFQ, starting in version 1.0.0. It is inspired by [Triqler](https://www.mcponline.org/content/18/3/561.abstract), though we take a slightly differing view through a more theoretical lens rather than empirical.

The [vignette](https://github.com/smith-chem-wisc/FlashLFQ/wiki/Vignettes) is a good introduction to understanding what the Bayesian quantification's purpose is.

It is designed to answer two questions for each protein:

1. By how much is the protein changing from condition A to condition B?
2. What is the probability that the protein's change is noise (caused by biological/sample prep/instrument/etc. variance)?

We will do this in a few steps:
1. Estimate "noise" by measuring the fold-change of each protein within a condition (intra-group)
2. Estimate the fold-change of each protein between conditions (inter-group)
3. Perform a Bayesian null hypothesis significance test, where the "noise" determined in step 1 is the null hypothesis

## Estimating the intra-group noise level via empirical null

## Estimating the fold-change of a protein between conditions

## Performing a Bayesian null hypothesis significance test
There are several methods to perform a null hypothesis significance test. Frequentist methods (i.e., a t-test) are common, but we choose a Bayesian approach here mainly for three reasons.
1. **It is easier to interpret the result.** The result of a Bayesian hypothesis test is the probability that a protein's fold-change falls below the specified noise level. This is the posterior error probability (PEP). In other words, if a protein's PEP is 0.3, there is a 30% chance that the protein's fold-change is noise. If a t-test is performed, the resulting p-value tells you the probability of getting the data given that the null hypothesis is true. This is fairly difficult to interpret; if you perform 1000 tests, 10 of those tests will provide p-values less than 0.01 simply by random chance (0.01 * 1000 = 10). Because of this, you need to perform a multiple testing correction (e.g., by estimating the [false discovery rate](https://en.wikipedia.org/wiki/False_discovery_rate)). 
2. **The null hypothesis makes more sense.** Additionally, the null hypothesis of the t-test is that the fold-change of the protein is exactly zero. This is _a priori_ not true, because even if the change is very small (e.g., 0.00001) it is not exactly equal to zero. Thus we must introduce a fold-change cutoff to filter out high-precision, small fold-changes. This fold-change cutoff, however, has no basis in frequentist statistics. It would be better if we could specify our own interval null hypothesis (e.g., <0.1 and >-0.1), but this is not possible with a t-test. It is, however, possible in Bayesian statistics.
3. **The model is more robust to outlier measurements.** The underlying assumption of a t-test is that the data is normally distributed. This has historically worked fairly well, especially given the [central limit theorem](https://en.wikipedia.org/wiki/Central_limit_theorem). Quantitative mass spectrometry-based proteomics data, however, is fairly scarce and noisy. It would be better if we could specify an underlying model for the data that is more robust to outliers instead of a normal distribution, such as a [Student's t-distribution](https://en.wikipedia.org/wiki/Student%27s_t-distribution), but this is not possible with a t-test. It is possible in Bayesian statistics.

