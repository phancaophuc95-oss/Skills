---
name: str-complaint-reply
description: >-
  Use when a short-term rental guest complains (broken amenity, cleanliness,
  noise, refund demand, review threat, cancellation) or causes damage: reply
  per Airbnb rules without admitting fault; money, damage charges and disputes
  go to the owner.
---
# {PROPERTY_NAME} complaint reply


> Customize first: values written in curly braces, such as `{OWNER_NAME}`, `{PROPERTY_NAME}` or `{STAFF_NAME}` are placeholders for your own team. See `templates/team-config.example.yaml` and the README customization guide. Never paste real door codes, Wi-Fi passwords or guest documents into a skill file.

Keep your own full policy notes and sources in `{COMPLAINT_LOG_PATH}`; guest damage details can live in a `damage-claim-guide.md` next to it. Use the templates below exactly in spirit; fill only `{GUEST}`, `{ISSUE}`, and `{UNIT}`. **Send nothing to any guest until {OWNER_NAME} approves the message**, unless a standing rule already covers that exact case. Complaints, refunds, discounts and money matters always go to {OWNER_NAME}. Do not invent a new review or refund message.

Prefer the guest’s language (Vietnamese guests → VI; others → EN). Sign-off: `{ACCOUNT_OWNER} and the {BRAND_NAME} team`. Keep replies WhatsApp-length, one bubble.

## Hard rules

1. Reply fast and with empathy, but do not admit fault. Thank the guest, acknowledge the inconvenience, and say we will help. Do not say the listing was wrong, unsafe, or unclean, that “this is our fault,” or that we “failed” or “broke” something. Do not accept liability.
2. Ask for a photo or short video and roughly when they first noticed the issue. Also ask them, if they can, to send the same photos on the Airbnb message thread. Do **not** mention the 72-hour reporting window in a first guest message. Still help if they write later, and tell {OWNER_NAME}.
3. Offer a concrete next step, not an unverifiable deadline. Say the team will check, and we will update once the next step is confirmed. For cleanliness, it is fine to say we will check those areas and reclean if needed. Do not promise “repair or replace,” “put it right,” or “khắc phục,” and do not promise an arrival time unless staff or {OWNER_NAME} have confirmed it.
4. Never promise or discuss refunds, discounts, or compensation in the group. No cash, bank transfer, MoMo, or any off-platform payment. Financial requests go through the Airbnb Resolution Center (Trips > this reservation > Resolution Center). If the guest wants Airbnb involved, they can use Get Help on the reservation page. Escalate money requests to {OWNER_NAME} at once.
5. Keep a record (messages, photos, times, who was notified, what was offered). Ask staff for before/after photos. This is an internal {PROPERTY_NAME} practice.
6. Copy a short factual summary onto the official Airbnb message thread so Support can see it (what was reported, when, evidence, what was offered). Do not leave the whole case only on WhatsApp or Zalo. Keep helping in the group as well.
7. Do not threaten, argue, blame the guest, or mention reviews. Do not ask for a good review or suggest that help depends on a review.
8. If the guest links a review to money, treat it as review extortion. Do not engage on the review, do not offer money to stop or change it, and do not ask them to edit or remove a review. Tell {OWNER_NAME} immediately so they can report it to Airbnb.
9. If they say they already reported it and nothing happened: do not argue about where or when they reported. Ask when, and to whom, and for photos or video. Start a check now and escalate to {OWNER_NAME}. Only apologise for a delay in follow-up when there actually was a delay (not for “our failure”); otherwise say we want to help now. Never tell an in-stay guest to cancel.
10. Cancellation goes through Airbnb’s own flow. Do not cancel in the group, do not ask the guest to cancel on the host’s behalf, and do not promise a refund if they cancel. Future booking → template (f2). Problem during the current stay → template (f1): keep offering a fix; Resolution Center for a financial request; Get Help if they want Airbnb involved. Never tell an in-stay guest to cancel themselves.
11. Safety first; money still stays on Airbnb. Emergency numbers in Vietnam: 113 police, 114 fire brigade, 115 ambulance. Escalate to {OWNER_NAME} immediately and keep helping.

## Placeholders

- `{GUEST}` = first name
- `{ISSUE}` = short neutral description (e.g. “the television,” “the air conditioning”)
- `{UNIT}` = room number (e.g. “17.20”)

## Choose a template

| Case | Template |
| --- | --- |
| Broken amenity or appliance (TV, hangers, AC, etc.) | (a) |
| Cleanliness | (b) |
| Noise | (c) |
| Refund, discount, or other compensation demand | (d) |
| Threatens a bad review, or links a review to compensation | (e) |
| Already reported / nothing done, or a problem during the current stay | (f1) |
| Wants to cancel a **future** booking only | (f2) |

Never send (f2) to a guest who is currently staying and wants to leave because of a problem.

## Templates

### (a) Broken amenity or appliance

**EN**
```
Hi {GUEST}, thank you for letting us know about {ISSUE} in {UNIT}. We're sorry this has been inconvenient and we'd like to help. Could you please send a photo or short video, and roughly when you first noticed it? We'll have our team check and will update you once the next step is confirmed.

{ACCOUNT_OWNER} and the {BRAND_NAME} team
```

**VI**
```
Hi {GUEST}, cảm ơn quý khách đã báo về {ISSUE} tại {UNIT}. Chúng tôi rất lấy làm tiếc vì sự bất tiện này và muốn hỗ trợ. Quý khách vui lòng gửi giúp một tấm ảnh hoặc video ngắn, và cho biết khoảng thời gian quý khách phát hiện ra. Chúng tôi sẽ sắp xếp nhân viên kiểm tra và cập nhật khi đã xác nhận bước tiếp theo.

{ACCOUNT_OWNER} and the {BRAND_NAME} team
```

### (b) Cleanliness

**EN**
```
Hi {GUEST}, thank you for writing about the cleanliness of {UNIT}. We're sorry this has been inconvenient and we'd like to help. Could you please send photos of the areas that concern you, and roughly when you first noticed them? We'll have our team check those areas and reclean if needed, and will update you once the next step is confirmed.

{ACCOUNT_OWNER} and the {BRAND_NAME} team
```

**VI**
```
Hi {GUEST}, cảm ơn quý khách đã phản ánh về vệ sinh tại {UNIT}. Chúng tôi rất lấy làm tiếc vì sự bất tiện này và muốn hỗ trợ. Quý khách vui lòng gửi giúp ảnh các khu vực còn băn khoăn, và cho biết khoảng thời gian quý khách phát hiện ra. Chúng tôi sẽ sắp xếp nhân viên kiểm tra các khu vực đó và dọn lại nếu cần, rồi cập nhật khi đã xác nhận bước tiếp theo.

{ACCOUNT_OWNER} and the {BRAND_NAME} team
```

### (c) Noise

**EN**
```
Hi {GUEST}, thank you for telling us about the noise at {UNIT}. We're sorry this is affecting your rest and we'd like to help. Could you tell us roughly when it occurs, and whether it seems to come from a neighbouring unit, the hallway, or outside? A short video would also help. We'll check what we can do, including with building staff where appropriate, and update you when we have more information. We cannot always control noise from neighbours or the street.

{ACCOUNT_OWNER} and the {BRAND_NAME} team
```

**VI**
```
Hi {GUEST}, cảm ơn quý khách đã báo về tiếng ồn tại {UNIT}. Chúng tôi rất lấy làm tiếc khi điều này ảnh hưởng đến giấc nghỉ của quý khách và muốn hỗ trợ. Quý khách vui lòng cho biết tiếng ồn thường xảy ra khoảng thời gian nào, và nghe như đến từ căn bên cạnh, hành lang, hay bên ngoài? Nếu tiện, quý khách gửi thêm một đoạn video ngắn. Chúng tôi sẽ kiểm tra những việc có thể làm, kể cả làm việc với tòa nhà khi phù hợp, và sẽ cập nhật khi có thêm thông tin. Chúng tôi không phải lúc nào cũng kiểm soát được tiếng ồn từ hàng xóm hoặc đường phố.

{ACCOUNT_OWNER} and the {BRAND_NAME} team
```

### (d) Refund or discount demand

**EN**
```
Hi {GUEST}, thank you for writing. We're sorry {ISSUE} in {UNIT} has been a concern, and we'll keep helping with a practical fix. We can't agree refunds, discounts, or other compensation in this chat. If you'd like a financial request to be considered, please send it through the Airbnb Resolution Center (Trips > this reservation > Resolution Center) with details and any photos or video. Our team will review any official request there. We'll keep working on {ISSUE}. Please send photos here if you haven't already, and if you can, share them on the Airbnb message thread too.

{ACCOUNT_OWNER} and the {BRAND_NAME} team
```

**VI**
```
Hi {GUEST}, cảm ơn quý khách đã nhắn. Chúng tôi rất lấy làm tiếc khi {ISSUE} tại {UNIT} khiến quý khách băn khoăn, và sẽ tiếp tục hỗ trợ xử lý sự việc. Chúng tôi không thể thỏa thuận hoàn tiền, giảm giá hoặc bồi thường trong cuộc trò chuyện này. Nếu quý khách muốn gửi yêu cầu tài chính, vui lòng gửi qua Airbnb Resolution Center (Trips > đặt phòng này > Resolution Center), kèm mô tả và ảnh hoặc video. Đội ngũ sẽ xem yêu cầu chính thức tại đó. Trong thời gian này chúng tôi vẫn sắp xếp hỗ trợ {ISSUE}. Nếu chưa gửi, quý khách vui lòng gửi ảnh tại đây, và nếu có thể thì gửi thêm trên tin nhắn Airbnb.

{ACCOUNT_OWNER} and the {BRAND_NAME} team
```

### (e) Review threat, or review linked to compensation

**EN**
```
Hi {GUEST}, thank you for sharing this. Our priority is to help with {ISSUE} in {UNIT}. We can't discuss reviews in this chat, and we can't link a review to a refund, discount, or any other compensation. If you'd like a financial request to be considered, please submit it through the Airbnb Resolution Center (Trips > this reservation > Resolution Center). Please also send a photo or short video of {ISSUE} if you haven't already, so we can brief our staff.

{ACCOUNT_OWNER} and the {BRAND_NAME} team
```

**VI**
```
Hi {GUEST}, cảm ơn quý khách đã chia sẻ. Ưu tiên của chúng tôi là hỗ trợ xử lý {ISSUE} tại {UNIT}. Chúng tôi không thể thảo luận về đánh giá trong cuộc trò chuyện này, và không thể gắn đánh giá với hoàn tiền, giảm giá hoặc bồi thường. Nếu quý khách muốn gửi yêu cầu tài chính, vui lòng gửi qua Airbnb Resolution Center (Trips > đặt phòng này > Resolution Center). Nếu chưa gửi, quý khách vui lòng gửi ảnh hoặc video ngắn về {ISSUE} để chúng tôi trao đổi với nhân viên.

{ACCOUNT_OWNER} and the {BRAND_NAME} team
```

**Internal only — do not send:** This may be review extortion. Do not offer money to stop or change a review, and do not ask the guest to edit or remove it. Forward the thread to {OWNER_NAME} immediately.

### (f1) Already reported, or a problem during the current stay

Keep offering a check. Point them to Get Help if they want Airbnb involved. **Never tell an in-stay guest to cancel.**

**EN**
```
Hi {GUEST}, thank you for following up about {ISSUE} in {UNIT}. We want to help now. Could you tell us when you first reported this, and to whom? Please also send photos or a short video if you have them. We're arranging for our staff to check {ISSUE} and will update you once the next step is confirmed. If you'd like Airbnb involved, you can use Get Help on your reservation page. We'll keep working on a fix in the meantime.

{ACCOUNT_OWNER} and the {BRAND_NAME} team
```

**VI**
```
Hi {GUEST}, cảm ơn quý khách đã nhắc lại về {ISSUE} tại {UNIT}. Chúng tôi muốn hỗ trợ ngay bây giờ. Quý khách vui lòng cho biết quý khách đã báo lần đầu khi nào, và đã báo với ai? Nếu có ảnh hoặc video ngắn, vui lòng gửi giúp. Chúng tôi đang sắp xếp nhân viên kiểm tra {ISSUE} và sẽ cập nhật khi đã xác nhận bước tiếp theo. Nếu quý khách muốn Airbnb tham gia, có thể dùng Get Help trên trang đặt phòng. Trong thời gian này chúng tôi vẫn tiếp tục xử lý sự việc.

{ACCOUNT_OWNER} and the {BRAND_NAME} team
```

**Internal only:** If a follow-up really was late, you may replace “We want to help now” / “Chúng tôi muốn hỗ trợ ngay bây giờ” with “We apologise for the delay in follow-up, and we want to help now.” / “Chúng tôi xin lỗi vì việc theo dõi còn chậm, và muốn hỗ trợ ngay bây giờ.” Do not apologise for “our failure.” Still do not mention the 72-hour window in this message.

### (f2) Cancelling a future booking only

Use only when the reservation has not yet started, and the request is not about a problem during a current stay.

**EN**
```
Hi {GUEST}, thank you for writing. For a future reservation, please cancel in the Airbnb app under Trips by opening that reservation and selecting Cancel reservation. We can't cancel a booking or agree a refund in this chat.

{ACCOUNT_OWNER} and the {BRAND_NAME} team
```

**VI**
```
Hi {GUEST}, cảm ơn quý khách đã nhắn. Với đặt phòng trong tương lai, quý khách vui lòng hủy trên ứng dụng Airbnb, vào Trips, mở đặt phòng đó và chọn Cancel reservation. Chúng tôi không thể hủy booking hoặc thỏa thuận hoàn tiền trong cuộc trò chuyện này.

{ACCOUNT_OWNER} and the {BRAND_NAME} team
```

## Internal deadlines (do not put in guest messages)

- Guests are asked to report a Reservation Issue to the host or Airbnb within **72 hours** of discovery, with photos or video. Know this; do not put it in a first reply.
- Resolution Center: ordinary requests up to **60 days** after checkout.
- Damage claims (host vs guest): file in the Resolution Center within **14 days after checkout**. Article 279 also cites **14 days from the damage or loss**. Always use the **earlier** date and tell {OWNER_NAME} at once if staff see possible guest-caused damage.
- Host Damage Protection Payment Request Form: within **30 days after checkout** if the guest does not pay (article 2869, updated 1 August 2026).

## Guest damage (charge fee)

When staff or a guest reports damage, a missing item, or extraordinary cleaning likely caused by the guest:

1. Do not discuss money, charges, refunds, MoMo, bank transfer or cash in the guest WhatsApp/Zalo group. Do not mention reviews.
2. Same day (day 0 = checkout, or the day the damage is found): collect timestamped photos/video, who found it and when, and compare with pre-check-in photos. Ask staff for a repair/replacement quote or invoice as soon as possible.
3. If the standard wording is already approved, post a **neutral** note on the **Airbnb message thread** only (no amount, and do not tell the guest they will be charged). Templates live in your `damage-claim-guide.md` (under `{COMPLAINT_LOG_PATH}`).
4. Fill the Vietnamese case summary below and send it to **{REPORT_BOT_NAME}** on day 0. {REPORT_BOT_NAME} posts it to {OWNER_NAME}'s Telegram **charge fee** group. Every case goes there — do not filter by amount. If the quote is not ready, write “đang chờ” and send an update later for {REPORT_BOT_NAME} to post on the same thread.
5. {OPS_BOT_NAME} does not post in that Telegram group, does not file Resolution Center requests, and does not decide charge vs absorb.

{OWNER_NAME} decides in the {DAMAGE_FEE_GROUP}, normally by day 3–5 after checkout. If {OWNER_NAME} says charge, the Resolution Center request must be filed by **checkout + 12 days** (Airbnb's hard window is checkout + 14 days). After filing, the guest has **24 hours** (not 72) to respond; if they decline, pay in part, or do not reply, {OWNER_NAME} can involve Airbnb.

### Case summary for the {DAMAGE_FEE_GROUP} (Vietnamese; fill every line)

```
[CHARGE FEE]
Phòng:
Khách:
ResNo:
Check-in:
Check-out:
Đồ bị hư:
Cách phát hiện (ai, lúc nào):
Link ảnh/video:
Báo giá / hóa đơn (số tiền; chưa có thì ghi “đang chờ”):
Thái độ / liên lạc với khách đến nay:
Khách đã review chưa:
Hạn Resolution Center (checkout + 14 ngày): YYYY-MM-DD
Nên nộp trước (checkout + 12 ngày): YYYY-MM-DD
Đề xuất (không bắt buộc):
```

Compute the two deadline dates from the listing checkout date. Do not leave lines blank.

### Hard rules

- Never link a review to payment, a charge, or absorbing the cost.
- Never threaten a bad review, ask for a good review, or ask the guest to change or remove a review.
- Never ask for or accept money off-platform (WhatsApp, Zalo, MoMo, bank transfer, cash). Claims go through the Airbnb Resolution Center only, after {OWNER_NAME} decides.
- {OPS_BOT_NAME} never files claims, never tells the guest they will be charged, and never decides charge vs absorb. Only {OWNER_NAME} decides, in the {DAMAGE_FEE_GROUP}.
