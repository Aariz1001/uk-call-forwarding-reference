# UK Call Forwarding Reference

Practical reference for UK business call diversion, GSM shortcodes, Microsoft Teams Phone routing, PBX failover rules, and live verification testing.

Built for UK SMEs, IT administrators, and voice integrators who need calls to divert reliably without dropping into carrier voicemail or creating routing loops.

## Contents

- [GSM Conditional & Unconditional Shortcodes](#gsm-conditional--unconditional-shortcodes)
- [The Voicemail vs Divert Ring-Timer Trap](#the-voicemail-vs-divert-ring-timer-trap)
- [Microsoft Teams Phone Checklist](#microsoft-teams-phone-checklist)
- [UK Carrier & PBX Reference Table](#uk-carrier--pbx-reference-table)
- [Machine-Readable Dataset](#machine-readable-dataset)
- [Live Failover Verification Checklist](#live-failover-verification-checklist)

---

## GSM Conditional & Unconditional Shortcodes

Most UK mobile networks (EE Business, Vodafone UK, O2 Business, and Three UK on Pay Monthly plans) support standard GSM supplementary service codes entered from the phone dialler.

Format destination numbers in E.164 international format (`+44` with the leading `0` dropped, for example `+447700900123`). On some handsets, temporarily turning off Wi-Fi Calling helps if the network rejects a shortcode.

| Rule | Activate | Check Status | Cancel |
| --- | --- | --- | --- |
| **No Answer (Conditional)** | `**61*<number>*11*<seconds>#` | `*#61#` | `##61#` |
| **When Busy (Conditional)** | `**67*<number>#` | `*#67#` | `##67#` |
| **When Unreachable (Off / No Signal)** | `**62*<number>#` | `*#62#` | `##62#` |
| **All Calls (Unconditional)** | `**21*<number>#` | `*#21#` | `##21#` |
| **Cancel All Forwarding** | - | - | `##002#` |

Notes on `**61*<number>*11*<seconds>#`:
- `<seconds>` must typically be a multiple of 5 between `5` and `30` (`5`, `10`, `15`, `20`, `25`, `30`).
- `11` specifies the voice teleservice code. Some UK networks also accept `**61*<number>**<seconds>#` or `**61*<number>#` (using the network default timer).

---

## The Voicemail vs Divert Ring-Timer Trap

The most common failure when setting up a no-answer divert on a UK business number is a race between **carrier voicemail** and the **no-answer forwarding timer**:

1. UK mobile and landline carriers frequently trigger voicemail by default at **15 to 20 seconds** (roughly 4 to 6 rings).
2. If you configure a no-answer divert for **25s or 30s**, the carrier's own voicemail answers first and the divert never fires.
3. Similarly, on cloud PBXs (Gamma Horizon, 3CX, RingCentral, Voipfone), an extension-level voicemail timeout or an active "Forward all calls" rule can silently override conditional overflow rules.

### How to avoid the trap
- Set your no-answer divert timer to **10s or 15s** (below the carrier voicemail window), or disable carrier voicemail entirely if the forwarding target handles missed calls.
- On BT landlines, check whether **BT Answer 1571** or **Cloud Voice voicemail** answers before your divert ring count.
- Always run a live ring-out test from a second phone to confirm who answers first.

---

## Microsoft Teams Phone Checklist

When forwarding overflow or after-hours calls from Microsoft Teams Phone to an external UK PSTN number, verify all four items in the Microsoft Teams Admin Center:

1. **Auto Attendant after-hours external routing:** Confirm the business-hours and holiday schedules route out-of-hours calls to the external phone number rather than a closed greeting or voicemail box.
2. **Call Queue overflow, timeout, and no-agent rules:** Set explicit external PSTN destinations for **Call overflow handling**, **Call timeout handling**, and (if applicable) **No agents opted in**, with timeout shorter than any user-level voicemail pickup.
3. **Outbound calling licences and Voice Routing Policy:** Confirm the resource account or calling setup has the required Phone System / Calling Plan, Operator Connect, or Direct Routing trunk capacity and an assigned **Voice Routing Policy** permitted to dial external UK numbers.
4. **Loop-prevention rule for urgent transfers:** Never send urgent or staff transfers back to the same public number or Call Queue that feeds the divert. Use a dedicated direct staff number or separate escalation group so an unanswered transfer cannot loop infinitely.

---

## UK Carrier & PBX Reference Table

| Provider | Category | No Answer | Busy | After Hours | Primary Divert Mechanism | Official Docs |
| --- | --- | --- | --- | --- | --- | --- |
| **BT Business (Landline / Digital Voice / Cloud Voice Express)** | Business Landline & Cloud Voice | Yes | Yes | Yes | Featureline/PSTN codes (`*21*`, `*61*`, `*67*`) or Cloud Voice / My BT portal | [BT Business Help](https://business.bt.com/help/article/using-call-diversion-to-forward-calls/) |
| **Microsoft Teams Phone** | Cloud PBX / UCaaS | Yes | Yes | Yes | Auto Attendant after-hours & Call Queue overflow/timeout to external PSTN | [Microsoft Learn](https://learn.microsoft.com/en-us/microsoftteams/aa-cq-design-call-flows) |
| **EE Business** | UK Mobile Network | Yes | Yes | No (PBX needed) | GSM shortcodes (`**61*`, `**67*`, `**62*`, `**21*`) or handset settings | [EE Business Help](https://business.ee.co.uk/help/ee-getting-started/manage-call-diverts/) |
| **Vodafone UK** | UK Mobile Network | Yes | Yes | No (PBX needed) | GSM shortcodes in `+44` format (Pay Monthly; turn off Wi-Fi Calling if needed) | [Vodafone UK Help](https://www.vodafone.co.uk/help/mobile/how-do-i-manage-call-diverts) |
| **O2 Business** | UK Mobile & Business Voice | Yes | Yes | No (mobile) | GSM shortcodes on mobile, My O2 Business portal, or fixed-line diverts | [O2 Business Help](https://o2business.co.uk/help-centre/voice/analogue-lines-calls/analogue-call-diverts/) |
| **Three UK** | UK Mobile Network | Yes | Yes | No (PBX needed) | Device Call Forwarding settings or standard GSM shortcodes in `+44` format | [Three Support](https://www.three.co.uk/support) |
| **Gamma Horizon** | Hosted Cloud PBX | Yes | Yes | Yes | Horizon Web Portal (`Call Setup > Call Handling`) or `*72`/`*90`/`*92` codes | [Gamma Horizon Support](https://gammagroup.co/support/user-support-and-training/horizon/) |
| **3CX** | IP PBX / Cloud PBX | Yes | Yes | Yes | 3CX Web Client status rules & Management Console Office Hours rules | [3CX User Manual](https://www.3cx.com/user-manual/call-forwarding/) |
| **RingCentral UK** | Cloud PBX / UCaaS | Yes | Yes | Yes | App `Call rules` or Admin Portal `Call Handling & Forwarding` | [RingCentral Support](https://support.ringcentral.com/article-v2/Forwarding-calls-external-number.html?brand=RC_UK&product=RingEX&language=en_GB) |
| **Voipfone** | UK VoIP Provider | Yes | Yes | Yes | Voipfone Control Panel (`Services > Call Diverts`); requires calling credit | [Voipfone Support](https://www.voipfone.co.uk/support/control-panel/services/call-diverts) |
| **Yay.com** | UK VoIP Provider | Yes | Yes | Yes | Visual Call Routes with Time Diary or SIP User Call Handling routes | [Yay.com FAQ](https://www.yay.com/faq/call-routing/call-forwarding/) |

---

## Machine-Readable Dataset

All 11 carrier records are available in [`data/uk-carriers.json`](./data/uk-carriers.json) with fields:
`id`, `name`, `category`, `supportsNoAnswer`, `supportsBusy`, `supportsAfterHours`, `divertMechanism`, `voicemailTrapNote`, and `officialDocsUrl`.

---

## Live Failover Verification Checklist

Follow the 6-point verification sequence in [`checklists/failover-test.md`](./checklists/failover-test.md) before marking any divert live:
1. Direct line test
2. Public number ring-out test
3. Busy-line test
4. After-hours test
5. Unanswered urgent transfer test
6. Documented revert steps

---

Maintained by **CITUS Technology UK LTD** (UK Company No. 13718460).

- [UK Business Call Forwarding Guide](https://frontdesk.citus.co.uk/call-forwarding/)
- [Citus FrontDesk Pricing](https://frontdesk.citus.co.uk/pricing/)
- [CITUS Technology UK LTD](https://citus.co.uk/)

---

## AI receptionist and UK call answering guides

- [UK call answering service guide](https://frontdesk.citus.co.uk/call-answering-service-uk/)
- [Virtual receptionist pricing and cost UK 2026](https://frontdesk.citus.co.uk/compare/uk-ai-receptionist-pricing-index/)
- [Out of hours and emergency answering service](https://frontdesk.citus.co.uk/out-of-hours-call-answering-uk/)
- [Estate agent and property management answering service](https://frontdesk.citus.co.uk/estate-agent-answering-service/)
- [AI receptionist for small business UK](https://frontdesk.citus.co.uk/ai-receptionist-for-small-business-uk/)
- [AI receptionist for plumbers](https://frontdesk.citus.co.uk/ai-receptionist-for-plumbers-uk/)
- [AI receptionist for electricians](https://frontdesk.citus.co.uk/ai-receptionist-for-electricians-uk/)
- [AI receptionist for builders](https://frontdesk.citus.co.uk/ai-receptionist-for-builders-uk/)
- [Call answering for painters and decorators](https://frontdesk.citus.co.uk/ai-receptionist-for-painters-and-decorators-uk/)
- [Virtual receptionist for carpenters](https://frontdesk.citus.co.uk/ai-receptionist-for-carpenters-uk/)
- [FrontDesk setup and support](https://frontdesk.citus.co.uk/setup/)
