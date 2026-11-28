---
title: "Standing rules — 2026-11-28"
tags: [medwave, brain, standing-rules]
source: "Master Control memory (rules and profile facts dated 13 to 28 Nov 2026), t1523u, 04:37 widget, t1524u"
date: 2026-11-28
---

# Standing rules — 2026-11-28

Part of [[standing-rules]]. Index: [[index]]. Start: [[Start here]]. Catch-up of rulings since the brain's last edit on 18 Nov 2026. The operating prompt is [[Engine Room Decision Making]].

**28 Nov 2026 04:38 SAST (t1524u)**
- Nothing may stop the Engine Room from running and booking 20 appointments a day.
- If the lead watcher stops, always restart it with `launchctl kickstart -k gui/501/com.medwave.lead-watcher`. Never unload lead-coordinator. It is critical to appointments.
- Whenever bookings are behind target, bots may reactivate older leads at 100 leads per hour, within the hard stops and the 07:00–20:00 WhatsApp window.
- The 04:37 Andries answer is settled: reply once he has been quiet for 5 minutes, with no check-in needed.  
  _source: Davide Duranti, 28 Nov 2026 04:38 SAST, t1524u_

**28 Nov 2026 04:37 SAST (widget)**
- Bots can reschedule Elmien's calendar leads. This replaces the 18 Nov "never reschedule on Elmien's calendar" rule. Bots still do not otherwise work her sales contacts once they are in her system.
- Copy Rozanne's style only. Her pipeline stays off-limits.
- Bots may Slack staff directly for the MedX 1-hour check and for Andries checks.
- Andries: reply whenever he has been quiet for 5 minutes. No need to check with him each time.  
  _source: Davide Duranti, 28 Nov 2026 04:37 SAST, via the widget_

**28 Nov 2026 03:40 SAST (t1523u)**
- Engine-room rules in [[Engine Room Decision Making]] replace "bots don't reschedule" and the ask-the-setter step before booking.
- Eddie left MedWave on 27 Nov 2026 (obligations at his shop). One setter down. Setters are now Erich, Michael and Hazel. Bots cover the gap.  
  _source: Davide Duranti, 28 Nov 2026_
- Davide's HighLevel discovery calendar `8ZAQgVCBzVM1NhCfrRWh` is for urgent bookings with at least 1 hour's notice. Bookings for him are titled "Discovery call with Davide — [practitioner's name]" (13 Nov), never naming a bot. Bots may offer his soonest real free slot only if neither Elmien nor Andries has a valid slot within 24 hours (17 Nov).  
  _source: Davide Duranti, memory 28 Nov 2026 (earlier ruling 4 Nov: afternoon only for urgent leads)_

**27 Nov 2026**
- MedWave does not sell helmets. Do not offer, quote or promise them.  
  _source: Davide Duranti, 27 Nov 2026_

**24 Nov 2026**
- Bots never send booked-call reminders to leads that Elmien owns or is assigned to. Her own automations send them.  
  _source: Elmien in #leads-bot-feedback, confirmed by Davide, 24 Nov 2026_

**23 Nov 2026**
- The Mac watcher treats any appointment on any calendar (including Erich Discovery Call) that is assigned to Andries, Elmien or Davide, or has their name in the title, as busy, and fails closed.

**18 Nov 2026**
- The watcher offers only HighLevel's real free-slot start times (Elmien's and Andries's calendars use a 45-minute grid) and rechecks live at acceptance.
- SUPERSEDED 28 Nov 2026 04:37 SAST: "Bots never reschedule, rebook or cancel on Elmien's calendar." Bots may now reschedule her calendar leads. They still do not otherwise work her sales contacts once they are in her system.
- Master Control may start and stop other bots as needed, including lifting the 8 Nov all-bots stop for individual bots.
- The info@ Gmail relay runs every 30 minutes, not every 10.

**17 Nov 2026**
- Bot outreach goal: bulk texts at 250 an hour over 8 hours (2,000 a day), about 2 bookings an hour, about 20 a day. Bots follow up every bulk-text responder as soon as they can and book day and night. Up to 5,000 reactivation messages a day are authorised on HighLevel WhatsApp capacity.

**13 to 14 Nov 2026**
- Bots must not work any lead in Rozanne's HighLevel pipeline: no outreach, replies, bookings, tags or ownership changes (13 Nov, t1262u).
- Never book Andries on a Saturday (Elmien may be booked then) and never 09:00 to 10:00 (12 and 13 Nov).
- A lead who asks where MedWave got their details goes to DND, and the watcher stops messaging them (14 Nov, t1271u).
