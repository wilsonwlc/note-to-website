### Definition
#### Single observation
Let $X$ be a [[Random variable|random variable]] with [[Probability density function (pdf)|probability density function (pdf)]] or [[Probability mass function (pmf)|probability mass function (pmf)]] $f(x;\theta)$, where $\theta$ is an unknown scalar parameter.
The **Fisher information** of $X$ with respect to $\theta$ is defined as
$$
\begin{align*} I(\theta) &= \mathbb{E}_{\theta}\left[ \left( \frac{\partial}{\partial \theta} \log f(X; \theta) \right)^{2} \right] \\ &= -\mathbb{E}_{\theta}\left[ \frac{\partial^{2}}{\partial\theta^{2}} \log f(X; \theta) \right] \end{align*}
$$

### Caution
- The second equality requires suitable **regularity** conditions, including:
    - $\log f(x;\theta)$ is twice differentiable with respect to $\theta$
    - Differentiation and integration (or summation) can be interchanged
    - The support of the distribution does not depend on $\theta$
### Interpretation
- It measures how much statistical information an observation of $X$ provides about the unknown parameter $\theta$
### Definition
#### Sample of size $n$
Let $\mathbf{X}=(X_{1},...,X_{n})$ be an iid [[Random sample|sample]] from the same distribution with pmf or pdf $f(x;\theta)$. Then the [[Likelihood function|likelihood]] of the data $L(\theta;\mathbf{X})=\prod_{i=1}^{n}f(x_{i};\theta)$
The **Fisher Information** of the sample w.r.t. the parameter $\theta$ is defined as 
$$
\begin{align*}
I_{n}(\theta) &= \mathbb{E}_{\theta}\left[\left(\frac{\partial}{\partial \theta} \log L(\theta;\mathbf{X})\right)^{2}\right] \\
&= -\mathbb{E}_{\theta}\left[\frac{\partial^{2}}{\partial \theta^{2}} \log L(\theta;\mathbf{X})\right]
\end{align*}
$$
### Property
- $I(\theta) \geq 0$ 
- $I_{n}(\theta)= nI(\theta)$
- $I(\theta) = \operatorname{Var}_{\theta}\left[\frac{\partial}{\partial \theta} \log f(X; \theta)\right]$
	- *Reason:* Under the usual regularity conditions, $\mathbb{E}_{\theta}\left[\frac{\partial}{\partial \theta} \log f(X; \theta)\right] = 0$
### When
- [[Cramér-Rao Inequality]]
- [[Maximum likelihood estimation (MLE)|Maximum likelihood estimator (MLE)]]