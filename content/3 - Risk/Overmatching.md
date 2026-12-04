### Concept
- *What is it:* matching on a variable that should not have been matched on, or matching so extensively that it harms the study
### Type
#### Type 1
- *Cause:* Matching on a variable associated with exposure but not with disease. That variable is not a cofounder which must be associated with both exposure and disease
- *Effect:* Cases and controls become artificially similar in exposure, producing many concordant pairs, which are uninformative → The measured link between exposure and disease (*i.e.* **odds ratio**: the odds of exposure among cases to the odds among controls) shrink toward no effect at all (*i.e.* **null**). Overmatching pushes this number toward 1. The effect looks weaker than it really is → With fewer useful pairs, the result is blurrier, so the plausible range around your estimate gets wider *i.e.* the **precision** drops → The study is less able to detect a real effect *i.e.* we lost **power**
- _Example_: You study whether smoking causes lung cancer, and you match cases and controls on "owns an ashtray." Ashtray ownership is tied to smoking but does not itself cause lung cancer. Since smokers tend to own ashtrays, matching on it makes your controls smoke as much as your cases. The difference you were trying to measure disappears.
#### Type 2
- *Cause:* Matching on a variable that lies between the exposure and the disease (the sequence of steps through which the exposure leads to the disease is called **causal pathway**; the variable that sits in the middle of the chain is called **intermediate**; the variable that carries the exposure's effect on to the disease is called **mediator**)
- *Effect:* Force cases and control to be alike on a mediator → Part of true effect would be removed → The measure shrinks toward no effect *i.e.* null → The exposure looks less harmful than it really is
- *Example:* You study whether eating a lot of salt causes stroke
	- Salt raises blood pressure, and high blood pressure causes stroke
	- Causal pathway: salt → blood pressure → stroke
		- Blood pressure: intermediate & mediator
		- Salt intake: exposure
		- Stroke: disease
	- If you match cases and controls on blood pressure, they will have similar blood pressure, and most of the effect of salt (which works through blood pressure) is hidden. You may wrongly conclude salt is only weakly linked to stroke
#### Type 3
- *Cause:* Matching on a variable linked to neither exposure nor disease
- *Effect:* It adds no benefit but makes finding controls harder and costs more time and money although no bias
- **Example:** You study whether coffee drinking is linked to pancreatic cancer, and you decide to match each case to a control with the same blood type (or the same favourite colour)
	- Blood type is not related to how much coffee someone drinks
	- Blood type is not related to whether someone gets pancreatic cancer
	- So matching on it removes no distortion
	- But you now need a control with the right blood type for every case. Rare blood types make controls hard to find, the recruitment takes longer, and you may lose cases from the study for lack of a match
### Practice
- Match only on established confounders (typically age, sex)
- Keep the number of matching variables small
- Control other variables in the analysis (stratification or regression) instead of matching. This is more flexible, and you can still estimate their effects