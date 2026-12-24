# Fit test

> Module 1 · Choose the Right Client and Pitch the Plan

Your company has one forward-deployed engineer free for the rest of 2026. Marlow and Halden Health have both asked. Score both, then recommend one.

## Six questions

For each client, yes, no or can’t tell, then one line on why.

1. **Unknown.** Is the workflow still unknown enough that someone has to work inside it to learn how it runs?
   - Marlow: Yes. The mails, chats, phone calls and personal notes aren't recorded in any system, so you only see the work by sitting with Priya.
   - Halden: Yes. Nobody has written down how referrals, scheduling or prior authorisation run, and each hospital does them differently.
2. **Worth it.** Is the value large enough to pay for an embedded engineer? A slogan is not a value.
   - Marlow: Yes. Dana funds a pilot if the median falls from 11 days to 5 and the four return reasons fall to zero, on a desk of about 40 files a month. That's a measured value, not a slogan.
   - Halden: No. "AI across patient access" is a slogan. The client has set no target number.
3. **An owner.** Will someone inside the business own the result after you leave? Name them. The person who uses it is a different role.
   - Marlow: Yes. Sam Okonkwo, onboarding operations lead, owns it if the handover fits on four pages and two analysts can run a file without the relationship manager. Priya uses it but doesn't own it.
   - Halden: Can't tell. The director of patient access retires on 15 January 2027 and no successor is named, so there is nobody to name yet.
4. **A way home.** Is what you learn on this engagement allowed to change the core product?
   - Marlow: Yes. The engagement letter says the platform team will review any pattern that shows up in more than one file, like the wrong-entity filings across nine relationship managers.
   - Halden: Yes. The platform team has agreed to take the patient record connector into the core product.
5. **An end.** Does the engagement have a fixed end date? Give the date.
   - Marlow: Yes. Friday 18 December 2026. After that the embedded engineer is gone and the desk keeps what was handed over.
   - Halden: Can't tell. 1 December 2026 to 31 March 2027, but with an option to extend, and it runs past the half.
6. **Alignment.** Does the client fit your company's values and priorities? FDE time is limited.
   - Marlow: Yes. A regulated bank, about 40 files a month, ending 18 December inside the half, and a named person signs every credit, Screen and booking decision.
   - Halden: No. It needs two engineers and Kestrel has one free, and it runs past 31 December 2026.

## One more question

**Building blocks.** Does the platform team already have the pieces this client needs, or would you build them first?
- Marlow: Mostly there. The five pilot tools already exist (`ledger.read`, `atlas.read`, `vault.lookup`, `screen.status`, `memo.draft`). No tool reads Mail, the Calendar or file contents, so those steps stay manual.
- Halden: No. There is no connector for their patient record system. About 10 weeks to build one first.

## Recommendation

Marlow. It passes all six questions: an unknown workflow, a measured value, a named owner in Sam, a way home through the platform team, an end on 18 December 2026, and a fit with our priorities. Most of the tools already exist.

Halden is declined: No on Worth it and No on Alignment. It needs two engineers when Kestrel has one, and it has no target number.
