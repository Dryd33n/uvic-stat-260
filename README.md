# <img src="https://github.com/Dryd33n/Dryd33n/blob/main/logos/uvic.png" height="25"> STAT 260: Introduction to Probability and Statistics
LaTeX files for assignments from UVic STAT 260, covering topics such as:
- **Descriptive Statistics**: Measures of central tendency and spread; variance, standard deviation, and the effect of data transformations.
- **Correlation and Association**: Computing and interpreting the correlation coefficient; assessing linear relationships between variables.
- **Discrete Distributions**: Binomial and Poisson distributions; computing probabilities and conditional probabilities.
- **Continuous Distributions**: Probability density functions; uniform, exponential, normal, and gamma distributions; integration for probability calculations.
- **Normal Distribution and Approximations**: Z-scores; normal approximation to the binomial with continuity correction.
- **Sampling Distributions and the CLT**: Central Limit Theorem; sampling distribution of the sample mean; R-based simulation and visualization.
- **Confidence Intervals**: Intervals for population means (z and t procedures) and proportions; margin of error; minimum sample size determination.
- **Hypothesis Testing**: Z-tests and t-tests for population means and proportions; p-values; one- and two-tailed tests; interpreting evidence against the null hypothesis.
- **R Programming**: Data entry, boxplots, scatterplots, histograms, and built-in distribution functions (`pbinom`, `ppois`, `pnorm`, `cor`, etc.).


### [Assignment 1](Assignment%201.pdf)
#### Question 1
- Descriptive statistics: mean, median, mode, sample variance, and standard deviation.
- Effect of scaling a dataset on the standard deviation.

#### Question 2
- Computing the correlation coefficient from paired data.
- Interpreting the strength and direction of a linear relationship.

#### Question 3
- R programming: reading data with `scan()` and producing comparative boxplots.
- Summarizing and comparing two distributions using mean and standard deviation.

#### Question 4
- R programming: creating scatterplots and computing correlation with `cor()`.
- Assessing the linearity of a relationship from a plot and correlation coefficient.

---

### [Assignment 2](Assignment%202.pdf)
#### Question 1
- Binomial distribution: computing tail probabilities with `pbinom`.
- Conditional probability using the definition $P(A \mid B) = P(A \cap B) / P(B)$.

#### Question 2
- Poisson distribution: computing probabilities with `ppois`.
- Compound events over multiple independent trials.

#### Question 3
- Continuous PDFs: evaluating probabilities via integration and substitution.

#### Question 4
- Probability of a point for continuous distributions.
- Finding the median of a continuous distribution by solving $\int f(x)\,dx = 0.5$.

#### Question 5
- Normal distribution: standardizing values and reading z-tables.
- Normal approximation to the binomial with continuity correction using `pnorm`.

#### Question 6
- Exponential distribution: computing survival probabilities.
- Memoryless property and conditional probability.

---

### [Assignment 3](Assignment%203.pdf)
#### Question 1
- Confidence intervals for a population mean with known variance (z-procedure).
- Rearranging the margin-of-error formula to determine minimum sample size.

#### Question 2
- Confidence intervals using the t-distribution with unknown variance.
- Selecting the appropriate critical value $t_{\alpha/2,\,n-1}$.

#### Question 3
- Computing sample mean and standard deviation from raw data.
- Constructing a 95% t-confidence interval.

#### Question 4
- Central Limit Theorem: approximating the distribution of $\bar{X}$ for large $n$.
- Computing probabilities for the sample mean using the normal distribution.

#### Question 5
- R simulation: generating sampling distributions of $\bar{X}$ via `rgamma` and `runif`.
- Visualizing the CLT with histograms and observing convergence to normality.

---

### [Assignment 4](Assignment%204.pdf)
#### Question 1
- Confidence interval for a population proportion.
- Computing standard error and margin of error for proportions.

#### Question 2
- Minimum sample size for a proportion confidence interval at a specified margin of error.

#### Question 3
- One-sided hypothesis test for a proportion (z-test); computing and interpreting the p-value.

#### Question 4
- Large-sample z-test for a population mean; right-tailed test with CLT justification.

#### Question 5
- Small-sample t-test for a population mean; left-tailed test; interpreting the p-value using the t-distribution.
