# Rút ngắn thời gian giữ khóa cho `POST /enrollments`

## Hạn chế cũ

Sau khi bật read cache 1 giây, thời gian xử lý GET phía server chỉ còn khoảng 6 ms và tải dồn sang đường ghi `POST /enrollments`. Trong lượt đo cache, trung bình 5,8–6,6 trong khoảng 10 phiên DB đang chạy là phiên chờ khóa (63–65%). Nguyên nhân là mỗi giao dịch đăng ký giữ khóa dòng trên bảng `section` qua thêm hai câu truy vấn không cần nằm trong đoạn giữ khóa: câu đọc danh sách lớp sinh viên đã đăng ký (`registered`) và câu `lockKey` (`SELECT ... FOR UPDATE`) đọc lại dòng `idempotency_record` vừa cập nhật.

## Cải tiến

Đưa hai câu truy vấn trên ra khỏi đoạn giữ khóa lớp:

- **Đọc trước khi khóa:** `registered(...)` chuyển lên trước `lockSections(...)`. Đầu giao dịch đã khóa tài khoản sinh viên (`lockAccount`), nên danh sách lớp đã đăng ký không thể thay đổi song song. Lần kiểm tra đợt đăng ký sau khi khóa lớp vẫn giữ nguyên.
- **Bỏ một lần đọc lại:** `completeKey` thêm `RETURNING response_body` vào câu `UPDATE idempotency_record` và trả thẳng nội dung phản hồi, nên bỏ được lần gọi `lockKey` thứ hai.
- **Phạm vi:** Chỉ đổi thứ tự và số câu truy vấn trong `POST /enrollments`. Luật nghiệp vụ, thứ tự khóa và nội dung phản hồi giữ nguyên, không thêm cấu hình mới.

## Thực hiện đo
Dữ liệu mẫu gồm 3000 sinh viên, 36 lớp và 2332 chỗ. Kịch bản cho 12 lượt đăng nhập mỗi giây, nên cửa sổ đăng nhập dài 84 giây ở 1000 VU và 250 giây ở 3000 VU. Giai đoạn rush được đo khoảng 92 giây.

Cả E-off và E-on đều bật read cache 1 giây (`READ_CACHE_TTL_MS=1000`).

## Kết quả ở 1000 VU

| Variant | Requests/s | Rush p95 (ms) | Rush p99 (ms) | Enroll 201/s | 201 Rate (%) | Time to 201 p95 (ms) | PostgreSQL CPU (%) | 5xx Errors | Invariants |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| E-off | 941,9 (940,3–956,7) | 1320 (1284–1344) | 2039 (2024–2145) | 229,2 (228,1–232,5) | 99,5 (99,4–99,6) | 1636 (1594–1712) | 107 (103–107) | 0 | PASS |
| E-on | 936,1 (923,8–1007,2) | 1211 (1139–1297) | 1855 (1846–2011) | 227,6 (224,7–245,0) | 99,6 (99,6–99,7) | 1494 (1465–1602) | 118 (104–120) | 0 | PASS |

Khi bật E, Rush p99 giảm 9,0%, từ 2039 xuống 1855 ms, vượt sai lệch. Rush p95 giảm 8,3% và Time to 201 p95 giảm 8,7%, nhưng vẫn trong sai lệch. Request/s và Enroll-201/s gần như không đổi. Số phiên chờ khóa trung bình giảm từ 6,2 xuống 5,6, còn thời gian xử lý đăng ký phía server đi ngang (318 và 325 ms). CPU PostgreSQL tăng từ 107% lên 118% nhưng trong sai lệch.

## Kết quả ở 3000 VU

| Variant | Requests/s | Rush p95 (ms) | Rush p99 (ms) | Enroll 201/s | 201 Rate (%) | Time to 201 p95 (ms) | PostgreSQL CPU (%) | 5xx Errors | Invariants |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| E-off | 1027,3 (1006,1–1153,3) | 3970 (3388–4296) | 5702 (5097–5896) | 212,1 (209,5–241,4) | 81,6 (80,6–82,0) | 4050 (3540–4334) | 122 (119–137) | 0 | PASS |
| E-on | 1167,9 (1142,2–1184,4) | 3414 (3372–3581) | 5074 (4767–5504) | 246,0 (243,4–248,1) | 83,6 (81,2–83,9) | 3602 (3471–3760) | 119 (115–120) | 0 (0–1) | PASS |

Khi có đông người dùng; Enroll-201/s +16,0%; từ 212,1 lên 246,0, vượt sai lệch. Request/s +13,7%, Rush p95 −14,0% và Time to 201 p95 −11,1% cùng chiều cải thiện nhưng vẫn trong sai lệch, vì một lượt `E-off` cao hẳn hai lượt còn lại (1153,3 so với 1006,1 và 1027,3 request/s). Phía server, thời gian DB của đăng ký giảm 20,2% (từ 27,8 xuống 22,2 ms), thời gian xử lý đăng ký giảm 13,5% (từ 367 xuống 317 ms) và số phiên chờ khóa trung bình giảm 11,2% (từ 6,6 xuống 5,8), phù hợp với việc giữ khóa lớp ngắn hơn. Một lượt `E-on` có 1 lỗi 5xx trên tổng 321.122 request của ba lượt. Invariants đều PASS.

## Tác động của E

Số liệu trong bảng là trung vị của ba lần chạy. Thời gian tính bằng ms. Enroll apiMs là thời gian xử lý đăng ký phía server; Enroll dbMs là phần thời gian truy vấn DB trong đó.

| VU | Variant | Enroll apiMs | Enroll dbMs | Write p95 phía k6 | Phiên DB đang chạy | Phiên chờ khóa | CPU Java (%) | CPU PostgreSQL (%) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1000 | E-off | 318,3 | 25,6 | 1646 | 9,4 | 6,2 | 162,3 | 107,4 |
| 1000 | E-on | 324,7 | 26,0 | 1494 | 9,7 | 5,6 | 157,3 | 117,8 |
| 3000 | E-off | 366,9 | 27,8 | 4920 | 9,8 | 6,6 | 165,2 | 121,5 |
| 3000 | E-on | 317,2 | 22,2 | 4226 | 9,5 | 5,8 | 171,7 | 118,7 |

- Ở 3000 VU, Enroll dbMs giảm 20,2%, từ 27,8 xuống 22,2 ms. Enroll apiMs giảm 13,5%, từ 366,9 xuống 317,2 ms. Số phiên chờ khóa trung bình giảm 11,2%, từ 6,6 xuống 5,8.
- Ở 1000 VU, số phiên chờ khóa giảm từ 6,2 xuống 5,6. Enroll apiMs và Enroll dbMs gần như không đổi, nên thông lượng chưa đổi. Lợi ích chỉ rõ khi tranh chấp khóa tăng ở 3000 VU.
- Số kết nối DB vẫn đạt đỉnh 21 ở mọi lượt, gồm 20 kết nối của pool và một kết nối lấy mẫu. CPU toàn máy ở 3000 VU đạt 91–92%. Enroll dbMs chỉ chiếm 7–8% Enroll apiMs.

## Đánh đổi


- Ràng buộc quy ước khóa khi mở rộng mã nguồn: Việc đọc danh sách môn đã đăng ký trước khi khóa lớp chỉ an toàn nhờ đầu giao dịch đã khóa tài khoản sinh viên. Vì vậy, mọi tính năng mới về sau có thay đổi dữ liệu đăng ký của sinh viên đều bắt buộc phải giữ quy ước khóa tài khoản trước để tránh xung đột dữ liệu.

## Quyết định

Tiêu chí giữ thay đổi: request/s, Enroll-201/s hoặc p95 tốt hơn vượt sai lệch ở ít nhất một mức tải, và không chỉ số nào kém hơn vượt sai lệch -> Tất cả tiêu chí đều đáp ứng. Đề xuất giữ E.