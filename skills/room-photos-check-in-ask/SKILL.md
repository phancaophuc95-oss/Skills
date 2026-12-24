---
name: room-photos-check-in-ask
description: >-
  Use when a guest sends photos of the room on their check-out day: treat them
  as checked out and send the existing review request form.
---
# Room photos on check-out day: send review request


> Customize first: values written in curly braces, such as `{OWNER_NAME}`, `{PROPERTY_NAME}` or `{STAFF_NAME}` are placeholders for your own team. See `templates/team-config.example.yaml` and the README customization guide. Never paste real door codes, Wi-Fi passwords or guest documents into a skill file.

1. Open the guest groups for today's check-outs, meaning groups whose out date is today. Look for guests who sent photos of the room or apartment today. Passport or ID photos don't count.
2. Treat any guest who did as already checked out. Don't ask them.
3. Skip the group if:
   - a review request was already sent there, or
   - the group is on the owner's do-not-message list.
4. Otherwise, send the existing review form once: "Review Ask 1" from the `str-guest-messaging` skill (EN by default, VI for Vietnamese guests), exactly as written. Fill {GUEST} with the first name and drop the {DETAIL} sentence unless a real stay detail is known. Never write a new review message.
5. Space sends at least 1 minute apart.

Report back for each group whether the guest sent room photos (with the time), and either when the review request was sent or why it wasn't.
