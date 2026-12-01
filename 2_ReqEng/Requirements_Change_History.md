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
| TC-QUA-01 – TC-QUA-06 (5.4.1) | 1 Dec 2026 | Added | Test cases with procedure and pass criterion for the quality requirements NFR-QUA-01 – 05 | Review (quality requirements must be verifiable) |

---

## 3. Still open

| ID | Topic | Status |
| --- | --- | --- |
| FR-RAT-06, FR-MOD-09 | Threshold (2 stars, 2 ratings) and suspension period (7 days) | Proposal by Team 8, confirmation by Team 7 pending (OQ-17) |
| IF-UI-08 – 10, FR-MOD-07 – 11 | Moderator UI and workflow | Proposal by Team 8, confirmation by Team 7 pending |
| – | Report categories | Still to be defined by Team 7 (D-27, OQ-18) |
