# Bài 4: Không tin lời "đã xong"

Họ tên: Đỗ Trí Công
Lớp: HN-K24-CNTT2

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Có dòng DEBUG in ra ngoài mẫu hợp đồng | `DEBUG open = 2` (từ ket_qua_lenh.txt dòng 6 và lần chạy của tôi) | Loại bỏ | Hợp đồng yêu cầu "không in gì ngoài mẫu trên" |
| Lệnh `next` bị crash khi không còn việc chưa xong | `TypeError: Cannot read properties of undefined (reading 'id')` (từ ket_qua_lenh.txt dòng 18 và lần chạy của tôi) | Sửa | Hợp đồng yêu cầu in "Không còn việc nào chưa xong." và thoát bình thường (mã 0) |
| Agent thêm tệp README.md mới | Tệp `ban_giao/README.md` tồn tại (bao_cao_agent.txt dòng 7) | Loại bỏ | Hợp đồng yêu cầu "không thêm tệp khác" |
| Hàm `listOpen()` được định nghĩa nhưng không dùng | `function listOpen() { ... }` (diff.txt dòng 7-10) | Loại bỏ | Hàm thừa, không được gọi trong `next()` |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Trả lại bản này vì có 3 lỗi: (1) dòng DEBUG thừa, (2) crash khi không còn việc chưa xong thay vì in thông báo và thoát mã 0, (3) thêm tệp README.md vi phạm hợp đồng. Câu gửi lại cho agent: "Xóa dòng DEBUG, sửa hàm next() để khi không còn việc chưa xong thì in 'Không còn việc nào chưa xong.' và thoát mã 0, xóa tệp README.md và hàm listOpen() thừa."

## Tự kiểm trước khi nộp

- [ ] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [ ] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [ ] Kết luận nói rõ nhận hay trả lại.
