### Discrete Probability Distributions

- A weighted average of the number of hypertensives brought under control, where the weights are the observed probabilities. The expected value, in comparison, can be written as a similar weighted average, where the weights are the theoretical probabilities:


#### Binomial Distribution
- In many instances we want to evaluate binomial probabilities for n > 20 and/or for values of p not given in Table 1 of the Appendix. For sufficiently large n, the normal distribution can be used to approximate the binomial distribution, and tables of the normal distribution can be used to evaluate binomial probabilities.

- Expected value and variance of a binomial distribution are np and npq, respectively.


#### Poisson Distribution

- Rare event
- [Proof](https://medium.com/@andrew.chamberlain/deriving-the-poisson-distribution-from-the-binomial-distribution-840cc1668239)
- If number excess 100 and enevt rate less than 0.01，can approximate Binormial
- For a binomial distribution there are a finite number of trials n, and the number of events can be no larger than n. For a Poisson distribution the number of trials is essentially infinite and the number of events (or number of deaths) can be indefinitely large, although the probability of k events becomes very small as k increases.
- For a Poisson distribution with parameter μ, the mean and variance are both equal to μ.


## Normal Distribution

### Concept

The normal distribution is the most widely used continuous distribution. It is also frequently called the Gaussian distribution, after the well-known mathematician Karl Friedrich Gauss

### Properties
- symmetry
- Large dataset can be seen as Normal Distribution
- Conversion from to standard Normal Distribution
- Normal Approximation to the Binomial Distribution when npq ≥ 5.

ANOVA

What ANOVA looks at is the way groups differ internally versus what the difference is between them. 

ANOVA calculates the mean for each of the final grading groups (HD, D, Cr, P, N) on the tutorial exercise figure - the Group Means.
It calculates the mean for all the groups combined - the Overall Mean.
Then it calculates, within each group, the total deviation of each individual's score from the Group Mean - Within Group Variation.
Next, it calculates the deviation of each Group Mean from the Overall Mean - Between Group Variation.
Finally, ANOVA produces the F statistic which is the ratio Between Group Variation to the Within Group Variation.
If the Between Group Variation is significantly greater than the Within Group Variation, then it is likely that there is a statistically significant difference between the groups.

The statistical package will tell you if the F ratio is significant or not.

All versions of ANOVA follow these basic principles but the sources of Variation get more complex as the number of groups and the interaction effects increase.