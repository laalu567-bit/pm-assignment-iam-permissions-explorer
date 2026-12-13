# pm-assignment-iam-permissions-explorer
IAM Permissions Explorer: Product Management Trainee Assignment

Candidate:M Lasya sri
Option chosen: 3, IAM Permissions Explorer

Summary

Security teams already know their cloud identities hold far more permissions than they use. What they lack is the confidence to remove them, because a wrong removal can break production.

This design helps a cloud security engineer find the riskiest identities, understand why they are risky, and remove excess permissions safely. Two ideas make the fix trustworthy: a replay check that tests the new policy against 90 days of real activity, and auto-rollback that restores the old policy if anything breaks.

Deliverables
Item	Where to find it
Problem statement and user persona	IAM_Permissions_Explorer_Submission.pdf, page 1
Write-up: features, prioritization, success metrics (1 page)	IAM_Permissions_Explorer_Submission.pdf, page 2
Bonus: development action items	IAM_Permissions_Explorer_Submission.pdf, page 3
Wireframes (3 screens, with annotations)	wireframes/ folder, and the Figma file below
Editable Figma source	IAM_Permissions_Explorer.fig
3-minute walkthrough video : [https://drive.google.com/file/d/1I2DjGLoQWKAnv0gFfHa1YfFId27GbMqI/view?usp=sharing]

Figma file:(https://www.figma.com/design/GNmyGzNW7me60mjn1ncAWU/IAM-Permissions-Explorer-%E2%80%93-PM-Trainee-Assignment?node-id=0-1&p=f&t=0T2quh1NwpbUAIGF-0
)

The user
Priya, Cloud Security Engineer. She owns posture for 46 cloud accounts and faces 12,000 unranked findings. Her real problem is not seeing risk, it is fear of breaking production, so nothing gets fixed.

The three screens
Find: risk-ranked identity list. Identities sorted by blast radius, with a bar showing permissions used vs granted and a clear next step for each (Safe fix ready, Needs review, Assign owner).
Understand: identity detail. A plain-language attack path, plus permissions grouped by purpose with usage evidence. Seasonal permissions are held back automatically ("Rare, keep").
Fix: safe-fix drawer. The exact policy change, a replay of the last 90 days, three ways to ship it (pull request, apply with watch, ask the owner), and auto-rollback.
Prioritization in one line

Trust must come before automation. The MVP is the ranked list, the attack path and the safe fix. Pull-request delivery and owner approval follow in v1.1. Trend reports and just-in-time access are deliberately left for later.

Success metrics
North star: excess permissions removed with zero incidents.
Guardrail: fixes rolled back or causing an outage stay below 2%. If the rate rises, automation pauses.
Notes

All figures in the wireframes and all metric targets are illustrative assumptions. I would validate them with user research and baseline data before building.
