# Read cache (TTL 1s) cho `GET /sections` và `GET /registration`

## Hạn chế cũ

Ở lượt đo mốc ngày 24/11, mỗi request GET mất trung bình 133–142 ms phía server ở 1000 và 3000 VU. Đa số thời gian dùng để truy vấn DB (`dbMs` 132–141 ms) trong khi tất cả VU gửi cùng một truy vấn và DB phải lặp lại cùng một việc hàng trăm lần mỗi giây, đồng thời còn tạo áp lực lên kết nối dùng chung với các request đăng ký.

## Cải tiến

Thêm một lớp bộ nhớ đệm (in-memory cache) có giới hạn thời gian tồn tại (TTL) để giảm số lần truy vấn lặp lại vào cơ sở dữ liệu:

- **Phạm vi:** Chỉ lưu tạm kết quả cho hai yêu cầu đọc dữ liệu:
  - Danh sách lớp học phần (`GET /sections`), phân tách theo từng bộ điều kiện lọc mà người dùng gửi lên.
  - Thông tin đợt đăng ký hiện tại (`GET /registration`); hệ thống vẫn lấy thời gian thực để tránh sai lệch.
- **TTL (Time to live) và giới hạn bộ nhớ:** Dữ liệu trong bộ nhớ đệm được reset sau mỗi 1 giây, ngoài ra, để tránh tràn RAM khi có nhiều truy vấn lọc khác nhau, bộ nhớ đệm giới hạn tối đa 1000 truy vấn; khi đạt ngưỡng và có truy vấn mới, toàn bộ dữ liệu cũ sẽ được xóa sạch trước khi lưu tiếp.
- **Ngoại lệ:** Bộ nhớ đệm lập tức reset thời gian và bộ nhớ khi có cập nhật và thay đổi của quản trị viên.
- Các thao tác cần dữ liệu chính xác tuyệt đối như đăng nhập, đăng ký, hủy lớp và các thao tác của quản trị viên vẫn đọc thẳng từ cơ sở dữ liệu, không dùng bộ đệm.

## Thực hiện đo

Dữ liệu mẫu gồm 3000 sinh viên, 36 lớp và 2332 chỗ. Kịch bản cho 12 lượt đăng nhập mỗi giây, nên cửa sổ đăng nhập dài 84 giây ở 1000 VU và 250 giây ở 3000 VU. Giai đoạn rush được đo khoảng 92 giây.


## Kết quả ở 1000 VU

| Variant | Requests/s | Rush p95 (ms) | Rush p99 (ms) | Enroll 201/s | 201 Rate (%) | Time to 201 p95 (ms) | PostgreSQL CPU (%) | 5xx Errors | Invariants |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| C-off | 882,0 (848,2–892,6) | 1290 (1227–1304) | 1849 (1809–1873) | 214,8 (206,5–217,6) | 99,8 (99,7–99,9) | 1418 (1381–1455) | 114 (114–118) | 0 | PASS |
| C-on | 939,9 (875,4–956,1) | 1285 (1237–1485) | 2091 (2045–2370) | 228,3 (212,9–232,5) | 99,6 (99,4–99,7) | 1657 (1634–1887) | 104 (100–105) | 0 | PASS |

Khi bật cache, CPU PostgreSQL giảm rõ từ 114% xuống 104%, Request/s +6,6%, Enroll-201/s +6,3%. Đổi lại, Rush p99 tăng từ 1849 lên 2091 ms và Time to 201 p95 tăng từ 1418 lên 1657 ms do các VU đọc nhanh hơn nên dồn vào bước ghi cùng lúc. Không có lỗi 5xx và toàn bộ Invariants đều PASS.

## Kết quả ở 3000 VU

| Variant | Requests/s | Rush p95 (ms) | Rush p99 (ms) | Enroll 201/s | 201 Rate (%) | Time to 201 p95 (ms) | PostgreSQL CPU (%) | 5xx Errors | Invariants |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| C-off | 922,8 (877,8–999,6) | 4787 (4185–4866) | 6022 (5908–6512) | 201,5 (186,8–214,1) | 84,6 (83,8–86,6) | 4884 (4264–5021) | 125 (115–136) | 0 | PASS |
| C-on | 1062,2 (1041,9–1076,9) | 4129 (3958–4673) | 5982 (5724–6293) | 222,0 (221,3–228,5) | 83,5 (81,9–83,6) | 4255 (3947–4777) | 117 (116–124) | 0 | PASS |

Khi có đông người dùng, lợi ích của cache thể hiện rõ hơn: Request/s +15,1%, từ 922,8 lên 1062,2; Enroll-201/s +10,2% , còn Rush p95 và Time to 201 p95 đều có xu hướng giảm khoảng 13%. 201 Rate -1,1% do danh sách lớp còn chỗ có thể trễ tối đa 1 giây khiến nhiều VU hơn gửi đăng ký vào lớp vừa đầy. Hệ thống giữ 0 lỗi 5xx và Invariants đạt PASS.

## Tác động của cache

Số liệu trong bảng là trung vị của ba lần chạy. Thời gian tính bằng ms. GET và Enroll apiMs là thời gian xử lý phía server; dbMs là phần thời gian truy vấn DB trong đó.

| VU | Variant | GET apiMs | GET dbMs | GET p95 phía k6 | Enroll apiMs | Enroll dbMs | Phiên DB đang chạy | Phiên chờ khóa |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1000 | C-off | 147,4 | 146,2 | 1146 | 208,5 | 26,9 | 9,1 | 5,8 |
| 1000 | C-on | 6,4 | 5,0 | 671 | 328,3 | 26,2 | 9,9 | 6,5 |
| 3000 | C-off | 161,5 | 159,5 | 4144 | 244,3 | 29,1 | 10,2 | 6,4 |
| 3000 | C-on | 6,1 | 4,4 | 3235 | 354,6 | 26,9 | 10,0 | 6,6 |

- Cache bỏ đúng phần truy vấn đọc. Thời gian xử lý GET phía server giảm khoảng 25 lần, từ 147–162 ms xuống khoảng 6 ms. CPU PostgreSQL giảm 6,5–8,7%.
- Enroll apiMs tăng 45–57%, trong khi Enroll dbMs giữ ở 26–29 ms. Phần tăng nằm ngoài các câu truy vấn được đo. Số kết nối DB đạt đỉnh 20–21 ở mọi lượt, tức pool 20 kết nối gần như luôn đầy.
- Ở cả hai cấu hình, khoảng 65% phiên DB đang chạy là phiên chờ khóa. Tuy vậy, Enroll dbMs chỉ chiếm 8–13% Enroll apiMs.
- VU đọc xong nhanh hơn nên req/s tăng 6,6% ở 1000 VU và 15,1% ở 3000 VU. Nhiều lượt đăng ký hơn cùng chen vào đường ghi.

## Đánh đổi

- Số chỗ và đợt đăng ký ở hai endpoint đọc có thể bị cũ tối đa 1 giây, tuy nhiên quyết định đăng ký và hủy không bị ảnh hưởng.
- Danh sách "còn chỗ" cũ đưa thêm VU vào lớp đã đầy. Số phản hồi 409 tăng từ 35 lên 82 ở 1000 VU và từ 3330 lên 4158 ở 3000 VU. Tỷ lệ 201 giảm 0,2 điểm ở 1000 VU và 1,1 điểm ở 3000 VU.
- Bộ nhớ: tối đa 1000 mục, mỗi mục giữ tối đa 101 dòng.
- Kịch bản này là trường hợp thuận lợi nhất cho cache, vì mọi VU gửi cùng một truy vấn.

## Quyết định

Tiêu chí giữ thay đổi: request/s, Enroll-201/s hoặc p95 tốt hơn vượt sai lệch ở ít nhất một mức tải, và không chỉ số nào kém hơn vượt sai lệch.

- Ở 3000 VU, request/s tăng 15,1%, vượt sai lệch.
- Ở cả hai mức, không chỉ số nào kém hơn vượt sai lệch.
- Enroll-201/s tăng 6,3% ở 1000 VU và 10,2% ở 3000 VU.

**Đề xuất giữ C với mặc định `READ_CACHE_TTL_MS=1000`**
