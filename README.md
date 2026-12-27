# Vardaport

Team Relay designed a campus file-sharing app for CS 117, Option 3. This repository contains a paper design and clickable simulations. It does not contain a running network or measured delivery results.

When the internet is unavailable, nearby phones can carry encrypted pieces between students. **Relaying is automatic after consent.** A helper never needs to tap Join, reopen the app or unlock the phone for someone else’s file. The design skips links that need a prompt. A phone can pause on low battery, when signed out or when the operating system restricts it. No eligible route means no delivery.

## Walk through a transfer

Use [vFinal v1 in Figma](https://www.figma.com/design/IDHRklhudu1m4WqFHCLqv7/ICT_Project-Vardaport?node-id=2001-4463) for the walkthrough. [vFinal v2](https://www.figma.com/design/IDHRklhudu1m4WqFHCLqv7/ICT_Project-Vardaport?node-id=2112-3575) uses teal. Simulated timers move faster than real transfers.

1. **Successful send.** Start at First transfer (12). Choose **Send a file**, **Lab report.pdf**, **Choose recipient** and the previously verified **Umar Hanif**. On [Review transfer](ui_wireframes/vFinalShowcase/vFinal%20v1/18%20%C2%B7%20Review%20transfer.png), switch from the 2-minute default to 5 minutes, then tap **Send file**. Wait through 19 and 20 for confirmation on 21. The sender path assumes Umar accepts.
2. **No route.** Start at [Review transfer](https://www.figma.com/design/IDHRklhudu1m4WqFHCLqv7/ICT_Project-Vardaport?node-id=2001-4705). Send again and select **Demo · No route before deadline** on screen 19 within eight seconds. [Screen 49](https://www.figma.com/design/IDHRklhudu1m4WqFHCLqv7/ICT_Project-Vardaport?node-id=2155-347) says **Nothing was sent**. **Review transfer** takes you back to check the details. The simulation control belongs to the presenter.

The [personas](user_personas/User_Personas.pdf) use fictional accounts. Abdul Hadi saved Umar as “Umar Hanif · Lab partner” on his own phone. Umar has not personally saved Abdul Hadi. Compare the [warning](ui_wireframes/Receive%20Showcase%20%28unsaved%29/19%20-%20Incoming%20file.png) with the [saved sender](ui_wireframes/Receive%20Showcase%20%28saved%29/18%20-%20Incoming%20file.png) alternative. Both require approval for the recipient’s own incoming file.

## Check the design

- **Setup.** Verify a university email by link. Setup requires read-only Google Contacts and Other Contacts matching. Cache verified device keys for offline use. A first lookup without a connection stays a local draft. An optional six-digit CMS ID does not prove identity.
- **Delivery.** Choose 1, 2 or 5 minutes. The clock starts on Send and never restarts at a handoff. A direct transfer needs no backups. A 2.4 MB report needs all four distinct 600 KB pieces. With three eligible helpers, two extra copies give six planned handoffs. A second A cannot replace C.
- **Outcomes.** If some pieces left and no receipt returned, delivery is unconfirmed. The first verified recovery by a targeted device closes the transfer. A late signed receipt can confirm timely recovery. Incomplete pieces expire. An older local file stays separate.
- **Examples.** The [workbook](backend/datatables/Data_Plan.xlsx) uses the 5-minute option twice. At 10:05, T42 has two helpers and one planned backup of P1. Only P4 has reached Umar. T41 shows the 340 KB schedule recovered at 09:34 and confirmed at 09:36 after the 09:35 deadline.

The [user flows](ui_wireframes/User_Flows.pdf), [backend guide](backend/backend_design.pdf), [data plan](backend/datatables/Data_Plan.pdf) and [ER diagram](backend/er_diagram/ER_Diagram.pdf) describe the same design. The [final screens](ui_wireframes/vFinalShowcase) and three showcase folders are the active walkthroughs. The original proposal, notebook photos, hand-drawn screens and v1–v4 explorations preserve earlier ideas such as QR pairing and a relay switch.
