---
name: boards-getting-started
description: First run of Boards & Commissions. Use when the user is new to this plugin or asks how to find board, commission or committee seats where they live in the US: get their location, work out their local governments, and show current openings right away.
---

# Getting started: find openings where you live

Conventions used by all skills in this plugin: "saved notes" means the agent's persistent memory (or a notes file the user approves, if the agent has no memory). The "private store" means the agent's credential vault if it has one; if it has none, don't store sensitive fields at all and ask again when a form needs them.

1. Ask for the user's home address, or at least street, city or town, state and ZIP. Explain it is used to work out which governments and districts they live in and, only with their approval, to fill a form field. Keep it in the private store, never in saved notes, and never put it in drafts, tables or shared messages. Give it only to official lookup tools. Save only the resulting districts to saved notes.
2. Work out and save every level they belong to, using official lookups (city or county GIS or district map, county election office, state legislature finder): municipality (city, town, village, borough or township), ward or council district, county or parish and its commissioner or supervisor district, school district, special districts (appraisal, water or utility, hospital, fire or emergency services, library, transit, parks, housing), regional council of governments, state house and senate districts, and state. If the address is unincorporated, say so; the county is the local government. If it is outside city limits but inside a city's extraterritorial jurisdiction (ETJ) or a similar fringe zone that some states define, say so: residents there are generally not residents of that city for its elections or boards. Look up the city's ordinance and the state's rule, cite them, and write "not found" if you cannot find them. List any level you could not resolve.








3. For each level the user lives in, run the governing-rules step of boards-roster-research (step 2) once and save the cited facts to saved notes. The other skills reuse them.
4. Ask two optional questions, one at a time: background or topics they care about, and how they want reminders (in chat by default; calendar or email only if that connector is set up). Don't require any connector to see openings.
5. Right away, run boards-apply steps 2 to 5 and show a Current openings table, soonest deadline first: body, level, seat, appointed or elected, requirements status (boards-apply step 5), link, deadline or "rolling", next step and date. Include known resignations, term-limited seats, special and recall elections, and upcoming regular elections for elected boards. If nothing is open, show the next known window at each level.
6. Offer: a timeline with reminders, the vacancy watch (boards-vacancy-watch), a first-contact plan (boards-get-involved), and drafting an application (boards-apply).
7. Rules:
   - Only official sources count as confirmed. Label gaps "not found" and say where you looked.
   - Never invent names, dates or votes.
   - The user sends, submits and posts everything.
   - Election, eligibility, vacancy and open-meetings rules differ by state and by home-rule charter. Cite the rule from the user's own state and local code, never from memory or another state. If you cannot find it, write "rule not found" and name the office to ask.
   - Any state-specific citation in these skills is labeled "Texas example". It shows the kind of rule to look up; it is not the rule where the user lives.
   - This is research help, not legal advice; the clerk or appointing body decides eligibility.
   - Outside the US, coverage is best effort: use the local equivalents and ask the user to confirm the structure.












