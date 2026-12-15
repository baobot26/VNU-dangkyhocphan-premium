## 5.3. Cache đọc cho danh sách lớp và đợt đăng ký

Nhóm so sánh cấu hình C-off với C-on. C-on bật cache đọc với thời gian lưu trữ 1 giây. Hai cấu hình chạy xen kẽ nhau, mỗi mức tải ba lần, ở 1.000 và 3.000 VU. [Thiết lập và số liệu chi tiết](C-report.md)

### 5.3.1. Hạn chế cũ và cải tiến

Ở lượt đo mốc ngày 24/11, mỗi request đọc mất 133–142 ms phía server ở 1.000 và 3.000 VU, hầu hết thời gian đó là truy vấn DB. Mọi VU gửi cùng một truy vấn `GET /sections`, nên DB lặp lại một việc hàng trăm lần mỗi giây. [Kết quả](../load/results/2026-11-24-stage1/tables.md)

Nhóm thêm cache trong bộ nhớ cho `GET /sections` và `GET /registration`. Kết quả được giữ 1 giây cho từng bộ điều kiện lọc. `GET /registration` vẫn trả giờ máy chủ thật. Đăng nhập, đăng ký và hủy vẫn đọc thẳng DB, nên không quyết định nào dựa trên dữ liệu cũ. Sau lượt đo, nhóm bổ sung việc xóa cache ngay khi admin lưu lớp hoặc đợt đăng ký. Kịch bản tải không có thao tác admin, nên bổ sung này không ảnh hưởng số liệu bên dưới. [Mã nguồn cache](../src/main/java/vn/edu/vnu/registration/domain/TtlCache.java)

### 5.3.2. Kết quả chạy 

| Chỉ số | 1000 VU, C-off | 1000 VU, C-on | 3000 VU, C-off | 3000 VU, C-on |
| --- | ---: | ---: | ---: | ---: |
| Requests/s | 882,0 | 939,9 | 922,8 | 1.062,2 |
| Enroll 201/s | 214,8 | 228,3 | 201,5 | 222,0 |
| Rush p95 (ms) | 1290 | 1285 | 4787 | 4129 |
| Rush p99 (ms) | 1849 | 2091 | 6022 | 5982 |
| Time to 201 p95 (ms) | 1418 | 1657 | 4884 | 4255 |
| GET apiMs (ms) | 147,4 | 6,4 | 161,5 | 6,1 |
| PostgreSQL CPU (%) | 114 | 104 | 125 | 117 |
| Invariants | PASS | PASS | PASS | PASS |

Ở 3000 VU, Requests/s tăng 15,1%. Enroll 201/s tăng 10,2%. Rush p95 và Time to 201 p95 giảm khoảng 13%. Rush p99 tăng 13,1% và Time to 201 p95 tăng 16,9% ở mức 1000 VU. [Kết quả C](../load/results/2026-11-29-C/tables.md)

Theo quy tắc so sánh của nhóm, chỉ Requests/s ở 3000 VU tăng vượt sai lệch giữa các lần chạy. Các thay đổi còn lại đều trong sai lệch, kể cả mức tăng của Rush p99 và Time to 201 p95 ở 1000 VU. Không lượt nào có lỗi 5xx, và bảy bất biến dữ liệu đều PASS. Đổi lại, số chỗ và trạng thái đợt ở hai endpoint đọc có thể cũ tối đa 1 giây. Vì vậy, số phản hồi 409 tăng ở cả hai mức tải. [Đánh đổi](C-report.md#đánh-đổi)

C đạt tiêu chí giữ thay đổi, nên nhóm giữ C và đặt mặc định `READ_CACHE_TTL_MS=1000`. Bằng chứng còn yếu, vì Requests/s là lợi ích rõ duy nhất. Thời gian xử lý request đọc phía server giảm từ 147–162 ms xuống khoảng 6 ms, nhưng phần năng lực dư ra chủ yếu thành hàng đợi ở đường ghi. Mục 5.5 xử lý điểm nghẽn này. [Quyết định C](C-report.md#quyết-định) · [Mục 5.5](bao-cao-muc-5.5.md)