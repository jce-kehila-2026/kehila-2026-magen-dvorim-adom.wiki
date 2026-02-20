## Risk Table

| # | Description / Impact | Prob (%) | Impact (L, M, H, VH) | Risk Code | Mitigation Plan / Contingency Plan | Status |
|---|---------------------|----------|----------------------|-----------|------------------------------------|--------|
| 1 | Incorrect or false bee reports submitted by users, leading to wasted volunteer effort and unreliable data | ?% | H | R1 | Require admin verification before reports are marked active; allow photo uploads; use report status (pending/verified/resolved) | Open |
| 2 | Data loss or system downtime due to software bugs, server issues, or deployment errors | 20% | VH | R2 | Perform regular database backups; use stable hosting; implement basic error handling and logging | Open |
| 3 | Exposure of sensitive data such as hive locations or user information | 15% | VH | R3 | Apply role-based access control; restrict visibility of exact locations; secure authentication and authorization | Open |
| 4 | Misalignment between system features and the organization’s actual needs due to unclear requirements | 30% | H | R4 | Hold periodic meetings with the organization; validate requirements early; present demos before final delivery | Open |
| 5 | Low adoption or inconsistent usage by volunteers due to usability issues or preference for existing tools | 40% | M | R5 | Design a simple and intuitive UI; ensure mobile-friendly access; provide short onboarding instructions | Open |
| 6 | Team delays or uneven workload distribution affecting delivery timelines | 25% | M | R6 | Define clear task assignments; set internal milestones; use version control and regular progress tracking | Open |


## Monitoring & Review

- **Weekly review** of high-risk items  
- **Monthly review** of medium-risk items  
- **Immediate review** upon incident occurrence  

Risk statuses will be updated accordingly (Open, Mitigated, Monitoring, Occurred).

This risk assessment focuses on risks identified during system development and initial deployment and is reviewed periodically throughout the project lifecycle.
