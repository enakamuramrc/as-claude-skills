---
name: travel
trigger: /travel
description: >
  Upcoming trip summary for Asif. Pulls all travel details: flights, hotels, ground
  transport, and the schedule during the trip window. Trigger on /travel, 'upcoming
  trip', 'travel summary', 'what are my travel plans', 'where am I going', or
  'trip details'.
---

# Travel Summary

A full picture of Asif's next trip: flights, hotels, ground transport, and what's on the schedule while he's away. Designed to give him everything in one place before he walks out the door.

## How to Run

1. Scan the calendar for the next upcoming trip
2. Pull all relevant logistics from calendar events, workspace files, and email
3. Present as a single clean itinerary-style brief

---

## 1. Identify the Upcoming Trip

Check the calendar for the next 30 days for any travel-related events:
- Flights, hotel check-ins, out-of-office holds, travel days, city name in event title
- Keywords to look for: flight, hotel, depart, arrive, OOO, out of office, [city name]

If multiple trips are detected, surface the next one first, then mention subsequent trips briefly.

If no travel is found in the next 30 days, say so clearly and stop.

---

## 2. Flights

Check the calendar and `notes/` workspace for flight details. Also search Outlook for confirmation emails from the travel agent (Staci Sugita, staci@otgadvisors.com), First in Service, or any airline.

For each flight, show:
- Date and day of week
- Departure: airport, terminal if known, departure time (PT)
- Arrival: airport, arrival time (local + PT equivalent if different)
- Flight number and airline
- Confirmation number if available
- Private or commercial? Note if private charter details apply.

Flag anything not yet confirmed: "No flight confirmation found — may need to check with Staci."

---

## 3. Hotel

Search the calendar and email for hotel confirmation details.

Show:
- Hotel name, city
- Check-in and check-out dates
- Confirmation number if found
- Any notes (suite, upgrade, preferred room type)

If no hotel confirmation is found, flag it.

Note: Always cc Richard Pyles (satchuhm@gmail.com) on hotel emails. If a hotel email is being drafted, include Richard automatically.

---

## 4. Ground Transport

Search email and calendar for car service or driver details.

Show:
- Provider name (First in Service, hired car, hotel car, other)
- Pickup date, time, and location
- Dropoff destination
- Driver name and contact if known
- Confirmation or booking reference if available

If ground transport hasn't been arranged, flag it: "Ground transport for [leg] not yet confirmed."

Reminder: When receiving ground transport emails from Richard, save to the travel itinerary in Dropbox.

---

## 5. Schedule During Trip

Pull all calendar events during the trip dates (from departure day to return day).

For each event, show: date, time (local timezone, bolded if non-PT with UTC offset), title, attendees, location.

Flag:
- Any meetings that conflict with travel legs (e.g., a call during a flight window)
- Any meetings that may need dial-in or videoconference setup in a hotel or remote location
- Any meetings that could be affected if the flight is delayed

---

## 6. Logistics Checklist

Run a quick check and surface the status of each:
- [ ] Flights confirmed
- [ ] Hotel confirmed
- [ ] Ground transport confirmed (arrival and departure)
- [ ] Amie notified of travel dates
- [ ] Richard notified of travel dates
- [ ] Elizabeth has a copy of the full itinerary
- [ ] Security/guest list updated if any guests expected on-site

Flag anything not yet done.

---

## Formatting

Present as a clean itinerary: flights first, then hotel, then ground transport, then schedule, then checklist. Use dates and times clearly. Bold non-PT timezones. No em dashes. Keep it practical — this should be the one document Asif looks at before packing.

---

## Example Output

**Travel Summary: New York, Apr 22-25**

**Flights**
Out: Wed Apr 22 — LAX to JFK, Delta 412, departs 8:00am PT, arrives 4:15pm ET (1:15pm PT). Confirmation: ABC123.
Return: Fri Apr 25 — JFK to LAX, Delta 415, departs 6:30pm ET (3:30pm PT), arrives 9:45pm PT. Confirmation: DEF456.
Both flights confirmed.

**Hotel**
The Carlyle, New York. Check-in: Apr 22. Check-out: Apr 25.
Confirmation: GHI789. Suite reserved.

**Ground Transport**
- Apr 22 arrival: First in Service, pickup at JFK at 4:15pm ET. Driver: Marcus. Contact: 212-555-0100.
- Apr 25 departure: Hotel to JFK, pickup at 5:00pm ET. Confirmed.

**Schedule During Trip**
Thu Apr 23
- 10:00am ET **(ET, UTC-4)**: Breakfast, Asif + David Glasser // Closer deal (The Mark Hotel)
- 2:00pm ET: Call, Asif + Ryan Hayden // CAA submission (Dial-in: [link])
- 7:00pm ET: Dinner, Asif + Scott Tenley // Quarterly check-in (Le Bernardin)

Fri Apr 25
- 11:00am ET: Internal call, Asif + Modi // Weekly sync (Dial-in: [link])
Note: This call ends at 12pm ET. Plenty of buffer before 5pm pickup.

**Logistics Checklist**
- [x] Flights confirmed
- [x] Hotel confirmed
- [x] Ground transport confirmed
- [ ] Amie notified of travel dates — not confirmed
- [x] Richard notified
- [x] Elizabeth has itinerary
- [ ] Security/guest list — not needed for this trip
