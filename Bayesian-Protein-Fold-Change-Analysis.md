The Bayesian protein fold-change analysis is a new feature of FlashLFQ, starting in version 1.0.0. It is inspired by [Triqler](https://www.mcponline.org/content/18/3/561.abstract), though we take a slightly differing view through a more theoretical lens rather than empirical.

You may wish to complete the [vignette](https://github.com/smith-chem-wisc/FlashLFQ/wiki/Vignettes) and take a look at the Bayesian quantification results as you read this Wiki article.

This algorithm is designed to answer two questions for each protein:

1. How much is the protein changing from condition A to condition B?
2. What is the probability that the protein's change is noise (caused by biological/sample prep/instrument/etc. variance)?

We will do this in a few steps:
1. Estimate "noise" by measuring the fold-change of each protein within a condition (intra-group)
2. Estimate the fold-change of each protein between conditions (inter-group)
3. Perform a Bayesian null hypothesis significance test, where the "noise" determined in step 1 is the null hypothesis

## General: Estimating the fold-change of a protein via Bayesian statistics
[John Kruschke's Bayesian estimation method](https://psycnet.apa.org/record/2012-18082-001)

First, we generate a list of fold-change measurements for the list of peptides that constitute a protein. This gives us a list of peptide-level fold-change measurements. These are usually fairly noisy. We will then fit a series of Student's t-distributions that to the data using Kruschke's method. Each parameter of the t-distribution (the mean [mu], standard deviation [sigma], and degrees of freedom [nu]) is estimated from the data. This is done by Markov Chain Monte Carlo sampling. By default, FlashLFQ performs 3000 iterations of the t-distribution fitting; in other words, 3000 different t-distributions are fit to the data. The algorithm generates t-distributions and measures each distribution's likelihood given the data, and automatically adapts to more likely distributions. The thousands of distributions thus should look fairly similar if the data is precise, and look dissimilar if the data is imprecise. 

## Step 1: Estimate intra-group protein change ("noise")
Now that we can estimate a protein's fold-change between any set of samples, let's put it to work. We first want to try to estimate what is considered to be a non-important change for a protein. For example, if a protein is very confidently changing by 0.01 log2 units, we may not really care; this is very close to no change. We could impose some lower limit on the magnitude of the change that we care about (a "fold-change cutoff"). However, it would be best if we had some algorithmic or quantitative way to figure out what this cutoff should be. We will use an [emperical null](https://pubs.acs.org/doi/abs/10.1021/acs.jproteome.5b00200) strategy for this. The basic premise is that if we analyze several samples that are from the same condition, any difference in these samples should be considered noise (aggregated and originating from various sources, such as biological variance, sample preparation, shot noise, etc.). For example, if we wanted to know how a particular drug affected _E. coli_ proteins quantitatively, we might have 3 samples of no treatment and 3 samples treated with the drug. Variance within the "no treatment" or within the "treatment" samples would be considered noise, because these samples are nominally identical.

Specifically, FlashLFQ first estimates the fold-change of each protein between samples within a condition (sample 1 to sample 2, sample 2 to sample 3, etc.). This is performed for both the control and treatment conditions with 500 MCMC iterations per protein. All of the protein fold-changes between each sample pair are aggregated into a single list. The standard deviation of this distribution is estimated by taking the [interquartile range](https://en.wikipedia.org/wiki/Interquartile_range) and dividing by [1.34896](https://mathbitsnotebook.com/Algebra2/Statistics/STstandardNormalDistribution.html). The emperical null hypothesis (i.e., the "fold-change cutoff") is set at 3 times this estimated standard deviation. This is a heuristic; future versions of FlashLFQ may alter this specific calculation, but the principle will likely largely stay the same.

If there is only one sample per condition, it is more challenging to create an emperical null hypothesis. In this case, we estimate the standard deviation of the protein fold-changes between the conditions (inter-group) as above, and multiply by 3 to get the fold-change cutoff. This assumes that most proteins are not supposed to be changing. Naturally, it is probably better to have more than one sample per condition.

## Step 2: Estimate inter-group protein change
This step is fairly straightforward. We simply estimate the fold-change of each protein between the samples of the two conditions (i.e., samples of condition A vs. samples of condition B).

## Step 3: Perform Bayesian null hypothesis significance testing
Frequentist methods to perform null hypothesis significance testing (i.e., a t-test) are commonly used in proteomics, but we choose a Bayesian approach here mainly for three reasons:
1. **It is easier to interpret the result.** The result of a Bayesian hypothesis test is called a _posterior error probability (PEP)_. This is the probability that a protein's fold-change falls below the specified noise level. In other words, if a protein's PEP is 0.3, there is a 30% chance that the protein's fold-change is noise (symbolically annotated as P(H<sub>0</sub>|D), or probability that the null hypothesis is true given the data). If a t-test is performed instead, the resulting p-value tells you the probability of getting the data given that the null hypothesis is true (symbolically, P(D|H<sub>0</sub>)). This is fairly difficult to interpret; if 1000 tests were performed, 10 of those tests will provide p-values less than 0.01 simply by random chance (0.01 * 1000 = 10). You would need to perform a multiple testing correction (e.g., by estimating the [false discovery rate](https://en.wikipedia.org/wiki/False_discovery_rate)) to account for this. The FDR is certainly more understandable than the p-value, but the p-value itself is still difficult to interpret. 
2. **The null hypothesis makes more sense.** The null hypothesis of the t-test is that the fold-change of the protein is exactly zero. This is _a priori_ not true, because even if the change is very small (e.g., 0.01) it is not exactly equal to zero. Thus we must introduce a fold-change cutoff to filter out high-precision but unimportant fold-changes. This fold-change cutoff, however, has no basis in frequentist statistics. It would be better if we could specify our own interval null hypothesis (e.g., <0.1 and >-0.1), but this is not possible with a t-test. It is, however, possible in Bayesian statistics.
3. **It is more robust to outlier measurements.** The underlying assumption of a t-test is that the data is normally distributed (the [central limit theorem](https://en.wikipedia.org/wiki/Central_limit_theorem) works pretty well, if you have enough data). Quantitative mass spectrometry-based proteomics data, however, is fairly sparse and noisy. It would be better if we could specify an underlying model for the data that is more robust to outliers instead of a normal distribution, such as a [Student's t-distribution](https://en.wikipedia.org/wiki/Student%27s_t-distribution), but this is not possible with a t-test. It is possible in Bayesian statistics.

There are several ways to perform a hypothesis test with Bayesian statistics. We based ours on Kruschke's estimation (linked above), except that we specify a different prior probability distribution for the mean. We will no longer use a weak/diffuse prior for the mean, but rather a specifically chosen prior to reflect the theoretical principles behind a null hypothesis significance test. We will also incorporate the fact that the null hypothesis is an interval, rather than a single value (e.g., [-0.2 to 0.2] instead of exactly zero).

_A priori_, given no data, we would be uncertain if a protein is significantly changing or not, because there is no data to classify the protein as signal or noise. This view should be reflected by the prior probability distribution, because it is the probability distribution before any data (evidence) is taken into account. Mathematically we translate this to a 50% probability of the null hypothesis being true, and a 50% probability of the alternative hypothesis being true, with the two being mutually exclusive. Thus, we will want to generate a prior probability distribution in which 50% of our probability is contained within the interval null hypothesis, and 50% is outside of it. We will use a Student's t-distribution centered at a fold-change of zero, a standard deviation equal to the fold-change cutoff, and a nu (degrees of freedom) equal to 1.0 for the prior probability distribution. We chose a heavy-tailed Student's t-distribution instead of Kruschke's normal distribution because the it reflects the belief that it is perfectly reasonable to have a large fold-change, given sufficient evidence. The normal distribution would not perform well if the protein changed by a large amount. This is why nu is set to 1.0 - it results in heavy tails. The sigma (standard deviation) of the t-distribution is set equal to the fold-change cutoff because this makes the cumulative probability contained within the interval null hypothesis equal to 50%.

<p align="center">
  <img width="350" src="https://user-images.githubusercontent.com/24705713/63456854-72269800-c415-11e9-9232-71aea546aef2.png">
</p>

Once we have specified our priors, we then perform the same MCMC sampling method as described above. The parameter that is of most interest to us is the mean; we want to know if the mean of the measurements is greater than the noise, and with what probability. The probability that the protein's fold-change is noise is the number of MCMC iterations in which the mean fell below the cutoff divided by the total number of MCMC iterations performed. So if 1000 out of the 3000 generated t-distributions' means fell below the fold-change cutoff, the PEP is ~0.333.

In summary, we take our data (peptide fold-change measurements) and combine it with the prior probability distribution using [Bayes' rule](https://en.wikipedia.org/wiki/Bayes%27_theorem), resulting in a posterior probability distribution. We sample this distribution with a Markov Chain Monte Carlo algorithm. More MCMC samples results in a more precise estimate of the posterior probability distribution, at the cost of increased computation time. 

### Examples
The posterior distribution can be plotted, along with the data, the prior, and the null hypothesis cutoff, for visual inspection. The posterior distribution can look somewhat noisy with relatively few iterations of the MCMC algorithm and a broad posterior distribution. Increasing the number of MCMC iterations increases the precision of the estimates of the fold-change, the PEP, and the false discovery rate, but 3000 iterations per protein is generally sufficient to get a good estimate of these values.

The following are three example plots of the posterior probability distribution (in blue) along with the peptide-level fold-changes (i.e., the data, in red) for the peptides assigned to the annotated protein. The data is from the vignette. 300000 MCMC iterations were performed so that the probability distributions appear more smooth. The probability distribution was binned in 0.01 fold-change increments.

<p align="center">
  <img width="350" src="https://user-images.githubusercontent.com/24705713/63448081-d724c280-c402-11e9-958f-a9ecb8e0d8bb.png">
</p>

<p align="center">
  <img width="350" src="https://user-images.githubusercontent.com/24705713/63448091-dd1aa380-c402-11e9-95a9-982948e2331b.png">
</p>

<p align="center">
  <img width="350" src="https://user-images.githubusercontent.com/24705713/63448098-e277ee00-c402-11e9-83f8-3c20a2687e55.png">
</p>