# Cleaning schedule format and checklist

Format as {STAFF_NAME} posts in "{CLEANING_GROUP}". Vietnamese, no emoji, no bullets.

```
Đủ giờ X/Y phòng, còn thiếu: …
Lịch dọn DD/MM
Phòng có khách in
<room> out <time> - in <time>
Phòng chưa có khách in
<room> out <time>
Lưu
<room> - <time window>        (omit the section if no stay-over clean is known)
<optional note, e.g. "Kiểm tra 15.10 - in 6h" for an in-only room>
```

Conventions
- Room codes: dotted floor.room, 07.12A for floor 7.
- Times: 8h, 12h, 9h30, 23:59.
- `cb` = chưa biết. A missing time is written `cb – đã hỏi hh:mm`, never bare `cb`.
- `in khuya` / `in tối` = late arrival; `out sớm` = early check-out; `(gửi hành lý)` = luggage left.

Example (made up)

```
Đủ giờ 4/5 phòng, còn thiếu: 12.04 (giờ out)
Lịch dọn 21/12
Phòng có khách in
12.04 out cb – đã hỏi 15:32 - in 14h
17.20 out 11h - in 15h
Phòng chưa có khách in
6.15 out 9h
Lưu
21.19 - 13h-15h
```

Missing-times list for {STAFF_NAME} ({REPORT_BOT_NAME} posts in the {STAFF_GROUP})

```
@{STAFF_NAME} nhờ hỏi giờ giúp em (lịch dọn DD/MM):
- <room> <guest name>: thiếu giờ out
- <room> <guest name>: thiếu giờ in
```

Timeline

| Time | Who | What |
|---|---|---|
| 15:30 | {OPS_BOT_NAME} | Draft + {TIME_TABLE_NAME} table to {OWNER_NAME}, ends "duyệt lịch"; missing times to {REPORT_BOT_NAME} for {STAFF_NAME} |
| before 16:30 | {OPS_BOT_NAME} | If {STAFF_NAME} adds times: update and resend once |
| 16:30 | {OPS_BOT_NAME} | One reminder if not approved |
| 17:00 | {OPS_BOT_NAME} | Still not approved: top line of the 17:30 report |
| after "duyệt lịch" | {REPORT_BOT_NAME} | Post once, only to {CLEANING_GROUP} |
