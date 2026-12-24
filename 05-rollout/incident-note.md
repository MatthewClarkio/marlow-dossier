# Incident note

> Module 5 · Drive adoption with a staged rollout
> Marlow go-live, Monday. Written outside the Lab 2 page, from the learner's answers.

## What happened, and when

On Monday from 00:02, every Screen call from the pilot timed out after 30 seconds with no answer. Northline had switched off the old v2 feed at midnight on Sunday and moved to v3. The notice reached compliance and Marlow IT, but the pilot was not updated. The system marked every file review with no case number. Priya found it at 09:30.

## Who and what it affected

All four drafts in the 09:04 go-live run: Pemberton, Harbor, Copperline and Ridgeway. Priya Shah was the user affected. Pemberton was due at committee at 14:00 and was held. No wrong status reached a client or the committee.

## What we have done

Triaged as Fix today: Screen returned nothing, but no wrong status reached a client. Told Priya to hold Pemberton. Sent Elena the evidence (the trace showing the 30-second Screen timeout, and the run history showing the first failure at 00:02) and asked her to get Marlow IT to point the pilot at the v3 feed.

## What happens next

Marlow IT points the Screen feed at v3. Then test one file, re-draft every file from the outage, and check Priya's screen with her. Pemberton should show clear. Harbor and Copperline will still show review, because those reviews are real. Add an alert when Screen stops answering, so a failure is caught at 00:02, not 09:30. The time of the fix is not recorded in this note.

## When you will hear from us again

Priya hears from me by 12:30, before the 14:00 committee. Dana Ruiz gets this note today and an update once the fix is confirmed.
