# Handover

> Module 6 · Write a handover pack the owner can run
> The pack Sam can run after 18 December 2026.

Replace every blank. Commit this file with the message `Write the Marlow handover.` Then close the Marlow files.

## Runbook

Four pages, enough that two analysts can run Tuesday. Link the files they open. Do not paste the whole case.

1. Run the four reads through the adapter (`ledger.read`, `atlas.read`, `vault.lookup`, `screen.status`), then `memo.draft` to write the staging draft, then `python3 evals/harbor_check.py`.
2. Read the Open blockers list on the draft. Priya acts on the waiver, the missing subsidiary financials and the related-party disclosure. Only Elena clears or escalates a Screen `review`. The analyst never clears a blocker.
3. Priya writes section 6, the recommendation, signs the memo and sends it. The draft never sends, clears or books. Nothing goes to committee while a blocker is open.

### What stays in the runbook

The edge that is this customer's policy, not a platform change: the $600,000 to Ortega Freight, a related-party payment through Lina Ortega's 30%.

## Owner

Name, and why it is not the person who uses the draft: Sam Okonkwo, onboarding operations lead, named in `marlow/engagement.md`. Priya uses the draft. The letter requires two analysts to run a file without the relationship manager, so the owner can't be her.

## Evals

The checks an operator can re-run. Dana's two numbers, and the blockers a trace has to catch.

Dana's two numbers, on 15 consecutive files: median cycle time 5 days or under (desk median 11), and zero compliance returns for the four reasons. Every trace has to catch the four blockers: missing source document, Vault file under the wrong legal entity, Screen still at `review` or `block`, and undisclosed related-party use of proceeds. Re-run with `python3 evals/harbor_check.py`.

## Access review

What is still allowed, what is still refused, and who signs: Allowed: `ledger.read`, `atlas.read`, `vault.lookup`, `screen.status`, `memo.draft` (staging draft only, at `Memo/<client id>/draft/`), run as `svc-onboarding-draft`. Refused: `screen.clear`, `ledger.book`, `memo.submit`. Elena signs Screen and the policy holes. Sam signs the off switch. Dana signs the spend.

## Off switch

Sam Okonkwo turns the draft off the same day, without the model agreeing. That hour, the relationship manager works the file by hand across the five systems. If a wrong figure has left the building, Priya tells Dana the same day.

## End date

Written in the pack: Friday 18 December 2026. After that I am gone, and Sam's desk keeps what was handed over.

## Platform note

A pattern from more than one file. The desk sample is the source. A note that only retells Harbor fails.

Vault documents filed under the wrong legal entity: 9 of the 30 returned files in the desk sample, on nine different relationship managers. It is a desk-wide pattern, not one person's habit, so it goes to the platform team for review instead of staying a local workaround. Harbor's waiver under Harbor Logistics is one example.
