## 5.5. Rút ngắn giao dịch đăng ký

Nhóm so sánh cấu hình E-off với E-on. Cả hai đều sử dụng (`READ_CACHE_TTL_MS=1000`). Hai cấu hình chạy xen kẽ nhau, mỗi mức tải ba lần, ở 1.000 và 3.000 VU. [Thiết lập và số liệu chi tiết](E-report.md)

### 5.5.1. Hạn chế cũ và cải tiến

Sau khi sử dụng (`READ_CACHE_TTL_MS=1000`), tải dồn sang `POST /enrollments`. Trung bình 5,8–6,6 trong khoảng 10 phiên DB đang chạy là phiên chờ khóa. Mỗi giao dịch đăng ký giữ khóa dòng `section` qua hai câu truy vấn không cần nằm trong đoạn giữ khóa. Câu thứ nhất đọc danh sách lớp sinh viên đã đăng ký (`registered`). Câu thứ hai (`lockKey`) đọc lại dòng `idempotency_record` vừa cập nhật.

Nhóm đưa hai câu này ra khỏi đoạn giữ khóa lớp:

- `registered(...)` chạy trước `lockSections(...)`. Đầu giao dịch đã khóa tài khoản sinh viên, nên danh sách lớp đã đăng ký không thể thay đổi song song.
- Câu `UPDATE idempotency_record` trong `completeKey` thêm `RETURNING response_body` và trả thẳng nội dung phản hồi. Lần gọi `lockKey` thứ hai được bỏ.

Luật nghiệp vụ, thứ tự khóa và nội dung phản hồi giữ nguyên. Thay đổi không thêm cấu hình mới. 

### 5.5.2. Kết quả

| Chỉ số | 1.000 VU, E-off | 1.000 VU, E-on | 3.000 VU, E-off | 3.000 VU, E-on |
| --- | ---: | ---: | ---: | ---: |
| Requests/s | 941,9 | 936,1 | 1.027,3 | 1.167,9 |
| Enroll 201/s | 229,2 | 227,6 | 212,1 | 246,0 |
| Rush p95 (ms) | 1320 | 1211 | 3970 | 3414 |
| Rush p99 (ms) | 2039 | 1855 | 5702 | 5074 |
| Time to 201 p95 (ms) | 1636 | 1494 | 4050 | 3602 |
| Enroll apiMs (ms) | 318,3 | 324,7 | 366,9 | 317,2 |
| Enroll dbMs (ms) | 25,6 | 26,0 | 27,8 | 22,2 |
| Phiên chờ khóa | 6,2 | 5,6 | 6,6 | 5,8 |
| Invariants | PASS | PASS | PASS | PASS |

Ở 3.000 VU, Enroll 201/s tăng 16,0%, vượt sai lệch giữa các lần chạy. Dải ba lần chạy của E-on (243,4–248,1) nằm hẳn trên dải của E-off (209,5–241,4). Requests/s tăng 13,7%. Rush p95 giảm 14,0% và Time to 201 p95 giảm 11,1%. Ba mức thay đổi này cùng chiều cải thiện nhưng trong sai lệch, vì một lượt E-off cao hẳn hai lượt còn lại. Ở 1.000 VU, Rush p99 giảm 9,0%, vượt sai lệch. Các chỉ số còn lại ở mức này đều trong sai lệch. Một lượt E-on ở 3.000 VU có 1 lỗi 5xx (`CannotCreateTransactionException`) trên tổng 321.122 request của ba lượt. Không lượt nào có phát lại sai lệch. [Kết quả E](../load/results/2026-12-07-E/tables.md)

Lợi ích của E đến từ việc giữ khóa lớp ngắn hơn. Ở 3.000 VU, Enroll dbMs giảm 20,2% và số phiên chờ khóa giảm 11,2%. Hai mức giảm này khớp với mức tăng 16,0% của Enroll 201/s. Ở 1.000 VU, tranh chấp khóa còn thấp, nên thay đổi chỉ thấy ở Rush p99. E đi kèm một ràng buộc: đọc danh sách lớp đã đăng ký trước khi khóa lớp chỉ an toàn vì giao dịch đã khóa tài khoản sinh viên từ đầu. 
