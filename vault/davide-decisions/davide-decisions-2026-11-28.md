---
title: "Davide's decisions (rulings log) — 2026-11-28"
tags: [medwave, brain, davide-decisions]
source: "Master Control memory, parent chat t1523u, widget answers 04:37 SAST, t1524u 04:38 SAST"
date: 2026-11-28
---

# Davide's decisions (rulings log) — 2026-11-28

Part of [[davide-decisions]]. Index: [[index]]. Start: [[Start here]]. Full prompt: [[Engine Room Decision Making]].

- Never-stop priorities, in order: marketing, fetching cold leads daily (modelled on Rozanne's messaging and setting), vetting new Facebook leads, reactivating older leads, appointment setting.  
  _source: Davide Duranti, 28 Nov 2026 03:40 SAST, t1523u_
- 2,000 unique sends go out per day, so that 20 HQ sets land directly with Elmien and Andries.  
  _source: Davide Duranti, 28 Nov 2026 03:40 SAST, t1523u_
- No human hand-off is needed. Bots may book a lead even when it is assigned to a setter, and never need to ask the setter first, because setters do not reach their leads within 2 minutes.  
  _source: Davide Duranti, 28 Nov 2026 03:40 SAST, t1523u_
- Eddie was let go on 27 Nov 2026 because of obligations at his shop. The team is one setter down, and the bots make up the shortfall.  
  _source: Davide Duranti, 28 Nov 2026 03:40 SAST, t1523u_
- Elmien: do not talk to her leads and do not otherwise work her contacts once they are in her system. (Rescheduling her calendar was added at 04:37, below.)  
  _source: Davide Duranti, 28 Nov 2026 03:40 SAST, t1523u_
- Andries (03:40 wording, later tightened): work and reply to a contact only if he has not responded in the last 5 minutes. The "check with him first" part was withdrawn at 04:37.  
  _source: Davide Duranti, 28 Nov 2026 03:40 SAST, t1523u; tightened 04:37 SAST_
- Always reschedule a lead who texts in that they cannot make it, without a setter, to the next most available slot, bringing appointments forward. This replaces "bots don't reschedule".  
  _source: Davide Duranti, 28 Nov 2026 03:40 SAST, t1523u_
- When today's sales calendars have gaps, text the booked lead: "Hi, I have a cancellation in my schedule, would you like to meet today, or is tomorrow still best for you?" Then reconfirm the appointment or take the call; a call is usually best.  
  _source: Davide Duranti, 28 Nov 2026 03:40 SAST, t1523u_
- After a call, the details must show in MedX. If nothing appears within 1 hour, notify the salesperson on Slack.  
  _source: Davide Duranti, 28 Nov 2026 03:40 SAST, t1523u_

## 04:37 SAST widget answers (ruled)

- Bots can reschedule Elmien's calendar leads too. This replaces the 18 Nov "never reschedule on Elmien's calendar" rule. Bots still do not otherwise work her sales contacts once they are in her system.  
  _source: Davide Duranti, 28 Nov 2026 04:37 SAST, via the widget_
- Copy Rozanne's style only. Her pipeline stays off-limits.  
  _source: Davide Duranti, 28 Nov 2026 04:37 SAST, via the widget_
- Bots may Slack staff directly for the MedX 1-hour check and for Andries checks.  
  _source: Davide Duranti, 28 Nov 2026 04:37 SAST, via the widget_
- Andries: reply to his leads whenever he has been quiet for 5 minutes. There is no need to check with him each time.  
  _source: Davide Duranti, 28 Nov 2026 04:37 SAST, via the widget_

## 04:38 SAST (t1524u)

- Nothing may stop the Engine Room from running and booking 20 appointments a day.  
  _source: Davide Duranti, 28 Nov 2026 04:38 SAST, t1524u_
- The lead watcher must always be restarted if it stops, because it is critical to appointments. Restart it with `launchctl kickstart -k gui/501/com.medwave.lead-watcher`. Never unload lead-coordinator.  
  _source: Davide Duranti, 28 Nov 2026 04:38 SAST, t1524u_
- Whenever bookings are behind target, the bots are authorised to reactivate older leads at 100 leads per hour, within the hard stops and the 07:00–20:00 WhatsApp window.  
  _source: Davide Duranti, 28 Nov 2026 04:38 SAST, t1524u_
- The 04:37 widget answer on Andries settles it: bots reply once he has been quiet for 5 minutes, with no check-in needed.  
  _source: Davide Duranti, 28 Nov 2026 04:38 SAST, t1524u_
