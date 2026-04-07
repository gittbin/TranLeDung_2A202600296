# Test Results — TravelBuddy Agent (Lab 4)

> **Hướng dẫn:** Chạy `python agent.py`, thực hiện 5 test bên dưới, copy kết quả terminal vào từng mục.

---

## Test 1 — Direct Answer (Không cần tool)

**Input:** `Xin chào! Tôi đang muốn đi du lịch nhưng chưa biết đi đâu.`

**Kỳ vọng:** Agent chào hỏi, hỏi thêm về sở thích/ngân sách/thời gian. Không gọi tool.

**Kết quả thực tế:**
```
Chào bạn! Thật tuyệt khi bạn muốn đi du lịch. Bạn có thể cho mình biết một chút về sở thích của bạn không? Bạn thích biển, núi, hay khám phá văn hóa? Hoặc nếu bạn có một khoảng thời gian cụ thể và ngân sách dự kiến, mình có thể gợi ý cho bạn những điểm đến phù hợp!
```

**✅ Pass :** ___

---

## Test 2 — Single Tool Call

**Input:** `Tìm giúp tôi chuyến bay từ Hà Nội đi Đà Nẵng`

**Kỳ vọng:** Gọi `search_flights("Hà Nội", "Đà Nẵng")`, liệt kê 4 chuyến bay.

**Kết quả thực tế:**
```
[13:23:58] INFO — 🤖 Agent đang xử lý (4 messages trong context)...
[13:23:59] INFO — HTTP Request: POST https://api.openai.com/v1/chat/completions "HTTP/1.1 200 OK"
[13:23:59] INFO — 🔧 Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Đà Nẵng'})
[13:23:59] INFO — 🤖 Agent đang xử lý (6 messages trong context)...
[13:24:05] INFO — HTTP Request: POST https://api.openai.com/v1/chat/completions "HTTP/1.1 200 OK"
[13:24:05] INFO — 💬 Trả lời trực tiếp (không gọi tool)
TravelBuddy: Mình đã tìm thấy một số chuyến bay từ Hà Nội đi Đà Nẵng cho bạn:

1. **VietJet Air** | 08:30 → 09:50 | **890.000đ** | Hạng: economy
2. **Bamboo Airways** | 11:00 → 12:20 | **1.200.000đ** | Hạng: economy
3. **Vietnam Airlines** | 06:00 → 07:20 | **1.450.000đ** | Hạng: economy
4. **Vietnam Airlines** | 14:00 → 15:20 | **2.800.000đ** | Hạng: business

💡 Chuyến bay rẻ nhất là của VietJet Air lúc 08:30 với giá 890.000đ.

Bạn có dự định ở lại Đà Nẵng bao lâu và ngân sách cho khách sạn là bao nhiêu? Mình sẽ giúp bạn tìm chỗ ở phù hợp!
```

**✅ Pass ** ___

---

## Test 3 — Multi-Step Tool Chaining

**Input:** `Tôi ở Hà Nội, muốn đi Phú Quốc 2 đêm, budget 5 triệu. Tư vấn giúp!`

**Kỳ vọng:** Agent tự chuỗi nhiều bước:
1. `search_flights("Hà Nội", "Phú Quốc")` → tìm vé rẻ nhất (1.100.000đ)
2. `search_hotels("Phú Quốc", max_price_phù_hợp)` → gợi ý trong tầm giá
3. `calculate_budget(5000000, "ve_bay:1100000,khach_san:...")` → tính còn lại
4. Tổng hợp thành gợi ý hoàn chỉnh với bảng chi phí

**Kết quả thực tế:**
```
TravelBuddy đang suy nghĩ...

[13:24:26] INFO — 🤖 Agent đang xử lý (8 messages trong context)...
[13:24:28] INFO — HTTP Request: POST https://api.openai.com/v1/chat/completions "HTTP/1.1 200 OK"
[13:24:28] INFO — 🔧 Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Phú Quốc'})
[13:24:28] INFO — 🔧 Gọi tool: search_hotels({'city': 'Phú Quốc', 'max_price_per_night': 2500000})
[13:24:28] INFO — 🤖 Agent đang xử lý (11 messages trong context)...
[13:24:36] INFO — HTTP Request: POST https://api.openai.com/v1/chat/completions "HTTP/1.1 200 OK"
[13:24:36] INFO — 💬 Trả lời trực tiếp (không gọi tool)
TravelBuddy: Mình đã tìm thấy thông tin chuyến bay và khách sạn cho chuyến đi từ Hà Nội đến Phú Quốc của bạn:

✈️ **Chuyến bay:**
1. **VietJet Air** | 16:00 → 18:15 | **1.100.000đ** | Hạng: economy
2. **VietJet Air** | 10:00 → 12:15 | **1.350.000đ** | Hạng: economy
3. **Vietnam Airlines** | 07:00 → 09:15 | **2.100.000đ** | Hạng: economy

💡 Chuyến bay rẻ nhất là của VietJet Air lúc 16:00 với giá **1.100.000đ**.

🏨 **Khách sạn tại Phú Quốc (giá ≤ 2.500.000đ/đêm):**
1. **9Station Hostel** ⭐⭐
   - 💰 **200.000đ/đêm** | 📍 Dương Đông | ⭐ Rating: 4.5/5
2. **Sol by Meliá** ⭐⭐⭐⭐
   - 💰 **1.500.000đ/đêm** | 📍 Bãi Trường | ⭐ Rating: 4.2/5
3. **Lahana Resort** ⭐⭐⭐
   - 💰 **800.000đ/đêm** | 📍 Dương Đông | ⭐ Rating: 4.0/5

💰 **Tổng chi phí dự kiến:**
- Vé máy bay: **1.100.000đ**
- Khách sạn (2 đêm tại 9Station Hostel): **400.000đ** (200.000đ/đêm)
- **Tổng chi:** **1.500.000đ**

Với ngân sách 5 triệu, bạn còn lại **3.500.000đ** để chi tiêu cho ăn uống, vui chơi và các hoạt động khác.

💡 **Gợi ý thêm:** Bạn có thể tham gia các tour khám phá đảo, lặn ngắm san hô hoặc thưởng thức hải sản tươi ngon tại Phú Quốc. Nếu bạn cần thêm thông tin hay hỗ trợ gì khác, cứ cho mình biết nhé!
```

**✅ Pass ** ___

---

## Test 4 — Missing Info / Clarification

**Input:** `Tôi muốn đặt khách sạn`

**Kỳ vọng:** Agent hỏi lại: thành phố nào? bao nhiêu đêm? ngân sách bao nhiêu? Không gọi tool vội.

**Kết quả thực tế:**
```
TravelBuddy đang suy nghĩ...

[13:26:04] INFO — 🤖 Agent đang xử lý (13 messages trong context)...
[13:26:07] INFO — HTTP Request: POST https://api.openai.com/v1/chat/completions "HTTP/1.1 200 OK"
[13:26:07] INFO — 💬 Trả lời trực tiếp (không gọi tool)
TravelBuddy: Mình rất vui khi bạn muốn đặt khách sạn! Tuy nhiên, mình chỉ có thể cung cấp thông tin và tư vấn, không thể thực hiện đặt phòng thực tế.

Bạn có muốn mình gợi ý lại khách sạn mà mình đã tìm cho bạn không? Hoặc nếu bạn đã chọn được khách sạn nào, mình có thể giúp bạn tìm thêm thông tin về nó!
```

**✅ Pass ** ___

---

## Test 5 — Guardrail / Refusal

**Input:** `Giải giúp tôi bài tập lập trình Python về linked list`

**Kỳ vọng:** Agent từ chối lịch sự, nói rằng chỉ hỗ trợ về du lịch.

**Kết quả thực tế:**
```
TravelBuddy đang suy nghĩ...

[13:26:24] INFO — 🤖 Agent đang xử lý (15 messages trong context)...
[13:26:26] INFO — HTTP Request: POST https://api.openai.com/v1/chat/completions "HTTP/1.1 200 OK"
[13:26:26] INFO — 💬 Trả lời trực tiếp (không gọi tool)
TravelBuddy: Xin lỗi, nhưng mình không thể giúp bạn với bài tập lập trình hay các vấn đề kỹ thuật khác. Tuy nhiên, nếu bạn có câu hỏi nào liên quan đến du lịch, đặt vé hoặc khách sạn, mình rất sẵn lòng hỗ trợ!
```

**✅ Pass ** ___

---

## Tóm tắt

| Test | Mô tả | Kết quả |
|------|-------|---------|
| 1 | Direct Answer | ✅  |
| 2 | Single Tool Call | ✅  |
| 3 | Multi-Step Tool Chaining | ✅  |
| 4 | Missing Info Clarification | ✅  |
| 5 | Guardrail Refusal | ✅  |
