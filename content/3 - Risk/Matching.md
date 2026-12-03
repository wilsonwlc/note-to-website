### Concept
- *What is it:* the process of pairing or grouping subjects on the basis of pre-specified characteristics. 
	- The characteristics are called **matching factors** / **matching variables
	- Each group of matched individuals is called a **matched set**
- *When matching takes place:* at the design stage
- *Why we need it:* 
	- Control [[Confounding factor|confounding]]. *How:* Balance the distribution of matching factors between groups
	- Improve statistical [[Efficiency|efficiency]] for the exposure of interest under the condition that the matching factors are strong confounders 
- *How many covariates are used for matching:* typically few (often 1–3)
### Type
- [[Individual matching|Individual matching]]
- [[Frequency matching|Frequency matching]]
### Example
- [[Matched case-control study|Matched case-control study]]
### Practice
- *Choosing between eligible controls:* After identifying a subgroup of all controls that meet the matching criteria for an index case, randomly select the required number of controls from this subgroup
	- *Problem:* When you are matching from a pool, it often turns out that one control participant will match more than one index case *i.e.* shared controls
	- *Solution:* Randomly assign the control to one index case and run algorithms to optimise the assignment
	- *Reason:* Just randomly assigning can lead to an imbalance in the number of controls per index case 
	- *e.g.* Suppose we want match 3 controls for each index case. Index case A has 6 potential controls and index case B has 3 potential controls, of which two are also in A's subgroup. If these two shared controls are randomly assigned to either A or B, then B could end up with only 1 control
	- *Cons:* Require multiple iterations of the matching process
### Caution
- Matching does *NOT* guarantee efficiency gains. Efficiency gains occur mainly when the matching factors are strong confounders. If they are not confounders (or only weakly associated with the outcome), matching can reduce efficiency
- Matching does *NOT* automatically eliminate confounding. The analysis (*e.g.* [[Conditional logistic regression model|conditional logistic regression]] or stratified analysis) must still account for the matching
- [[Overmatching|Overmatching]] may happen