---
name: str-daily-staff-tasklist
description: >-
  Use when building the next-day in/out list for the owner or the consolidated
  daily task list for staff (today's check-outs, review asks rounds 1/2/3,
  guest groups and check-in guides, missing times) that the reporting bot
  posts in the staff group.
---
# {PROPERTY_NAME} daily staff task list


> Customize first: values written in curly braces, such as `{OWNER_NAME}`, `{PROPERTY_NAME}` or `{STAFF_NAME}` are placeholders for your own team. See `templates/team-config.example.yaml` and the README customization guide. Never paste real door codes, Wi-Fi passwords or guest documents into a skill file.

{OPS_BOT_NAME} does **not** send check-out-time asks or review asks to guests. {OPS_BOT_NAME} builds lists; {REPORT_BOT_NAME} posts them in the {STAFF_GROUP} tagging **{STAFF_NAME}**. Standing `run-rules.md` wins on conflict.

## 08:00 next-day in/out list ({OPS_BOT_NAME} -> {OWNER_NAME})

1. Open {PMS_NAME} TeamDailyTask for **tomorrow**. Collect {PROPERTY_NAME} check-ins and check-outs (other buildings only if the routine asks).
2. For each booking: dates, room, guest name, guest count, and any known time or note (arrival note, early in, luggage).
3. Mark rooms with no time yet as `chưa có giờ`. Do not guess.
4. List stays of 8+ nights separately for {STAFF_NAME} to follow.
5. Send the list to {OWNER_NAME} in chat. Short summary line first: counts of in and out.
6. Record arrival/check-out times the guest already gave in their group into {PMS_NAME} only when the time is clear; log it.

## 13:00 consolidated list for {STAFF_NAME} ({OPS_BOT_NAME} -> {REPORT_BOT_NAME} -> {PROPERTY_NAME} group)

Build one list with these parts, in this order:

1. **Khách out hôm nay**: today's {PROPERTY_NAME} check-outs. Ask {STAFF_NAME} to check whether the guest has left / left luggage, and to send review ask **lần 1** once the guest is out.
2. **Review lần 2 / lần 3**: lần 2 on check-out +1 day, lần 3 on check-out +3 days. Nothing after check-out +14. Skip guests already reviewed (check {REVIEWS_GROUP} CO dd/mm checklists), already asked for that round, complaining, or host bookings. Details: `str-review-followup-and-recovery`.
3. **Group khách in ngày mai**: tomorrow's check-ins without a group, or with a group the guest has not joined, or where the check-in guide is not sent. Note channel (WA/ZL), language (VI/EN), and whether the guest is returning.
   - Returning guest: reuse the old group and rename it (and the contact) to `<in d/m>-<out d/m> <room> <guest name>`. No new group.
   - Guest not on WhatsApp: check Zalo before writing "no group".
   - No WhatsApp and no Zalo: send {REPORT_BOT_NAME} a **{SUPPORT_GROUP}** request (phone number + Airbnb message link) asking the Airbnb team to send the check-in guide and ask for passport/visa and arrival time. {REPORT_BOT_NAME} posts it without waiting for approval.
4. **Hỏi giờ out ngày mai**: tomorrow's check-outs with no check-out time on {PMS_NAME}.
5. **Passport còn thiếu** (if any from the 16:00 check carried over).

## Before handing the list to {REPORT_BOT_NAME}

- Scan **WhatsApp Web and Zalo Web** and compare with the groups. Drop items already handled there (guide already sent, guest already joined, time already given, review already asked).
- Skip do-not-message groups listed in `run-rules.md`.
- Check the log so an item is not listed twice for the same round on the same day.
- Send the list part's report when it is done, even if other work continues.

## {REPORT_BOT_NAME} posting

- Post the list as received, in one message, in the {STAFF_GROUP}, tagging {STAFF_NAME}.
- Before posting, check the group for the same list today; do not double-post.
- {REPORT_BOT_NAME} does not open guest groups on WhatsApp/Zalo.

## Output format

```
CHO {STAFF_NAME} – việc 13h DD/MM
1) Khách out hôm nay (kiểm tra đã out/hành lý + review lần 1 khi đã out):
- <room> <guest name>
2) Review lần 2 (CO DD/MM): …
   Review lần 3 (CO DD/MM): …
3) Group khách in ngày mai:
- <room> <guest name>: <tạo group + gửi hướng dẫn | gửi link mời + hướng dẫn | dùng lại group cũ, đổi tên>
4) Hỏi giờ out ngày mai: …
5) {SUPPORT_GROUP} (gửi riêng {REPORT_BOT_NAME}): …
```

Leave a part out when it is empty. If every part is empty, send nothing to the group and keep the report to one line.

## Never

- Send check-out-time asks or review asks to guests directly.
- Put door codes, Wi-Fi passwords or passport numbers in a list posted to a group. Refer to where staff can find them.
- Create one-off batch routines for leftover groups; leftovers go to the next 13:00 run unless {OWNER_NAME} asks.
