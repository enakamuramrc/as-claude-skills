---
name: prep
trigger: /prep [meeting name or topic]
description: >
  Pre-meeting context brief for Asif. Pull background on who he's meeting,
  recent touchpoints, deal or relationship history, and suggested talking points.
  Trigger on /prep, 'prep for [meeting]', 'brief me on [person]', 'what do I need
  to know before [meeting]', or 'meeting prep for [name/topic]'.
---

# Meeting Prep

Pre-meeting intelligence brief for Asif. When he says /prep [name or topic], pull everything relevant: who they are, history with MRC, last touchpoint, open items, and suggested talking points.

## How to Run

1. Parse the meeting name or person name from the trigger
2. Search the calendar to find the meeting (time, attendees, topic)
3. Run all research steps below in parallel where possible
4. Present as a single, structured brief — the kind a deal executive reads in 90 seconds before walking into the room

---

## 1. Identify the Meeting

Search today's (or upcoming) calendar for a match to the meeting name or attendee.

Pull: exact time, location or dial-in, full attendee list.

If multiple matches, list them and ask Asif which one.

---

## 2. Who Is He Meeting

For each external attendee:
- Name, title, company
- What the company does (1-2 sentences)
- Their role in the deal or relationship with MRC
- Search `notes/people/` for any existing notes on them

For internal attendees (MRC), pull from `notes/people/` if available. Skip background — Asif knows his team.

If the attendee is a new contact with no notes: do a web search on their name + company. Pull LinkedIn title, company description, and any notable recent news. Keep it factual and brief.

---

## 3. Last Touchpoint

Search Outlook email for recent correspondence with all attendees (last 30 days, or last 90 days if nothing recent).

Surface:
- Most recent email thread: date, subject, key points
- Any outstanding threads that haven't been replied to
- Any commitments made in prior emails (e.g., "I'll send over the deck by Friday")

Also check `notes/meetings/` for any prior meeting notes with this person or company.

---

## 4. Deal or Project Context

If this meeting is deal-related:
- Search `notes/projects/` for a file matching the company or deal name
- Pull: deal stage, what's been agreed, what's still open, who the key players are
- If no project file exists, search emails for deal-related correspondence and summarize the state of play

If this is an internal or operational meeting (not a deal), pull any relevant notes from `notes/meetings/` instead.

---

## 5. Talking Points

Based on everything above, draft 3-5 suggested talking points for Asif to consider:
- One or two that continue from the last conversation or open thread
- One that addresses any outstanding ask or commitment
- One or two forward-looking (next step, ask, or decision to make)

Label these clearly as suggestions. Asif will adapt as needed.

---

## 6. Watch-Outs

Flag anything that might come up that Asif should be aware of:
- Sensitive topics from prior conversations
- Anything that went sideways in a prior email or meeting
- Pending items the other party is waiting on from MRC
- Any news about their company that could affect the conversation (check recent web search if relevant)

If nothing notable, skip this section.

---

## Formatting

Lead with the basics (who, when, where). Then context. Then talking points. Tight and scannable. This should be readable in 2 minutes or less. No em dashes.

---

## Example Output

**Meeting Prep: David Glasser // Closer deal update — Today at 11am**

**Who**
David Glasser, CEO, Closer Media. Former WME co-CEO. Closer is developing a slate of premium limited series with a first-look at HBO. MRC has been in conversations about co-financing a 3-picture deal since Q4 2025.

**Last Touchpoint**
Email, Apr 9: David sent a revised term sheet. You replied Apr 10 asking for a 15% improvement on the backend split. No reply yet — this call likely addresses that ask.

**Deal Context**
From notes/projects/closer-deal.md: Deal is at term sheet stage. Key open items: backend split, credit position, and distribution rights for international. Internal approval from Modi needed before countering.

**Talking Points**
1. Get his read on the revised backend split ask — does the 15% work or do we need to find a different structure?
2. Clarify the international rights question — MRC wants first right of refusal on non-US streaming.
3. Timeline: when does he need a signed deal to keep the HBO window?
4. If things are moving, flag that Modi needs to be looped in before any handshake.

**Watch-Outs**
David mentioned in a Feb call that he was also talking to A24. Status unknown. Worth noting if he references other interest.
