---
name: str-review-followup-and-recovery
description: >-
  Use when tracking short-term rental review asks lần 1/2/3 for guests who
  checked out (the ops bot 13:00 list for staff), checking the reviews group
  for reviewed guests, coordinating the reporting bot's review reminders in
  staff groups, or handling a low review or unhappy guest before asking for a
  review.
---
# {PROPERTY_NAME} review follow-up and recovery


> Customize first: values written in curly braces, such as `{OWNER_NAME}`, `{PROPERTY_NAME}` or `{STAFF_NAME}` are placeholders for your own team. See `templates/team-config.example.yaml` and the README customization guide. Never paste real door codes, Wi-Fi passwords or guest documents into a skill file.

{OPS_BOT_NAME} does not send review asks to guests. {OPS_BOT_NAME} builds the review list; {REPORT_BOT_NAME} posts it in the {STAFF_GROUP} tagging **{STAFF_NAME}**. Approved ask texts live in the shared {PROPERTY_NAME} `review-request.md`; use them unchanged when a text is needed.

## Cadence

| Round | When | Skip if |
|---|---|---|
| Lần 1 | Check-out day, after the guest has left | reviewed, complained, host booking |
| Lần 2 | Check-out + 1 day | reviewed, already asked lần 2, complained |
| Lần 3 | Check-out + 3 days (last ask) | reviewed, already asked lần 3, complained |
| Stop | After check-out + 14 days | always |

## Build the list ({OPS_BOT_NAME} 13:00)

1. From {PMS_NAME}, list {PROPERTY_NAME} check-outs for today (lần 1), yesterday (lần 2) and 3 days ago (lần 3).
2. Read Telegram **{REVIEWS_GROUP}** CO dd/mm checklists. A guest ticked done, or who said they reviewed, is **reviewed**: drop them.
3. Read `passport-log.md` for rounds already listed, so a round is not listed twice.
4. Scan WhatsApp/Zalo groups: drop guests who already got that ask, and flag guests who complained or reported a problem.
5. Complained or problem guests: **do not list them for a review ask**. Put them under "cần xử lý trước" for {OWNER_NAME}, with the guest's words.
6. Log each listed round.

Output (part of the 13:00 list):

```
Review lần 1 (CO DD/MM, khi khách đã out): <room> <guest>
Review lần 2 (CO DD/MM): …
Review lần 3 (CO DD/MM): …
Đã review: <room> <guest> <stars>
Cần xử lý trước (không xin review): <room> <guest> – <vấn đề>
```

## Recovery before a review

- A guest unhappy during the stay or at check-out is a recovery case, not a review ask. Complaints, refunds, money and damage go to {OWNER_NAME} (see `str-complaint-reply`).
- Low review already posted: tell {OWNER_NAME} with room, stars and the review's main point. Any public reply is drafted for {OWNER_NAME}; nothing is posted without approval.
- Tag recurring themes (cleanliness, noise, check-in, amenities) so maintenance or cleaning can fix the cause.

## Fair asks

- Ask every eligible guest the same way. Do not offer anything in exchange for a review, and do not ask for a specific star rating or wording.
- Do not pressure: at most the three rounds, then stop.

## {REPORT_BOT_NAME}

- Post {OPS_BOT_NAME}'s review list as received, once, tagging {STAFF_NAME}.
- Review reminders in staff groups ({REVIEWS_GROUP}) follow {REPORT_BOT_NAME}'s standing role; do not repeat a reminder already posted.

## Never

- Send review asks to guests directly.
- Ask a guest who complained for a review before {OWNER_NAME} decides.
- Put passport numbers, codes or passwords in review lists.
