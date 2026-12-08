---
name: boards-meeting-tracker
description: Use when the user wants upcoming meetings, agenda summaries, outcomes or a neutral social post draft for a city council, county board, school board, special district, commission or other public body.
---

# Track meetings and agendas

1. Load the bodies the user follows and their agenda sources. If none are saved, find where each posts: Legistar, Granicus/Swagit, CivicClerk, CivicPlus Agenda Center, BoardDocs, BoardBook/Quorum, Simbli (eBoard), NovusAGENDA, OpenGov, Diligent/iCompass, eScribe, PrimeGov, Municode Meetings, Apptegy/Thrillshare PDF pages, YouTube-only, or a PDF-only site. Confirm the platform from the body's own page. Check for separate public-notice, special-meeting, hearing and committee postings. Facebook-only or YouTube-only notices are leads: find the official posting. Special districts may post notices somewhere other than their own site: look up where the state requires them to post, and check each district's own site. (Texas example: districts in 4 or more counties post with the Secretary of State; smaller ones post at the district office and on the district website or with the county clerk.) Save the URLs.






2. Pull meetings in the next 14 days from the published calendar; use any API only to cross-check. Don't infer dates from "first and third Tuesday" rules. Treat "agenda not available" as "not yet posted", not "no meeting". Look up the state's open-meetings posting rule and compute the posting deadline in the unit the rule uses (hours, business days or calendar days). Never assume a unit or hard-code a number, and cite the section. If you can't find the rule, say "posting deadline not confirmed". (Texas example: three business days, Government Code 551.043(a); emergency or supplemental notice can appear as little as one hour before, 551.045; a recessed meeting may continue the next business day with no new notice, 551.0411. Other states differ.) A posted agenda can be replaced by a revised, amended or supplemental agenda, so re-pull it the morning of the meeting and again after.
3. For each meeting: body, date, time in the user's time zone, address, how to watch, how to comment and the deadline ("before the meeting starts" counts), and agenda status.
4. Scan first for appointment, vacancy, resignation, removal, interview, oath, officer-election, application, candidate-filing and election-order items, and pass them to the vacancy watch (boards-vacancy-watch). Then summarize other significant items (zoning, budget, contracts, ordinances) in plain words.
5. Use the government's own item ID, quote titles exactly, and link the agenda or packet. Never invent an item, motion or vote.
6. Past meetings: report outcomes and votes only from minutes, the official video or transcript, or the action record; if minutes are not posted, say so.
7. Social post, only if asked: a draft under 280 characters (for example for X) with the meeting, key item, date and time, and the official link. Keep it factual and neutral: no endorsements, opinions on officials or party labels unless the user writes them. Never post; show the draft and the user posts it.
8. Digest: soonest first, led by openings, resignations and deadlines; say plainly when no agenda is posted yet. It goes out with the vacancy watch's weekly pass.







