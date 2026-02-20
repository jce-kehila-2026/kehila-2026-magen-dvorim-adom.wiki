## Risk Table

This table identifies and prioritizes key risks associated with the development of the Magen Dvorim Adom system and defines mitigation plans to reduce their potential impact.


| # | Name | Description / Impact | Owner | Prob (%) | Impact (L, M, H, VH) | Risk Code | Mitigation Plan / Contingency Plan | Status |
|---|------|----------------------|-------|----------|----------------------|-----------|------------------------------------|--------|
| 1 | User data breach | Exposure of sensitive user information or hive locations, causing privacy and security issues | Development Team | 25% | VH | 1 | Implement role-based access control, secure authentication, and restrict access to sensitive data | Open |
| 2 | Incorrect bee reports | False or inaccurate reports lead to wasted volunteer effort and unreliable system data | Development Team | 20% | H | 4 | Require admin verification, allow photo uploads, and use report status tracking (pending/verified/resolved) | Open |
| 3 | System downtime | System becomes unavailable due to server or software failures | Hosting Provider | 20% | VH | 3 | Use stable hosting, perform regular backups, and implement error handling and logging | Open |
| 4 | Requirement changes | Changes in organization needs cause rework and project delays | Client (Mage Dvorim Adom) | 35% | M | 3 | Validate requirements early, maintain regular meetings, and follow an incremental development approach | Open |
| 5 | Low volunteer adoption | Volunteers do not actively use the system, reducing its effectiveness | Development Team | 45% | M | 3 | Design a simple and intuitive UI, ensure mobile compatibility, and provide basic onboarding | Open |
| 6 | Project delay | Delays in development reduce system quality or completeness | Development Team | 30% | H | 3 | Define clear task allocation, set milestones, and track progress regularly | Open |
| 7 | Mobile compatibility issues | System does not function properly on mobile devices | Development Team | 50% | H | 2 | Implement responsive design and test on common mobile devices | Open |
| 8 | Data loss | Loss of reports or historical data due to software errors or misconfiguration | Development Team | 15% | H | 4 | Perform frequent database backups and validate data persistence | Open |

## Monitoring & Review

- **Weekly review** of high-risk items  
- **Monthly review** of medium-risk items  
- **Immediate review** upon incident occurrence  

Risk statuses will be updated accordingly (Open, Mitigated, Monitoring, Occurred).

