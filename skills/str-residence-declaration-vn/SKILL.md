---
name: str-residence-declaration-vn
description: >-
  Use when declaring guests' temporary residence in Vietnam on the Bộ Công an
  site (tbltkbtt.bocongan.gov.vn, Vietnam's public government portal) from
  passport/visa images in the property management system.
---
# BCA residence declaration (khai tạm trú)


> Customize first: values written in curly braces, such as `{OWNER_NAME}`, `{PROPERTY_NAME}` or `{STAFF_NAME}` are placeholders for your own team. See `templates/team-config.example.yaml` and the README customization guide. Never paste real door codes, Wi-Fi passwords or guest documents into a skill file.

## Before you start
- Log in to tbltkbtt.bocongan.gov.vn with the login the owner sends through the Secure Form. Get the Authenticator code from the owner. Never repeat codes or passwords in chat.
- Open {PMS_NAME} ({PMS_URL}) in another tab. Read only, never edit.

## For each room
1. In {PMS_NAME}, open the booking and every ID image. For each guest, read the full name exactly as on the passport, the passport number, nationality, date of birth, gender, and the booking check-in and check-out dates.
2. **Foreigners** need a passport bio page plus one of the following:
   - a visa or e-visa (permitted stay = its expiry date)
   - an entry stamp with its permitted-stay date
   - a visa-exemption certificate. If there is no current entry stamp, ask the owner which date to use (example: exemption expiry).
   If a date is blurry or unclear, don't guess. Report what you see and ask the owner.
3. **Vietnamese guests** (CCCD or VN passport) go on the 'QL TBLT cho công dân Việt Nam' form and need both sides of the CCCD. Only declare them when the owner says to.
4. Use the 'QLTT KBTT cho NNN' form. Fill in:
   - arrival = check-in date. The date picker blocks future dates, so for guests landing after midnight, ask the owner (example: use the check-in date)
   - departure = check-out date
   - room number
   - permitted-stay date
   - children: none
5. **No duplicates:** search the passport number in 'Khách đang tạm trú' right before saving. If a record exists, skip that guest and report who entered it and its status.
6. Save once and check the 'Khai báo tạm trú thành công' toast. Then confirm the row in the list (status is usually 'Chưa xác nhận').

## Never
- Edit or delete existing records.
- Declare a guest twice.

## Report back
For each guest: declared or skipped (and why), last 3 digits of the passport, arrival date, departure date, permitted-stay date, and list status.
