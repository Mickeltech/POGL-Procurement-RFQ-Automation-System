# POGL Procurement & RFQ Automation System
## Overview
This project is a role‑based end‑to‑end procurement and RFQ automation solution built using Microsoft Power Apps, Power Automate, SharePoint Online, and Microsoft Outlook.
It covers the full procurement lifecycle — from request creation to vendor quotation — while enforcing clear role separation, accountability, and auditability.
The solution demonstrates how low‑code platforms can be used to design scalable, transparent, and governance‑ready procurement processes.

🔁 End‑to‑End Process Flow
👤 Requester Experience

Submit procurement requests via a role‑based Canvas App
View all submitted requests
Track request status in real time (Pending, Approved, RFQ Sent, Vendor Responded)


👔 Procurement Head Experience
View all approved procurement requests across the organization
Assign internal buyers based on scope, category, or workload
Maintain full oversight and control of procurement activities


🧑‍💼 Buyer Experience
Buyers can see only the requests assigned to them
No visibility into other buyers’ workloads
Buyers manage RFQs and vendor interactions for their assigned requests


📩 RFQ & Vendor Interaction
Buyers trigger RFQs directly from the Canvas App
Power Automate sends RFQs to selected vendors via email
Vendors respond by email with:

Comments
Quotation attachments

⚙️ Automation & Data Handling
Vendor email responses are automatically captured using Power Automate
Quotation attachments and comments are stored in SharePoint
Responses are correctly mapped using the MR Number extracted from the email subject
Prevents RFQ and vendor response mix‑ups


👀 Visibility & Governance
Requesters track request progress
Buyers handle only assigned requests
Procurement Heads maintain full visibility
All interactions are centralized, traceable, and auditable within the Canvas App


✅ Key Problems Solved
Role‑based access control (Requester, Buyer, Procurement Head)
Buyer assignment and workload segregation
End‑to‑end request‑to‑RFQ flow
RFQ triggering directly from Canvas App actions
Prevention of vendor response mix‑ups
Automated capture of vendor attachments via email
🛠 Tools & Technologies
Power Apps (Canvas App)
Power Automate
SharePoint Online
Microsoft 365 / Outlook
