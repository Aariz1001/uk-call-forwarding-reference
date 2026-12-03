# Live Call Forwarding & Failover Verification Checklist

Run these six live checks after configuring any UK landline, mobile SIM, VoIP portal, or cloud PBX divert rule. Always call from an external phone (not the line being forwarded).

## 1. Direct Line Test (Destination Sanity Check)
- Dial the forwarding destination number directly (for example, your dedicated reception, overflow, or AI receptionist UK number).
- Confirm the call connects cleanly without silence, carrier errors, or authentication blocks.
- Confirm the expected post-call notification (SMS, email, webhook, or ticket) arrives for your team.

## 2. Public Number Ring-Out Test (No-Answer Divert)
- Call your public business number from a second, unrelated mobile phone.
- Do not answer on your office handset or mobile.
- Time how many seconds it rings and confirm the call diverts to the destination rather than dropping into carrier voicemail (BT 1571, EE 222, Vodafone 121, O2 901, Three 123, or PBX voicemail).

## 3. Busy-Line Test (Engaged / Declined)
- Place an active call on your main line (or set all Call Queue agents to busy / DND if testing a PBX).
- Dial the public business number from a separate phone.
- Confirm the busy rule triggers the external divert rather than playing an engaged tone or sending the caller straight to voicemail.

## 4. After-Hours Test (Opening-Hours & Holiday Schedules)
- Temporarily set the current time inside a closed window (or test during an actual closed period / bank holiday rule).
- Call the public business number from an external phone.
- Confirm the Auto Attendant or Time Diary routes immediately to the after-hours destination without ringing closed-office handsets.
- Restore the live opening-hours schedule immediately after testing if you shifted the clock for the test.

## 5. Unanswered Urgent Transfer Test (Failover & Loop Prevention)
- Trigger an urgent transfer or escalation back toward a staff duty number.
- Leave that staff line unanswered on purpose.
- Confirm the call falls back cleanly to a callback request, backup number, or duty voicemail rather than looping infinitely back into the original queue or reception line.

## 6. Documented Revert Steps
Record these details before finishing the rollout so anyone on your team can restore the previous setup in under 60 seconds:
- Previous destination or voicemail setting (e.g. "BT 1571", "Teams Queue Voicemail", or specific fallback number).
- Exact revert action:
  - **UK Mobile GSM:** Dial `##002#` to cancel all conditional and unconditional diverts, or `##61#` / `##67#` / `##62#` / `##21#` individually.
  - **BT Landline / Featureline:** Dial `#21#`, `#61#`, or `#67#` (or toggle off in Digital Voice / Cloud Voice Express portal).
  - **Cloud PBX / Teams Phone:** Screenshot or export the active Auto Attendant / Call Queue / Call Handling rule before editing.
- Named owner responsible for monthly spot checks and billing credit checks (for VoIP providers that require outbound credit for diverted legs).
