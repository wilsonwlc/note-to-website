### Definition
The **efficiency** of an [[Bias|unbiased]] estimator $\hat{\theta}$ is defined as the ratio of the [[Cramér-Rao Inequality|Cramér-Rao lower bound]] to the [[Population variance|variance]] of $\hat{\theta}$
$$
\begin{align*}
\operatorname{Efficiency}(\widehat{\theta}) &= \frac{\operatorname{CRLB}}{\operatorname{Var}(\widehat{\theta})} 
\\
&= \frac{\frac{1}{nI(\theta)}}{\operatorname{Var}(\widehat{\theta})}
\end{align*}
$$
- $n$: sample size
- $I(\theta)$: [[Fisher Information|Fisher information]] provided by one observation
- $nI(\theta)$: Fisher information provided by $n$ independent and identically distributed observations
### Property
- $0 \le \operatorname{Efficiency}(\widehat{\theta}) \le 1$
### Interpretation
- When $\operatorname{Efficiency}(\widehat{\theta}) = 1$, $\operatorname{Var}(\widehat{\theta}) = \operatorname{CRLB}$. Hence, $\hat{\theta}$ achieves the [[Cramér-Rao Inequality|Cramér–Rao lower bound]], and is an [[Efficient|efficient]] estimator. This means it  is an [[UMVUE|UMVUE]]