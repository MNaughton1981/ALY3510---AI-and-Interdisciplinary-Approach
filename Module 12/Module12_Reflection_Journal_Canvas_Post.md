**What happened.** I chose the health-care risk algorithm that Obermeyer et al. (2019) studied. Hospitals use tools like it to pick patients for extra nurse support through care-management programs. At the academic hospital studied, patients above the 97th percentile were enrolled automatically. At the same risk score, Black patients were sicker than white patients. Black patients made up only 17.7% of automatic enrollees. Correcting the gap would raise that to 46.5%.

**What caused it.** Race was never an input. The designers had the algorithm predict future health-care cost as a stand-in for need. Because of unequal access to care, less money is spent on Black patients at the same level of illness, so the model read lower spending as lower need. In our lecture's terms, that is measurement bias through a proxy variable (Shapiro, 2026). Deployment made it worse because the score decided who got scarce care. The attached figure shows the chain.

**What clicked.** I used to think biased AI mostly meant biased data or biased developers. This case shows that one design choice, picking what to predict, can do the damage even with accurate data and no bad intent. The model did what it was asked. The question was the problem.

**How it could be fairer.**
1. Ask what a label really measures. Cost is not need.
2. Audit outcomes by group. The gap showed up only when actual health was compared at each score.
3. Change the target. Retraining on measures like avoidable cost or chronic conditions significantly reduced the bias, and the manufacturer began working on a fix once alerted (Manke, 2019).
4. Keep auditing. Toolkits such as Fairlearn and AI Fairness 360 already exist for this.

**Professional connection and application.** In Module 11 I proposed ranking HVAC faults using past work orders. A building whose occupants rarely report problems would look healthy, which is the same trap. Before trusting a score like that, I would compare its predictions with inspection findings for each building. I will also ask any vendor tool three questions: what does it measure, who might be missing from the data, and who checks the results?

**Still unclear.** Who should choose the target and the fairness definition, given that our lecture showed those definitions can conflict? Here the target looks like a convenient default more than a decision anyone weighed.

*Sources:* [Obermeyer et al. (2019)](https://doi.org/10.1126/science.aax2342); [Manke (2019)](https://news.berkeley.edu/2019/10/24/widely-used-health-care-prediction-algorithm-biased-against-black-people/); Shapiro (2026).
