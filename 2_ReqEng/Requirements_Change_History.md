# CampusRide – Requirements Change History

Companion document to the *Software Requirements Specification for CampusRide* (SRS, Version 1.0). Requirements Engineering by Team 8 for Team 7 (Requirement Rebels).

The **Revision History** of the SRS lists the document versions (who changed which section when). This document lists the **individual requirements whose content changed** during elicitation and validation, with the old and the new content and the reason for the change. Pure wording, typo, formatting or numbering fixes are not listed.

**Sources used in the "Reason / source" column**

| Abbreviation | Source |
| --- | --- |
| Inception | CampusRide Inception Document v1.1, Team 7, 24 Nov 2026 |
| D-x | Decisions from the interviews with Team 7 on 24 and 26 Nov 2026, see [Interview_Results.md](Interview_Results.md) |
| OQ-x | Open questions, see [Open_Questions.md](Open_Questions.md) |
| Review | Internal consistency review of the SRS by Team 8 (30 Nov and 1 Dec 2026) |
| Feedback | Feedback on the SRS draft received on 1 Dec 2026 |
| Change list | Change list before acceptance from the reviewing group, received on 2 Dec 2026 |
| Team meeting | Team 8 decision in the team meetings on 30 Nov and 1 Dec 2026 |

**Change types:** *Changed* = content of an existing requirement changed, *Added* = new requirement, *Deleted* = requirement removed.

---

## 1. Changes compared to the Inception Document (before SRS v1.0)

These decisions changed or narrowed what the Inception Document had proposed. They are the basis of the SRS requirements named in the last column.

| Topic | Inception Document | Now | Reason / source | SRS requirements |
| --- | --- | --- | --- | --- |
| Price | The system suggests a cost contribution | The driver sets the price per seat; no upper limit; payment outside the app | D-3, D-4, D-5 | FR-RID-01, FR-RID-08, BR-02 |
| Route data | Route details | Only start city and destination city, checkbox "willing to make stop-overs"; no addresses or routes | D-1 | FR-RID-01, FR-RID-03 |
| Platform (Q7) | Open | Cross-platform mobile app (Android + iOS, Flutter), no web application | D-12, D-32 | CON-3, NFR-QUA-03 |
| Moderation (Q5) | Measures open | Moderators (StuV) can only suspend users | D-8, D-24, D-25 | FR-MOD-03, BR-07 |
| Booking (OQ-21) | Driver confirms booking | Unchanged after clarification: the driver confirms every seat request | D-38 | FR-BOO-03, BR-03 |

---

## 2. Changes to individual requirements in the SRS

| Req-ID | Date | Type | Change (old → new) | Reason / source |
| --- | --- | --- | --- | --- |
| FR-RAT-02 (and 4.8 description) | 30 Nov 2026 | Changed | Rating scale **1–10 stars → 1–5 stars** | D-43 (interview 2 replaced the earlier answer of 25 Nov) |
| FR-CHA-01 | 30 Nov 2026 | Changed | Chat is opened **after the driver confirms** the booking → chat is opened **when a booking is created** | D-21 (chat opens with the seat request); Review A1 |
| FR-CHA-01 | 1 Dec 2026 | Changed | "If a booking is created, a 1-on-1 chat is opened" → "If a passenger submits a seat request and no chat between the passenger and the driver exists, the system **shall create** a 1:1 chat" (exact trigger, "shall", source) | Feedback (chat requirement not clear enough); D-20, D-21 |
| FR-CHA-05 | 1 Dec 2026 | Added | If a chat between passenger and driver already exists, the system shall use the existing chat (no second chat) | D-20; follows from new FR-CHA-01 |
| FR-CHA-06 | 1 Dec 2026 | Added | Each chat has exactly two participants; no group chats | D-20 |
| FR-CHA-02 | 30 Nov 2026 | Changed | Chats deleted **7 days → 14 days** after the booking is "completed" | D-29, aligned with NFR-SEC-07 |
| FR-REQ-09 (old) → FR-CHA-04 | 30 Nov 2026 | Changed | "Chat" on a ride request moved from the ride request section to the chat section (4.4); FR-REQ-10 – 13 renumbered to FR-REQ-09 – 12 | Review (chat behaviour in one place); D-21 |
| FR-REQ-01, FR-REQ-02, FR-REQ-05 | 1 Dec 2026 | Changed | Ride request **no longer contains a number of required seats** (only start, destination, date, time, luggage pieces); seat check and seat display removed from FR-REQ-02 and FR-REQ-05 | Team meeting; Review (contradiction FR-REQ-01 ↔ FR-REQ-02/05) |
| FR-BOO-01 | 1 Dec 2026 | Changed | Seat request now includes the **number of luggage pieces** | D-37 |
| FR-BOO-09 | 1 Dec 2026 | Changed | Completion must be confirmed by **the driver and all passengers → the driver or one passenger** | D-40; Review A3 (otherwise rides without full confirmation could never be rated) |
| FR-RAT-06 | 1 Dec 2026 | Changed | Suspension after bad ratings: **[TBD threshold] / [TBD duration] → average below 2 stars with at least 2 ratings, suspension for 7 days** (TBD-01, TBD-02 resolved) | Team meeting (proposal by Team 8, D-15, D-33); to be confirmed by Team 7 |
| FR-RAT-07 | 30 Nov 2026 | Added | Driver cancels a ride with confirmed bookings less than 24 h before departure → automatic 1-star rating | BR-04, D-17, D-18 |
| FR-RAT-08 | 1 Dec 2026 | Added | Passenger cancels a confirmed booking less than 24 h before departure (and the driver did not change the time) → automatic 1-star rating | BR-04, BR-05, D-17, D-18, D-39 |
| FR-MOD-02 | 1 Dec 2026 | Changed | Moderators access the **reported chat message → the reported chat** | D-23 |
| FR-MOD-04 | 1 Dec 2026 | Changed | Non-payment: "bad rating" → **1-star rating** and temporary suspension | D-9, D-34 |
| FR-MOD-07 – FR-MOD-11 | 1 Dec 2026 | Added | Moderator functions: list of open reports, report detail page, suspension with period (7 days) or permanent plus confirmation, resolved reports with decision/moderator/date, automatic end of suspension | Review (moderator workflow was not specified); D-23 – D-25, D-27, D-33; to be confirmed by Team 7 |
| IF-UI-08 – IF-UI-10 | 1 Dec 2026 | Added | Moderator UI inside the same app: "Reports" tab only for the role "Moderator", lists "Open"/"Resolved", report detail page with "Suspend user" and "Dismiss" | No web app (CON-3, D-12); NFR-SEC-03; proposal by Team 8, to be confirmed by Team 7 |
| FR-RID-11 | 1 Dec 2026 | Changed | **Price per seat removed** from the editable fields of a published ride (prices cannot be changed after publishing) | OQ-22 (price change after booking was open); Team meeting |
| FR-NOT-05 | 1 Dec 2026 | Deleted | Notification about a price change removed | Follows from FR-RID-11 (price can no longer be changed) |
| FR-RID-12 | 1 Dec 2026 | Deleted | Rule "start and destination city cannot be changed if bookings exist" removed; cities are not editable according to FR-RID-11 anyway | Review (FR-RID-11 and FR-RID-12 overlapped) |
| Recurring rides (FR-RID-18 ff.) | 1 Dec 2026 | Deleted | Weekly recurring rides / ride series removed from the scope | Team meeting (reduce scope to the prototype, D-42) |
| TC-QUA-01 – TC-QUA-05 (5.4.1) | 1 Dec 2026 | Added | Test cases with procedure and pass criterion for the quality requirements NFR-QUA-01 – 05 | Review (quality requirements must be verifiable) |
| FR-SEA-11, IF-UI-04 | 1 Dec 2026 | Deleted | Filter "minimum rating" removed (FR-SEA-11 deleted; IF-UI-04 and UC-05 adjusted on 2 Dec 2026) | Team meeting; ratings are a later version (D-42); Change list 1.3 |
| NFR-PER-01, NFR-PER-02 | 30 Nov – 1 Dec 2026 (date to be checked) | Changed | 2 s → 10 s (lists), 5 s → 15 s (seat count) | Team 8 (reason to be added) |
| NFR-PER-01, NFR-PER-02 | 2 Dec 2026 | Changed | 10 s → **2 s** (lists), 15 s → **5 s** (seat count) | Change list 2.6; 10 s is not a meaningful target for loading a list |
| FR-COS-01 | 2 Dec 2026 | Changed | "If a ride is published or modified, the system shall update the price per seat" → the system **stores the price per seat when the ride is published; the price shall not be changed after publication** | Change list 1.1; consistent with FR-RID-11 |
| FR-NOT-07 | 2 Dec 2026 | Added | If the driver accepts or declines a seat request, the system shall notify the passenger (UC-09 used FR-NOT-02, which only covers changes of the ride) | Change list 1.7; D-38 |
| FR-NOT-01 | 2 Dec 2026 | Changed | Notification via "e-mail/external push service" → **push notification and badge** only | Change list 1.12; IF-SW-02, IF-UI-06 |
| FR-BOO-07 | 2 Dec 2026 | Changed | Driver cancels ride: "all associated bookings" → all bookings in the state **"requested" or "confirmed"** are cancelled | Change list 1.12 (rewording); completed or declined bookings must not change |
| FR-BOO-08 | 2 Dec 2026 | Changed | Completion request at the "scheduled completion time" → at the **estimated arrival** | Change list 1.16; D-40 (only an estimated arrival time exists) |
| FR-BOO-09 | 2 Dec 2026 | Changed | "the driver or one associated passenger" → the driver or **at least one passenger with a confirmed booking**; UC-12 adjusted | Change list 2.1; D-40 |
| FR-BOO-10 | 2 Dec 2026 | Added | If nobody confirms the completion within **24 hours after the estimated arrival**, all confirmed bookings are set to "completed" | Change list 2.1; D-40 (no consequences if nobody confirms); otherwise no rating would be possible |
| FR-BOO-11 | 2 Dec 2026 | Added | When a ride departs, all bookings still "requested" are set to **"declined"** and the passengers are notified | Change list 2.4 (unanswered seat requests had no end state) |
| FR-CHA-02, NFR-SEC-07 | 2 Dec 2026 | Changed | Chats deleted 14 days after the booking is "completed" → 14 days after the **later of the last shared ride (confirmed/completed booking) and the last message**; 30 days if a non-payment report is open. NFR-SEC-07 now refers to FR-CHA-02 for chats | Change list 2.2; D-29, D-36 (covers chats about ride requests, declined/cancelled bookings and reused chats) |
| FR-RAT-01 | 2 Dec 2026 | Changed | Rating allowed after "completed" → allowed **once, until 14 days after the departure** | Change list 1.12 (rewording); BR-06, D-36 |
| FR-RAT-06 | 2 Dec 2026 | Changed | Average below 2 stars with at least 2 ratings: **automatic 7-day suspension → report for moderation** (moderator decides on the suspension) | Change list 2.3; BR-07 (only moderators suspend users, D-24 – D-26) |
| FR-MOD-04 | 2 Dec 2026 | Changed | Non-payment: suspension period now **selected according to FR-MOD-09** (7 days or permanent) | Change list 2.3; D-33 |
| FR-MOD-06 | 2 Dec 2026 | Changed | Suspension cancels upcoming rides and bookings **and notifies the affected users** | Change list 1.12 (rewording); consistent with UC-14 |
| TC-QUA-03 (5.4.1) | 2 Dec 2026 | Deleted | Test case for NFR-QUA-03 (portability) removed | Change list 1.9 |
| Scope (1.4) | 2 Dec 2026 | Changed | Recurring rides and sharing rides as links → **later version**; drafts, payment confirmation by both sides, 99 % availability and generated display names (first name + initial) → **out of scope**; reservations such as "if confirmed as a project requirement" removed; identity check → verification of the DHBW e-mail address | Change list 1.11, 2.5; D-42 |
---

## 3. Still open

| ID | Topic | Status |
| --- | --- | --- |
| FR-RAT-06, FR-MOD-09 | Threshold (2 stars, 2 ratings) now creates a report; suspension period 7 days or permanent, chosen by the moderator | Proposal by Team 8, confirmation by Team 7 pending (OQ-17) |
| FR-BOO-10 | Automatic completion 24 h after the estimated arrival | Proposal by Team 8 (change list 2.1), confirmation by Team 7 pending |
| TBD-06, TBD-07 | Hosting environment on DHBW servers; library for end-to-end encryption | Open, to be decided in Part II |
| IF-UI-08 – 10, FR-MOD-07 – 11 | Moderator UI and workflow | Proposal by Team 8, confirmation by Team 7 pending |
| – | Report categories | Still to be defined by Team 7 (D-27, OQ-18) |
