### Concept
- *What it does:* compare how well the alternative and null parameter values explain the observed data
### Definition
For testing $H_{0}: \theta= \theta_{0}$ vs $H_{1}:\theta=\theta_{1}$, the likelihood ratio is 
$$
\text{LR} = \Lambda(\mathbf{X}) = \frac{L(\theta_{1};\mathbf{X})}{L(\theta_{0};\mathbf{X})}
$$
- $L(\theta;\mathbf{x})=f(\mathbf{x};\theta)$: [[Likelihood function|Likelihood function]]
### Interpretation
- It is expected to take a large value if the alternative hypothesis is true *i.e.* large value of the likelihood ratio should lead to the rejection of the null hypothesis
- $\Lambda$ is large when the data are much more likely under $H_1$ than $H_{0}$
- Reject $H_{0}$ when $\Lambda > k$, where $k$ is chosen so that $P(\Lambda >k|H_{0})=\alpha$
### Caution
- There is alternative definition $$\text{LR} = \Lambda(\mathbf{X}) = \frac{L(\theta_{0};\mathbf{X})}{L(\theta_{1};\mathbf{X})}$$
- For this definition, $\Lambda$ is small when the data are much more likely under $H_1$ than $H_{0}$. Reject $H_{0}$ when $\Lambda < k$, where $k$ is chosen so that $P(\Lambda < k|H_{0})=\alpha$
### When
- [[Neyman-Pearson Lemma|Neyman-Pearson Lemma]]