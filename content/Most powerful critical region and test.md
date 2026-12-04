### Motivation
- *Problem:* For general distributions, it is not always obvious which test statistic or rejection region to use. Many rejection regions can have the same size, so we need a criterion for choosing among them
- *Approach:* Fix the probability of a [[Type I error|type I error]] at $\alpha$ and, among all regions with [[Size and significance level|size]] at most $\alpha$, look for the one that minimises the probability of a [[Type II error|type II error]] at $\theta_{1}$ (equivalently, maximises the power at $\theta_{1}$)
### Definition
Assume the hypotheses are $H_{0}:\theta=\theta_{0}$ and $H_{1}:\theta=\theta_{1}$ 
- The rejection region $C$ is said to be a **most powerful critical region** of size $\alpha$ if the following conditions hold
	- $C$ has [[Size and significance level|size]] $\alpha$ *i.e.* $K_{C}(\theta_{0})=\alpha$
	- For all critical region $D$ with size $K_{D}(\theta_{0})\leq \alpha$, $K_{D}(\theta_{1})\leq K_{C}(\theta_{1})$
- The corresponding test "Reject $H_{0}$ if $\mathbf{X} \in C$" is said to be a **most powerful test** of size $\alpha$
### Interpretation
- A most powerful test of size $\alpha$ has [[Power|power]] no smaller than any other $\alpha$-level test. *Recall:* $\text{power at} \; \theta_1 = P(\text{Reject } H_0 \mid \theta = \theta_1) = K(\theta_1)$