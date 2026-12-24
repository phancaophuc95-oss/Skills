---
name: str-cleaning-schedule-draft
description: >-
  Use when drafting, updating, reminding about, or posting the daily cleaning
  schedule for a short-term rental property (afternoon draft and arrival time
  table, staff-reported times, approval reminder, posting after the owner
  approves).
---
# {PROPERTY_NAME} cleaning schedule draft


> Customize first: values written in curly braces, such as `{OWNER_NAME}`, `{PROPERTY_NAME}` or `{STAFF_NAME}` are placeholders for your own team. See `templates/team-config.example.yaml` and the README customization guide. Never paste real door codes, Wi-Fi passwords or guest documents into a skill file.

Owner of the draft: **{OPS_BOT_NAME}**. Approver: **{OWNER_NAME}**. Poster: **{REPORT_BOT_NAME}**. Cleaner-side asker: **{STAFF_NAME}**.
Standing rules in the shared {PROPERTY_NAME} `run-rules.md` win over this skill when they differ.

## Roles

| Step | Responsible | Approves | Informed |
|---|---|---|---|
| Collect in/out times | {OPS_BOT_NAME} | – | – |
| Ask guests for missing times | {STAFF_NAME} (via {STAFF_GROUP}) | – | {OPS_BOT_NAME} |
| Draft + {TIME_TABLE_NAME} time table | {OPS_BOT_NAME} | {OWNER_NAME} | – |
| Post approved schedule | {REPORT_BOT_NAME} | {OWNER_NAME} ("duyệt lịch") | cleaning team |

## 15:30 draft ({OPS_BOT_NAME})

1. Open {PMS_NAME} TeamDailyTask for **tomorrow**. List every {PROPERTY_NAME} room with a check-out, a check-in, or a stay-over clean.
2. For every room, find **both** the check-out time and the check-in time. Sources, newest wins:
   - {PMS_NAME} time cells and notes
   - the guest's WhatsApp/Zalo group (scan both apps before building any list)
   - times {STAFF_NAME} already reported
3. A room still missing a time:
   - add it to the "missing times" list for {REPORT_BOT_NAME} to post in the {STAFF_GROUP}, tagging {STAFF_NAME}. **{OPS_BOT_NAME} does not message the guest.**
   - write the room in the draft as `cb – đã hỏi hh:mm` (hh:mm = when the room was handed to {STAFF_NAME}). Never leave a bare `cb`.
4. First line of the draft: `Đủ giờ X/Y phòng, còn thiếu: …` (or `còn thiếu: không`).
5. Build the draft in {STAFF_NAME}'s posting format (see `references/format-and-checklist.md`), plus the {TIME_TABLE_NAME} time table.
6. Send the draft to {OWNER_NAME} in chat only. The last line is exactly `duyệt lịch`. {OPS_BOT_NAME} posts nothing to Telegram.
7. Do not start creating guest groups for the day after tomorrow in this window.

## Updates and reminders

- **{STAFF_NAME} reports more times before 16:30:** update the draft, replace `cb – đã hỏi hh:mm` with the real time, recount `Đủ giờ X/Y`, and resend to {OWNER_NAME} **once**. Last line still `duyệt lịch`.
- **16:30, not approved:** {OPS_BOT_NAME} reminds {OWNER_NAME} **once** in chat.
- **17:00, still not approved:** put "lịch dọn chưa được duyệt" at the top of the 17:30 report.

## Posting ({REPORT_BOT_NAME})

1. Post only after {OWNER_NAME} writes `duyệt lịch`. If {OWNER_NAME} writes only "duyệt", ask which item before posting.
2. Post the approved version {OPS_BOT_NAME} passes on, unchanged, **only to {CLEANING_GROUP}**. Not to older or duplicate cleaning groups, not to other buildings' housekeeping groups.
3. Post once. If the schedule is already in the group, do not repost; report that instead.

## Check before sending the draft

- [ ] Every room on tomorrow's list is in the draft, in the right section.
- [ ] Every room has an out time and an in time, or reads `cb – đã hỏi hh:mm`.
- [ ] First line `Đủ giờ X/Y phòng, còn thiếu: …` matches the rooms marked `cb – đã hỏi`.
- [ ] Room codes are dotted `floor.room` (e.g. 21.19, 07.12A); times like 8h, 9h30, 23:59.
- [ ] Missing-time list for {STAFF_NAME} matches the `cb – đã hỏi` rooms, and WhatsApp/Zalo were scanned first.
- [ ] Last line is `duyệt lịch`.
- [ ] No door code, Wi-Fi password or passcode appears in the draft.

## Never

- Message guests for missing times.
- Post the schedule before `duyệt lịch`, or post it to any other group.
- Guess a time. Unknown stays `cb – đã hỏi hh:mm`.
