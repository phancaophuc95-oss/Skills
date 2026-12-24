---
name: str-passport-intake-and-sync
description: >-
  Use when checking, collecting or uploading passport/visa/entry-stamp/CCCD
  images for short-term rental guests checking in today (the ops bot 16:00),
  logging "ready for BCA" or "missing" for the reporting bot's 20:45 Bộ Công
  an declaration, or listing missing documents for staff.
---
# {PROPERTY_NAME} passport intake and sync


> Customize first: values written in curly braces, such as `{OWNER_NAME}`, `{PROPERTY_NAME}` or `{STAFF_NAME}` are placeholders for your own team. See `templates/team-config.example.yaml` and the README customization guide. Never paste real door codes, Wi-Fi passwords or guest documents into a skill file.

{OPS_BOT_NAME} collects documents into {PMS_NAME} and `passport-log.md`. **{REPORT_BOT_NAME}** does the Bộ Công an declaration (see `str-residence-declaration-vn`). {OPS_BOT_NAME} never opens the Bộ Công an site.
Guest ID images are sensitive: keep them on {PMS_NAME} and local run folders; never paste passport numbers or images into chat or group lists.

## What counts as complete

| Guest | Needed |
|---|---|
| Foreign guest | Passport bio page **and** one of: visa/e-visa, Vietnam entry stamp, visa-exemption certificate |
| Vietnamese guest | CCCD front and back (or VN passport) |

Count people, not images: a booking for 4 needs documents for 4. Blurry or unreadable: treat as missing and say why.

## 16:00 check ({OPS_BOT_NAME})

1. Open {PMS_NAME}. List **today's {PROPERTY_NAME} check-ins** (skip host bookings; note them as "host booking").
2. For each booking open the customer record and count ID images. Read `passport-log.md` first so nothing is uploaded twice.
3. If images are missing on {PMS_NAME}, look in the guest's WhatsApp/Zalo group. Upload each new, readable document image to that customer's record, save, and reopen the record to confirm the image count.
4. Classify each booking:
   - `complete`
   - `missing hộ chiếu x/y khách`
   - `missing mộc nhập cảnh | visa`
   - `missing hộ chiếu/CCCD x/y khách`
5. Missing documents go on a list for {REPORT_BOT_NAME} to post in the {STAFF_GROUP} tagging **{STAFF_NAME}**. Scan WhatsApp/Zalo first so a document the guest already sent is not reported missing.
6. Append one log line per booking: `date time | unit | guest | CusCode | 16h: <status> | listed for {STAFF_NAME}` (when listed).

## Evening status for {REPORT_BOT_NAME} (20:45 handoff)

- Write in `passport-log.md`, per booking: `ready for BCA` or `missing: …`. Then stop.
- Do **not** send a list to {REPORT_BOT_NAME}; {REPORT_BOT_NAME} reads `passport-log.md` and {PMS_NAME} itself.
- Documents that arrived after 16:00 change the status; re-check {PMS_NAME} before writing.

## Escalation

- Guest unreachable (no WhatsApp/Zalo group): note it in the log and the list; {SUPPORT_GROUP} route applies if the guest has no group at all.
- Images belong to other people than the booking name, or the guest count looks wrong: report to {OWNER_NAME}, do not upload or relabel.
- {PMS_NAME} logged out: follow the re-login rule in `run-rules.md`; tell {OWNER_NAME} only if re-login fails.

## Report to {OWNER_NAME} (short)

```
Passport 16h DD/MM: đủ X/Y phòng.
Thiếu (đã chuyển {STAFF_NAME}): <room> – <what is missing>
Khác thường: <room> – <issue>
```

## Never

- Declare residence, or open the Bộ Công an site.
- Upload the same image twice, or delete images.
- Ask guests for documents yourself when the current rule routes missing documents to {STAFF_NAME}'s list.
