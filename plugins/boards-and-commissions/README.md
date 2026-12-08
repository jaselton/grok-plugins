# Boards & Commissions

Skills that help anyone in the US find, track and apply for seats on local public bodies: city councils and commissions, county boards, school boards, and special districts such as water, hospital, library or fire districts. It also covers elected seats (filing windows and requirements) and state-level appointments.

It is research and drafting help. It never submits, emails or posts for you, it cites official sources for every rule and date, and it writes "not found" instead of guessing. It is not legal advice; the clerk or appointing body decides eligibility.

## What's included

| Skill | Use it to |
|---|---|
| `boards-getting-started` | Give your address once, work out which governments and districts you live in, and see current openings right away. |
| `boards-apply` | Build an openings table, check published requirements, plan a timeline with reminders, and draft an application or candidate filing plan. |
| `boards-vacancy-watch` | Set up one recurring check for new vacancies, resignations, application windows and filing deadlines. |
| `boards-meeting-tracker` | Pull upcoming meetings, summarize agendas, report outcomes from minutes, and draft a neutral social post. |
| `boards-roster-research` | Find who sits on a body, how they were seated, term limits, and what the charter, statute and ordinance say about vacancies. |
| `boards-get-involved` | Find citizens academies and on-ramps, and draft meeting requests, phone scripts, briefs and thank-yous. |

## State-agnostic by design

Election, vacancy, term, holdover, residency and open-meetings rules differ by state, by city charter and by body. The skills never assume a rule. Each one tells the agent to look up your state and local rule, cite the section, and write "not found" (or "rule not found") when it can't find it. Where a skill gives a concrete example, it is labeled "Texas example" and is for illustration only.














## Install

This plugin is skills-only. There is no MCP server, no API key and nothing to configure. The agent needs web browsing or fetch access to read public government sites.

- **Grok Build:** in Customize, import this repository with **From GitHub Repository** (`https://github.com/jaselton/grok-plugins`). The repository has `.cursor-plugin/marketplace.json` at its root, as the docs require for repository imports. Menu labels may change; see the [Grok Build plugin docs](https://docs.grok.com/build/agents-window/plugins).
- **Any Agent Plugins client:** the plugin folder `plugins/boards-and-commissions` has a root `plugin.json` that follows the [Agent Plugins standard](https://agent-plugins.org).
- Once the plugin is listed in the Grok Marketplace, install it from there.

## Example

> **You:** I live at [your address]. What board seats are open near me?
>
> **Agent** (using `boards-getting-started`): Works out your city or town, council district, county, school district and special districts from official lookups, and saves only those districts. Then shows a table, soonest deadline first:
>
> | Body | Level | Seat | Appointed / elected | Requirements | Deadline | Next step |
> |---|---|---|---|---|---|---|
> | Planning Commission | City | Place 4 | Appointed | Need to confirm (resident of city) | Rolling | Emailed form to the clerk |
> | Library Board | County | At large | Appointed | Appears to meet published requirements | Jan 15 | Council vote Feb 3 |
>
> The rows are illustrative. Real rows come from your local official pages and always include a source link, the date checked, and "not found" where a fact could not be confirmed.

Then try: "Watch my city for vacancies" (`boards-vacancy-watch`), "What's on the planning commission agenda this week?" (`boards-meeting-tracker`), "Who sits on the zoning board and when do their terms end?" (`boards-roster-research`), or "Help me apply for the Library Board" (`boards-apply`).


















## Data-source notes

The skills rely only on public, official sources and tell the agent to label anything else a lead:

- **Local government sites:** the clerk's or secretary's page, boards and commissions pages, application forms and portals, and code of ordinances sites.
- **Agenda and meeting platforms:** Legistar, Granicus, CivicClerk, CivicPlus, BoardDocs, BoardBook, Simbli, NovusAGENDA, OpenGov, Diligent, eScribe, PrimeGov, Municode Meetings, and PDF-only or video-only sites. APIs and feeds can omit meetings that are not yet posted, so the skills cross-check the published calendar.
- **Election authorities:** county or state election office filing notices and the election-code sections they cite. Filing windows are fixed by law and are never projected from prior years.
- **State sources:** state constitution and statutes, the legislature's district finder, and the governor's or secretary of state's appointment notices. Many states have no seat-level vacancy list and notices can lag.
- **Not used:** people-search sites, data brokers, or social media for background on members.

## Privacy

- Your home address, date of birth and voter ID are used only to look up districts or, with your approval, to fill a form field the form actually requires.
- They are kept in the agent's private credential store if it has one, never in saved notes, drafts, tables or shared messages. If the agent has no such store, it asks again when needed.
- Applications and emails to officials may be public records. The skills say so before you submit.

## Limits

- US-focused. Outside the US, coverage is best effort.
- Eligibility statements are phrased as "appears to meet", "appears not to meet" or "need to confirm", never as legal rulings.
- You send, submit and post everything. The skills draft; they do not act.

## License

MIT. See [LICENSE](../../LICENSE).

















