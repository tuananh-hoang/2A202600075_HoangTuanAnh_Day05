# UX Exercise — V-App, V-AI Chatbot

**Họ tên:** Hoàng Tuấn Anh — 2A202600075 <br>
**Sản phẩm:** V-App — Trợ lý ảo V-AI (chatbot text, gợi ý theo context)

---

## Phần 1 — Khám phá

**Marketing hứa gì?**
- "AI hỗ trợ gợi ý nội dung, dịch vụ và tiện ích phù hợp"
- "Trải nghiệm liền mạch, thông minh, cá nhân hóa"
- **"Trợ lý voice/text"** — highlight cả voice lẫn text

**Thực tế khi dùng:**
- Mở app → vào V-AI → chỉ có giao diện chat text, không có bất kỳ nút voice nào
- Tính năng voice được quảng cáo nổi bật → **không tồn tại trong app**
- Chatbot hoạt động ổn với các câu hỏi thông thường

**Gap lớn nhất ngay từ đầu:**
> Marketing nói "voice/text" → App chỉ có text → User bị bait-and-switch trước khi kịp dùng AI

---

## Phần 2 — Phân tích 4 Paths

### Path 1 — Khi AI đúng 
- Hỏi thời tiết → AI trả lời đầy đủ: sáng/chiều/tối, có nguồn, có khuyến nghị mang áo mưa
- UI hiển thị rõ ràng, có badge số nguồn đã xem xét
- **Nhận xét:** Tốt. Happy path được thiết kế kỹ.

### Path 2 — Khi AI không chắc 
- Hỏi mơ hồ *"giúp tôi với"* → AI **không hỏi lại**, tự liệt kê toàn bộ năng lực
- Ví dụ: "V-AI có thể hỗ trợ: Tìm kiếm thông tin / Giải đáp thắc mắc / Tóm tắt tài liệu..."
- **Nhận xét:** Recall cao — không bỏ sót người dùng, nhưng hơi cứng. Với chatbot thông thường, đây là chấp nhận được.

### Path 3 — Khi AI sai 

**Lỗi 1 — Financial data sai thực tế (nghiêm trọng nhất):**
- Hỏi "giá cổ phiếu VFS ngay lúc này" → AI trả lời **4.54 USD**, bold tự tin, có nguồn
- Giá thực tế tại thời điểm hỏi: **3.88 USD**
- Chênh lệch: **~17%** — đủ để gây mất tiền thật nếu dùng để đặt lệnh
- Disclaimer timestamp để **cuối trang, chữ nhỏ** — user đọc số trước, cảnh báo sau
- **Precision cực thấp với financial data** — nguy hiểm vì context đòi hỏi độ chính xác cao

**Lỗi 2 — Language switch không báo trước:**
- Hỏi bằng tiếng Việt về Knowledge Graph → AI trả lời **toàn bộ bằng tiếng Anh**
- Không có cảnh báo "kết quả này bằng tiếng Anh vì nguồn gốc tài liệu"
- User bối rối, không hiểu tại sao bị switch ngôn ngữ

### Path 4 — Khi user mất tin
- Có nút **back** rõ ràng để thoát
- Đây là chatbot đơn thuần nên không cần human fallback
- **Nhận xét:** Ổn với context là chatbot thông thường

---

## Path yếu nhất: Path 3

Hai vấn đề cộng dồn, đặc biệt nghiêm trọng ở lỗi financial data:
- Giá cổ phiếu sai ~17%, present bold tự tin như thật
- Tự ý đổi ngôn ngữ không thông báo

**Kết luận Precision vs Recall:**
> V-AI chọn **Recall cao** (luôn trả lời, hiếm khi nói "không biết") — phù hợp với tin tức thông thường, nhưng **nguy hiểm với financial data** vì sai 17% mà vẫn present bold tự tin 100%.

---

## Gap Marketing vs Thực tế

| Marketing hứa | Thực tế |
|---|---|
| "Trợ lý **voice**/text" |  Không có voice trong app |
| "Thông tin chính xác" |  Giá cổ phiếu VFS sai ~17% |
| "Tự nhiên và hiệu quả" |  Đổi ngôn ngữ đột ngột không báo trước |

**Kết luận gap:**
> Gap lớn nhất không phải AI sai nhỏ mà là **tính năng voice được quảng cáo không tồn tại** và **financial data sai ~17% nhưng được present tự tin 100%**. Cả hai đều phá vỡ trust ngay từ đầu.

---

## Sketch

*(Ảnh đính kèm: ở thư mục extras)*

**As-is — Chỗ gãy (Language switch):**
```
User hỏi bằng tiếng Việt: "bài báo mới nhất về knowledge graph"
↓
AI trả lời toàn bộ bằng tiếng Anh
↓
[ GÃY] Không có cảnh báo ngôn ngữ
↓
User bối rối, không hiểu tại sao
```

**To-be — Đề xuất cải thiện:**
```
User hỏi bằng tiếng Việt
↓
AI phát hiện nguồn kết quả là tiếng Anh
↓
[Banner nhỏ phía trên]:
"Tìm thấy kết quả bằng tiếng Anh —
bạn muốn đọc bản gốc hay dịch sang tiếng Việt?"
↓
→ Nút: "Dịch sang tiếng Việt" | "Giữ tiếng Anh"
↓
User chủ động chọn → không bị bất ngờ
```

**Thêm gì:** Banner chọn ngôn ngữ trước khi show kết quả <br>
**Bớt gì:** Việc tự ý switch ngôn ngữ không thông báo <br>
**Đổi gì:** Từ AI tự quyết → User được chọn <br>

