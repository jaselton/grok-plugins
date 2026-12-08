---
name: boards-vacancy-watch
description: Use when setting up or running the recurring check for new openings, resignations, application and candidate-filing windows, and appointment items on local and state boards, commissions and elected bodies.
---

# Vacancy watch

Once the user agrees, set up one routine for all saved levels, not one per body. The timings below are defaults the user can change. Cadence:
- Event first: subscribe the user to the clerk's or agenda system's email or RSS notices and trigger on new mail from those senders, or poll the feed.
- For each body the user follows, and only those: check daily from 5 business days before through the day after each appointing-body meeting, plus the morning of the meeting for revised or supplemental agendas.
- One weekly pass (Monday morning, user's time zone) for pages with no feed.
- Bounded deadline reminders (boards-apply step 6, and step 4 below for filing) that expire the day after the deadline.
- No other daily checks. Places with no website: check monthly and suggest the user ask the clerk to email notices.

Each run, per saved level, reuse the saved governing-rules facts (term lengths, limits, fill and holdover rules):
1. Roster or boards pages against the saved copy: names dropped, "vacant", terms ending within 6 months, apply banners. Application portals: open or closed, deadline.
2. Agenda feed or notice email first; open the calendar page only when the feed shows a change or on the weekly pass. Search agenda packets, board-packet memos, the clerk's communications attachments, the roster diff, and the meeting video or transcript, not only agenda titles. Also search the appointing body's orders, minutes and agenda system for each board's name. Keywords: resign, resignation, vacancy, vacant, remove, removal, forfeit, excessive absences, declare vacant, unexpired term, interim, acting, holdover, fill the vacancy, call a special election, recall.














3. State appointments: find the user's state's equivalents and label them unverified until confirmed. Typical sources: the governor's or secretary of state's appointments page or news feed, the state register or bulletin, legislative confirmation records, and any state boards directory. Many states publish no seat-level vacancy list, and notices can lag by weeks. Texas example: use (a) the Governor's "appointment" news category; (b) the weekly Texas Register "Governor: Appointments" section, which names the replaced member, says resigned or term expired, and lags about 2 weeks; (c) the Governor's positions list; (d) Senate confirmations.
4. Elected seats: the election authority's filing notices and any election ordered to fill a vacancy, with its filing deadline.
5. Members at their term limit at the next term end, from the saved rule and terms served.

Classify each hit before alerting, and label it confirmed, probable or lead:
- A resignation letter or a name dropped from the official roster is confirmed. A roll-call absence, news item or social post is a lead. Never infer a move-away from absences.
- A resignation of staff (manager, superintendent, clerk) or a contractor is not a board vacancy. A reappointment or "term expiring" is not a vacancy. A proclamation honoring a departing member is a lead until the effective date is found.






- A holdover past term end: where the governing rule lets a member keep serving until a successor is named, the seat is not an opening until the appointing body declares a vacancy or appoints a successor. A term end that passes with no item is a holdover only if the rule allows it. Cite the rule allowing the holdover, or write "holdover rule not found".
- Skip regional bodies appointed by member governments (for example a council of governments' transportation council) in citizen-seat alerts.

Alert when:
- a confirmed or probable vacancy, resignation, removal, death or recall appears (say how and by when it is filled, quoting the saved rule or "fill rule not found", and how much term remains);
- a member reaches the term limit or a term ends within 6 months;
- an application window opens or closes within 14 days;
- interview signup opens;
- a term starts within 30 days;
- a pipeline deadline is within 14 days;
- for elected seats: the clerk's filing notice is posted, the first day to file, 14 and 3 days before the last day, and the morning of the last day with the closing hour;
- an election is ordered to fill a vacancy.

Track each appointment seat through announced, posted, tabled or deferred, decided. Confirm decisions from the video timestamp, action record or minutes; if the attachment is a blank template, say names were not found. Closed-session deliberation may not appear on the agenda; only the open vote will (check the state's open-meetings rules).

Output: one short message with what changed, deadline countdowns, official links and requirements status (never "you qualify" for elected seats). Quiet if nothing changed, unless the user wants a no-change note. The weekly digest rides on the weekly pass.

Save per body: roster snapshot, status, deadline, appointment date, term-limit rule, terms served, source URL, date checked. Only official sources are confirmed. The user sends, submits and posts everything.














