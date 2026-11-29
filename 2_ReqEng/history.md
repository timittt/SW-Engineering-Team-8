# Requirements History – CampusRide (RE by Team 8 for Team 7)

## 24 Nov 2026 – Elicitation interview with Team 7 (oral)

Participants: Team 8 (Tim, Fridolin), Team 7 (Requirement Rebels)
Technique: interview / walkthrough of the inception document, open questions Q1–Q7

Decisions by Team 7 (customer):
- Q7 Platform: cross-platform mobile app (Android + iOS), no web application, written in Flutter.
- Data is stored on DHBW servers.
- Verification via DHBW e-mail address.
- One user can be driver and passenger (no separate accounts).
- Q1 Matching: a ride offer only contains start city and destination city, number of seats (updated live), checkbox "willing to make stop-overs" and the price.
- Q2 Cost: price is set by the driver (replaces "suggested contribution" from inception -> to confirm, TBD-10).
- Q4 Communication: integrated in-app chat, encrypted.
- Mutual ratings between driver and passengers; too many bad ratings -> temporary suspension.
- Payment is not handled in the app but privately.
- Non-payment: user can contact moderators; the person is rated badly and suspended for a period.
- Q5 Moderation: handled by the StuV.

Still open (see SRS Appendix C): Q3 cancellations, Q6 privacy/retention, thresholds and durations, chat type, admin role.

## 24 Nov 2026 (evening) – UI concept proposal for Team 7 (Team 8 internal)

Basis: Team 7 asked for proposals on the app's overlay/UI. Decided by Tim (Team 8) as proposal:
- Bottom tab bar; profile opened from avatar top right.
- Marketplace principle (like eBay): users publish both offers and requests; both filterable.
- Home = list of all offers; offers and requests are two separate lists with a toggle, each with a "+" button.
- Filters: start/destination city, date, time, max price, free seats, stop-overs yes/no, min rating, offer/request.
- Sorting by departure time.
- Detail page: driver card with Book and Chat buttons.
- Profile: own offers and requests, ratings written, history, settings, logout, report.
- Wireframes only, no branding.
Result: SRS v0.2 Section 3.1 with Figures 1–6; open for Team 7 confirmation as TBD-22.

## 24 Nov 2026 (evening) – UI concept revision (Tim)
- Driver states how many luggage pieces can be taken (FR-RIDE-01; requests state luggage needed). Open: TBD-23 whether luggage capacity is reduced per booking.
- Notifications tab removed; notifications only as push and tab badges (FR-NOT-02, UI-1).
- No names in wireframes.
Result: SRS v0.3.
- (v0.4) No car make/model in profile or driver card (FR-PRO-01, UI-7). Individual ratings visible only to their author; others see only average and count (FR-RAT-03, FR-PRO-04, UI-9).
