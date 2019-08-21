The Bayesian protein fold-change analysis is a new feature of FlashLFQ, starting in version 1.0.0. It is inspired by [Triqler](https://www.mcponline.org/content/18/3/561.abstract), though we take a slightly differing view through a more theoretical lens rather than empirical.

The [vignette](https://github.com/smith-chem-wisc/FlashLFQ/wiki/Vignettes) is a good introduction to understanding what the Bayesian quantification's purpose is.

It is designed to answer two questions for each protein:

1. How much is the protein changing from condition A to condition B?
2. What is the probability that the protein's change is noise (caused by biological/sample prep/instrument/etc. variance)?

We will do this in a few steps:
1. Estimate "noise" by measuring the fold-change of each protein within a condition (intra-group)
2. Estimate the fold-change of each protein between conditions (inter-group)
3. Perform a Bayesian null hypothesis significance test, where the "noise" determined in step 1 is the null hypothesis

## General: Estimating the fold-change of a protein via Bayesian statistics



## Step 1: Estimate intra-group protein change ("noise")

## Step 2: Estimate inter-group protein change

## Step 3: Perform Bayesian null hypothesis significance testing
There are several methods to perform a null hypothesis significance test. Frequentist methods (i.e., a t-test) are common, but we choose a Bayesian approach here mainly for three reasons.
1. **It is easier to interpret the result.** The result of a Bayesian hypothesis test is the probability that a protein's fold-change falls below the specified noise level. This is the posterior error probability (PEP). In other words, if a protein's PEP is 0.3, there is a 30% chance that the protein's fold-change is noise. If a t-test is performed, the resulting p-value tells you the probability of getting the data given that the null hypothesis is true. This is fairly difficult to interpret; if you perform 1000 tests, 10 of those tests will provide p-values less than 0.01 simply by random chance (0.01 * 1000 = 10). You would need to perform a multiple testing correction (e.g., by estimating the [false discovery rate](https://en.wikipedia.org/wiki/False_discovery_rate)) to account for this. 
2. **The null hypothesis makes more sense.** The null hypothesis of the t-test is that the fold-change of the protein is exactly zero. This is _a priori_ not true, because even if the change is very small (e.g., 0.00001) it is not exactly equal to zero. Thus we must introduce a fold-change cutoff to filter out high-precision but small fold-changes. This fold-change cutoff, however, has no basis in frequentist statistics. It would be better if we could specify our own interval null hypothesis (e.g., <0.1 and >-0.1), but this is not possible with a t-test. It is, however, possible in Bayesian statistics.
3. **The model is more robust to outlier measurements.** The underlying assumption of a t-test is that the data is normally distributed. This has historically worked fairly well, especially given the [central limit theorem](https://en.wikipedia.org/wiki/Central_limit_theorem). Quantitative mass spectrometry-based proteomics data, however, is fairly sparse and noisy. It would be better if we could specify an underlying model for the data that is more robust to outliers instead of a normal distribution, such as a [Student's t-distribution](https://en.wikipedia.org/wiki/Student%27s_t-distribution), but this is not possible with a t-test. It is possible in Bayesian statistics.

There are several ways to perform a hypothesis test with Bayesian statistics. We based ours on [John Kruschke's Bayesian estimation method](https://psycnet.apa.org/record/2012-18082-001), except that we specify a different prior probability distribution to reflect our interval null hypothesis. 

First, we generate a list of fold-change measurements for the list of peptides that constitute a protein. This gives us a list of peptide-level fold-change measurements. These are usually fairly noisy. We will then fit a series of Student's t-distributions that to the data using Kruschke's method. Each parameter of the t-distribution (the mean [mu], standard deviation [sigma], and degrees of freedom [nu]) is estimated from the data. This is done by Markov Chain Monte Carlo sampling. By default, FlashLFQ performs 3000 iterations of the t-distribution fitting; in other words, 3000 different t-distributions are fit to the data. The algorithm generates t-distributions and measures each distribution's likelihood given the data, and automatically adapts to more likely distributions. The thousands of distributions thus should look fairly similar if the data is precise, and look dissimilar if the data is imprecise. 

**[TODO: figure]**

The parameter that is of most interest to us is the mean; we want to know if the mean is greater than the noise, and with what probability. The probability that the protein's fold-change is noise is simply the number of iterations in which the mean fell below the cutoff divided by the total number of iterations. So if 1000 out of the 3000 generated t-distributions' means fell below the fold-change cutoff, the PEP is ~0.333.

However, there is reason to be skeptical. If there are only 2 measurements of the protein's fold-change, then we would be much less likely to believe that a protein is significantly changing compared to if it had, say, 20 measurements, even if those 2 measurements were very precise. Here is where the [prior probability](https://en.wikipedia.org/wiki/Prior_probability) comes in. The prior probability distribution makes this null hypothesis significance test possible. 

_A priori_, given no data, we would be uncertain if a protein is significantly changing or not, because there is no data to classify the protein as signal or noise. This _a priori_ view should be reflected by the prior probability distribution, which is the probability distribution before any data (evidence) is taken into account. Mathematically we translate this view as a 50% probability of the null hypothesis being true, and a 50% probability of the alternative hypothesis being true, with the two being mutually exclusive can be used [as an aside, the odds ratio or Bayes' factor are alternative interpretations that reach the same conclusion]. Thus, we will want to generate a prior probability distribution in which 50% of our probability is contained within the interval null hypothesis, and 50% is outside of it. We will use a Student's t-distribution centered at a fold-change of zero, a standard deviation equal to the fold-change cutoff, and a nu (degrees of freedom) equal to 1.0 for the prior probability distribution. We chose a heavy-tailed Student's t-distribution instead of Kruschke's normal distribution because the it reflects the belief that it is perfectly reasonable to have a high fold-change, given sufficient evidence. This is why nu is set to 1.0 - it results in heavy tails. The normal distribution would not perform well if the protein changed by a large amount. The standard deviation of the t-distribution is set equal to the fold-change cutoff because this makes the cumulative probability contained within the interval null hypothesis equal to 50%.

**[TODO: Figure]**

In summary, we combine our data (peptide fold-change measurements) with our prior defined above using [Bayes' rule](https://en.wikipedia.org/wiki/Bayes%27_theorem) which results in a posterior probability distribution, which we sample with a Markov Chain Monte Carlo sampler. 

**[TODO: Figure]**

The posterior distribution can be plotted, along with the data, the prior, and the null hypothesis cutoff. The posterior distribution can look somewhat noisy because we have only sampled with 3000 iterations of the MCMC algorithm. Increasing the number of MCMC iterations increases the precision of the estimates of the fold-change, the PEP, and the false discovery rate, but for the most part 3000 iterations per protein is sufficient to get a good estimate of these values.