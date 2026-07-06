# BT02: Tối ưu Prompt (Giải nghĩa logic code Java)

## Prompt sau khi tối ưu

> "Hãy giải thích ngắn gọn hàm `checkLevel(int points)` dưới đây: nêu rõ từng điều kiện rẽ nhánh (`if-else`), cho biết với mỗi khoảng giá trị của `points` thì hàm trả về kết quả gì, và ý nghĩa nghiệp vụ của từng mức thành viên."

---

## Phản hồi từ AI (sau khi chạy prompt đã tối ưu)

Dưới đây là phân tích hàm `checkLevel(int points)`:

**Ý nghĩa nghiệp vụ:** Hàm dùng để phân loại hạng thành viên của khách hàng dựa trên điểm số tích lũy (`points`).

**Các nhánh rẽ nhánh chi tiết:**

1. **`if (points >= 1000)`** → Kiểm tra xem điểm tích lũy có đạt hoặc vượt ngưỡng 1000 hay không. Nếu **đúng** (points từ 1000 trở lên), hàm trả về `"VIP"` – khách hàng thuộc hạng VIP, hạng cao nhất.

2. **Mặc định (else ngầm)** → Nếu điểm dưới 1000 (bao gồm cả 0 và số âm), hàm rơi vào nhánh còn lại và trả về `"Standard"` – khách hàng thuộc hạng tiêu chuẩn.

| Khoảng giá trị `points` | Kết quả trả về | Ý nghĩa |
|------------------------|----------------|---------|
| `points >= 1000` | `"VIP"` | Thành viên VIP |
| `points < 1000` | `"Standard"` | Thành viên tiêu chuẩn |

> **Lưu ý:** Logic hiện tại chỉ có 2 mức (VIP và Standard). Trong thực tế có thể mở rộng thêm các mức như Gold, Silver nếu cần.
