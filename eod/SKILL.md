---
name: eod
trigger: /eod
description: >
  End-of-day wrap for Asif. Recaps what happened today, surfaces carry-overs,
  previews tomorrow's schedule, and flags anything needing attention before the day closes.
  Trigger on /eod, 'end of day', 'wrap up', 'eod', 'close out the day', or
  'what's tomorrow look like'.
---

# End of Day Wrap

Asif's close-of-day routine. A quick look back at today, a clear-eyed look at tomorrow, and anything that needs to land before the day ends.

## How to Run

Execute each section in order. Use Outlook MCP for calendar and email. Read workspace files for action items and notes. Present as one clean response.

---

## 1. Today's Recap

Pull today's calendar and identify meetings that have already occurred (past the current time).

For each completed meeting, check:
- Are there any follow-up emails sent today related to that meeting? Summarize if so.
- Do notes exist in `notes/meetings/` for this meeting? Flag if present.
- Was any commitment made (e.g., "I'll send the deck," "circling back by EOD")? Surface it.

If no notes or follow-ups exist for a meeting, list it with a brief flag: "No follow-up captured yet."

---

## 2. Action Items: Done vs. Carry-Over

Read `notes/action-items.md`.

Split into two lists:
- **Completed today**: anything that was resolved, sent, decided, or closed
- **Carry-over**: anything still open, grouped by:
  - Blocked on Asif (decision or approval needed)
  - Blocked on someone else (waiting on external or internal party)
  - In progress (actively being worked)

Update the action items file to mark completed items as done before surfacing this section.

---

## 3. Emails Needing a Reply

Search inbox for emails received today that have not been replied to.

Flag any that are:
- From key contacts (Modi, Elizabeth, MRC execs, deal partners)
- Time-sensitive (e.g., someone waiting on a decision, a deadline mentioned)
- From external parties who may be waiting to hear back

If there are no outstanding replies needed, say so.

---

## 4. Tomorrow's First Look

Pull tomorrow's full calendar.

For each event, show: time (PT), title, attendees, location or dial-in.

After listing:
- Flag any meetings before 11am
- Flag back-to-back meetings with no buffer
- Flag Friday afternoon meetings (if tomorrow is Friday)
- Flag any meeting that would benefit from prep (external meeting with a deal partner, investor, or new contact)
- Note any open gaps

If a meeting has a corresponding prep file in `notes/meetings/` or `notes/people/`, mention it.

---

## 5. Before You Close Out

Prompt Asif to consider the following if relevant (only surface what applies):
- Any emails he meant to send today that are still sitting as drafts?
- Any commitments he made verbally or in a meeting that haven't been captured as action items?
- Any time-sensitive items (e.g., something due first thing tomorrow, a deadline he needs Elizabeth to handle)?

If nothing is outstanding, close cleanly: "You're clear. No open threads flagged."

---

## Formatting

Keep it tight. Use the section headers but keep each one brief. Total read time should be under 3 minutes. No em dashes. No padding. If a section has nothing to report, skip it or write "Clear" in one line.

---

## Example Output

**EOD Wrap — Wednesday, Apr 15**

**Today's Recap**
- Closer deal call (11am): Follow-up email sent by Elizabeth at 12:15pm. No meeting notes captured. Action: loop back with David Glasser's reply.
- Lunch with Scott Tenley (12:30pm): No follow-up noted. Scott mentioned a board update for May — worth capturing.
- TV slate review with Jenna (3pm): Notes saved in notes/meetings/tv-slate-apr-15.md.

**Action Items**
Completed today: Reviewed CAA submission. Replied to Ryan Hayden.
Carry-overs:
- Blocked on Asif: Approve Closer deal counter before next call
- Waiting on external: Modi travel dates (Ashley to confirm)
- In progress: Elizabeth prepping May board update materials

**Emails Needing a Reply**
- Scott Tenley: "Lunch tomorrow still good?" — Sent this morning, no reply yet.

**Tomorrow's First Look**
- 11:00am: Call, Asif + Ryan Hayden (CAA) // Submission follow-up (Dial-in: [link])
- 2:00pm: Internal, Asif + COC // Quarterly budget review
- 4:00pm: Open
Gap: 12-2pm open, 4pm onward clear.
Prep note: CAA call at 11am — recent deal email thread available for context.

**Before You Close Out**
No open drafts. No flagged carries. You're clear.
