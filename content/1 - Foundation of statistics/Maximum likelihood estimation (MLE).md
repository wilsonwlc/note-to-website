### Definition
The **maximum likelihood estimator** (MLE) $\hat{\theta}_{ML}$ of $\theta$ is the value of $\theta$ that maximises the [[Likelihood function|likelihood function]]
### Practice
- We can obtain $\hat{\theta}_{ML}$ by maximising the log-likelihood function. *Reason:* The logarithm function is strictly increasing
- **Invariance principle**: for any parameter $\tau=g(\theta)$, the maximum likelihood estimator is 
$$
\hat{\tau}_{ML}=g(\hat{\theta}_{ML})
$$
- Under some **regularity** conditions,
	- Asymptotically [[Bias|unbiased]]: The MLE $\hat{\theta}_{ML}$ is approximately unbiased in large sample. *Reason:* [[MLE - Asymptotic normality|Asymptotic distribution of MLE]] and definition of [[Bias|bias]] 
	- Asymptotically [[Efficient|efficient]]: The MLE $\hat{\theta}_{ML}$ has the smallest [[Population variance|variance]] among all unbiased estimator as $n \rightarrow \infty$. *Reason:* [[MLE - Asymptotic normality|Asymptotic distribution of MLE]], [[Cramér-Rao Inequality|Cramér-Rao Inequality]] and definition of [[Efficient|efficient]]
	- [[Consistency]]: The MLE $\hat{\theta}_{ML}$ is a consistent estimator of $\theta$
	- [[MLE - Asymptotic normality|Asymptotic Normality]]: The MLE $\hat{\theta}_{ML}$ is approximately distributed as [[Normal distribution|normal]] when the sample size is large
### Caution
- The MLE may be biased in small sample
