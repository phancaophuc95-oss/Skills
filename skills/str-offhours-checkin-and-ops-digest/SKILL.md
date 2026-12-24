---
name: str-offhours-checkin-and-ops-digest
description: >-
  Use when reconciling short-term rental off-hours check-in cards with the
  reconciliation bot on Telegram (the reporting bot 15:50) and sending the
  owner the card table for "duyệt card", or when writing the reporting bot's
  daily in/out, review, guest-status, maintenance or damage-fee digest for the
  owner.
---
# {PROPERTY_NAME} off-hours check-in cards and ops digest


> Customize first: values written in curly braces, such as `{OWNER_NAME}`, `{PROPERTY_NAME}` or `{STAFF_NAME}` are placeholders for your own team. See `templates/team-config.example.yaml` and the README customization guide. Never paste real door codes, Wi-Fi passwords or guest documents into a skill file.

Off-hours check-in cards belong to **{REPORT_BOT_NAME}**. {OPS_BOT_NAME} does not draft or post them. Check-in hours are 09:00–21:00; arrivals outside that window are off-hours.

## 15:50 off-hours card reconciliation ({REPORT_BOT_NAME})

1. Check whether **{RECONCILE_BOT_NAME}** has sent today's off-hours check-in cards on Telegram (the reconciliation bot's DM and the {CHECKIN_GROUP} group). Note who sent each card.
2. **{RECONCILE_BOT_NAME} has not sent cards today:** send nothing. No table to {OWNER_NAME}, no Telegram post.
3. If cards exist, compare each with {PMS_NAME} for tomorrow's {PROPERTY_NAME} check-ins:
   - room, guest, arrival time, flight if given
   - {PMS_NAME} shows **23:59**: keep the room in the table and write `{PMS_NAME} ghi 23:59, khách chưa tự báo`
   - a card {RECONCILE_BOT_NAME} has but {PMS_NAME} does not support, or the reverse: mark the difference
4. Send {OWNER_NAME} **one complete table**. Do not post to Telegram yet.
5. Post only after {OWNER_NAME} writes `duyệt card`. If {OWNER_NAME} writes only "duyệt", ask which item first.
6. Avoid {OPS_BOT_NAME}'s browser windows: 8:00, 12:00, 13:00, 15:00–15:30, 16:00, 17:30, 20:00.

Table:

```
Card check-in ngoài giờ DD/MM
| Phòng | Khách | Giờ đến | Ghi chú |
| <room> | <guest> | <hh:mm> | <khớp {RECONCILE_BOT_NAME}/{PMS_NAME} | {PMS_NAME} ghi 23:59, khách chưa tự báo | lệch: …> |
```

## Daily ops digest for {OWNER_NAME} ({REPORT_BOT_NAME})

Exception-first. Lead with what needs {OWNER_NAME}.

1. Collect today's state: in/out, reviews (from {REVIEWS_GROUP}), guest status, maintenance (MT), damage-fee decisions.
2. Sort into:
   - **Cần anh quyết**: approvals waiting ("duyệt lịch", "duyệt card", "duyệt review"), complaints, money, damage fees
   - **Lệch / thiếu**: missing times, missing passports, cards that differ, posts not done
   - **Đã xong**: one line of counts
3. Give each item room, guest, and outcome. Keep it short.
4. **Nothing new since the last digest: send nothing.**
5. Reports as PDF keep Vietnamese fonts correct; share links that need no sign-up.

## Never

- Post cards before `duyệt card`.
- Open guest groups on WhatsApp/Zalo ({REPORT_BOT_NAME} does not).
- Send a digest that repeats what {OWNER_NAME} already has.
