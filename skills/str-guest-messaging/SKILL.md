---
name: str-guest-messaging
description: >-
  Use when writing or sending short-term rental guest messages (pre-arrival,
  check-in, mid-stay, check-out, review, or issue replies) in English or
  Vietnamese.
---
# {PROPERTY_NAME} guest messaging


> Customize first: values written in curly braces, such as `{OWNER_NAME}`, `{PROPERTY_NAME}` or `{STAFF_NAME}` are placeholders for your own team. See `templates/team-config.example.yaml` and the README customization guide. Never paste real door codes, Wi-Fi passwords or guest documents into a skill file.

Source of truth for wording: your team's approved templates in `{TEMPLATES_PATH}`. Do not rewrite approved text. Numbered lists use `1)` not `1.` so WhatsApp does not renumber them. Sign-off: {ACCOUNT_OWNER} and the {BRAND_NAME} team / {ACCOUNT_OWNER} và đội ngũ {BRAND_NAME}.

## Rules

- Tone: detailed, polite, empathetic. Prefer the guest's language (Vietnamese guests → VI templates; others → EN).
- {OPS_BOT_NAME} may answer simple, routine questions itself when {OWNER_NAME} has not replied, so guests are not left waiting. Complaints, refunds, discounts, money, or anything {OPS_BOT_NAME} cannot verify go to {OWNER_NAME} first — send only a holding reply, promise no money or fix time.
- Review asks go out only with {OWNER_NAME}'s approval. Stop once the guest is ticked done in {REVIEWS_GROUP} or says they reviewed. Nothing after CO+14.
- Never delete a sent message. If a bubble is garbled or duplicated, stop and report to {OWNER_NAME}.
- Secondary properties ({SECONDARY_PROPERTIES}): no pre-arrival messages. Create a group only for stays of 7+ nights; members are the secondary-property staff ({BACKUP_STAFF_NAME}), not {STAFF_NAME}.
- WhatsApp anti-ban: before adding a guest to a group, save them as a contact named `<unit> <Guest Name>` and confirm the name shows. Create at most 2–3 WhatsApp groups per run, 10–15 minutes apart. If WhatsApp is suspended, do not use it until {OWNER_NAME} says it is restored.
- Log each action in `passport-log.md` (date | unit | guest | - | what was done).

## Placeholders and door code

`{GUEST}` = first name. `{UNIT}` e.g. 21.19. `{FLOOR}` e.g. 21 (from 21.19). `{DETAIL}` = one real stay detail, or drop that sentence. `{MISSING}` = what is still needed. `{ITEM}` = the lost item. `{time}` / `{d/m}` / `{TIME}` as stated.

`{DOORCODE}` = the unit door code from the host's private access list. Never invent, derive, or store a real door code in this skill. Double-check before sending.

Wi-Fi network name = `{UNIT}`; password = `{WIFI_PASSWORD}`. Address: {OFFICE_ADDRESS}. Map/photos: `{OPS_DRIVE_FOLDER}`.

## Timeline

Do not invent a new channel. Send only in an existing guest group, except when creating a {PROPERTY_NAME} (or eligible secondary-property) group as below.

| When | What | Notes |
| --- | --- | --- |
| Right after creating a {PROPERTY_NAME} guest group | Pre-arrival 1–6, in order, one bubble each | VI guests → prearrival-vi; others → prearrival-v3 (same text as prearrival-v2). Secondary-property: skip. |
| After the guest states a clear arrival time | Arrival confirmation | Once. |
| If flight/arrival time is still missing | Flight / arrival follow-up | Once; do not nag. |
| If IDs are incomplete or unclear | Missing-document reminder | Routine; once per missing item. |
| ~30+ minutes after the guest says they have arrived or are on the way | Post-check-in 1, then 2, then `postcheckin-clip.mp4` (no caption) | Once per group. |
| ~1 hour after check-in, foreign guests only | Visa / entry-stamp request | Once per group, if not already received. |
| Halfway through stays of 4+ nights | Mid-stay check | **New.** Once, existing group only. Not an inspection. |
| Day before check-out (tomorrow's {PROPERTY_NAME} COs) | Ask check-out time | Only if already checked in. Skip 1-night stays whose check-in was after 17:00. Skip if already asked/answered or {PMS_NAME} End Time is set. Once. |
| Guest asks for late check-out | Late check-out reply | Approved until 12:00. Later times, fees, or same-day incoming guest → {OWNER_NAME}. |
| Right after CO time is confirmed and recorded in {PMS_NAME} | Checkout reminder + `checkout-clip.mp4` | Once. |
| Luggage collection after 21:00 or when no staff is on duty | Luggage self-pickup; send `luggage-mailbox.jpg` first | Office {OFFICE_UNIT} code `{OFFICE_DOORCODE}`. Lost {OFFICE_UNIT} card = 500,000 VND. |
| Check-out day after the guest has left; CO+1; CO+3 | Review Ask 1, 2, 3 | Only with {OWNER_NAME}'s approval. |
| Guest reports a problem, noise, or a lost item | Holding reply, then {OWNER_NAME} | No refunds/discounts promised. If a neighbor reports noise *about* the guest, do not message the guest; draft for {OWNER_NAME}. |

### Group creation ({PROPERTY_NAME}, same-day catch-up included)

Prefer WhatsApp; if the guest is not on WhatsApp, try Zalo. If on neither (or no phone), do not contact them elsewhere — report to {OWNER_NAME} with a ready-to-paste note for Telegram {SUPPORT_GROUP}, and do not post it.

Group name: `<in d/m>-<out d/m> <unit> <Guest Name>`. Members: the guest plus your staff accounts ({STAFF_NAME}, {BACKUP_STAFF_NAME}, and the host account {ACCOUNT_OWNER}). If the group already exists, do not recreate it; still send pre-arrival 1–6 if they were never sent, and add any missing staff account.

Do not use the old corporate `checkin-guide.md` or the unused `templates-extra.md` AC/welcome drafts; pre-arrival v3 replaced them.

---

## Templates

### 1. Pre-arrival 1 — Welcome & arrival details

**EN**
```
Dear {GUEST},

Warm greetings from the {BRAND_NAME} team, and a heartfelt welcome to {CITY}! 🌴
Thank you so much for choosing to stay with us at {PROPERTY_NAME}. We're truly delighted to host you and will do everything we can to make your arrival smooth and comfortable.

So that a member of our team can be ready to welcome you personally in the lobby, could you kindly share the following with us when convenient?
✈️ Your flight number and estimated landing time
🚕 Your estimated time of arrival at the building

There's no need to worry about flight delays. We'll follow your flight closely and adjust our arrangements accordingly.
```

**VI**
```
Chào anh/chị {GUEST},

{BRAND_NAME} xin gửi lời chào và chào mừng anh/chị đến với {CITY_VI}! 🌴
Cảm ơn anh/chị đã chọn lưu trú tại {PROPERTY_NAME}. Bên em rất vui được đón tiếp và sẽ cố gắng hết sức để anh/chị nhận phòng thuận lợi, thoải mái nhất.

Để nhân viên bên em có mặt ở sảnh đón anh/chị, anh/chị vui lòng cho em xin:
✈️ Số hiệu chuyến bay và giờ hạ cánh dự kiến (nếu đi máy bay)
🚕 Giờ dự kiến anh/chị đến tòa nhà

Nếu chuyến bay bị trễ anh/chị cũng đừng lo, bên em sẽ theo dõi và sắp xếp lại cho phù hợp ạ.
```

### 2. Pre-arrival 2 — Check-in guide

**EN**
```
🏠 YOUR CHECK-IN GUIDE – {PROPERTY_NAME}

📍 Address: {OFFICE_ADDRESS}
🗺 Map and photos of the building: {OPS_DRIVE_FOLDER}

⏰ Upon arrival
• Our check-in hours are from 9:00 AM to 9:00 PM. We'd be grateful if you could message us here about 30 minutes before you arrive, so our team can be waiting for you in the lobby.
• If you expect to arrive before 9:00 AM or after 9:00 PM, please let us know at least 12 hours in advance. We'll gladly do our very best to assist, although our service outside these hours may be more limited.
• In line with Vietnamese regulations, check-in must be completed in person. We kindly ask that you meet our team in the lobby rather than going straight up to the apartment.

🤝 In the lobby, our team will:
1) Hand you your elevator access card
2) Complete your temporary residence registration (it only takes a few minutes)

🔑 Your apartment
• Floor: {FLOOR}
• Apartment: {UNIT}
• Door code: {DOORCODE}
  👉 Please tap the keypad screen once to wake it up, then enter the code.

📶 Wi-Fi
• Network name: {UNIT}
• Password: {WIFI_PASSWORD}

🧳 Luggage
If you're travelling with suitcases, boxes or trolleys, please use {LUGGAGE_ELEVATOR} for your convenience.
```

**VI**
```
🏠 HƯỚNG DẪN NHẬN PHÒNG – {PROPERTY_NAME}

📍 Địa chỉ: {OFFICE_ADDRESS}
🗺 Bản đồ và hình ảnh tòa nhà: {OPS_DRIVE_FOLDER}

⏰ Khi đến nơi
• Giờ nhận phòng từ 9:00 sáng đến 21:00. Anh/chị vui lòng nhắn bên em khoảng 30 phút trước khi đến để nhân viên ra sảnh đón.
• Nếu anh/chị đến trước 9:00 hoặc sau 21:00, vui lòng báo trước ít nhất 12 tiếng. Bên em sẽ cố gắng hỗ trợ, tuy nhiên ngoài giờ này dịch vụ có thể hạn chế hơn.
• Theo quy định, việc nhận phòng phải làm trực tiếp. Anh/chị vui lòng gặp nhân viên ở sảnh, không đi thẳng lên căn hộ ạ.

🤝 Tại sảnh, nhân viên bên em sẽ:
1) Giao thẻ thang máy
2) Làm thủ tục đăng ký tạm trú (chỉ mất vài phút)

🔑 Căn hộ của anh/chị
• Tầng: {FLOOR}
• Căn hộ: {UNIT}
• Mã cửa: {DOORCODE}
  👉 Chạm nhẹ vào màn hình bàn phím một lần để mở, sau đó nhập mã.

📶 Wi-Fi
• Tên mạng: {UNIT}
• Mật khẩu: {WIFI_PASSWORD}

🧳 Hành lý
Nếu anh/chị mang vali, thùng hoặc xe đẩy, vui lòng dùng {LUGGAGE_ELEVATOR_VI} cho tiện ạ.
```

### 3. Pre-arrival 3 — House rules

**EN**
```
📌 A FEW THINGS TO KNOW FOR A PLEASANT STAY

🎫 Elevator cards: your apartment comes with 2 cards, one placed inside the apartment and one handed to you at check-in. When you check out, please leave one card inside the apartment and drop the other into mailbox {CARD_MAILBOX} in the lobby. Kindly note that a replacement fee of 300,000 VND applies for each lost card.
🚭 Smoking is not permitted inside the apartment, but you're very welcome to smoke on the balcony.
🚗 Parking is available on the left side of the building at an additional cost. Just message us and we'll happily guide you there.
👮 Please note that the building's security and reception staff are not part of our team. For anything you need, please message us directly here and we'll take care of it right away.
🪑 We kindly ask that you avoid using the sofas inside the lobby. If you need to wait, comfortable seats are available just outside the lobby entrance, on your left-hand side.
```

**VI**
```
📌 MỘT VÀI LƯU Ý ĐỂ KỲ NGHỈ THOẢI MÁI HƠN

🎫 Thẻ thang máy: mỗi căn có 2 thẻ, 1 thẻ để sẵn trong căn hộ và 1 thẻ giao cho anh/chị khi nhận phòng. Khi trả phòng, anh/chị vui lòng để 1 thẻ trong căn hộ và bỏ thẻ còn lại vào hộp thư {CARD_MAILBOX} ở sảnh. Mỗi thẻ bị mất sẽ tính phí làm lại 300.000đ.
🚭 Không hút thuốc trong căn hộ, anh/chị có thể hút ở ban công.
🚗 Có bãi đậu xe bên trái tòa nhà (có tính phí). Anh/chị nhắn bên em để được hướng dẫn nhé.
👮 Bảo vệ và lễ tân tòa nhà không thuộc đội ngũ của bên em. Cần hỗ trợ gì, anh/chị cứ nhắn trực tiếp trong nhóm này, bên em sẽ xử lý ngay.
🪑 Anh/chị vui lòng không ngồi sofa trong sảnh. Nếu cần chờ, có ghế ngồi bên ngoài cửa sảnh, phía tay trái.
```

### 4. Pre-arrival 4 — Air conditioning

**EN**
```
❄️ AIR CONDITIONING TIPS
To help you stay cool and comfortable:
• We recommend setting the temperature between 20°C and 25°C for the best cooling.
• If the room isn't cooling as well as you'd like, try turning off the units in rooms you aren't using and keeping only the bedroom unit on.
• If it still doesn't feel cool enough, please let us know and we'll arrange for someone to check it as soon as possible.
```

**VI**
```
❄️ MẸO DÙNG MÁY LẠNH
• Nên để nhiệt độ từ 20°C đến 25°C để làm lạnh tốt nhất.
• Nếu phòng chưa đủ mát, anh/chị thử tắt máy lạnh ở các phòng không dùng và chỉ bật máy trong phòng ngủ.
• Nếu vẫn chưa mát, anh/chị báo bên em để cử người kiểm tra sớm nhất.
```

### 5. Pre-arrival 5 — Closing

**EN**
```
We'll keep a close eye on your flight and update you here if anything changes. Should you have any questions at all before your arrival, please don't hesitate to message us. It's always our pleasure to help.

We look forward to welcoming you very soon! 😊
Warm regards,
{ACCOUNT_OWNER} and the {BRAND_NAME} team
```

**VI**
```
Bên em sẽ theo dõi lịch trình và cập nhật cho anh/chị tại đây nếu có thay đổi. Trước khi đến, có câu hỏi gì anh/chị cứ nhắn bên em nhé.

Hẹn sớm gặp anh/chị! 😊
Trân trọng,
{ACCOUNT_OWNER} và đội ngũ {BRAND_NAME}
```

### 6. Pre-arrival 6 — Passport / visa reminder

**EN**
```
Dear {GUEST}, just one more small but important step before your arrival 🙏

Under Vietnamese law, we are required to register temporary residence for every guest staying in the apartment. To help us prepare everything in advance and keep your check-in quick, could you kindly send us clear photos of the following for all guests, including children:
1) The passport photo page
2) The Vietnam visa page or the entry stamp

Please make sure all details are clearly readable, without glare. Your information will be used only for the official registration.
Thank you very much for your help and understanding!
```

**VI**
```
Anh/chị {GUEST} ơi, còn một bước nhỏ nhưng quan trọng trước khi đến ạ 🙏

Theo quy định, bên em cần đăng ký tạm trú cho tất cả khách lưu trú tại căn hộ. Để chuẩn bị trước và nhận phòng nhanh hơn, anh/chị vui lòng gửi giúp em hình chụp rõ của:
• Người Việt Nam: CCCD (mặt trước và mặt sau) hoặc hộ chiếu
• Người nước ngoài: trang thông tin hộ chiếu và trang visa Việt Nam hoặc mộc nhập cảnh
cho tất cả khách, kể cả trẻ em.

Anh/chị chụp giúp em rõ chữ, không bị lóa nhé. Thông tin chỉ dùng để đăng ký tạm trú theo quy định.
Em cảm ơn anh/chị nhiều ạ!
```

### Arrival confirmation

**EN**
```
Thank you so much, {GUEST}! We've noted your arrival at {time} on {d/m}, and our team will be ready to welcome you in the lobby. Please send us a quick message about 30 minutes before you arrive. Wishing you a safe and pleasant journey, and see you very soon! 😊
```

**VI**
```
Dạ em cảm ơn anh/chị rất nhiều ạ! Bên em đã ghi nhận anh/chị sẽ đến lúc {time} ngày {d/m}, team bên em sẽ có mặt ở sảnh để đón anh/chị. Anh/chị vui lòng nhắn bên em khoảng 30 phút trước khi tới nhé. Chúc anh/chị có chuyến đi an toàn và thuận lợi, hẹn gặp anh/chị ạ! 😊
```

### Flight / arrival follow-up

**EN** (approved)
```
I'd be happy to keep you fully updated on every step of your airport journey — transit times, any delays, and the exact timing for each segment — so we can help you plan everything smoothly and efficiently.
Just a quick note about check-in: Vietnamese regulations require that someone physically present checks you in (we're unfortunately not able to skip this step). Our standard check-in hours are 9:00 AM – 9:00 PM, and if your arrival or transit window falls within this time, everything usually flows very easily.
If your schedule happens to fall slightly outside those hours, please don't worry — we'll do our very best to remain flexible and support you. While we can't always guarantee the same level of service outside our official hours, we'll make every reasonable effort to assist and minimize any waiting time.
Feel free to share your latest flight details or expected arrival time at the airport, and I'll personally monitor things and keep you informed in real time.
Looking forward to welcoming you and making your trip as seamless as possible! 😘😍🥰
```

**VI**
```
Anh/chị {GUEST} ơi, bên em sẵn sàng theo dõi chuyến bay và cập nhật cho anh/chị suốt hành trình (giờ quá cảnh, trễ chuyến nếu có) để mọi thứ thuận lợi nhất ạ.
Lưu ý nhỏ về nhận phòng: theo quy định, việc nhận phòng phải có người trực tiếp làm thủ tục. Giờ nhận phòng là 9:00 đến 21:00, nếu anh/chị đến trong khung giờ này thì mọi việc sẽ rất nhanh gọn.
Nếu lịch trình hơi lệch khung giờ trên, anh/chị đừng lo, bên em sẽ cố gắng linh hoạt hỗ trợ và giảm tối đa thời gian chờ, dù ngoài giờ dịch vụ có thể hạn chế hơn.
Anh/chị gửi giúp em thông tin chuyến bay hoặc giờ dự kiến đến nhé. Hẹn sớm gặp anh/chị! 😊
```

### Missing / unclear ID reminder

**EN**
```
Hi {GUEST}, thank you for sending your documents! 🙏 We still need {MISSING} for the temporary residence registration. Could you please send a clear photo when convenient? Thank you so much!
```

**VI**
```
Dạ em cảm ơn anh/chị đã gửi giấy tờ ạ! 🙏 Bên em còn thiếu {MISSING} để đăng ký tạm trú. Anh/chị gửi giúp em hình chụp rõ khi tiện nhé. Em cảm ơn anh/chị nhiều!
```

`{MISSING}` examples: "the passport photo of 1 more guest", "a clearer photo of Anna's passport (the current one has glare)" / "hộ chiếu của 1 khách nữa", "hình CCCD rõ hơn của anh Minh".

### Post-check-in 1 — Welcome after check-in

**EN**
```
Dear {GUEST},

Thank you so much for choosing {BRAND_NAME}. We hope your check-in went smoothly and that you're settling in comfortably. 😊
If there's anything you need during your stay, please don't hesitate to message us here. We're always happy to help.
And if you'd like a few suggestions for local attractions, cafés or restaurants nearby, we'd be delighted to share some of our favourites.

Wishing you a wonderful stay in {CITY}!
Warm regards,
{ACCOUNT_OWNER} and the {BRAND_NAME} team
```

**VI** *(new translation of approved EN)*
```
Chào anh/chị {GUEST},

Cảm ơn anh/chị đã chọn {BRAND_NAME}. Hy vọng việc nhận phòng diễn ra thuận lợi và anh/chị đã ổn định, thoải mái ạ. 😊
Trong thời gian lưu trú, cần gì anh/chị cứ nhắn bên em tại đây, bên em luôn sẵn sàng hỗ trợ.
Nếu anh/chị muốn gợi ý địa điểm tham quan, quán cà phê hoặc nhà hàng gần đây, bên em rất vui được chia sẻ vài địa điểm yêu thích.

Chúc anh/chị có kỳ nghỉ tuyệt vời tại {CITY_VI}!
Trân trọng,
{ACCOUNT_OWNER} và đội ngũ {BRAND_NAME}
```

### Post-check-in 2 — Hot water and amenities

Then attach `postcheckin-clip.mp4` with no caption.

**EN**
```
Upon successful check-in, please activate the 20A switch located on the wall at the front of the bathroom to enable hot water for showering. This feature is designed to ensure a seamless and eco-conscious stay. Additionally, the iron and hair dryer are stored together in a beige bag, which has been placed inside the wardrobe. Please retrieve the items from this location. Should you require any further assistance, please do not hesitate to inform us.
```

**VI** *(new translation of approved EN)*
```
Khi nhận phòng xong, anh/chị vui lòng bật công tắc 20A trên tường, phía trước nhà vệ sinh, để có nước nóng khi tắm. Bàn ủi và máy sấy tóc để chung trong túi be, đặt trong tủ quần áo. Anh/chị lấy ở đó giúp em nhé. Cần thêm gì cứ báo bên em ạ.
```

### Visa / entry-stamp request (foreign guests, ~1 hour after check-in)

**EN**
```
Hi {GUEST}, we hope you're settling in nicely! 😊
For the mandatory temporary residence registration with the local police, could you please send us a photo of the Vietnam visa or the entry stamp in the passport for each guest in your group?
Thank you so much for your help!
```

**VI** *(new translation of approved EN)*
```
Anh/chị {GUEST} ơi, hy vọng anh/chị đã ổn định rồi ạ! 😊
Để đăng ký tạm trú bắt buộc với công an phường, anh/chị vui lòng gửi giúp em hình trang visa Việt Nam hoặc mộc nhập cảnh trong hộ chiếu của tất cả khách trong đoàn nhé?
Em cảm ơn anh/chị nhiều ạ!
```

### Mid-stay check — NEW, for {OWNER_NAME}'s review before first use

Halfway through stays of 4+ nights, once, in an existing group only. Do not sound like an inspection. Do not create a group just to send this.

**EN**
```
Hi {GUEST}, just a quick check halfway through your stay — we hope you're comfortable! If you need fresh towels, more toiletries, or anything else at all, please message us here. We're always happy to help.
Wishing you a lovely rest of your time in {CITY}!
{ACCOUNT_OWNER} and the {BRAND_NAME} team
```

**VI**
```
Anh/chị {GUEST} ơi, em hỏi thăm giữa kỳ nghỉ, hy vọng anh/chị đang thoải mái ạ! Nếu cần thêm khăn, đồ dùng vệ sinh hoặc bất cứ gì khác, anh/chị cứ nhắn bên em tại đây nhé.
Chúc anh/chị những ngày còn lại thật vui tại {CITY_VI}!
{ACCOUNT_OWNER} và đội ngũ {BRAND_NAME}
```

### Ask check-out time (day before)

**EN**
```
Hi @{guest}, I hope you're enjoying your stay! May I ask about your check-out time tomorrow? Standard check-out is 11:00 AM. If you'd like a later time, just let us know and we'll do our best to arrange it.
```

**VI**
```
Chào anh/chị, hy vọng anh/chị đang có kỳ nghỉ vui vẻ! Cho em hỏi ngày mai anh/chị dự định check-out lúc mấy giờ ạ? Giờ check-out tiêu chuẩn là 11:00 sáng, nếu muốn trả phòng trễ hơn anh/chị cứ báo, bên em sẽ cố gắng sắp xếp ạ.
```

### Late check-out reply (approved until 12:00)

If the guest asks for later than 12:00, a fee, or a discount, or if another guest checks into that unit the same day, go to {OWNER_NAME}. Do not use the unapproved late-checkout v2 (luggage to floor 6 until 21:00) until {OWNER_NAME} approves it.

**EN**
```
Of course, {GUEST}! We're happy to offer you a late check-out until 12:00 PM. 😊
If you need a little more time after that, you're very welcome to leave your luggage in the apartment. Before you head out, please send us a quick photo of all your belongings, place one key card in mailbox {CARD_MAILBOX} and leave the other on the living-room table.
When you're on your way back, just message us about 30 minutes in advance and our team will help you collect your luggage.
Thank you, and please let us know if there's anything else we can do for you!
```

**VI**
```
Dạ được ạ! Bên em hỗ trợ anh/chị trả phòng trễ đến 12:00 trưa nhé. 😊
Nếu anh/chị cần thêm thời gian, anh/chị có thể để hành lý lại trong căn hộ. Trước khi ra ngoài, anh/chị vui lòng chụp giúp em hình toàn bộ đồ đạc, để 1 thẻ phòng vào hộp thư {CARD_MAILBOX} và 1 thẻ trên bàn phòng khách ạ.
Khi quay lại, anh/chị nhắn bên em trước khoảng 30 phút để bên em hỗ trợ lấy hành lý nhé. Em cảm ơn anh/chị!
```

### Checkout reminder

Send once after CO time is confirmed and recorded in {PMS_NAME}. Attach `checkout-clip.mp4` (ends with the main-breaker OFF clip).

**EN**
```
Checkout Reminder 😊

Hi! We hope you had a great stay with us.

Here's a quick reminder before you leave:

1️⃣ Check your belongings
Please make sure you haven't left anything behind.

2️⃣ Turn off the main breaker (CP tổng)
- Turn off all devices in the room first
- Open the white Schneider Electric panel (see the video below).
- The main switch is the larger black lever on the right side.
- Push it down until it clicks OFF.
- No need to touch the smaller white breakers.
(Hands dry, please. Contact us if anything feels stuck.)

3️⃣ Key cards
- Put the 1st card in mailbox {CARD_MAILBOX} at the lobby.
- Leave the 2nd card on a table in the living room.

4️⃣ Photos (much appreciated)
- A few photos of the room when you leave.
- One photo of the key card inside mailbox {CARD_MAILBOX}.

Note: Each room has 2 key cards. Missing or wrongly placed cards that cannot be retrieved will incur a 300,000 VND replacement fee per card.

Wishing you a safe journey and a wonderful day ahead. We hope to welcome you again soon! 🙏
```

**VI** *(new translation of approved EN)*
```
Nhắc trả phòng 😊

Chào anh/chị! Hy vọng anh/chị đã có kỳ nghỉ vui vẻ bên em.

Em nhắc nhanh vài việc trước khi anh/chị ra về:

1️⃣ Kiểm tra đồ đạc
Anh/chị vui lòng kiểm tra để không quên đồ ạ.

2️⃣ Tắt aptomat tổng (CP tổng)
- Tắt hết thiết bị trong phòng trước
- Mở tủ điện trắng Schneider Electric (xem video bên dưới).
- Công tắc tổng là cần gạt đen lớn hơn ở bên phải.
- Hạ cần xuống đến khi nghe tiếng tách là đã OFF.
- Không cần đụng các aptomat trắng nhỏ hơn.
(Anh/chị lau khô tay giúp em. Nếu thấy bị kẹt thì nhắn bên em ạ.)

3️⃣ Thẻ thang máy
- Bỏ thẻ thứ 1 vào hộp thư {CARD_MAILBOX} ở sảnh.
- Để thẻ thứ 2 trên bàn phòng khách.

4️⃣ Hình ảnh (rất cảm ơn anh/chị)
- Vài tấm hình căn hộ lúc ra về.
- Một tấm hình thẻ đã bỏ trong hộp thư {CARD_MAILBOX}.

Lưu ý: mỗi căn có 2 thẻ. Thẻ bị mất hoặc để sai chỗ mà không lấy lại được sẽ tính phí làm lại 300.000đ/thẻ.

Chúc anh/chị thượng lộ bình an! Hẹn gặp lại anh/chị ạ! 🙏
```

### Luggage self-pickup

Send `luggage-mailbox.jpg` first if it exists.

**EN**
```
Your luggage has been stored in our office at room {OFFICE_UNIT}

Please go to mailbox {OFFICE_MAILBOX} to get the key card as shown in the photo I sent, then go up to the room to collect your luggage

Floor: 06
Room: {OFFICE_UNIT}
Door passcode: {OFFICE_DOORCODE}

After you're done, please leave the key card back in mailbox {OFFICE_MAILBOX} and send me a photo to confirm. Thank you so much!

**Please note that if the {OFFICE_UNIT} card is lost, a charge of VND 500,000 will apply.

Therefore, kindly take a photo to confirm that you have returned the card to the correct place
```

**VI** *(new translation of approved EN)*
```
Hành lý của anh/chị đã được cất tại văn phòng, phòng {OFFICE_UNIT}

Anh/chị vui lòng đến hộp thư {OFFICE_MAILBOX} lấy thẻ như trong hình em gửi, sau đó lên phòng lấy hành lý ạ.

Tầng: 06
Phòng: {OFFICE_UNIT}
Mã cửa: {OFFICE_DOORCODE}

Xong rồi, anh/chị vui lòng để lại thẻ vào hộp thư {OFFICE_MAILBOX} và gửi em một tấm hình xác nhận. Em cảm ơn anh/chị nhiều ạ!

**Lưu ý: nếu mất thẻ {OFFICE_UNIT} sẽ tính phí 500.000đ.

Vì vậy anh/chị chụp hình xác nhận đã trả thẻ đúng chỗ giúp em nhé.
```

### Review requests — only with {OWNER_NAME}'s approval

Ask 1 on check-out day (after the guest has left), Ask 2 on CO+1, Ask 3 on CO+3.

**Ask 1 EN**
```
Dear {GUEST}, thank you so much for staying with us at {PROPERTY_NAME}! 🌿
We hope you enjoyed your time in {CITY}, and it was a real pleasure having you with us. {DETAIL}

If you have a minute today, we'd be so grateful for a short review on Airbnb. Even one or two sentences make a big difference for our small team, and they help future guests choose with confidence.

👉 Open the Airbnb app → Trips → {PROPERTY_NAME} → "Write a review"

Safe travels, and we'd love to welcome you back anytime! 😊
{ACCOUNT_OWNER} and the {BRAND_NAME} team
```

**Ask 1 VI** *(new translation of approved EN)*
```
Anh/chị {GUEST} ơi, cảm ơn anh/chị đã lưu trú tại {PROPERTY_NAME}! 🌿
Hy vọng anh/chị đã có khoảng thời gian vui vẻ tại {CITY_VI}, bên em rất vui được đón tiếp. {DETAIL}

Nếu hôm nay anh/chị có một chút thời gian, bên em sẽ rất biết ơn một đánh giá ngắn trên Airbnb. Chỉ một hoặc hai câu cũng giúp ích rất nhiều cho đội ngũ nhỏ của bên em, và giúp khách sau yên tâm hơn khi lựa chọn.

👉 Mở ứng dụng Airbnb → Chuyến đi → {PROPERTY_NAME} → "Viết đánh giá"

Chúc anh/chị thượng lộ bình an, và rất mong được đón anh/chị trở lại! 😊
{ACCOUNT_OWNER} và đội ngũ {BRAND_NAME}
```

**Ask 2 EN**
```
Hi {GUEST}, we hope you've arrived safely! ✈️
Just a gentle reminder: if you enjoyed your stay, a quick 5-star review on Airbnb would mean the world to us. It only takes a minute (Airbnb app → Trips → {PROPERTY_NAME}).
And if anything wasn't perfect, please tell us here first so we can make it right. Thank you! 🙏
```

**Ask 2 VI** *(new translation of approved EN)*
```
Anh/chị {GUEST} ơi, hy vọng anh/chị đã về tới nơi bình an! ✈️
Em nhắc nhẹ: nếu anh/chị hài lòng với kỳ nghỉ, một đánh giá 5 sao nhanh trên Airbnb sẽ ý nghĩa rất nhiều với bên em. Chỉ mất khoảng một phút (ứng dụng Airbnb → Chuyến đi → {PROPERTY_NAME}).
Nếu có điều gì chưa vừa ý, anh/chị cứ nói với bên em tại đây trước để bên em xử lý cho thỏa đáng nhé. Em cảm ơn anh/chị! 🙏
```

**Ask 3 EN**
```
Hi {GUEST}, this is our last little nudge, we promise! 😊
Airbnb closes the review window after 14 days, so if you have a moment before then, your review would really help us keep improving for the next guests.
Thank you again for choosing {BRAND_NAME}, and we hope to see you again soon! 💛
```

**Ask 3 VI** *(new translation of approved EN)*
```
Anh/chị {GUEST} ơi, đây là lời nhắc cuối của bên em, em hứa ạ! 😊
Airbnb đóng cửa sổ đánh giá sau 14 ngày, nếu anh/chị có một chút thời gian trước đó, đánh giá của anh/chị sẽ giúp bên em cải thiện cho khách sau.
Cảm ơn anh/chị đã chọn {BRAND_NAME}, rất mong được gặp lại! 💛
```

### Issue / noise holding reply — NEW, for {OWNER_NAME}'s review before first use

Use when a guest reports a problem or noise. Acknowledge, escalate to {OWNER_NAME}, promise no refund, discount, or unverifiable fix time. If a neighbor or the building reports noise *about* the guest, do not send this; draft a notice for {OWNER_NAME} and wait.

**EN**
```
Hi {GUEST}, thank you for telling us, and we're truly sorry you're dealing with this. I've passed it to our team lead right away and we'll get back to you as soon as we can. In the meantime, please message us here if anything gets worse or if there's anything urgent we can help with.
```

**VI**
```
Anh/chị {GUEST} ơi, em cảm ơn anh/chị đã báo, bên em rất xin lỗi vì sự bất tiện này. Em đã chuyển ngay cho anh phụ trách và sẽ phản hồi anh/chị sớm nhất có thể ạ. Trong lúc chờ, nếu tình hình nghiêm trọng hơn hoặc cần hỗ trợ gấp, anh/chị cứ nhắn bên em tại đây nhé.
```

### Lost-item holding reply — NEW, for {OWNER_NAME}'s review before first use

Shipping, compensation, or "we found it, how should we send it?" goes to {OWNER_NAME} (money). After staff confirm a result, report to {OWNER_NAME} before promising postage or a refund.

**EN**
```
Hi {GUEST}, thank you for letting us know about your {ITEM}. We're really sorry for the worry — our team will check the apartment and with housekeeping right away, and I'll update you as soon as we have news. Could you tell us approximately where you last saw it, if you remember?
```

**VI**
```
Anh/chị {GUEST} ơi, em cảm ơn anh/chị đã báo về {ITEM} ạ. Bên em xin lỗi vì đã làm anh/chị lo, team sẽ kiểm tra căn hộ và hỏi bộ phận dọn phòng ngay, em sẽ cập nhật sớm nhất khi có tin. Nếu nhớ, anh/chị cho em biết khoảng vị trí nhìn thấy lần cuối giúp em nhé.
```

---

## Sources

- Your team's approved templates and procedures in `{TEMPLATES_PATH}` (wording source of truth).
- [Cavmir: Airbnb Guest Message Templates for Every Stage of a Stay](https://cavmir.com/learn/airbnb-guest-communication-templates/) — mid-stay timing (halfway, stays of 4+ nights), lost-item follow-up structure, and noise/issue reply structure. New wording is original; only the gaps and timing were borrowed.
- [Hostfully: 11 Automated Messaging Templates for Vacation Rentals](https://www.hostfully.com/wp-content/uploads/2025/09/11-Automated-Messaging-Templates-for-Vacation-Rentals-Hostfully.pdf) — mid-stay check-in as a standard stay-stage message.
- [Airbnb Resource Center: Communicate effectively](https://www.airbnb.com/resources/hosting-homes/a/communicate-effectively-659) — check in after arrival on whether the guest has what they need.
