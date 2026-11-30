# 📋 HƯỚNG DẪN KIỂM THỬ CHATBOT HANDLER - TẤT CẢ CÂU HỎI

## I. CHÀO HỎI & MENU (6 câu)

Những câu này sẽ kích hoạt **welcome message**:

\`\`\`
- "hi"
- "chào"
- "xin chào"
- "hello"
- "bắt đầu"
- "menu"
\`\`\`

**Expected Response**: "Xin chào, tôi có thể giúp gì cho bạn?"

---

## II. TÌM SẢN PHẨM THEO MÃ (4 câu)

Nhập **mã SP đúng format** `SP00001` - `SP99999`:

\`\`\`
- "SP00001"
- "SP00002"
- "SP12345"
- "sp99999"
\`\`\`

**Expected Response**: Chi tiết sản phẩm (Tên SP, Tồn kho, Tình trạng, Giá bán, Thể loại)

---

## III. TÌM SẢN PHẨM THEO TÊN (7 câu - FUZZY SEARCH)

Nhập **tên hoặc từ khóa** để tìm sản phẩm:

\`\`\`
- "nhẫn"
- "vòng tay"
- "dây chuyền"
- "bông tai"
- "nhẫn bạc"
- "vòng tay vàng"
- "dây chuyền kim cương"
\`\`\`

**Expected Response**: 
- Nếu 1 kết quả: Hiển thị chi tiết + button "Có (Xem chi tiết)"
- Nếu nhiều: Danh sách tối đa 5 sản phẩm + yêu cầu nhập mã SP
- Nếu không có: "Không tìm thấy sản phẩm nào khớp với: '...'"

---

## IV. TÌM PHIẾU THEO MÃ (4 câu)

Nhập **mã Phiếu Nhập (PN)** hoặc **Phiếu Xuất (PX)**:

\`\`\`
- "PN00001"
- "PN00005"
- "pn12345"
- "PX00001"
- "PX00010"
- "px55555"
\`\`\`

**Expected Response**: 
- PN: Ngày nhập, Người nhập, Trạng thái, Chi tiết SP
- PX: Ngày xuất, Người xuất, Cửa hàng, Trạng thái, Chi tiết SP

---

## V. TÌM PHIẾU THEO NGÀY (5 câu)

Nhập **ngày** kèm "phiếu nhập/phiếu xuất":

\`\`\`
- "phiếu nhập ngày 15/01/2024"
- "phiếu xuất ngày 20-02-2024"
- "phiếu 10/12/2023"
- "phiếu nhập hôm nay"
- "phiếu xuất hôm nay"
\`\`\`

**Expected Response**: Danh sách các phiếu của ngày đó

---

## VI. TÌM PHIẾU THEO THÁNG (5 câu)

Nhập **tháng** kèm "phiếu":

\`\`\`
- "phiếu nhập tháng 01/2024"
- "phiếu xuất tháng 02 năm 2024"
- "phiếu tháng 12"
- "pn tháng 06/2024"
- "px tháng 03 2024"
\`\`\`

**Expected Response**: Danh sách các phiếu của tháng đó

---

## VII. TÌM CỬA HÀNG CỦA PHIẾU XUẤT (4 câu)

Nhập **"cửa hàng"** kèm **mã PX**:

\`\`\`
- "cửa hàng của PX00001"
- "cửa hàng phiếu PX00005"
- "PX00001 ở cửa hàng nào"
- "cửa hàng cho px12345"
\`\`\`

**Expected Response**: Mã CH, Tên CH, Địa chỉ, SĐT

---

## VIII. TRẠNG THÁI SẢN PHẨM (3 câu)

Nhập **trạng thái sản phẩm**:

\`\`\`
- "sản phẩm còn hàng"
- "sản phẩm hết hàng"
- "sản phẩm ngừng kinh doanh"
\`\`\`

**Expected Response**: Danh sách tối đa 10 sản phẩm ở trạng thái đó

---

## IX. TRẠNG THÁI PHIẾU (9 câu)

Nhập **trạng thái + loại phiếu**:

\`\`\`
- "phiếu đang xử lý"
- "phiếu đã duyệt"
- "phiếu bị từ chối"
- "phiếu hoàn thành"
- "phiếu có thay đổi"
- "phiếu nhập đang xử lý"
- "phiếu xuất hoàn thành"
- "pn bị từ chối"
- "px đã duyệt"
\`\`\`

**Trạng thái hợp lệ**: 
- "Đang xử lý"
- "Đã duyệt"
- "Bị từ chối"
- "Hoàn thành"
- "Có thay đổi"

**Expected Response**: 
- Nếu xác định được loại phiếu: Danh sách PN hoặc PX
- Nếu không: Danh sách cả PN và PX

---

## X. THỐNG KÊ SẢN PHẨM (5 câu)

Nhập **từ khóa thống kê sản phẩm**:

\`\`\`
- "sản phẩm nhập nhiều nhất"
- "sản phẩm nhập ít nhất"
- "sản phẩm xuất nhiều nhất"
- "sản phẩm xuất ít nhất"
- "tồn kho nhiều nhất"
\`\`\`

**Expected Response**: Tên SP + số lượng

---

## XI. THỐNG KÊ NHÂN VIÊN (4 câu)

Nhập **từ khóa thống kê nhân viên**:

\`\`\`
- "nhân viên nhập nhiều nhất"
- "nhân viên nhập ít nhất"
- "nhân viên xuất nhiều nhất"
- "nhân viên xuất ít nhất"
\`\`\`

**Expected Response**: Tên nhân viên + số phiếu

---

## XII. THỐNG KÊ CỬA HÀNG (2 câu)

Nhập **từ khóa thống kê cửa hàng**:

\`\`\`
- "cửa hàng nhận nhiều phiếu nhất"
- "cửa hàng nhận ít phiếu nhất"
\`\`\`

**Expected Response**: Tên cửa hàng + số phiếu

---

## XIII. HƯỚNG DẪN (9 câu)

Nhập **từ khóa hướng dẫn**:

\`\`\`
- "hướng dẫn"
- "cách tạo phiếu nhập mới"
- "làm sao để sửa sản phẩm" (hoặc "sửa sản phẩm")
- "hướng dẫn sửa sản phẩm"
- "làm sao để in báo cáo"
- "cách in báo cáo"
- "kiểm kê cuối tháng"
- "làm sao phân quyền nhân viên"
- "cách thêm nhân viên mới"
\`\`\`

**Expected Response**:
- "hướng dẫn" (không có chỉ định): Menu chọn hướng dẫn
- Các câu cụ thể: Hướng dẫn chi tiết

---

## XIV. CÂUHỎI NGOÀI LUỒNG (FALLBACK) (4 câu)

Các câu hỏi **không liên quan** đến hệ thống:

\`\`\`
- "hôm nay thời tiết như thế nào"
- "bạn là ai"
- "khỏe không"
- "bạn ăn cơm chưa"
\`\`\`

**Expected Response**: "Hiện tại, chatbot không hỗ trợ phần này."

---

## XV. KIỂM THỬ API TRỰC TIẾP

### Sử dụng CURL:

\`\`\`bash
curl -X POST http://localhost/path/to/chatbot_handler.php \
  -H "Content-Type: application/json" \
  -d '{"action": "parse_message", "payload": "SP00001"}'
\`\`\`

### Sử dụng Postman:

1. Chọn **POST**
2. URL: `http://localhost/path/to/chatbot_handler.php`
3. Headers: `Content-Type: application/json`
4. Body (raw JSON):
\`\`\`json
{
  "action": "parse_message",
  "payload": "nhẫn"
}
\`\`\`

---

## XVI. KẾT LUẬN

**Tổng số câu hỏi test**: **60+ câu**

Các loại test:
- ✅ Chào hỏi (6 câu)
- ✅ Tìm kiếm (19 câu)
- ✅ Trạng thái (12 câu)
- ✅ Thống kê (11 câu)
- ✅ Hướng dẫn (9 câu)
- ✅ Ngoài luồng (4 câu)
**Mọi câu hỏi đều sẽ trả về kết quả đúng (hoặc fallback nếu data không có).**