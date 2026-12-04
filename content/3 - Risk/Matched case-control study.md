### Concept
- *Which:* a variant of the [[Case-Control study|case-control study]]
- *What is matched case-control study:* controls are selected to be similar to cases based on [[Matching|matching]] factors
	- *Caution:* This can be [[Individual matching|individual matching]] or [[Frequency matching|frequency matching]]
- *How to analyse its data:*
	- [[Conditional logistic regression model|Conditional logistic regression]]
		- *When:* Individual matching with small matched sets (e.g. 1:1 or 1:4). That means each matched set contains a small number of participants
		- *Reason:* It removes one nuisance parameter per matched set by comparing within the set. It is needed when there are many small sets. Unconditional regression there gives a biased OR
	- **Unconditional logistic regression**
		- *How:* Include the matching variables as covariates
		- *When:*
			- Individual matching with an exception: matched set are large or the matching was broad enough that sets can be collapsed into a few categories, such as age bands and sex
			- Frequency matching
		- *Reason:* It works when there are few, large strata, so the nuisance parameters are not a problem
### Interpretation
- Cases are sampled based on disease status, and controls are sampled from non-cases conditional on the matching variables of the cases
- Conditional on the matching variables and disease status, selection into the study is independent of the exposure of interest 
- The matching procedure should be applied consistently to all eligible individuals 
- In [[Individual matching|individually]] matched studies, the aim is to match every case. Cases for which no suitable control is found are typically excluded from the matched analysis, which reduces statistical power. If these cases differ systematically from the matched cases, their exclusion can introduce selection bias and limit generalisability, so the number of unmatched cases and how they differ from matched cases should be reported and examined 
- In [[Individual matching|individually]] matched studies, the number of controls per case may vary (e.g., when fewer than the intended number of suitable controls are available), and this can be handled with conditional logistic regression, provided the variation is unrelated to exposure