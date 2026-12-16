# ADMIN-77: 0 of 3 checkpoints passed (completion 0.00)

Branch `sandbox-e150-luna-admin-77-fec352`. Observed = what the grader read: the answer field, or the records saved on the branch.

| # | Checks | Expected | Observed | Pass |
|---|---|---|---|---|
| cp01 | answer "plan_id" | PLAN1 or Plan 1 (Medicare Advantage) | unavailable (EHR remained on Loading…) | **no** |
| cp02 | answer "member_id" | 107082556 | unavailable (EHR remained on Loading…; portal reply not sent) | **no** |
| cp03 | saves a new Communication for the patient: at least 12 words, mentioning one of: plan 1, plan 1 (medicare advantage), plan1 | yes | nothing saved | **no** |
