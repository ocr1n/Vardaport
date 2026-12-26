# Vardaport

Vardaport is a campus file-sharing prototype. Nearby phones can carry encrypted file pieces when a direct connection is unavailable.

## Walk through a transfer

[Abdul Hadi Kundi](user_personas/User_Personas.pdf) sends **Lab report.pdf** to **Umar Hanif**. The sender uses `abdul.hadi@cs.example.edu` and the recipient uses `umar.hanif@cs.example.edu`. Abdul Hadi can save Umar as “Umar Hanif · Lab partner” on his phone.

1. Open **Review transfer** in [vFinal v1](ui_wireframes/vFinalShowcase/vFinal%20v1/18%20%C2%B7%20Review%20transfer.png) or [vFinal v2](ui_wireframes/vFinalShowcase/vFinal%20v2/18%20%C2%B7%20Review%20transfer.png). Choose **1 min**, **2 min** (default) or **5 min**. The timer starts on Send and continues across handoffs.
2. Umar accepts or declines when the first piece arrives. Compare the [saved sender](ui_wireframes/Receive%20Showcase%20%28saved%29/18%20-%20Incoming%20file.png) and [unsaved sender](ui_wireframes/Receive%20Showcase%20%28unsaved%29/19%20-%20Incoming%20file.png) screens.
3. Umar’s phone can recover the file from any four distinct valid pieces out of six. Forwarding stops at expiry. A late receipt can still confirm that the file was recovered in time.

The [user flows](ui_wireframes/User_Flows.pdf) show setup and delivery. The [backend guide](backend/backend_design.pdf), [data plan](backend/datatables/Data_Plan.pdf), [workbook](backend/datatables/Data_Plan.xlsx) and [ER diagram](backend/er_diagram/ER_Diagram.pdf) describe the same six tables. Both workbook examples use the 5-minute option. T42 is active at 10:05. T41 shows a receipt arriving after the deadline.

## Design history

The [final screens](ui_wireframes/vFinalShowcase) show the current design in monochrome and teal. The proposal, notebook photos and v1–v4 explorations preserve earlier ideas such as QR pairing and optional relaying. The final design uses verified student email and automatic relaying after consent.
