### Concept
- *What it does:* give a lower bound to the [[Population variance|variance]] of all unbiased estimators
### Theorem
Given $n$ iid observations and an [[Bias|unbiased]] estimator $\hat{\theta}$ of a parameter $\theta$
$$Var(\hat{\theta}) \geq \frac{1}{nI(\theta)}$$
- $I(\theta)$: [[Fisher Information|Fisher Information]] from one observation
- $nI(\theta)$: [[Fisher Information|Fisher Information]] from the entire sample
- $\frac{1}{nI(\theta)}$: **Cramér-Rao Lower Bound (CRLB)**
### Example
- Given the [[Poisson distribution|Poisson distribution]] with [[Probability mass function (pmf)|pmf]] $f(x;\theta)=\frac{e^{-\theta} \theta^{x}}{x!}$ where $x=0,1,2,...$
- Hence, we have 
$$
\begin{aligned}
\log f(X;\theta) &= -\theta + X \log\theta - \log X! \\
\frac{d}{d\theta} \log f(X;\theta) &= -1 + \frac{X}{\theta} \\ 
\frac{d^{2}}{d\theta^{2}} \log f(X;\theta) &= -\frac{X}{\theta^{2}} \\
I(\theta) &= E\left( -\frac{d^{2}}{d\theta^{2}} \log f(X;\theta) \right) \\ &= E\left( \frac{X}{\theta^{2}} \right) \\ &= \frac{1}{\theta}
\end{aligned}
$$
- The Cramér-Rao Lower Bound is given by $\frac{1}{nI(\theta)} = \frac{\theta}{n}$
- By Cramér-Rao Inequality, for any **unbiased** estimator $\hat{\theta}$ of $\theta$, we have $Var(\hat{\theta}) \geq \frac{\theta}{n}$
- Assume we use the [[Sample mean|sample mean]] $\overline{X}$ as an unbiased estimator for $\theta$
	- $Var(\overline{X})=\frac{Var(X)}{n}=\frac{\theta}{n}$, so the variance of $\overline{X}$ attains the the Cramér-Rao Lower Bound. *i.e.* 
		- $Var(\hat{\theta}) \geq Var(\overline{X})$ for all unbiased estimator $\hat{\theta}$
		- $\overline{X}$ had the minimum variance among all unbiased estimator
		- $\overline{X}$ is an [[UMVUE]]
	- Since the variance of $\overline{X}$ attains the the Cramér-Rao Lower Bound, $\overline{X}$ is an [[Efficient|efficient]] estimator. An efficient estimator must be an [[UMVUE]]