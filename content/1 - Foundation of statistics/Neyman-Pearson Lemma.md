### Lemma
Consider testing two [[Hypothesis|simple hypotheses]]
- $H_{0}:\theta=\theta_{0}$
- $H_{1}:\theta=\theta_{1}$
Let $L(\theta;\mathbf{X})$ denote the [[Likelihood function|likelihood]] of the data under parameter $\theta$, and $\mathcal{X}$ be the sample space
The critical region $$C = \left\{ \mathbf{X} \in \mathcal{X} \;\middle|\; \frac{L(\theta_{1}; \mathbf{X})}{L(\theta_{0}; \mathbf{X})} > k \right\}$$
for some constant $k>0$ is a [[Most powerful critical region and test|most powerful]] critical region of [[Size and significance level|size]] $\alpha=K_C(\theta_{0})$, where $K$ is the [[Power function|power function]]
The corresponding most powerful test takes the form "Reject $H_0$ if  $\frac{L(\theta_{1}; \mathbf{X})}{L(\theta_{0}; \mathbf{X})} > k$"
#### Proof
- Assume that $\mathbf{X}$ has a [[Continuous random variable|continuous distribution]]
- Suppose that $D$ is a critical region of size $\gamma=K_{D}(\theta_{0})\leq \alpha$
- For any $k>0$, $$\begin{align*} & \hspace{0.7cm} K_{C}(\theta_{1}) - K_{D}(\theta_{1}) - k(\alpha - \gamma) \\ &= K_{C}(\theta_{1}) - K_{D}(\theta_{1}) - k(K_{C}(\theta_{0}) - K_{D}(\theta_{0})) \\ &= K_{C}(\theta_{1}) - k K_{C}(\theta_{0}) - (K_{D}(\theta_{1}) - k K_{D}(\theta_{0})) \\ &= \int_{C} (L(\theta_{1}; \mathbf{x}) - k L(\theta_{0}; \mathbf{x})) d\mathbf{x} \\ &\hspace{1cm} - \int_{D} (L(\theta_{1}; \mathbf{x}) - k L(\theta_{0}; \mathbf{x})) d\mathbf{x} \\ &= \int_{\mathcal{X}} (I_{\mathbf{X} \in C} - I_{\mathbf{X} \in D}) (L(\theta_{1}; \mathbf{x}) - k L(\theta_{0}; \mathbf{x})) d\mathbf{x} \end{align*}$$
- $I_{\mathbf{X} \in C}$ is the indicator variable such that $I_{\mathbf{X} \in C} = \begin{cases} 1 & \text{if } \mathbf{X} \in C \\ 0 & \text{otherwise} \end{cases}$ and similarly for $I_{\mathbf{X} \in D}$
- If $\mathbf{X} \in C$, then $I_{\mathbf{X} \in C} = 1 \ge I_{\mathbf{X} \in D}$ (by definition of the indicator function) and $L(\theta_{1}; \mathbf{x}) - k L(\theta_{0}; \mathbf{x}) > 0$ (by definition of $C$)
- If $\mathbf{X} \notin C$, then $I_{\mathbf{X} \in C} = 0 \le I_{\mathbf{X} \in D}$ and $L(\theta_{1}; \mathbf{x}) - k L(\theta_{0}; \mathbf{x}) \le 0$
- As a result, the integrand is always non-negative and so is the integral *i.e.* $$K_{C}(\theta_{1}) - K_{D}(\theta_{1}) \ge k(\alpha - \gamma) \ge 0 \quad (\gamma \le \alpha)$$
- Hence $K_{C}(\theta_{1}) \ge K_{D}(\theta_{1})$ for every test $D$ of size at most $\alpha$, so $C$ is a most powerful critical regions of size $\alpha$
##### Caution
- *Division by zero:* The ratio $\dfrac{L(\theta_{1}; \mathbf{x})}{L(\theta_{0}; \mathbf{x})}$ is undefined where $L(\theta_{0}; \mathbf{x}) = 0$. Need to rewrite the condition as $L(\theta_1; x) > kL(\theta_0; x)$ 
- *Discrete case:* The proof is similar, with integrals replaced by summations. However, for discrete data, there may be no $k$ for which the region $C$ has size exactly $\alpha$. The lemma still holds for the size $K_C(\theta_0)$ that $C$ actually has
### Example
#### Continuous - Normal distribution
- Suppose that a [[Random sample|random sample]] $\{X_{1},X_{2},...,X_{n}\}$ from a [[Normal distribution|normal]] population $N(\mu,\sigma^{2}_{0})$ with known $\sigma_{0}$ is used to test. The sample is independent and identically distributed
- The hypotheses are $H_{0}:\mu=\mu_{0}$ VS $H_{1}:\mu=\mu_{1}$ where $\mu_{1}>\mu_{0}$
- The [[General likelihood ratio|likelihood ratio]] can be obtained $$\begin{align*} &\hspace{0.7cm} \frac{L(\mu_{1}; \mathbf{x})}{L(\mu_{0}; \mathbf{x})} \\ &= \frac{\left(2\pi\sigma_{0}^{2}\right)^{\frac{-n}{2}} \exp\left( -\frac{1}{2\sigma_{0}^{2}} \left( \sum_{i=1}^{n} (x_{i} - \bar{x})^{2} + n(\bar{x} - \mu_{1})^{2} \right) \right)}{\left(2\pi\sigma_{0}^{2}\right)^{\frac{-n}{2}} \exp\left( -\frac{1}{2\sigma_{0}^{2}} \left( \sum_{i=1}^{n} (x_{i} - \bar{x})^{2} + n(\bar{x} - \mu_{0})^{2} \right) \right)} \\ &= \exp\left( \frac{n}{2\sigma_{0}^{2}} \left( (\bar{x} - \mu_{0})^{2} - (\bar{x} - \mu_{1})^{2} \right) \right) \\ &= \exp\left( \frac{n(\mu_{1} - \mu_{0})(2\bar{x} - \mu_{0} - \mu_{1})}{2\sigma_{0}^{2}} \right) \end{align*}$$
- By the **Neyman-Pearson lemma**, a most powerful test would reject $H_{0}$ if $$\begin{align*} &\hspace{0.7cm} \exp\left( \frac{n(\mu_{1} - \mu_{0})(2\overline{X} - \mu_{0} - \mu_{1})}{2\sigma_{0}^{2}} \right) > k \\ &\Leftrightarrow \overline{X} > \frac{1}{2} \left(\frac{2\sigma_{0}^{2}}{n(\mu_{1} - \mu_{0})} \log k + \mu_{0} + \mu_{1} \right) \end{align*}$$
- $k>0$ is obtained such that the size of the test is $\alpha$ 
- In actual practice, the most powerful test can be obtained as "Reject $H_0$ if $\overline{X}>c$" such that $$\begin{align*} &\hspace{0.7cm} \alpha = P\left( \overline{X} > c \mid \mu = \mu_{0} \right) = 1 - \Phi\left( \frac{c - \mu_{0}}{\frac{\sigma_{0}}{\sqrt{n}}} \right) \\ &\Rightarrow c = \mu_{0} + z_{\alpha} \frac{\sigma_{0}}{\sqrt{n}} \end{align*}$$
	- $z_\alpha$ satisfies $\Phi(z_{\alpha}) = 1 - \alpha$ *i.e.* $z_{\alpha}$ is the upper $\alpha$ quantile of $N(0,1)$
	- *Reason:* 
		- In this example, the lemma's condition $\frac{L(\theta_{1}; \mathbf{X})}{L(\theta_{0}; \mathbf{X})} > k$ is mathematically equivalent to $\overline{X}>c$
		- The constant $c$ is a one-to-one function of $k$
		- Requiring size $\alpha$ fixes $c$, which in turn fixes $k$ uniquely
		- The two tests are identical, and we avoid computing $k$
- The most powerful test of size $\alpha$ is "Reject $H_{0}$ if $\overline{X}> \mu_{0} + z_{\alpha} \frac{\sigma_{0}}{\sqrt{n}}$"
- Similarly, if $\mu_{1}<\mu_{0}$, then $$\begin{align*} &\hspace{0.7cm} \exp\left( \frac{n(\mu_{1} - \mu_{0})(2\overline{X} - \mu_{0} - \mu_{1})}{2\sigma_{0}^{2}} \right) > k \\ &\Leftrightarrow \overline{X} < \frac{1}{2} \left(\frac{2\sigma_{0}^{2}}{n(\mu_{1} - \mu_{0})} \log k + \mu_{0} + \mu_{1} \right) \end{align*}$$
	- The most powerful test of size $\alpha$ is "Reject $H_{0}$ if $\overline{X} < \mu_{0} - z_{\alpha} \frac{\sigma_{0}}{\sqrt{n}}$"
#### Discrete - Binomial
- Suppose that a single observation $X$ from a [[Binomial distribution|binomial distribution]] $b(n,p)$ 
- The hypotheses are $H_{0}:p=p_{0}$  VS $H_{1}: p=p_{1}$ where $p_{1}>p_{0}$
- The [[General likelihood ratio|likelihood ratio]] is $$\begin{align*} \frac{L(p_{1}; x)}{L(p_{0}; x)} &= \frac{\binom{n}{x} p_{1}^{x}(1 - p_{1})^{n - x}}{\binom{n}{x} p_{0}^{x}(1 - p_{0})^{n - x}} \\ &= \left(\frac{1 - p_{1}}{1 - p_{0}}\right)^{n} \left(\frac{p_{1}(1 - p_{0})}{p_{0}(1 - p_{1})}\right)^{x} \end{align*}$$
- For $k>0$, $$\begin{align*} &\hspace{0.7cm} \left(\frac{1 - p_{1}}{1 - p_{0}}\right)^{n} \left(\frac{p_{1}(1 - p_{0})}{p_{0}(1 - p_{1})}\right)^{x} > k \\ &\Leftrightarrow n \log\left(\frac{1 - p_{1}}{1 - p_{0}}\right) + x \log\frac{p_{1}(1 - p_{0})}{p_{0}(1 - p_{1})} > \log k \\ &\Leftrightarrow x > \frac{\left(\log k - n \log\left(\frac{1 - p_{1}}{1 - p_{0}}\right)\right)}{ \log\frac{p_{1}(1 - p_{0})}{p_{0}(1 - p_{1})}} \end{align*}$$
- By **Neyman-Pearson lemma**, the test with the form "Reject $H_{0}$ if $X>c$" is a most powerful test of size $P(X>c \mid p=p_{0})$
- However, since $X$ is discrete, we may not be able to find a value of $c$ such that the test has size exactly equal to $\alpha$. For a test of size at most $\alpha$, the value of $c$ should be taken as the smallest integer such that $P(X>c|p=p_{0}) \leq \alpha$
- Suppose that $n=10$, $H_{0}:p=0.5$ vs $H_{1}:p=0.7$ at 5% significance level
	- We need to find the smallest integer $c$ such that $$\begin{align*} P(X > c \mid p = 0.5) &= \sum_{x=c+1}^{10} \binom{10}{x} (0.5)^{x} (0.5)^{10 - x} \\ &\le 0.05 \end{align*}$$
	- By trial-and-error, 
		- When $c=7$, $\sum_{x=8}^{10} \binom{10}{x} (0.5)^{10} = 0.0547 > 0.05$
		- When $c=8$, $\sum_{x=9}^{10} \binom{10}{x} (0.5)^{10} = 0.0107 < 0.05$
	- Hence, we take $c=8$ and the test becomes "Reject $H_{0}$ if $X>8$"
	- The size of the test is 0.0107