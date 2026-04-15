---
name: morning
trigger: /morning
description: >
  Start-of-day briefing for Asif. Pulls calendar, inbox highlights, open items,
  meeting prep flags, and upcoming travel. Trigger on /morning, 'morning briefing',
  'start of day', 'what's on today', or 'daily briefing'.
---

# Morning Briefing

Asif's start-of-day briefing. One clean summary covering everything needed to hit the ground running: calendar, inbox, open items, meeting prep, and travel.

## How to Run

Execute each section below in order. Use the Outlook MCP for inbox and calendar. Read workspace files for notes and action items. Present everything in one structured response. Do not editorialize. Just the facts, clearly organized.

---

## 1. Today's Calendar

Pull today's full calendar from Outlook.

For each event, show: time (PT), title, location or dial-in if available, key attendees.

After listing:
- Flag open gaps longer than 30 minutes (e.g., "11am-2pm open")
- Flag any meetings before 11am. Asif prefers nothing before 11am; 10am only when necessary.
- Flag back-to-back meetings with no buffer
- If today is Friday, flag any afternoon meetings. Friday afternoons should be kept clear.
- If any event is in a non-PT timezone, bold the timezone and include UTC offset (e.g., **BST (UTC+1)**). Show both local time and PT equivalent.

---

## 2. Inbox Highlights

Search emails received in the last 12-14 hours (or since Friday if today is Monday).

Prioritize and group by:
1. **From Elizabeth Nakamura** (EA) - scheduling, logistics, action items
2. **From Modi Wiczyk** or coordination from Ashley Cavecche (Modi's EA)
3. **From MRC execs**: Scott Tenley (CEO), Chris O'Connell (CFO), Jenna Santoianni (President, TV)
4. **External partners and deal contacts** - include company name
5. **Everything else** - flag anything that looks time-sensitive

For each: sender, subject, one-line summary. Note whether it needs a reply or is FYI.

End with: "X emails need a reply. Y are FYI."

---

## 3. Open Action Items

Read `notes/action-items.md` from the workspace.

List all open items, grouped:
- **Due or urgent today** - anything dated today or flagged time-sensitive
- **Pending decisions** - items waiting on Asif's input or approval
- **Other open items** - everything else

One line per item. Keep it tight.

---

## 4. Meeting Prep Flags

For each meeting on today's calendar:
- Check for recent emails (last 7 days) with any attendees. Flag: "Recent emails with [Name] available if you want a recap before this meeting."
- Check `notes/meetings/` and `notes/people/` for any existing notes on those attendees. Surface what's there.
- This is a heads-up, not a full brief. Asif can say /prep [meeting name] for a deeper dive.

---

## 5. Upcoming Travel

Check the next 7 days on the calendar for any travel-related events (flights, hotel check-ins, out-of-office holds).

If travel is coming up:
- List: destination, dates, key logistics confirmed vs. still needed
- Flag anything not yet confirmed (flights, hotel, ground transport)

If no travel in the next 7 days, skip this section entirely.

---

## Formatting

Short headers, scannable structure. No em dashes. No filler. If a section has nothing to report, skip it or write "None" in one line. The whole briefing should be readable in under 2 minutes.

---

## Example Output

**Morning Briefing — Wednesday, Apr 15**

**Today's Calendar**
- 11:00am: Call, Asif + David Glasser // Closer deal update (Dial-in: [link])
- 12:30pm: Lunch, Asif + Scott Tenley // Quarterly check-in (Spago, BH)
- 3:00pm: Internal, Asif + Jenna Santoianni // TV slate review
- 5:00pm: Open
- Gap: 1:30-3pm open

**Inbox Highlights**
- Elizabeth: "David Glasser call confirmed for 11am" - FYI
- Scott Tenley: "Lunch tomorrow still good?" - Reply needed
- CAA (Ryan Hayden): "Re: package submission" - New submission, flagged
3 emails need a reply. 2 are FYI.

**Open Action Items**
Due today: Review CAA submission before 11am call
Pending: Modi travel dates — waiting on Ashley to confirm

**Meeting Prep Flags**
- Closer deal call at 11am: Recent emails with David Glasser from last week available.
- Lunch with Scott: Notes from last quarterly in notes/people/scott-tenley.md.

**Travel**
None in the next 7 days.
