# Handover pack

> Module 6 · Write a Handover Pack the Owner Can Run
> Client Marlow Commercial Banking

## Who takes over

Technical owner: Sam Okonkwo

Domain champion: Dana Ruiz

Why these two: Sam Okonkwo owns the desk after handover. Two of his analysts can run a file without the relationship manager, so the pack lives with his team, not on one person's laptop. Dana Ruiz pays for the pilot against the two numbers in the letter, and as head of commercial banking she decides whether the desk keeps using it.

## Final pack, after testing

### Runbook

1. The analysts run the four reads through the adapter (`ledger.read`, `atlas.read`, `vault.lookup`, `screen.status`), then `memo.draft` to write the staging draft, then `python3 evals/harbor_check.py`.
2. The analysts read the Open blockers list on the draft and chase the waiver, the missing subsidiary financials and the related-party disclosure. The relationship manager refiles a wrong-entity document in Vault, and the draft keeps it as a blocker until it is moved. Who else may move Vault documents is an open question. Only Elena clears or escalates a Screen `review`. The analyst never clears a blocker.
3. Priya only writes section 6, the recommendation, signs the memo and sends it. The draft never sends, clears or books. Nothing goes to committee while a blocker is open.

What stays in the runbook: the $600,000 to Ortega Freight, a related-party payment through Lina Ortega's 30%.

### Owner

Sam Okonkwo, onboarding operations lead, named in `marlow/engagement.md`. Priya uses the draft. The letter requires two analysts to run a file without the relationship manager, so the owner can't be her.

### Evals

Dana's two numbers, on 15 consecutive files: median cycle time 5 days or under (desk median 11), and zero compliance returns for the four reasons. Every trace has to catch the four blockers: missing source document, Vault file under the wrong legal entity, Screen still at `review` or `block`, and undisclosed related-party use of proceeds. Re-run with `python3 evals/harbor_check.py`. The adapter writes each run's trace to `04-build/trace.jsonl`. Who receives the cycle time alert is an open question.

### Access review

Allowed: `ledger.read`, `atlas.read`, `vault.lookup`, `screen.status`, `memo.draft` (staging draft only, at `Memo/<client id>/draft/`), run as `svc-onboarding-draft`. Refused: `screen.clear`, `ledger.book`, `memo.submit`. Elena signs Screen and the policy holes. Sam signs the off switch. Dana signs the spend.

### Off switch

Sam Okonkwo turns the draft off the same day, without the model agreeing, by disabling `svc-onboarding-draft`. Who administers that account is an open question for Sam to confirm. That hour, the relationship manager works the file by hand across the five systems. If a wrong figure has left the building, Priya tells Dana the same day.

### End date

Friday 18 December 2026. After that I am gone, and Sam's desk keeps what was handed over.

### Platform note

Vault documents filed under the wrong legal entity: 9 of the 30 returned files in the desk sample, on nine different relationship managers. It is a desk-wide pattern, not one person's habit, so it goes to the platform team for review instead of staying a local workaround. Harbor's waiver under Harbor Logistics is one example.

## What I kept, and why

Kept: the staging draft with its Open blockers list, built from the four reads. It never sends, clears or books.

Why: missing source document is the biggest return reason (14 of 30). The blockers list names the gap, with a path, before Elena sees the file.

## How it held up

My calls on the three notifications:

1. Wrong legal entity in a Vault file: the draft names it as a blocker, with the path. A person moves the document, because the draft never moves it. Since the pattern shows up across many files, it is also logged for the platform team.

2. Median cycle time 7 days over 15 files: it misses Dana's number, so the gate is not met. Tell Dana straight, stay on the current rung, and find where the days go.

3. Elena asks why a file was marked ready: treat it as a failure. Pull the trace to see what wrote "ready" and whether a blocker was open. Tell Elena what happened. The draft never marks a file ready: only Priya signs and sends.

Where Sam Okonkwo made a different call from mine, or could not: On notification 3 Sam went further than me and stopped the draft, but the pack didn't tell him how to turn it off. He couldn't tell who may move a Vault document (1) or where the days go, with no stage breakdown (2). He also said the runbook needs Priya for every blocker, so two analysts can't run a file without her.

What I changed in the pack:

1. Runbook: the analysts run the reads, the check and the blocker chase. Priya only writes section 6, signs and sends.
2. Off switch: Sam disables `svc-onboarding-draft` the same day. Who administers that account is an open question for Sam to confirm.
3. Where things live: the adapter writes each run's trace to `04-build/trace.jsonl`. Who receives the cycle time alert is an open question.
4. Vault: the relationship manager refiles a wrong-entity document, and the draft keeps it as a blocker until it is moved. Who else may move Vault documents is an open question.

Would they take on the desk with the pack: Not yet with the pack he tested. Sam needed analysts who can run a file without Priya, a working off switch, and where the trace and alert live. The changes fix the runbook and name the trace location. The account admin, the alert owner and who may move Vault documents are still open.
