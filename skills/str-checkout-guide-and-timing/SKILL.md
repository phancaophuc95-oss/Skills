---
name: str-checkout-guide-and-timing
description: >-
  Use when sending the short-term rental check-out guide (checkout reminder +
  clip) to guests checking out tomorrow (the ops bot 17:30), recording
  confirmed check-out times, checking invite-link joins, or drafting replies
  for late check-out and luggage requests for the owner.
---
# {PROPERTY_NAME} check-out guide and timing


> Customize first: values written in curly braces, such as `{OWNER_NAME}`, `{PROPERTY_NAME}` or `{STAFF_NAME}` are placeholders for your own team. See `templates/team-config.example.yaml` and the README customization guide. Never paste real door codes, Wi-Fi passwords or guest documents into a skill file.

The check-out guide is the approved "Checkout Reminder" text plus `checkout-clip.mp4` from the shared {PROPERTY_NAME} templates folder. Send the saved text exactly; do not rewrite it. {OPS_BOT_NAME} does not **ask** guests for their check-out time; missing times go to {STAFF_NAME}'s list (`str-daily-staff-tasklist`).

## 17:30 run ({OPS_BOT_NAME})

1. Open {PMS_NAME} for **tomorrow's {PROPERTY_NAME} check-outs**. Read `passport-log.md` for guides already sent.
2. Open each guest's group on WhatsApp or Zalo (click the chat in the list; check which box is focused before typing). Scan both apps before sending anything.
3. Skip the guest when:
   - the guide was already sent in that group (by {OPS_BOT_NAME}, staff or {OWNER_NAME})
   - the group is on the do-not-message list
   - the room, guest name or dates in the group differ from {PMS_NAME}: do not send; tell {OWNER_NAME} what differs and wait
   - the guest has not checked in yet: send after check-in
   - staff are mid-conversation with the guest about check-in or a problem: report to {OWNER_NAME} instead
4. Send once: the guide text in the guest's language (Vietnamese guests get the VI text, others EN), then the clip as an mp4 document, no caption. If the clip upload hangs, retry once; if it still fails, tell {OWNER_NAME}.
5. If the guest already confirmed a clear check-out time that is not on {PMS_NAME}, record it in the GUEST OUT End Time and verify it saved.
6. Check guests who received an invite link earlier (ledger status "created"): note whether they joined.
7. If the cleaning schedule is still unapproved at 17:00, put "lịch dọn chưa được duyệt" at the top of this report.
8. Log every send and skip: `date time | unit | guest | - | checkout reminder + clip sent | <time confirmed / not confirmed>`.

## Late check-out and luggage requests

- Do not agree to a late check-out or luggage storage yourself unless {OWNER_NAME} approved that exact reply.
- Put a **ready-to-send draft reply** for each such guest in the 17:30 report, using the approved late check-out template.
- Check tomorrow's check-ins for that room: a same-day arrival limits late check-out. Say so in the report so {OWNER_NAME} can decide.
- Standard late check-out offer in the approved template: until 12:00, then luggage can stay in the apartment; one key card in mailbox {CARD_MAILBOX}, the other on the living-room table.
- After {OWNER_NAME} approves a late time, record it on {PMS_NAME} and send the approved reply once.

## Report to {OWNER_NAME} (short)

```
Check-out guide 17:30 (CO DD/MM): đã gửi X/Y.
Bỏ qua: <room> – <lý do>
Late check-out / hành lý: <room> – khách xin <gì>; nháp trả lời: …
Link mời chưa vào nhóm: <room>
```

## Never

- Ask the guest for their check-out time in this run.
- Send the guide twice, or send after 22:30.
- Promise a late check-out time that clashes with the next arrival.
- Include door codes or Wi-Fi passwords in the report.
