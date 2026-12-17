# Báo cáo pha 2: cải tiến thuộc tính chất lượng

Bài toán và phạm vi của pha 2 nằm trong [phase-2-scope.md](phase-2-scope.md), kết quả thử tải pha 1 nằm trong [load-test-report.md](load-test-report.md). Mọi số liệu dưới đây đo trên máy Kaggle 4 vCPU bằng notebook [loadtest_kaggle_phase2.ipynb](../load/notebooks/loadtest_kaggle_phase2.ipynb). Phụ lục A liệt kê từng lượt đo và gói kết quả. Phân tích kiến trúc và các design pattern áp dụng nằm trong [architecture-analysis.md](architecture-analysis.md).

## 1. Tóm tắt

Pha 2 đặt mục tiêu 10.000 người dùng cùng lúc, gấp 10 lần mức cao nhất đã đo ở pha 1. Nhóm đo lại bản pha 1 bằng kịch bản tải mới để làm mốc, tìm điểm nghẽn, thử từng cải tiến, rồi so bản cuối với bản pha 1 trong hai session Kaggle độc lập.

Kết quả chính:

- Bảy bất biến trong cơ sở dữ liệu đều PASS ở cả 356 lượt đo của pha 2, kể cả ở 10.000 VU. Có một lần gửi lại nhận phản hồi không khớp, chưa xác minh được nguyên nhân (mục 7).
- Ở 10.000 VU, k6 không còn ghi nhận request lỗi hay mất phản hồi ở bản cuối trong giai đoạn đăng ký. Bản pha 1 có 2,9–3,6% request bị lỗi. Kết quả này lặp lại ở cả hai session (mục 6.2).
- Ở mức đó hệ thống vẫn quá tải. Chỉ khoảng 66–67% VU có ít nhất một lượt đăng ký thành công trước khi hết giờ, bản pha 1 là 61–65%.
- Ở 3.000 VU, bản cuối nhanh hơn bản pha 1 trong cả sáu cặp lượt chạy. Ở hai session, req/s cao hơn 7,6% và 12,4%, p95 thấp hơn 16,3% và 18,9%. Nhưng trong từng session, mức chênh này vẫn nhỏ so với độ dao động giữa các lần chạy, nên nhóm chưa dám nói chắc bản cuối nhanh hơn (mục 6.3).
- Điểm kém đi rõ nhất là tỷ lệ 201: ở 3.000 VU, nó giảm từ khoảng 86% xuống 82–83% ở cả hai session. Nhóm nghĩ là do cache, vì danh sách lớp có thể cũ tới 1 giây (mục 6.4).
- Mức tải đạt ngưỡng không tăng. Cả hai bản đều dừng ở 1.000 VU. Ở 3.000 VU, p95 của bản cuối là 3,2–3,3 giây, còn ngưỡng là 3 giây (mục 6.5). Điểm nghẽn rõ nhất là CPU, vì máy 4 vCPU phải chạy cả backend, PostgreSQL và k6.

| Cải tiến | Kết quả đo chính | Quyết định |
| --- | --- | --- |
| A. Nâng giới hạn kết nối Tomcat (5.1) | 10.000 VU: request không có phản hồi từ 3.660 xuống 0, enroll-201/s giảm 15,5% | Giữ |
| B. Admission control (5.2) | 3.000 VU: giới hạn cả ba nhóm làm p95 giảm hơn 80% nhưng enroll-201/s không tăng (giảm vượt sai lệch ở hầu hết các cỡ, kể cả 64 và 96 suất), còn chỉ giới hạn đăng nhập ở mức 3 thì 17% VU không lấy được token khi đăng nhập dồn trong 30 giây. 10.000 VU: cỡ tốt nhất (`3/96/32`) tăng enroll-201/s 44% và 66% trong hai lần đo | Giữ code, tắt mặc định |
| C. Cache đọc 1 giây (5.3) | 3.000 VU: req/s tăng 15,1% | Giữ |
| D. Trả 503 khi hết kết nối pool (5.4) | Lỗi hiếm gặp, nay luôn trả 503 nên client biết là có thể gửi lại | Giữ |
| E. Rút ngắn giao dịch đăng ký (5.5) | 3.000 VU: enroll-201/s tăng 16,0% | Giữ |
| Cỡ pool, số luồng, thời gian chờ (5.6) | Không giá trị nào tốt hơn mặc định | Không đổi |

Mục 6.7 đối chiếu các kết quả này với mục tiêu nhóm đặt ra cho pha 2.

## 2. Phương pháp đo

### 2.1. Môi trường

Backend, PostgreSQL và k6 chạy chung một máy Kaggle có 4 vCPU và 31,3 GB RAM, gọi nhau qua `127.0.0.1`. Cách này giữ phần cứng cố định như đề bài yêu cầu. Đổi lại, số đo không có độ trễ mạng và k6 giành CPU với backend. Phần mềm gồm OpenJDK 21.0.12, PostgreSQL 16 và k6 0.54.0. File `env.json` trong mỗi gói kết quả ghi phiên bản, commit và cấu hình của lượt đo đó.

Bộ giới hạn tần suất của pha 1 (`RATE_LIMIT_*`) được nâng lên rất cao ở mọi lượt, vì nó đếm theo IP mà mọi request của k6 đều đến từ một địa chỉ.

### 2.2. So sánh trong cùng một session

Mỗi phép so sánh có một mốc và một hoặc nhiều biến thể, chỉ khác nhau ở commit hoặc biến môi trường. Notebook build jar cho từng commit rồi chạy xen kẽ chúng trong cùng một session Kaggle. Lần lặp lẻ chạy mốc trước, lần lặp chẵn đảo lại thứ tự, để việc máy nhanh chậm theo thời gian không có lợi cho riêng bên nào.

Trước mỗi lượt, backend được khởi động lại, dữ liệu đăng ký bị xóa và PostgreSQL chạy `VACUUM ANALYZE` cùng `CHECKPOINT`. Sau đó có 20 giây warm-up với 50 VU, rồi dữ liệu bị xóa lần nữa. Kịch bản k6, schema và dữ liệu mẫu giống nhau cho mọi biến thể trong một session.

Nhóm không so số của hai session khác nhau. Ngày 08/12, cùng một commit được đo ở 3.000 VU trong hai session liên tiếp, mỗi session một lượt, và p95 là 5.166 ms rồi 2.788 ms.

### 2.3. Hình dạng tải

Mỗi VU (người dùng ảo) là một sinh viên có tài khoản riêng và chỉ đăng nhập một lần. Các lượt đăng nhập được rải đều ở tốc độ 12 lượt/giây, nên cửa sổ đăng nhập dài 84 giây ở 1.000 VU và 834 giây ở 10.000 VU. Tốc độ này bằng khoảng một nửa khả năng đăng nhập của máy (mục 4.2).

Khi cửa sổ đăng nhập đóng, mọi VU cùng bước vào giai đoạn đăng ký, dưới đây gọi là rush. Mỗi VU lặp lại các bước: xem đợt đăng ký, xem các lớp còn chỗ, đăng ký một lớp, chờ 1 giây, hủy lớp đó, chờ thêm 1 giây. Rush giữ tải 60 giây rồi giảm dần trong 30 giây. Khoảng 10% lượt đăng ký được gửi lại với cùng `Idempotency-Key` để kiểm tra rằng server trả lại đúng phản hồi cũ.

Các mức tải là 100, 300, 1.000, 3.000 và 10.000 VU, mỗi mức chạy ba lần.

### 2.4. Chỉ số

| Chỉ số | Ý nghĩa |
| --- | --- |
| p95, p99 | Thời gian phản hồi của các request trong rush |
| req/s | Số request trong rush chia cho thời lượng rush |
| Enroll-201/s | Số lượt đăng ký thành công mỗi giây trong rush |
| Thời gian tới 201 | Từ lúc VU gửi đăng ký đến lúc nhận 201, tính cả các lần thử lại |
| Thời gian tới token | Từ lúc VU gửi đăng nhập đến lúc nhận token, tính cả các lần thử lại |
| Tỷ lệ 201 | 201 / (201 + 409 + 422), đếm trong cơ sở dữ liệu |
| VU có 201 | Tỷ lệ VU có ít nhất một lượt đăng ký thành công khi lượt đo kết thúc |
| Lỗi | Tỷ lệ request trong rush không có phản hồi hoặc nhận mã lỗi. Các mã 409, 422 và 429 là câu trả lời hợp lệ nên không tính |
| CPU theo tiến trình | Trung bình trong rush. 100% là một nhân, cả máy có 400% |
| Chờ khóa | Số phiên PostgreSQL đang chờ khóa, lấy mẫu mỗi giây |
| `apiMs`, `dbMs` | Thời gian server xử lý một request, và phần nằm trong các câu truy vấn. Đọc từ log ứng dụng |

Nhóm luôn đọc p95 cùng với enroll-201/s và thời gian tới 201. Khi server từ chối nhiều request, p95 của các request còn lại tự giảm, dù sinh viên không đăng ký được nhanh hơn.

Thời gian tới 201 chỉ tính các lượt đăng ký thành công: VU chưa đăng ký được lần nào thì không được tính, VU thành công nhiều lần thì được tính nhiều lần. Nếu p95 là 15 giây thì đó là 95% số lượt thành công, không phải 95% sinh viên. Muốn biết bao nhiêu người đăng ký được thì xem tỷ lệ VU có 201.

### 2.5. Khi nào một thay đổi được công nhận

Mỗi con số là trung vị của ba lần chạy, trong ngoặc là giá trị nhỏ nhất và lớn nhất. Một thay đổi vượt sai lệch khi có đủ hai điều kiện: hiệu của hai trung vị lớn hơn khoảng dao động rộng nhất của hai bên, và hai khoảng dao động không chồng lên nhau. Các trường hợp khác ghi là trong sai lệch: hai bản có thể vẫn khác nhau, nhưng ba lần chạy chưa đủ để thấy. Với lượt đo cuối, một kết luận phải vượt sai lệch ở cả hai session. Quy tắc này do nhóm tự đặt để lọc bớt nhiễu, không phải kiểm định thống kê. Điểm yếu của nó là chỉ cần một lượt chạy bất thường thì khoảng dao động đã rộng ra nhiều.

Tiêu chí giữ một cải tiến: req/s, enroll-201/s hoặc p95 tốt hơn vượt sai lệch ở ít nhất một mức tải, và không chỉ số nào kém hơn vượt sai lệch. Các chỉ số được xét là req/s, enroll-201/s, p95, p99, thời gian tới 201, thời gian tới token, lỗi và request không có phản hồi. Tỷ lệ 201, CPU và tỷ lệ 429 chỉ để tham khảo. Tiêu chí này dùng cho lượt đo riêng của từng cải tiến, không dùng để chấm bản cuối. Có hai ngoại lệ. Giới hạn kết nối Tomcat nhằm giảm lỗi nên được xét theo tỷ lệ lỗi (mục 5.1). Admission control làm p95 giảm chỉ bằng cách từ chối bớt, nên được xét theo enroll-201/s, thời gian tới 201 và số VU lấy được token (mục 5.2).

Một lượt chạy chỉ được tính khi bảy bất biến trong [invariants.sql](../docker/verify/invariants.sql) đều PASS và k6 không phải là giới hạn (mục 4.1).

Ngưỡng đạt theo quyết định D6, xét trên trung vị: p95 dưới 3 giây, p99 dưới 5 giây, lỗi dưới 1%, thời gian tới 201 p95 dưới 5 giây và thời gian tới token p95 dưới 2 giây. Ngoài ra `replay_mismatch` (số lần gửi lại nhận phản hồi khác lần đầu) phải bằng 0 và bảy bất biến phải PASS. D6 quy định giữ tải 60 giây.

### 2.6. Độ nhiễu của phép đo

Ngày 29/11, nhóm đo hai bản giống hệt nhau, cùng commit `11bbb13` và cùng cấu hình, để xem các lần chạy tự lệch nhau bao nhiêu.

| VU | Chỉ số | Bản 1 | Bản 2 | Chênh | Theo quy tắc 2.5 |
| ---: | --- | --- | --- | ---: | --- |
| 1.000 | req/s | 852,5 (815,2–889,8) | 790,7 (764,5–916,0) | −7,3% | trong sai lệch |
| 1.000 | Enroll-201/s | 207,6 (198,5–216,5) | 192,6 (186,1–223,1) | −7,2% | trong sai lệch |
| 1.000 | p95 (ms) | 1.358 (1.170–1.432) | 1.400 (1.211–1.450) | +3,1% | trong sai lệch |
| 3.000 | req/s | 882,9 (821,2–970,2) | 973,3 (895,0–974,2) | +10,2% | trong sai lệch |
| 3.000 | Enroll-201/s | 194,1 (178,6–207,4) | 208,4 (193,2–209,8) | +7,4% | trong sai lệch |
| 3.000 | p95 (ms) | 4.777 (4.648–4.788) | 4.593 (4.474–4.620) | −3,9% | vượt sai lệch |

Hai bản giống hệt nhau vẫn lệch tới 10%. Riêng p95 ở 3.000 VU còn vượt sai lệch theo đúng quy tắc ở mục 2.5, dù chỉ chênh 3,9%. Vì vậy nhóm chạy lượt đo cuối ở hai session, và không kết luận từ một chỉ số đơn lẻ có mức chênh dưới khoảng 10%, trừ khi nó vượt sai lệch ở cả hai session đó.

## 3. Khác biệt so với cách đo ở pha 1

Kịch bản tải đã được viết lại, nên số liệu pha 2 không so được với số trong [load-test-report.md](load-test-report.md). Bản pha 1 vì vậy được đo lại bằng kịch bản mới (mục 4.3).

| Pha 1 | Pha 2 | Lý do |
| --- | --- | --- |
| Đăng nhập lại ở mỗi vòng lặp | Mỗi VU đăng nhập một lần | Cứ 5 request thì 1 là đăng nhập, trong khi sinh viên thật đăng nhập một lần và dùng token 60 phút |
| Trên 1.000 VU thì dùng chung tài khoản | Mỗi VU một tài khoản | Hai VU chung tài khoản phải chờ khóa của nhau |
| Tự đếm lỗi, bỏ sót request đọc và hủy | Dùng `http_req_failed` của k6 | Tỷ lệ lỗi của pha 1 không dùng được |
| Không gửi lại request | Gửi lại 10% lượt đăng ký | Cơ chế idempotency chưa từng được thử dưới tải |
| Hết chỗ thì mọi VU đăng ký lớp 1 | Hết chỗ thì chọn lớp ngẫu nhiên | Tránh dồn mọi VU vào một dòng dữ liệu |
| Đăng nhập lẫn với đăng ký | Đăng nhập xong mới tới rush | Tách chi phí băm mật khẩu khỏi số đo của rush |
| Mỗi mức chạy một lần | Ba lần, lấy trung vị | Ở pha 1, p95 của ba lần chạy 1.000 VU lệch nhau tới 50% |
| Đo một commit | Chạy xen kẽ nhiều bản trong một session | Mốc và bản cải tiến phải chạy trên cùng máy, cùng lúc |
| Không đo CPU của từng tiến trình | Đo CPU của Java, PostgreSQL, k6 và số phiên chờ khóa | Cần để tìm điểm nghẽn |

## 4. Mốc và điểm nghẽn

Nguồn: [gói kết quả ngày 24/11](../load/results/2026-11-24-stage1/). Bản được đo là commit `11bbb13`, commit cuối của pha 1, có tag `phase-1`. Dữ liệu mẫu gồm 10.000 sinh viên, 36 lớp và 2.332 chỗ.

### 4.1. k6 có phải là giới hạn không

Một lượt thử ở 10.000 VU cho thấy k6 dùng 0,64 nhân CPU và tối đa 4,4 GB RAM. Nhóm coi k6 là giới hạn khi nó dùng quá 1,5 nhân hoặc 20 GB RAM. Không lượt nào trong 356 lượt chạm hai mức này, cao nhất là 1,1 nhân và 4,9 GB.

Lượt thử cũng có 3.549 request không nhận được phản hồi. Đó là do giới hạn kết nối của Tomcat, được xử lý ở mục 5.1.

### 4.2. Đăng nhập và bcrypt

Một lượt đăng nhập khi máy rảnh mất 129 ms, gần như toàn bộ là băm bcrypt với cost 10. Khi 200 VU đăng nhập liên tục, máy đạt 24,9 lượt/giây và Java dùng 379% CPU, gần hết 4 nhân. Nếu chỉ tính thời gian băm, 4 nhân làm được tối đa khoảng 31 lượt/giây.

Để kiểm chứng, nhóm tạm hạ cost xuống 4 trong cơ sở dữ liệu của session đó. Tốc độ tăng lên 194,5 lượt/giây, gấp 7,8 lần. Vậy tốc độ đăng nhập bị giới hạn bởi bcrypt.

Nhóm giữ cost 10 để không làm yếu mật khẩu, và rải đăng nhập ở 12 lượt/giây. Nhờ vậy chi phí băm không lẫn vào số đo của rush. Thời gian tới token p95 chỉ 133–139 ms ở mọi mức tải.

### 4.3. Kết quả của bản pha 1

| VU | req/s | p95 (ms) | p99 (ms) | Lỗi (%) | Tới 201 p95 (ms) | Enroll-201/s | Tỷ lệ 201 (%) | Đạt D6 |
| ---: | --- | --- | --- | --- | --- | --- | --- | --- |
| 100 | 167,6 (166,9–167,8) | 23 (20–23) | 97 (92–106) | 0,0 (0,0–0,0) | 55 (40–58) | 40,9 (40,7–40,9) | 100,0 (100,0–100,0) | Đạt |
| 300 | 493,0 (492,3–496,3) | 59 (52–68) | 214 (202–224) | 0,0 (0,0–0,0) | 110 (91–116) | 120,2 (120,1–120,9) | 100,0 (100,0–100,0) | Đạt |
| 1.000 | 951,4 (919,1–1.041,8) | 1.117 (963–1.128) | 1.682 (1.560–1.696) | 0,0 (0,0–0,0) | 1.246 (1.118–1.302) | 231,6 (223,9–253,7) | 99,8 (99,7–99,9) | Đạt |
| 3.000 | 1.102,0 (1.010,6–1.117,2) | 3.794 (3.640–3.903) | 4.592 (4.457–4.770) | 0,0 (0,0–0,0) | 3.923 (3.750–3.995) | 244,5 (221,7–246,2) | 87,7 (87,2–88,3) | Không (p95) |
| 10.000 | 1.303,7 (1.161,2–1.311,2) | 12.021 (11.772–13.553) | 15.770 (15.527–16.846) | 2,9 (2,3–3,4) | 18.150 (14.582–19.783) | 126,5 (102,5–130,3) | 34,7 (31,9–35,8) | Không (p95, p99, lỗi, tới 201) |

Bản pha 1 đạt mọi ngưỡng đến 1.000 VU. Ở 3.000 VU, p95 là 3,8 giây, vượt ngưỡng 3 giây. Ở 10.000 VU, p95, p99, tỷ lệ lỗi và thời gian tới 201 đều trượt. Số lượt đăng ký thành công mỗi giây cũng chỉ còn khoảng một nửa so với 3.000 VU. Tỷ lệ 201 giảm khi số VU tăng vì dữ liệu mẫu chỉ có 2.332 chỗ.

### 4.4. Nguyên nhân lỗi 5xx

Ở pha 1, lượt 1.000 VU có một lỗi 500 và ba lỗi 503 chưa rõ nguyên nhân. Nhóm đoán rằng cả 20 kết nối trong pool đều bận và request chờ quá 5 giây. Log của pha 2 xác nhận điều này:

- Hết thời gian chờ lúc mở giao dịch thì Spring ném `CannotCreateTransactionException`. Code pha 1 trả 500.
- Hết thời gian chờ ở một truy vấn thường thì Spring ném `CannotGetJdbcConnectionException`. Code pha 1 trả 503.

Bảng dưới liệt kê mọi lỗi 5xx tìm thấy trong các gói kết quả, cộng cả ba lần chạy.

| Ngày đo | Bản được đo | VU | Số lỗi | Tổng request | Mã trả về |
| --- | --- | ---: | ---: | ---: | --- |
| 24/11 | `phase-1` | 10.000 | 1 | 354.207 | 503 |
| 24/11 | `phase-1`, giới hạn kết nối mới | 10.000 | 1 | 348.228 | 500 |
| 25/11 | Admission control tắt | 10.000 | 1 | 291.070 | 500 |
| 26/11 | Admission control tắt | 10.000 | 2 | 303.075 | 500 và 503 |
| 29/11 | `main`, tắt cache | 10.000 | 1 | 306.228 | 500 |
| 29/11 | `main`, 400 luồng Tomcat | 1.000, 3.000 | 7 | 591.565 | 500 và 503 |
| 29/11 | `main`, chờ kết nối tối đa 2 giây | 1.000, 3.000 | 85 | 611.773 | 500 và 503 |
| 03/12 | `phase-1` | 10.000 | 15 | 233.586 | 500 |
| 03/12 | `main`, bật cache | 1.000, 3.000, 10.000 | 8 | 751.014 | 500 |
| 07/12 | Giao dịch đăng ký rút ngắn | 3.000 | 1 | 321.122 | 503 |
| 08/12 | Đăng nhập chồng lên đăng ký | 3.000 | 3 | 3.612.621 | 503 |
| 08/12 | `main`, lượt profile | 3.000 | 1 | 75.642 | 503 |
| 10/12, session 1 | `phase-1` | 10.000 | 2 | 315.485 | 500 |
| 10/12, session 2 | `phase-1` | 10.000 | 7 | 315.879 | 500 |

Với thời gian chờ mặc định 5 giây và 200 luồng, lỗi này hiếm: nhiều nhất là 15 lỗi trên khoảng 234.000 request, ngày 03/12, khi máy chậm hơn hẳn các session khác. Khi nhóm thử hạ thời gian chờ xuống 2 giây (mục 5.6), số lỗi lên 85. Từ ngày 07/12, code trả 503 cho cả hai trường hợp để client biết là có thể gửi lại (mục 5.4). Lỗi ngày 07/12 và bốn lỗi ngày 08/12 trong bảng thuộc loại này. Dòng đăng nhập chồng lên đăng ký chỉ tính request của hai cấu hình có lỗi, không phải của cả bốn cấu hình đã đo.

Lỗi thường gặp ở 10.000 VU không phải 5xx mà là request không nhận được phản hồi. Bản pha 1 có khoảng 2.100–3.700 request như vậy trong mỗi lượt chạy, do số kết nối vượt giới hạn của Tomcat (mục 5.1).

### 4.5. Điểm nghẽn của rush

Mỗi ô là trung vị của ba lần chạy. Với cột CPU máy, 100% là cả bốn nhân. Với từng tiến trình, 100% là một nhân. `apiMs` và `dbMs` tính bằng ms cho mỗi request.

| VU | CPU máy (%) | Java (%) | PostgreSQL (%) | k6 (%) | Request đang xử lý | Phiên DB đang chạy | Phiên chờ khóa | Đăng ký `apiMs` | Đăng ký `dbMs` | GET `apiMs` | GET `dbMs` |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 100 | 22,5 | 52,0 | 17,7 | 13,5 | 1 | 0,4 | 0,0 | 12,8 | 5,6 | 1,6 | 0,9 |
| 300 | 50,4 | 102,7 | 51,6 | 34,2 | 8 | 1,9 | 0,6 | 24,5 | 9,9 | 5,5 | 4,8 |
| 1.000 | 86,1 | 160,9 | 116,4 | 52,2 | 361 | 8,8 | 5,7 | 189,0 | 25,0 | 132,8 | 131,6 |
| 3.000 | 91,8 | 169,5 | 128,9 | 55,7 | 1.995 | 9,1 | 5,9 | 197,2 | 24,0 | 142,3 | 140,5 |
| 10.000 | 94,2 | 171,8 | 129,1 | 62,3 | 6.657 | 6,3 | 2,8 | 216,8 | 19,6 | 94,5 | 92,6 |

CPU là điểm nghẽn rõ nhất. Từ 1.000 lên 3.000 VU, req/s chỉ tăng 16% trong khi p95 tăng hơn ba lần. Từ 1.000 VU trở lên, máy bận 86–94%: Java dùng 1,6–1,7 nhân, PostgreSQL 1,2–1,3 nhân, k6 0,5–0,6 nhân. Dữ liệu nằm gọn trong bộ nhớ của PostgreSQL nên không phải đọc đĩa.

Phần lớn thời gian của một request là chờ. Từ 1.000 VU, một lượt đăng ký mất 189–217 ms ở server nhưng chỉ 20–25 ms nằm trong các câu truy vấn. Với request đọc, `dbMs` gần bằng `apiMs` vì nó tính cả thời gian chờ lấy kết nối từ pool. Trong lúc đó PostgreSQL chỉ có khoảng 9 phiên đang chạy trên 20 kết nối. Nhóm suy ra rằng các kết nối còn lại bị giữ bởi những luồng Java đã mở giao dịch nhưng đang đợi CPU. Theo nhóm, request phải xếp hàng ở pool là do thiếu CPU. Nhóm suy ra điều này từ bảng trên, chưa đo trực tiếp.

Trong khoảng 9 phiên đang chạy đó, gần 6 phiên đang chờ khóa dòng của tài khoản hoặc lớp. Mọi VU cùng tranh 36 lớp nên nhiều giao dịch phải đợi nhau trên cùng một dòng. Chờ khóa và chờ kết nối cũng làm request chậm đi, nhưng nhóm chưa tách được mỗi thứ chiếm bao nhiêu.

Từ đó nhóm chọn bốn hướng để thử ở mục 5: bớt số lần đọc vào cơ sở dữ liệu (5.3), giữ khóa lớp ngắn hơn (5.5), giới hạn số request xử lý cùng lúc (5.2) và đổi cỡ pool (5.6).

## 5. Các cải tiến

Mỗi mục nêu điểm nghẽn, thay đổi, số đo trước và sau trong cùng một session, đánh đổi và quyết định.

### 5.1. Nâng giới hạn kết nối Tomcat

Với cấu hình mặc định của Spring Boot, Tomcat giữ tối đa 8.192 kết nối và cho thêm 100 kết nối xếp hàng. Ở 10.000 VU, phần vượt quá bị từ chối hoặc chờ đến khi timeout mà ứng dụng không hề biết.

Nhóm nâng `max-connections` lên 20.000 và `accept-count` lên 1.000. Hai giá trị này là cấu hình nên đo được ngay trên code pha 1. Bảng dưới lấy từ [gói kết quả ngày 24/11](../load/results/2026-11-24-A/), ở 10.000 VU.

| Chỉ số | `phase-1` | `phase-1`, giới hạn mới | Thay đổi | Kết luận |
| --- | --- | --- | ---: | --- |
| Lỗi (%) | 3,1 (3,0–3,4) | 0,0 (0,0–0,0) | −100,0% | tốt hơn |
| Request không có phản hồi | 3.660 (3.552–3.742) | 0 (0–0) | −100,0% | tốt hơn |
| p95 (ms) | 11.709 (10.491–13.278) | 16.215 (13.174–16.336) | +38,5% | trong sai lệch |
| p99 (ms) | 14.741 (12.685–15.622) | 18.307 (15.810–19.245) | +24,2% | kém hơn |
| Tới 201 p95 (ms) | 16.462 (15.896–22.192) | 17.710 (15.343–18.137) | +7,6% | trong sai lệch |
| Enroll-201/s | 119,2 (116,2–121,7) | 100,8 (95,7–112,0) | −15,5% | kém hơn |
| req/s | 1.248,8 (1.157,0–1.272,9) | 1.211,5 (1.173,5–1.303,6) | −3,0% | trong sai lệch |

Nhóm đo lại ngày 29/11, so bản pha 1 với bản `main` lúc đó, khi cache và admission control đều tắt. Lỗi cũng về 0, từ 2,6%. Enroll-201/s giảm từ 103,5 xuống 85,3, trong sai lệch.

Cải tiến này không làm máy nhanh hơn. Khoảng 3.600 request mỗi lượt trước đây bị rớt thì nay được vào xếp hàng, nên hàng đợi dài ra: p99 tăng 24,2% và enroll-201/s giảm 15,5%.

Nhóm giữ thay đổi này và đặt làm mặc định trong `application.yml`. Khi kết nối bị cắt, client không biết request của mình đã được xử lý hay chưa, nên nhóm chấp nhận phản hồi chậm hơn để không còn trường hợp này. Ở lượt đo cuối, khi có thêm cache và giao dịch ngắn hơn, enroll-201/s ở 10.000 VU chênh +17,0% và −1,2% so với bản pha 1, đều trong sai lệch (mục 6.2).

### 5.2. Admission control

#### 5.2.1. Mục tiêu và thiết kế

Ban đầu mọi request dùng chung 200 luồng Tomcat. Khi tải tăng mạnh, ba loại request cùng tranh 4 vCPU và 20 kết nối cơ sở dữ liệu: đăng nhập (băm bcrypt tốn khoảng 90–130 ms CPU mỗi lượt), đăng ký hoặc hủy, và xem lớp. Hàng đợi dài ra và mọi request cùng chậm đi.

Nhóm thêm `AdmissionController`, được gọi trong `ApiSecurityFilter` ngay sau bộ giới hạn theo IP, trước khi kiểm tra JWT và trước mọi truy vấn. Các request tới `/api/v1/` được chia thành ba nhóm, mỗi nhóm có một `Semaphore` riêng:

- Nhóm đăng nhập: `POST /auth/login`.
- Nhóm ghi: `POST /enrollments` và `DELETE /enrollments/{enrollmentId}`.
- Nhóm đọc: mọi request `GET` dưới `/api/v1/`, trừ `/api/v1/health`.

`/api/v1/health` và hai thao tác quản trị `PUT /admin/sections/{sectionId}`, `PUT /admin/registration` không bị giới hạn, để vẫn theo dõi và xử lý sự cố được khi hệ thống bận.

Khi một nhóm hết suất, server trả ngay 429 (`RATE_LIMITED`) kèm `Retry-After`: 3 giây với đăng nhập, 1 giây với hai nhóm còn lại. Nhóm không cho request xếp hàng chờ suất, vì request đang chờ vẫn giữ một luồng Tomcat và có thể làm hai nhóm kia hết luồng. Ba giới hạn được đặt qua biến môi trường `ADMIT_LOGIN`, `ADMIT_WRITE` và `ADMIT_READ`, giá trị 0 là tắt.

#### 5.2.2. Giới hạn cả ba nhóm ở tải đăng ký

Mỗi cấu hình chạy ba lần ở 3.000 và 10.000 VU, với môi trường, dữ liệu mẫu và quy tắc so sánh như ở mục 2 và mục 4. Tên cấu hình ghi theo thứ tự đăng nhập / ghi / đọc, ví dụ `3/48/32`.

Ba session ngày 25/11 (`2/16/32`, `3/24/32`, `4/32/64`), 26/11 (`3/32/32`, `3/40/32`, `3/48/32`, `3/48/48`) và 27/11 (`3/64/32`, `3/96/32`) đều chạy trên commit `7492507`, trước khi nâng giới hạn kết nối Tomcat. Vì vậy ở 10.000 VU, mọi cấu hình đều có 2.774–3.556 request không có phản hồi và tỷ lệ lỗi 1,2–3,2%. Bảng dưới gồm mốc không giới hạn và cấu hình tiêu biểu của từng session.

| Session và cấu hình | VU | req/s | p95 (ms) | Enroll-201/s | Tới 201 p95 (ms) | Bị 429 (%) | Lỗi (%) | Bất biến |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 25/11 · Không giới hạn | 3.000 | 875,7 (848,7–885,1) | 5.103 (4.596–5.286) | 189,1 (178,5–191,5) | 5.242 (4.606–5.315) | 0,0 | 0,0 | PASS |
| 25/11 · `3/24/32` | 3.000 | 1.934,6 (1.824,2–2.027,8) | 986 (776–1.378) | 109,6 (108,6–111,7) | 8.674 (8.569–9.472) | 55,6 | 0,0 | PASS |
| 26/11 · Không giới hạn | 3.000 | 876,3 (860,6–1.020,5) | 4.826 (4.277–4.840) | 193,4 (182,4–224,6) | 4.714 (4.714–5.269) | 0,0 | 0,0 | PASS |
| 26/11 · `3/48/32` | 3.000 | 1.925,4 (1.894,9–1.970,0) | 828 (684–846) | 160,1 (149,3–166,0) | 7.239 (7.090–7.422) | 62,3 | 0,0 | PASS |
| 27/11 · Không giới hạn | 3.000 | 897,0 (838,7–902,9) | 4.803 (4.682–4.930) | 191,2 (176,6–196,2) | 4.884 (4.844–4.950) | 0,0 | 0,0 | PASS |
| 27/11 · `3/96/32` | 3.000 | 1.884,1 (1.648,8–1.945,1) | 936 (743–1.445) | 176,4 (144,2–188,3) | 4.942 (3.921–6.870) | 65,7 | 0,0 | PASS |
| 26/11 · Không giới hạn | 10.000 | 1.028,1 (997,1–1.127,4) | 14.724 (13.543–15.218) | 92,9 (89,6–101,5) | 18.832 (15.998–19.561) | 0,0 | 3,2 | PASS |
| 26/11 · `3/48/32` | 10.000 | 2.424,0 (2.281,6–2.518,9) | 2.953 (2.946–3.508) | 119,5 (112,7–119,7) | 18.463 (17.031–20.290) | 68,5 | 1,5 | PASS |
| 27/11 · Không giới hạn | 10.000 | 1.128,8 (1.096,7–1.182,3) | 12.626 (11.509–14.419) | 106,1 (104,9–109,1) | 20.074 (16.854–21.268) | 0,0 | 3,0 | PASS |
| 27/11 · `3/96/32` | 10.000 | 2.638,6 (2.452,3–2.684,2) | 2.710 (2.665–3.366) | 152,9 (147,6–160,4) | 16.345 (14.683–16.783) | 74,3 | 1,2 | PASS |

Ở 3.000 VU, giới hạn cả ba nhóm làm p95 giảm 80–85%, vượt sai lệch, và req/s tăng hơn gấp đôi. Phần lớn req/s tăng thêm là phản hồi 429, chiếm 55,6–65,7% tổng request. Số đăng ký thành công thì không tăng:

- Ngày 25/11, enroll-201/s giảm 42,0–57,4%, vượt sai lệch.
- Ngày 26/11, `3/48/32` làm enroll-201/s giảm 17,2%, trong sai lệch. Thời gian tới 201 p95 tăng từ 4.714 lên 7.239 ms (+53,6%, vượt sai lệch), vì client bị từ chối nhiều lần và phải đợi `Retry-After` trước khi gửi lại.
- Ngày 27/11, `3/64/32` làm enroll-201/s giảm 10,8% và thời gian tới 201 p95 tăng 30,7%, đều vượt sai lệch. `3/96/32` đưa hai chỉ số này về trong sai lệch (−7,8% và +1,2%), nhưng không tốt hơn mốc.

Ở 10.000 VU, nới nhóm ghi làm enroll-201/s tăng vượt sai lệch: +28,6% với `3/48/32`, +27,2% với `3/64/32` và +44,2% với `3/96/32`. p95 giảm 73,8–79,9%. Nhóm đọc vẫn bị giữ ở 32 suất, nên phần lớn 429 rơi vào request đọc và nhường chỗ cho đường ghi. Thời gian tới 201 p95 không cải thiện vượt sai lệch ở cấu hình nào.

Phụ lục C ghi kết quả của mọi cấu hình đã thử. Lượt `4/32/64` ở 10.000 VU có một lần `replay_mismatch`, được bàn ở mục 7.

Ngày 02/12, nhóm đo lại mức 64 và 96 sau khi đã nâng giới hạn kết nối Tomcat. Ở 3.000 VU, enroll-201/s giảm từ 173,7 xuống 157,1 với `3/64/32` (−9,6%) và 163,6 với `3/96/32` (−5,8%), cả hai vượt sai lệch. Ở 10.000 VU, `3/96/32` tăng enroll-201/s từ 80,7 lên 134,2 (+66,4%, vượt sai lệch) nhưng thời gian tới 201 p95 vẫn không cải thiện. Trong session 27/11, `3/96/32` vừa đủ đạt ngưỡng D6 ở 3.000 VU, với thời gian tới 201 p95 là 4.942 ms so với ngưỡng 5.000 ms. Lượt ngày 02/12 không đạt lại được, con số này là 5.601 ms.

#### 5.2.3. Đăng nhập riêng

Nhóm so cấu hình không giới hạn (B-off) với B-on, giới hạn đăng nhập, ghi và đọc ở mức 3, 48 và 32. Cả hai chạy trên commit `a82e8a4`.

Ở 500 VU, B-on giảm số lượt đăng nhập thành công từ 26,2 xuống 22,4 lượt/giây. Trong nhóm lấy được token, thời gian tới token p50 giảm từ 13,91 xuống 4,04 giây. p95 tăng từ 16,19 lên 17,36 giây, trong mức sai lệch giữa các lần chạy. Với B-on, 30,0% lượt đăng nhập bỏ cuộc sau sáu phản hồi 429. Các lượt bỏ cuộc nằm ngoài mẫu tính độ trễ tới token. Kết quả này chưa cho thấy cấu hình B-on cải thiện khả năng đăng nhập ở mức tải đã đo. [Kết quả B-login](../load/results/2026-12-01-B-login/tables.md)

#### 5.2.4. Đăng nhập chồng lên đăng ký

Ở 3.000 VU, nhóm rút cửa sổ đăng nhập xuống 30 giây để các lượt đăng nhập tiếp tục diễn ra trong giai đoạn đăng ký. Với B-off, p95 lên tới 60,6 giây, tức là nhiều request chờ đến khi k6 tự ngắt ở 60 giây. Tổng cộng 3.120 request không có phản hồi qua ba lần chạy B-off. B-on đưa p95 xuống 0,389 giây và không ghi nhận request không phản hồi. Ở cấu hình này, 61,1% request nhận 429. [Kết quả B-overlap](../load/results/2026-12-01-B-overlap/tables.md)

| Chỉ số | B-off | B-on |
| --- | ---: | ---: |
| Enroll-201/s | 21,5 | 132,1 |
| p95 thời gian tới 201 (s) | 5,96 | 3,59 |
| p95 (s) | 60,6 | 0,389 |
| VU lấy được token | 2.785/3.000 (92,8%) | 1.429/3.000 (47,6%) |
| Kiểm tra bất biến dữ liệu | PASS | PASS |

Với những VU đã đăng nhập được, B-on tốt hơn hẳn: enroll-201/s cao gấp sáu lần, thời gian tới 201 và p95 đều giảm. Nhưng 52,4% VU vẫn chưa có token khi lượt đo kết thúc. Enroll-201/s cao là do các VU đã có token đăng ký rồi hủy nhiều lần, trong khi số VU có token lại ít hơn B-off.

Lượt đo này chỉ giữ tải 60 giây, nên chưa cho biết những VU còn lại có lấy được token về sau hay không. Mục 5.2.5 đo lại với thời gian giữ tải dài hơn.

#### 5.2.5. Chỉ giới hạn nhóm đăng nhập

Lợi ích lớn nhất của admission control xuất hiện khi đăng nhập diễn ra cùng lúc với đăng ký, còn giới hạn nhóm ghi và đọc lại làm giảm số đăng ký thành công ở 3.000 VU. Vì vậy ngày 08/12 nhóm đo thêm hai session chỉ giới hạn đăng nhập ở mức 3 hoặc 2, nhóm ghi và đọc để bằng 0. Bản được đo là `main` (commit `d596c3c`), đã có giới hạn kết nối Tomcat mới, cache đọc và giao dịch đăng ký rút ngắn.

Session thứ nhất đo tải đăng ký với đăng nhập rải 12 lượt/giây, ở 3.000 và 10.000 VU ([dữ liệu chi tiết](../load/results/2026-12-08-X1-rush/tables.md)):

| Cấu hình | VU | req/s | p95 (ms) | Enroll-201/s | Tới 201 p95 (ms) | VU có token (%) | Bị 429 (%) | Lỗi (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Không giới hạn | 3.000 | 973,4 (853,1–1.015,8) | 4.243 (3.942–4.874) | 209,0 (181,8–211,7) | 4.564 (3.870–5.203) | 100,0 | 0,0 | 0,0 |
| `ADMIT_LOGIN=3` | 3.000 | 1.035,8 (1.027,6–1.053,9) | 3.819 (3.623–3.879) | 221,0 (214,4–221,2) | 3.820 (3.706–4.209) | 100,0 | 0,0 | 0,0 |
| `ADMIT_LOGIN=2` | 3.000 | 964,5 (882,3–1.026,3) | 4.101 (4.044–4.633) | 207,4 (187,4–216,2) | 4.505 (4.335–4.817) | 100,0 | 0,1 | 0,0 |
| Không giới hạn | 10.000 | 1.178,7 (1.171,2–1.238,1) | 14.726 (13.899–14.931) | 90,9 (89,4–101,6) | 16.578 (15.808–16.978) | 100,0 | 0,0 | 0,0 |
| `ADMIT_LOGIN=3` | 10.000 | 1.168,3 (1.001,6–1.278,5) | 15.729 (12.448–16.995) | 87,4 (76,4–102,2) | 17.238 (14.165–18.897) | 100,0 | 0,0 | 0,0 |
| `ADMIT_LOGIN=2` | 10.000 | 1.118,7 (1.036,8–1.202,4) | 16.539 (15.597–16.600) | 91,4 (79,5–99,9) | 18.576 (17.879–18.844) | 100,0 | 0,0–0,3 | 0,0 |

Cả 18 lượt đều không có lỗi, không mất phản hồi và có `replay_mismatch` bằng 0. Với 12 lượt đăng nhập mỗi giây, mỗi lượt khoảng 98 ms, trung bình chỉ có khoảng 1,2 lượt đăng nhập cùng lúc. Vì vậy mức 3 gần như không bị chạm tới (0 lượt từ chối ở 3.000 VU, 1–5 lượt ở 10.000 VU) và không làm chỉ số nào kém đi vượt sai lệch. Mức 2 làm thời gian tới 201 p95 tăng 12,0% và p95 tăng 12,3% ở 10.000 VU, cả hai vượt sai lệch, nên bị loại.

Session thứ hai đo đăng nhập chồng lên đăng ký ở 3.000 VU. Cửa sổ đăng nhập rút xuống 30 giây và thời gian giữ tải kéo lên 450 giây, để xem mọi VU có kịp lấy token và đăng ký hay không. Session này có thêm một cấu hình không giới hạn gì ở server nhưng rải đăng nhập trong 250 giây, trên cùng commit và cùng máy ([dữ liệu chi tiết](../load/results/2026-12-08-X1-overlap/tables.md)).

| Cấu hình (3.000 VU, giữ tải 450 giây) | req/s | p95 (ms) | p99 (ms) | Enroll-201/s | Tới 201 p95 (ms) | VU có token (%) | VU tới 201 p95 (s) | Không phản hồi | Bị 429 (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Không giới hạn (chồng tải 30 giây) | 1.158,5 (1.150,0–1.163,8) | 2.699 (2.686–2.734) | 6.273 (6.191–6.379) | 245,8 (244,6–246,6) | 2.798 (2.763–2.799) | 100,0 | 127,3 | 366 (223–770) | 0,0 |
| `ADMIT_LOGIN=3` (chồng tải 30 giây) | 1.128,1 (1.094,0–1.147,8) | 1.664 (1.643–1.702) | 2.223 (2.192–2.228) | 268,8 (261,2–273,5) | 1.876 (1.850–1.893) | 83,0 (80,4–84,7) | Chưa đạt 95% | 0 | 26,7 |
| `ADMIT_LOGIN=2` (chồng tải 30 giây) | 1.095,4 (1.094,8–1.121,2) | 1.248 (1.245–1.261) | 1.788 (1.768–1.812) | 264,9 (264,4–271,3) | 1.477 (1.464–1.489) | 64,2 (63,6–66,1) | Chưa đạt 95% | 0 | 33,0 |
| Không giới hạn, rải đăng nhập 250 giây | 1.364,9 (1.351,8–1.377,3) | 2.501 (2.462–2.566) | 3.496 (3.489–3.552) | 290,4 (287,4–292,8) | 2.696 (2.659–2.748) | 100,0 | 276,4 | 0 | 0,0 |

Với mức 3, các VU đã có token chạy nhanh hơn mốc không giới hạn: enroll-201/s tăng 9,4%, p95 giảm 38,3%, p99 giảm 64,6% và thời gian tới 201 p95 giảm 33,0%, đều vượt sai lệch. Số request không có phản hồi giảm từ 366 xuống 0. Nhưng sau gần 9 phút, chỉ 83,0% VU lấy được token và 82,7% VU có lượt đăng ký đầu tiên. Với mức 2, chỉ 64,2% VU có token. Khi không giới hạn, cả 3.000 VU đều đăng nhập được, 95% trong đó trước giây 96,9, và 95% VU đăng ký được lần đầu trước giây 127,3.

Nguyên nhân là tranh chấp CPU. Các VU vào trước liên tục đăng ký rồi hủy, đẩy CPU cả máy lên 96–97%. Ba suất đăng nhập phải chia CPU với chúng, nên mỗi lượt đăng nhập chậm đi từ 91 ms lên khoảng 610 ms. Ba suất, mỗi lượt 0,61 giây, cho tối đa khoảng 4,9 lượt đăng nhập mỗi giây, tức khoảng 2.530 VU trong 516 giây. Con số này khớp với kết quả đo. Giảm `Retry-After` không giúp được, vì cả ba suất luôn bận trong suốt session (hơn 201.000 request nhận 429).

Rải đăng nhập trong 250 giây cho kết quả tốt hơn: mọi VU đều có token và đăng ký được, không request nào mất phản hồi, và enroll-201/s cao hơn 18,1% so với khi đăng nhập dồn trong 30 giây. Đổi lại, 95% VU đăng ký được lần đầu trước giây 276,4 thay vì giây 127,3, vì nhiều người được xếp vào sau. Cấu hình này đạt mọi ngưỡng D6 ở 3.000 VU, nhưng với thời gian giữ tải 450 giây thay vì 60 giây, nên không được tính là mức tải đạt ngưỡng (mục 6.5).

#### 5.2.6. Đánh đổi và quyết định

Admission control giúp các request được nhận chạy nhanh, nhưng những người khác nhận 429 và phải thử lại nhiều lần. Trên một máy 4 vCPU, việc chia suất chỉ tách ba nhóm được một phần, vì chúng vẫn dùng chung CPU, 200 luồng Tomcat và 20 kết nối cơ sở dữ liệu. Khi đăng nhập bị giới hạn chặt trong lúc nhóm ghi chạy hết công suất, người đăng nhập sau phải chờ rất lâu.

Cả hai cách giới hạn đều chưa đạt tiêu chí giữ khi xét cả tốc độ đăng ký và số người vào được hệ thống. Nhóm giữ lại code cùng ba biến môi trường để bật nhanh khi có sự cố, và để mặc định bằng 0 (tắt).

### 5.3. Cache đọc cho danh sách lớp và đợt đăng ký

Nhóm so sánh cấu hình C-off với C-on. C-on bật cache đọc với thời gian lưu trữ 1 giây. Hai cấu hình chạy xen kẽ nhau, mỗi mức tải ba lần, ở 1.000 và 3.000 VU.

#### 5.3.1. Hạn chế cũ và cải tiến

Ở lượt đo mốc ngày 24/11, mỗi request đọc mất 133–142 ms phía server ở 1.000 và 3.000 VU, hầu hết thời gian đó là truy vấn DB. Mọi VU gửi cùng một truy vấn `GET /sections`, nên DB lặp lại một việc hàng trăm lần mỗi giây. [Kết quả](../load/results/2026-11-24-stage1/tables.md)

Nhóm thêm cache trong bộ nhớ cho `GET /sections` và `GET /registration`. Kết quả được giữ 1 giây cho từng bộ điều kiện lọc, tối đa 1.000 bộ để không tốn bộ nhớ. `GET /registration` vẫn trả giờ thật của server. Đăng nhập, đăng ký và hủy vẫn đọc thẳng DB, nên không quyết định nào dựa trên dữ liệu cũ. Cache này nằm ở server và khác với ETag đã có từ pha 1: ETag giúp client không phải tải lại nội dung chưa đổi, còn cache giúp server không phải truy vấn lại. Sau lượt đo, nhóm bổ sung việc xóa cache ngay khi admin lưu lớp hoặc đợt đăng ký. Kịch bản tải không có thao tác admin, nên bổ sung này không ảnh hưởng số liệu bên dưới. [Mã nguồn cache](../src/main/java/vn/edu/vnu/registration/domain/TtlCache.java)

#### 5.3.2. Kết quả chạy

| Chỉ số | 1.000 VU, C-off | 1.000 VU, C-on | 3.000 VU, C-off | 3.000 VU, C-on |
| --- | ---: | ---: | ---: | ---: |
| req/s | 882,0 | 939,9 | 922,8 | 1.062,2 |
| Enroll-201/s | 214,8 | 228,3 | 201,5 | 222,0 |
| p95 (ms) | 1.290 | 1.285 | 4.787 | 4.129 |
| p99 (ms) | 1.849 | 2.091 | 6.022 | 5.982 |
| Tới 201 p95 (ms) | 1.418 | 1.657 | 4.884 | 4.255 |
| GET `apiMs` (ms) | 147,4 | 6,4 | 161,5 | 6,1 |
| CPU PostgreSQL (%) | 114 | 104 | 125 | 117 |
| Bất biến | PASS | PASS | PASS | PASS |

Ở 3.000 VU, req/s tăng 15,1%. Enroll-201/s tăng 10,2%. p95 giảm 13,7% và thời gian tới 201 p95 giảm 12,9%. Ở 1.000 VU, p99 tăng 13,1% và thời gian tới 201 p95 tăng 16,9%. [Kết quả C](../load/results/2026-11-29-C/tables.md)

Theo quy tắc so sánh của nhóm, chỉ req/s ở 3.000 VU tăng vượt sai lệch giữa các lần chạy. Các thay đổi còn lại đều trong sai lệch, kể cả mức tăng của p99 và thời gian tới 201 p95 ở 1.000 VU. Không lượt nào có lỗi 5xx, và bảy bất biến dữ liệu đều PASS. Đổi lại, số chỗ và trạng thái đợt ở hai endpoint đọc có thể cũ tối đa 1 giây. Vì vậy, số phản hồi 409 tăng ở cả hai mức tải: từ 35 lên 82 ở 1.000 VU và từ 3.330 lên 4.158 ở 3.000 VU.

C đạt tiêu chí giữ (mục 2.5), nên nhóm giữ C và đặt mặc định `READ_CACHE_TTL_MS=1000`, dù chỉ có req/s tăng rõ. Request đọc giờ chỉ mất khoảng 6 ms ở server thay vì 147–162 ms. Các VU đọc xong nhanh hơn thì dồn sang bước đăng ký và xếp hàng ở đó, mục 5.5 xử lý chỗ này.

### 5.4. Trả 503 khi hết kết nối cơ sở dữ liệu

#### 5.4.1. Vấn đề

Pool HikariCP có 20 kết nối và chờ tối đa 5 giây (`connection-timeout: 5000`). Log của các session ngày 24–26/11 ở 10.000 VU cho thấy cùng một nguyên nhân, hết kết nối trong pool, lại trả về hai mã khác nhau:

- Truy vấn đọc ngoài giao dịch: Spring ném `CannotGetJdbcConnectionException`. Lớp này kế thừa `DataAccessException` nên `ApiExceptionHandler` bắt được, ghi log `databaseFailure` và trả 503 (`SERVICE_UNAVAILABLE`).
- Thao tác ghi (`POST /enrollments`, `DELETE /enrollments/{enrollmentId}`): `TransactionTemplate` ném `CannotCreateTransactionException`. Lớp này không kế thừa `DataAccessException` nên rơi vào nhánh bắt lỗi chung, ghi log `internalFailure` và trả 500 (`INTERNAL_ERROR`).

Khi nhận 500, client không biết đây là quá tải tạm thời hay lỗi trong code, nên không biết có nên gửi lại không. Người xem log cũng dễ nhầm hai loại lỗi.

#### 5.4.2. Thay đổi và kiểm thử

Nhóm thêm `CannotCreateTransactionException` vào cùng hàm xử lý lỗi cơ sở dữ liệu trong `ApiExceptionHandler`. Cả hai trường hợp nay trả 503 và ghi log `databaseFailure`. Log và phản hồi không in chi tiết lỗi JDBC để tránh lộ thông tin kết nối.

`ApiExceptionHandlerTest` dùng một controller nhỏ ném các lỗi này và gọi qua `MockMvc`, nên kiểm tra được cả việc Spring chọn đúng hàm xử lý. Trước khi sửa, test này nhận 500. Sau khi sửa, cả 46 test của dự án đều đạt.

#### 5.4.3. Kết quả và đánh đổi

Từ khi có thay đổi, các gói kết quả ghi nhận năm lần hết kết nối trên code mới, đều trả 503: một lần ngày 07/12 (mục 5.5), một lần ở lượt profile và ba lần ở session đăng nhập chồng lên đăng ký ngày 08/12 ([bảng ngoại lệ](../load/results/2026-12-08-X1-overlap/failures.csv)). Session này có hơn 6,9 triệu request trên bốn cấu hình. Bảng ở mục 4.4 ghi 3.612.621 request vì chỉ tính hai cấu hình có lỗi.

Đoạn code này chỉ chạy khi có ngoại lệ. Nhóm không đo riêng ảnh hưởng của nó tới tốc độ và chưa thấy ảnh hưởng nào trong các lượt đo sau đó. Giao dịch chưa mở được nên dữ liệu không đổi, và client có thể gửi lại an toàn với cùng `Idempotency-Key`.

### 5.5. Rút ngắn giao dịch đăng ký

Nhóm so bản trước thay đổi (E-off) với bản đã rút ngắn giao dịch (E-on). Cả hai đều bật cache đọc (`READ_CACHE_TTL_MS=1000`). Hai cấu hình chạy xen kẽ nhau, mỗi mức tải ba lần, ở 1.000 và 3.000 VU.

#### 5.5.1. Hạn chế cũ và cải tiến

Sau khi bật cache đọc, tải dồn sang `POST /enrollments`. Trung bình 6,5–6,6 trong khoảng 10 phiên DB đang chạy là phiên chờ khóa. Mỗi giao dịch đăng ký giữ khóa dòng `section` qua hai câu truy vấn không cần nằm trong đoạn giữ khóa. Câu thứ nhất đọc danh sách lớp sinh viên đã đăng ký (`registered`). Câu thứ hai (`lockKey`) đọc lại dòng `idempotency_record` vừa cập nhật.

Nhóm đưa hai câu này ra khỏi đoạn giữ khóa lớp:

- `registered(...)` chạy trước `lockSections(...)`. Đầu giao dịch đã khóa tài khoản sinh viên, nên danh sách lớp đã đăng ký không thể thay đổi song song.
- Câu `UPDATE idempotency_record` trong `completeKey` thêm `RETURNING response_body` và trả thẳng nội dung phản hồi. Lần gọi `lockKey` thứ hai được bỏ.

Luật nghiệp vụ, thứ tự khóa và nội dung phản hồi giữ nguyên. Thay đổi không thêm cấu hình mới.

#### 5.5.2. Kết quả

| Chỉ số | 1.000 VU, E-off | 1.000 VU, E-on | 3.000 VU, E-off | 3.000 VU, E-on |
| --- | ---: | ---: | ---: | ---: |
| req/s | 941,9 | 936,1 | 1.027,3 | 1.167,9 |
| Enroll-201/s | 229,2 | 227,6 | 212,1 | 246,0 |
| p95 (ms) | 1.320 | 1.211 | 3.970 | 3.414 |
| p99 (ms) | 2.039 | 1.855 | 5.702 | 5.074 |
| Tới 201 p95 (ms) | 1.636 | 1.494 | 4.050 | 3.602 |
| Đăng ký `apiMs` (ms) | 318,3 | 324,7 | 366,9 | 317,2 |
| Đăng ký `dbMs` (ms) | 25,6 | 26,0 | 27,8 | 22,2 |
| Phiên chờ khóa | 6,22 | 5,60 | 6,56 | 5,82 |
| Bất biến | PASS | PASS | PASS | PASS |

Ở 3.000 VU, enroll-201/s tăng 16,0%, vượt sai lệch giữa các lần chạy. Dải ba lần chạy của E-on (243,4–248,1) nằm hẳn trên dải của E-off (209,5–241,4). Ngoài ra, req/s tăng 13,7%. p95 giảm 14,0% và thời gian tới 201 p95 giảm 11,1%. Ba chỉ số này đều tốt lên nhưng vẫn trong sai lệch, vì một lượt E-off chạy nhanh hơn hẳn hai lượt kia. Ở 1.000 VU, p99 giảm 9,0%, vượt sai lệch. Các chỉ số còn lại ở mức này đều trong sai lệch. Một lượt E-on ở 3.000 VU có 1 lỗi 5xx (`CannotCreateTransactionException`, trả 503, xem mục 5.4) trên tổng 321.122 request của ba lượt. Mọi lần gửi lại đều nhận đúng phản hồi cũ. [Kết quả E](../load/results/2026-12-07-E/tables.md)

Lợi ích của E đến từ việc giữ khóa lớp ngắn hơn. Ở 3.000 VU, `dbMs` của một lượt đăng ký giảm 20,2% và số phiên chờ khóa giảm 11,2%. Hai mức giảm này khớp với mức tăng 16,0% của enroll-201/s. Ở 1.000 VU, tranh chấp khóa còn thấp, nên thay đổi chỉ thấy ở p99. E đi kèm một ràng buộc: đọc danh sách lớp đã đăng ký trước khi khóa lớp chỉ an toàn vì giao dịch đã khóa tài khoản sinh viên từ đầu.

E đạt tiêu chí giữ (mục 2.5): enroll-201/s ở 3.000 VU tốt hơn vượt sai lệch và không chỉ số nào kém hơn vượt sai lệch. Nhóm giữ E.

### 5.6. Cỡ pool, số luồng và thời gian chờ kết nối

Mục 4.5 cho thấy request xếp hàng ở pool kết nối, nên nhóm thử đổi các giá trị liên quan. Lượt đo ngày 29/11 chạy trên `main` (commit `a82e8a4`) ở 1.000 và 3.000 VU, cache và admission control đều tắt. Mặc định là pool 20 kết nối, 200 luồng Tomcat và chờ kết nối tối đa 5 giây. Mỗi dòng còn lại chỉ đổi một giá trị.

| VU | Cấu hình | req/s | Enroll-201/s | p95 (ms) | Tới 201 p95 (ms) |
| ---: | --- | --- | --- | --- | --- |
| 1.000 | Mặc định | 1.064,7 (959,7–1.110,4) | 259,2 (233,7–270,3) | 902 (827–1.064) | 1.001 (957–1.199) |
| 1.000 | Pool 10 | 1.020,4 (991,0–1.027,0) | 248,7 (241,2–250,0) | 982 (960–1.031) | 1.111 (1.085–1.174) |
| 1.000 | Pool 40 | 1.054,7 (1.017,4–1.077,5) | 256,8 (247,9–262,0) | 922 (888–967) | 1.077 (1.054–1.168) |
| 1.000 | 100 luồng | 1.095,4 (1.091,6–1.118,3) | 266,5 (265,3–271,8) | 797 (775–808) | 907 (884–983) |
| 1.000 | 400 luồng | 987,4 (933,4–1.078,3) | 240,6 (227,6–263,0) | 1.290 (1.100–1.427) | 1.484 (1.186–1.535) |
| 1.000 | Chờ tối đa 2 giây | 1.064,6 (1.053,4–1.118,9) | 259,7 (256,6–272,4) | 915 (819–938) | 1.047 (941–1.050) |
| 3.000 | Mặc định | 1.217,1 (1.056,0–1.230,6) | 263,3 (221,0–263,4) | 3.298 (3.005–3.640) | 3.334 (2.873–3.351) |
| 3.000 | Pool 10 | 1.018,9 (989,2–1.101,6) | 219,0 (212,2–240,1) | 3.780 (3.535–3.925) | 3.756 (3.654–3.877) |
| 3.000 | Pool 40 | 1.241,3 (1.206,4–1.241,3) | 261,5 (255,4–262,4) | 3.165 (2.927–3.255) | 2.973 (2.718–3.060) |
| 3.000 | 100 luồng | 1.260,5 (1.179,2–1.274,7) | 266,7 (249,9–267,7) | 3.401 (2.837–3.742) | 3.308 (2.724–3.438) |
| 3.000 | 400 luồng | 1.120,5 (1.088,4–1.230,5) | 249,6 (239,2–272,7) | 3.788 (3.339–3.790) | 3.929 (3.505–3.981) |
| 3.000 | Chờ tối đa 2 giây | 1.168,7 (1.067,7–1.190,3) | 248,7 (227,9–254,9) | 3.609 (3.279–3.674) | 3.436 (3.247–3.485) |

Không giá trị nào tốt hơn mặc định vượt sai lệch. Tăng lên 400 luồng còn kém hơn vượt sai lệch ở hai chỗ: p95 tại 1.000 VU và thời gian tới 201 p95 tại 3.000 VU. Kết quả này hợp với nhận định rằng CPU là điểm nghẽn chính: thêm luồng hay thêm kết nối không tạo thêm CPU. Hai cấu hình còn sinh thêm lỗi 5xx do hết kết nối: 85 lỗi khi chỉ chờ 2 giây và 7 lỗi với 400 luồng, trong khi bốn cấu hình kia không có lỗi nào. Nhóm giữ cấu hình mặc định.

## 6. Lượt đo cuối

### 6.1. Hai bản được so sánh

Mốc là bản pha 1 (`phase-1`, commit `11bbb13`). Bản cuối là `main` tại commit `d7683e3` với cấu hình mặc định: giới hạn kết nối Tomcat 20.000, cache đọc 1 giây, trả 503 khi hết kết nối pool, giao dịch đăng ký rút ngắn, admission control tắt.

Admission control tắt vì không cỡ nào đạt tiêu chí giữ (mục 5.2). Một lượt thử ngày 03/12 cũng cho thấy lợi ích của nó không cộng thêm được vào cache. Ở 3.000 VU, bật thêm mức `3/96/32` trên bản đã có cache làm enroll-201/s giảm 57,6% và thời gian tới 201 p95 tăng gấp ba, cả hai vượt sai lệch.

Hai thành viên chạy cùng một notebook trên hai tài khoản Kaggle vào tối 10/12. Mỗi session có 30 lượt: hai bản, năm mức tải, ba lần lặp.

### 6.2. Kết quả

Ở 100 và 300 VU, mọi chỉ số đều trong sai lệch. Bảng dưới ghi trung vị ở ba mức tải còn lại. Số liệu đầy đủ kèm khoảng dao động nằm ở Phụ lục B.

![p95, thông lượng, tỷ lệ lỗi và tỷ lệ 201 của bản pha 1 và bản cuối theo số VU, ở hai session](assets/phase-2-luot-do-cuoi.png)

| VU | Chỉ số | Session 1: `phase-1` | Session 1: `main` | Thay đổi | Session 2: `phase-1` | Session 2: `main` | Thay đổi | Kết luận |
| ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 1.000 | req/s | 947,9 | 1.008,8 | +6,4% | 919,0 | 963,3 | +4,8% | trong sai lệch |
| 1.000 | Enroll-201/s | 231,0 | 245,2 | +6,1% | 223,9 | 234,0 | +4,5% | trong sai lệch |
| 1.000 | p95 (ms) | 1.052 | 1.119 | +6,3% | 1.133 | 1.248 | +10,1% | trong sai lệch |
| 1.000 | p99 (ms) | 1.588 | 1.809 | +13,9% | 1.666 | 1.952 | +17,2% | kém hơn ở session 1 |
| 1.000 | Tới 201 p95 (ms) | 1.171 | 1.438 | +22,8% | 1.273 | 1.579 | +24,1% | kém hơn ở session 1 |
| 1.000 | Tỷ lệ 201 (%) | 99,9 | 99,5 | −0,4% | 99,8 | 99,5 | −0,3% | kém hơn ở cả hai |
| 3.000 | req/s | 1.056,2 | 1.136,7 | +7,6% | 1.070,4 | 1.203,1 | +12,4% | trong sai lệch |
| 3.000 | Enroll-201/s | 234,8 | 237,6 | +1,2% | 232,5 | 250,8 | +7,9% | trong sai lệch |
| 3.000 | p95 (ms) | 3.908 | 3.270 | −16,3% | 3.982 | 3.231 | −18,9% | trong sai lệch |
| 3.000 | p99 (ms) | 4.871 | 5.210 | +7,0% | 5.288 | 5.093 | −3,7% | trong sai lệch |
| 3.000 | Tới 201 p95 (ms) | 4.008 | 3.620 | −9,7% | 4.241 | 3.343 | −21,2% | trong sai lệch |
| 3.000 | Tỷ lệ 201 (%) | 86,5 | 83,2 | −3,9% | 86,0 | 81,8 | −4,9% | kém hơn ở cả hai |
| 10.000 | req/s | 1.050,7 | 1.286,0 | +22,4% | 1.105,5 | 1.182,1 | +6,9% | trong sai lệch |
| 10.000 | Enroll-201/s | 93,7 | 109,6 | +17,0% | 106,2 | 105,0 | −1,2% | trong sai lệch |
| 10.000 | p95 (ms) | 13.631 | 13.519 | −0,8% | 12.297 | 14.884 | +21,0% | trong sai lệch |
| 10.000 | p99 (ms) | 14.217 | 15.078 | +6,1% | 14.368 | 16.573 | +15,3% | trong sai lệch |
| 10.000 | Tới 201 p95 (ms) | 19.502 | 14.785 | −24,2% | 18.708 | 15.734 | −15,9% | tốt hơn ở session 1 |
| 10.000 | Tỷ lệ 201 (%) | 33,5 | 28,4 | −15,4% | 34,1 | 30,2 | −11,5% | kém hơn ở session 1 |
| 10.000 | Lỗi (%) | 3,6 | 0,0 | −100,0% | 3,2 | 0,0 | −100,0% | tốt hơn ở cả hai |
| 10.000 | Không có phản hồi | 3.515 | 0 | −100,0% | 3.573 | 0 | −100,0% | tốt hơn ở cả hai |

Trong bảng trên, có ba kết quả vượt sai lệch ở cả hai session:

- Ở 10.000 VU, lỗi về 0. Số request không có phản hồi trong mỗi lượt giảm từ khoảng 3.500 xuống 0.
- Ở 3.000 VU, tỷ lệ 201 giảm 3,3 và 4,2 điểm phần trăm. Đây là điểm kém đi, lý do nằm ở mục 6.4.
- Ở 1.000 VU, tỷ lệ 201 cũng giảm, nhưng chỉ 0,4 và 0,3 điểm.

Các thay đổi còn lại nằm trong sai lệch ở ít nhất một session, nên chưa đủ bằng chứng để kết luận.

Không còn lỗi, nhưng vẫn có nhiều VU không đăng ký được. Từ 3.000 VU trở xuống, mọi VU ở cả hai bản đều có ít nhất một lượt thành công. Ở 10.000 VU, bản cuối chỉ có 65,9% và 67,1% ở hai session, bản pha 1 là 60,9% và 64,5%, chênh nhau trong sai lệch. Ở lượt thấp nhất của bản cuối (54,9%), 4.507 VU chưa đăng ký được lần nào khi hết giờ. Đây cũng không phải số sinh viên giữ được lớp, vì các VU đăng ký rồi hủy liên tục.

Số câu lệnh gửi tới PostgreSQL cho mỗi request giảm 12,1% đến 15,6% tùy mức tải, vượt sai lệch ở cả năm mức và cả hai session. Cache và giao dịch rút ngắn đều bỏ bớt truy vấn nên đây là kết quả nhóm chờ đợi.

### 6.3. So từng cặp lượt chạy

Trong mỗi lần lặp, hai bản chạy liền nhau, nên có thể so chúng theo từng cặp. Hai session có tổng cộng sáu cặp ở mỗi mức tải. Bảng dưới đếm số cặp mà `main` tốt hơn.

| Chỉ số | 100 VU | 300 VU | 1.000 VU | 3.000 VU | 10.000 VU |
| --- | ---: | ---: | ---: | ---: | ---: |
| req/s | 3 | 4 | 4 | 6 | 5 |
| Enroll-201/s | 3 | 4 | 4 | 6 | 3 |
| p95 | 2 | 4 | 3 | 6 | 3 |

Ở 3.000 VU, `main` tốt hơn trong cả sáu cặp, ở cả ba chỉ số. Ở 100 và 300 VU máy còn rảnh nên hai bản gần như bằng nhau. Ở 1.000 và 10.000 VU kết quả chưa rõ ràng.

Nhóm nghĩ ra cách so này sau khi đã xem số liệu, nên chỉ dùng để tham khảo. Kết luận chính vẫn theo quy tắc ở mục 2.5. Lượt thử ngày 03/12, khi `main` chưa có giao dịch rút ngắn, cho kết quả tốt hơn ở hai trên ba cặp.

### 6.4. Những chỗ kém hơn bản pha 1

- Tỷ lệ 201 ở 3.000 VU giảm từ 86,5% xuống 83,2% và từ 86,0% xuống 81,8%, vượt sai lệch ở cả hai session. Nguyên nhân có khả năng cao là cache: danh sách lớp còn chỗ có thể cũ tới 1 giây, nên nhiều VU chọn phải lớp vừa đầy và nhận 409. Lượt đo riêng của cache cũng cho thấy tỷ lệ này giảm, 0,2 điểm ở 1.000 VU và 1,1 điểm ở 3.000 VU. Bản cuối còn các thay đổi khác, nên nhóm chưa tách riêng được phần của cache. Kịch bản k6 cũng chỉ chọn trong 10 lớp còn chỗ đầu tiên, nên các VU có thể tranh nhau nhiều hơn thực tế.
- Ở 1.000 VU, các request chậm nhất của bản cuối còn chậm hơn bản pha 1: p99 cao hơn 13,9% và 17,2%, thời gian tới 201 p95 cao hơn 22,8% và 24,1%. Mức tăng vượt sai lệch ở session 1, còn ở session 2 thì trong sai lệch. Lượt đo riêng của cache (mục 5.3) cũng cho thấy hai chỉ số này tăng ở 1.000 VU.
- Thời gian server xử lý một lượt đăng ký dài hơn. Ở 3.000 VU, `apiMs` tăng từ 208 lên 325 ms ở session 1 và lên 312 ms ở session 2. Request đọc không còn phải chờ kết nối, nên các VU tới bước đăng ký nhanh hơn và dồn lại ở đó. Có thể vì vậy mà p99 ở 1.000 VU cũng tăng.

### 6.5. Mức tải đạt ngưỡng

Theo D6, cả bản pha 1 và bản cuối đều đạt tới 1.000 VU, ở cả hai session. Ở 3.000 VU, p95 của `main` là 3,27 giây và 3,23 giây, vẫn trên ngưỡng 3 giây. P99 là 5,21 giây và 5,09 giây, ngưỡng là 5 giây. Ở 10.000 VU, `main` đạt ngưỡng lỗi nhưng trượt p95, p99 và thời gian tới 201.

Ở mục 5.2.5, cùng code này đạt mọi ngưỡng ở 3.000 VU với p95 là 2,50 giây. Cửa sổ đăng nhập ở hai lượt đo như nhau, 250 giây, nhưng lượt đó giữ tải 450 giây thay vì 60 giây. Nó được làm để xem mọi VU có kịp đăng ký hay không, nên không dùng để xác định mức tải đạt ngưỡng. Hai lượt đo còn khác session, nên nhóm không quy toàn bộ chênh lệch cho thời gian giữ tải.

### 6.6. Điểm nghẽn còn lại

Request đọc giờ tốn rất ít thời gian ở server: ở 3.000 VU, `apiMs` của GET giảm từ 140–148 xuống 5–6 ms. Dù vậy CPU cả máy vẫn ở mức 92%, bằng bản pha 1.

Để biết CPU được dùng vào đâu, ngày 08/12 nhóm chạy một lượt 3.000 VU trên `main` với Java Flight Recorder và `pg_stat_statements`. Code ứng dụng ở lượt này giống hệt bản đo cuối. Vì chỉ có một lượt, số liệu dùng để xem tỷ trọng chứ không để so sánh.

- Trong backend, Spring và Tomcat chiếm 62,7% số mẫu CPU. Code do nhóm viết chiếm 4,9%, phần còn lại là JDBC, JSON, JWT và các thư viện khác.
- Trong PostgreSQL, câu `SELECT … FOR UPDATE` khóa các lớp cần đăng ký chiếm gần hết thời gian: 587 giây cộng dồn, trong khi câu đứng thứ hai chỉ 8,6 giây. Phần lớn là thời gian chờ khóa, trung bình có 6,4 phiên chờ cùng lúc.
- Câu `SHOW TRANSACTION ISOLATION LEVEL` chạy 58.366 lần, mỗi giao dịch một lần. Câu này do code đặt mức cô lập cho từng giao dịch, dù PostgreSQL đã mặc định ở mức đó. Bỏ đi được nhưng nhóm chưa kịp đo (mục 9).

Code của nhóm chỉ chiếm 4,9%, nhưng sửa code vẫn có ích nếu bớt được số lần đi qua Spring, JDBC và PostgreSQL, như cache đã làm với request đọc. Ở 3.000 VU, p95 chỉ còn cao hơn ngưỡng 8–9%, nên tối ưu thêm có thể đạt. Ở 10.000 VU, p95 gấp hơn bốn lần ngưỡng, khó đạt nếu không thêm CPU hoặc thêm backend.

### 6.7. Đối chiếu với mục tiêu của pha 2

Các mục tiêu lấy từ [phase-2-scope.md](phase-2-scope.md) và quyết định D6 trong [open-decisions.md](open-decisions.md).

| Mục tiêu | Kết quả | Đánh giá |
| --- | --- | --- |
| Thử tải tới 10.000 VU, trên 50.000 request | Mỗi lượt 10.000 VU của bản cuối có 105.314–132.001 request trong rush | Đạt |
| Bảy bất biến PASS ở mọi mức tải | 356/356 lượt | Đạt |
| TC01–TC14 vẫn chạy được | 14/14 | Đạt |
| Giảm lỗi ở 10.000 VU | 2,9–3,6% xuống 0% theo số đo của k6 | Đạt |
| Cải thiện p95 hoặc thông lượng vượt sai lệch, trong lượt đo riêng của từng cải tiến | Ở 3.000 VU, cache tăng req/s 15,1% và giao dịch rút ngắn tăng enroll-201/s 16,0%. Giới hạn kết nối Tomcat và trả 503 nhằm xử lý lỗi, không làm hệ thống nhanh hơn | Đạt ở hai cải tiến |
| Bản cuối có p95 hoặc thông lượng tốt hơn bản pha 1 vượt sai lệch | Ở 3.000 VU, cả sáu cặp đều tốt hơn, nhưng chưa đủ bằng chứng ở từng session | Chưa chứng minh được |
| Đạt ngưỡng D6 ở 10.000 VU | Đạt tới 1.000 VU | Chưa đạt |

Mức 10.000 người dùng là mục tiêu nhóm tự đặt, đề bài không bắt buộc. Kết quả chắc nhất của pha 2 là ở mức này k6 không còn ghi nhận lỗi hay request mất phản hồi, và bảy bất biến vẫn PASS. Hệ thống không sập nhưng cũng chưa phục vụ tốt: p95 hơn 13 giây và khoảng một phần ba số VU không đăng ký được. Mức cao nhất đạt D6 vẫn là 1.000 VU, và nhóm chưa chứng minh được bản cuối nhanh hơn trên cùng một máy.

## 7. Tính đúng của dữ liệu

### 7.1. Bất biến, ca kiểm thử và gửi lại request

- Bảy bất biến đều PASS ở cả 356 lượt đo của pha 2. Chúng kiểm tra rằng số chỗ đã đếm khớp với số lượt đăng ký, không lớp nào vượt sĩ số, không sinh viên nào có hai lớp cùng học phần, trùng ca hay vượt tín chỉ, không có khóa idempotency bị treo và chỉ có một đợt đăng ký đang mở.
- Bảy bất biến không kiểm tra phản hồi mà client nhận được. Phần đó dựa vào TC01–TC14 và việc gửi lại request dưới đây.
- TC01–TC14 đều đạt trên commit của lượt đo cuối, với cache bật và admission control tắt. Kết quả từng ca nằm trong [test-matrix.md](test-matrix.md).
- Khi gửi lại cùng `Idempotency-Key`, server trả đúng phản hồi cũ ở mọi lượt trừ một. Kịch bản không xét các lần gửi lại nhận 429 hoặc 5xx, vì request đó chưa có kết quả nghiệp vụ để so. Lượt ngày 25/11 (`4/32/64`, 10.000 VU) ghi nhận 1 trường hợp không khớp trên 1.301 lần gửi lại. Trong kịch bản k6, một lần gửi lại bị mất kết nối cũng bị đếm là không khớp, và lượt này có 2.644 request không có phản hồi. Đây là nguyên nhân khả dĩ, nhưng log không ghi từng lần gửi lại nên nhóm chưa xác minh được. Bảy bất biến của lượt này vẫn PASS.

### 7.2. Cơ sở dữ liệu ghi nhận nhiều lượt 201 hơn k6

Ở 10.000 VU, cơ sở dữ liệu ghi nhận nhiều lượt đăng ký thành công hơn k6. Bảng dưới lấy từ session 2, cộng ba lần chạy. Ở session 1, mức chênh là 7,4% với bản pha 1 và 5,0% với bản cuối.

| VU | Bản | 201 trong cơ sở dữ liệu | 201 do k6 đếm | Chênh | Request chậm nhất (giây) |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1.000 | `phase-1` | 59.498 | 59.498 | 0 | 4,5 |
| 1.000 | `main` | 65.320 | 65.320 | 0 | 6,1 |
| 3.000 | `phase-1` | 62.487 | 62.487 | 0 | 8,9 |
| 3.000 | `main` | 65.244 | 65.244 | 0 | 9,6 |
| 10.000 | `phase-1` | 32.275 | 29.598 | 2.677 (8,3%) | 59,1 |
| 10.000 | `main` | 30.858 | 29.191 | 1.667 (5,4%) | 21,3 |

Lời giải thích phù hợp nhất là cách k6 kết thúc một lượt chạy. Khi giảm tải, mỗi VU chỉ có thêm 10 giây để làm xong việc đang dở (`gracefulRampDown`). Ở 10.000 VU có request mất hơn 16 giây, nên k6 dừng VU trước khi nhận được phản hồi và không đếm request đó, trong khi server vẫn xử lý xong. Số liệu khớp với cách hiểu này ở ba điểm:

- Từ 3.000 VU trở xuống, không request nào quá 10 giây và hai con số bằng nhau ở cả 48 lượt của hai session.
- Trong các gói khác cũng vậy, nếu admission control tắt. Tính cả lượt đo cuối, có 191 lượt từ 3.000 VU trở xuống, chỉ 6 lượt bị chênh và cả 6 đều có request chậm hơn 10 giây.
- Phần chênh có ở mọi loại request, không riêng đăng ký. Ở 10.000 VU, log của server nhiều hơn k6 khoảng 2.800–3.900 request mỗi lượt chạy.

Khi admission control bật ở 10.000 VU, có lượt chênh tới 238 dù không request nào quá 10 giây. Có thể do VU bị từ chối phải chờ rồi gửi lại, nên cả vòng lặp vẫn dài hơn 10 giây. Nhóm chưa kiểm tra phần này.

Vì vậy enroll-201/s ở 10.000 VU trong báo cáo thấp hơn thực tế khoảng 5–10% ở cả hai bản. Tỷ lệ VU có 201, p95, p99 và thời gian tới 201 có lẽ cũng thấp hơn thực tế. Tính theo cơ sở dữ liệu thì kết luận không đổi: trung vị của bản pha 1 và bản cuối là 9.616 và 10.889 lượt ở session 1, 11.214 và 10.563 lượt ở session 2, đều trong sai lệch.

## 8. Giới hạn của kết quả

- Backend, PostgreSQL và k6 chạy chung một máy. Số liệu ở đây không cho biết bản triển khai bốn máy qua Tailscale sẽ nhanh hay chậm hơn bao nhiêu.
- Tốc độ của Kaggle thay đổi nhiều giữa các session, nên báo cáo chỉ dùng mức thay đổi trong cùng một session.
- Lượt đo cuối so cả gói cải tiến với bản pha 1, nên không tách được phần đóng góp của từng cải tiến. Phần đó nằm ở mục 5.
- Enroll-201/s đếm lượt đăng ký, không đếm sinh viên. Một VU đăng ký rồi hủy nhiều lần trong một lượt chạy.
- Đăng nhập được rải đều ở 12 lượt/giây. Trường hợp đăng nhập dồn trong 30 giây mới chỉ đo ở 3.000 VU (mục 5.2).
- Mọi VU gửi cùng một truy vấn danh sách lớp, nên đây là trường hợp thuận lợi nhất cho cache. Ngược lại, k6 không gửi `If-None-Match` nên các số đo chưa tính lợi ích của ETag.
- Ở 10.000 VU, k6 không đếm những request chưa xong khi lượt chạy kết thúc (mục 7.2).
- Mỗi cấu hình chỉ chạy ba lần, nên những thay đổi nhỏ có thể bị bỏ sót hoặc bị nhầm với nhiễu.
- Các cỡ admission control chỉ đúng với máy 4 vCPU này.

## 9. Hướng tiếp theo

- Bỏ hai câu lệnh thừa trong mỗi giao dịch: đọc mức cô lập và đặt `lock_timeout`. Cả hai đã có sẵn trong cấu hình kết nối. Thay đổi nhỏ, nhưng cần đo riêng trước khi đưa vào.
- Chạy nhiều backend sau một load balancer. Đây là cách trực tiếp nhất để có thêm CPU. Khi đó bộ giới hạn tần suất đang nằm trong bộ nhớ từng tiến trình sẽ phải dùng chung trạng thái.
- Điều tiết đăng nhập từ phía client, ví dụ bằng phòng chờ. Ở mục 5.2.5, rải đăng nhập trong 250 giây thay vì dồn trong 30 giây làm enroll-201/s tăng 18,1%, đổi lại sinh viên cuối phải chờ lâu hơn để vào.
- Đưa đăng ký vào hàng đợi và trả 202. Cách này đổi API của pha 1, và hàng đợi chỉ giúp khi tải cao trong thời gian ngắn. Ở đây CPU bận suốt rush nên hàng đợi sẽ dài dần.

## Phụ lục A. Các lượt đo

Cách chạy lại: mở [notebook](../load/notebooks/loadtest_kaggle_phase2.ipynb) trên Kaggle, bật Internet, chọn `PRESET` ở ô đầu tiên rồi chọn Save & Run All. Notebook đóng gói kết quả vào `load_results.zip`.

| Ngày | Nội dung | Mục | `PRESET` | Số lượt | Gói kết quả |
| --- | --- | --- | --- | ---: | --- |
| 24/11 | Bản pha 1, đăng nhập, lượt thử k6 | 4 | `stage1` | 19 | [2026-11-24-stage1](../load/results/2026-11-24-stage1/) |
| 24/11 | Giới hạn kết nối Tomcat | 5.1 | `A` | 8 | [2026-11-24-A](../load/results/2026-11-24-A/) |
| 25/11 | Admission control, tải đăng ký | 5.2.2 | `B-rush` | 24 | [2026-11-25-B-rush](../load/results/2026-11-25-B-rush/) |
| 26/11 | Admission control, nới nhóm ghi | 5.2.2 | `B-rush` | 30 | [2026-11-26-B-rush](../load/results/2026-11-26-B-rush/) |
| 27/11 | Admission control, nhóm ghi 64 và 96 | 5.2.2 | `B-rush` | 18 | [2026-11-27-B-rush](../load/results/2026-11-27-B-rush/) |
| 29/11 | Cache đọc | 5.3 | `C` | 12 | [2026-11-29-C](../load/results/2026-11-29-C/) |
| 29/11 | Hai bản giống hệt nhau | 2.6 | `AA` | 12 | [2026-11-29-noise](../load/results/2026-11-29-noise/) |
| 29/11 | Giới hạn kết nối cùng admission control | 5.1 | tự đặt | 18 | [2026-11-29-combo](../load/results/2026-11-29-combo/) |
| 29/11 | Cỡ pool, số luồng, thời gian chờ | 5.6 | tự đặt | 36 | [2026-11-29-pool](../load/results/2026-11-29-pool/) |
| 01/12 | Admission control, đăng nhập riêng | 5.2.3 | `B-login` | 6 | [2026-12-01-B-login](../load/results/2026-12-01-B-login/) |
| 01/12 | Admission control, đăng nhập chồng lên đăng ký | 5.2.4 | `B-overlap` | 6 | [2026-12-01-B-overlap](../load/results/2026-12-01-B-overlap/) |
| 02/12 | Đo lại nhóm ghi 64 và 96, đã nâng giới hạn kết nối | 5.2.2 | `B-rush` | 18 | [2026-12-02-B-rush](../load/results/2026-12-02-B-rush/) |
| 03/12 | Lượt thử trước lượt đo cuối | 4.4, 6.1 | `final` | 45 | [2026-12-03-final](../load/results/2026-12-03-final/) |
| 07/12 | Rút ngắn giao dịch đăng ký | 5.5 | `code-ab` | 12 | [2026-12-07-E](../load/results/2026-12-07-E/) |
| 08/12 | Chỉ giới hạn đăng nhập, tải đăng ký | 5.2.5 | `login-only-rush` | 18 | [2026-12-08-X1-rush](../load/results/2026-12-08-X1-rush/) |
| 08/12 | Chỉ giới hạn đăng nhập, đăng nhập chồng lên đăng ký | 5.2.5 | `login-only-overlap` | 12 | [2026-12-08-X1-overlap](../load/results/2026-12-08-X1-overlap/) |
| 08/12 | Hai lượt profile | 2.2, 6.6 | `profile` | 2 | [2026-12-08-profile](../load/results/2026-12-08-profile/) |
| 10/12 | Lượt đo cuối, session 1 | 6 | `final` | 30 | [2026-12-10-final-s1](../load/results/2026-12-10-final-s1/) |
| 10/12 | Lượt đo cuối, session 2 | 6 | `final` | 30 | [2026-12-10-final-s2](../load/results/2026-12-10-final-s2/) |

Repo chỉ giữ bảng tóm tắt và số liệu từng lượt chạy (`runs.csv`) của mỗi gói. Dữ liệu thô của các gói đã từng đưa lên nằm trong [lịch sử Git tại commit d9c8006](https://github.com/baobot26/VNU-dangkyhocphan-premium/tree/d9c8006/load/results).

## Phụ lục B. Số liệu đầy đủ của lượt đo cuối

Session 1:

| VU | Bản | req/s | Enroll-201/s | p95 (ms) | p99 (ms) | Tới 201 p95 (ms) | Tới token p95 (ms) | Tỷ lệ 201 (%) | Lỗi (%) |
| ---: | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 100 | `phase-1` | 166,8 (166,6–167,3) | 40,7 (40,7–40,8) | 22 (19–23) | 87 (85–97) | 46 (40–49) | 103 (96–120) | 100,0 (100,0–100,0) | 0,0 (0,0–0,0) |
| 100 | `main` | 167,2 (167,2–167,6) | 40,8 (40,7–40,9) | 23 (20–23) | 97 (78–110) | 50 (49–69) | 102 (98–107) | 100,0 (100,0–100,0) | 0,0 (0,0–0,0) |
| 300 | `phase-1` | 492,2 (491,8–497,2) | 120,1 (120,0–121,2) | 69 (47–70) | 260 (246–284) | 123 (92–132) | 103 (103–106) | 100,0 (100,0–100,0) | 0,0 (0,0–0,0) |
| 300 | `main` | 495,5 (495,3–502,1) | 120,9 (120,8–122,4) | 52 (30–64) | 207 (191–266) | 124 (89–143) | 102 (102–103) | 100,0 (100,0–100,0) | 0,0 (0,0–0,0) |
| 1.000 | `phase-1` | 947,9 (943,1–980,1) | 231,0 (229,6–239,0) | 1.052 (1.028–1.093) | 1.588 (1.563–1.639) | 1.171 (1.158–1.192) | 102 (98–122) | 99,9 (99,7–100,0) | 0,0 (0,0–0,0) |
| 1.000 | `main` | 1.008,8 (922,0–1.055,0) | 245,2 (224,3–256,0) | 1.119 (1.050–1.307) | 1.809 (1.783–1.952) | 1.438 (1.344–1.546) | 101 (99–104) | 99,5 (99,4–99,7) | 0,0 (0,0–0,0) |
| 3.000 | `phase-1` | 1.056,2 (1.030,2–1.118,3) | 234,8 (224,7–243,9) | 3.908 (3.359–4.123) | 4.871 (4.573–5.245) | 4.008 (3.498–4.257) | 101 (100–101) | 86,5 (86,5–88,6) | 0,0 (0,0–0,0) |
| 3.000 | `main` | 1.136,7 (1.122,6–1.217,3) | 237,6 (237,5–258,2) | 3.270 (3.245–3.465) | 5.210 (4.656–5.246) | 3.620 (3.385–3.743) | 102 (101–105) | 83,2 (82,0–83,5) | 0,0 (0,0–0,0) |
| 10.000 | `phase-1` | 1.050,7 (997,3–1.287,6) | 93,7 (88,9–119,7) | 13.631 (10.105–14.287) | 14.217 (12.641–16.566) | 19.502 (17.608–19.760) | 101 (100–102) | 33,5 (30,7–34,2) | 3,6 (2,9–3,6) |
| 10.000 | `main` | 1.286,0 (1.258,4–1.408,4) | 109,6 (102,9–114,6) | 13.519 (11.828–13.823) | 15.078 (14.003–16.495) | 14.785 (13.847–16.313) | 100 (99–102) | 28,4 (28,3–29,8) | 0,0 (0,0–0,0) |

Session 2:

| VU | Bản | req/s | Enroll-201/s | p95 (ms) | p99 (ms) | Tới 201 p95 (ms) | Tới token p95 (ms) | Tỷ lệ 201 (%) | Lỗi (%) |
| ---: | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 100 | `phase-1` | 167,4 (167,3–167,5) | 40,8 (40,8–40,9) | 20 (20–21) | 92 (91–101) | 53 (52–60) | 101 (99–102) | 100,0 (100,0–100,0) | 0,0 (0,0–0,0) |
| 100 | `main` | 167,0 (166,6–167,7) | 40,7 (40,7–40,9) | 23 (20–25) | 94 (92–102) | 61 (55–62) | 99 (99–103) | 100,0 (100,0–100,0) | 0,0 (0,0–0,0) |
| 300 | `phase-1` | 492,5 (486,4–498,7) | 120,2 (118,8–121,7) | 65 (49–84) | 225 (224–278) | 111 (104–144) | 101 (100–102) | 100,0 (100,0–100,0) | 0,0 (0,0–0,0) |
| 300 | `main` | 492,5 (488,9–495,6) | 120,3 (119,3–121,0) | 61 (47–72) | 268 (257–282) | 140 (100–152) | 101 (100–103) | 100,0 (100,0–100,0) | 0,0 (0,0–0,0) |
| 1.000 | `phase-1` | 919,0 (758,3–984,5) | 223,9 (184,7–239,8) | 1.133 (1.016–1.434) | 1.666 (1.562–2.032) | 1.273 (1.127–1.606) | 100 (98–122) | 99,8 (99,8–99,8) | 0,0 (0,0–0,0) |
| 1.000 | `main` | 963,3 (894,2–1.073,9) | 234,0 (217,3–261,0) | 1.248 (994–1.428) | 1.952 (1.704–2.180) | 1.579 (1.333–1.773) | 100 (99–103) | 99,5 (99,5–99,6) | 0,0 (0,0–0,0) |
| 3.000 | `phase-1` | 1.070,4 (921,2–1.145,5) | 232,5 (198,0–249,8) | 3.982 (3.456–4.683) | 5.288 (4.713–6.491) | 4.241 (3.719–5.098) | 101 (98–103) | 86,0 (84,8–86,4) | 0,0 (0,0–0,0) |
| 3.000 | `main` | 1.203,1 (963,8–1.233,5) | 250,8 (201,2–257,7) | 3.231 (3.192–4.285) | 5.093 (4.846–6.233) | 3.343 (3.174–4.270) | 99 (99–103) | 81,8 (81,6–81,9) | 0,0 (0,0–0,0) |
| 10.000 | `phase-1` | 1.105,5 (890,0–1.316,6) | 106,2 (82,4–121,7) | 12.297 (9.363–20.737) | 14.368 (11.834–56.812) | 18.708 (17.358–22.498) | 100 (99–101) | 34,1 (33,5–35,4) | 3,2 (3,0–3,4) |
| 10.000 | `main` | 1.182,1 (1.107,1–1.398,5) | 105,0 (83,3–120,6) | 14.884 (11.885–16.892) | 16.573 (14.067–19.408) | 15.734 (13.272–19.165) | 102 (98–103) | 30,2 (26,1–31,2) | 0,0 (0,0–0,0) |

Số request, tài nguyên và gửi lại ở session 2. Số request và số lần gửi lại là tổng của ba lần chạy, các cột khác là trung vị. Cột CPU đọc như ở mục 4.5.

| VU | Bản | Tổng request trong rush | p50 (ms) | CPU máy (%) | Java (%) | PostgreSQL (%) | RAM của Java, đỉnh (MB) | VU có 201 (%) | Gửi lại cùng key | Không khớp |
| ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: |
| 100 | `phase-1` | 45.992 | 5 | 24 | 57 | 20 | 595 | 100,0 (100,0–100,0) | 1.132 | 0 |
| 100 | `main` | 45.969 | 5 | 23 | 53 | 18 | 599 | 100,0 (100,0–100,0) | 1.109 | 0 |
| 300 | `phase-1` | 134.969 | 6 | 53 | 105 | 60 | 560 | 100,0 (100,0–100,0) | 3.193 | 0 |
| 300 | `main` | 135.317 | 6 | 49 | 96 | 53 | 637 | 100,0 (100,0–100,0) | 3.153 | 0 |
| 1.000 | `phase-1` | 244.279 | 333 | 86 | 157 | 126 | 598 | 100,0 (100,0–100,0) | 5.957 | 0 |
| 1.000 | `main` | 268.790 | 223 | 86 | 165 | 109 | 581 | 100,0 (100,0–100,0) | 6.574 | 0 |
| 3.000 | `phase-1` | 288.183 | 1.748 | 92 | 172 | 123 | 625 | 100,0 (100,0–100,0) | 7.213 | 0 |
| 3.000 | `main` | 312.565 | 1.532 | 92 | 167 | 126 | 646 | 100,0 (100,0–100,0) | 7.938 | 0 |
| 10.000 | `phase-1` | 315.879 | 5.290 | 92 | 176 | 121 | 1.011 | 64,5 (58,6–66,3) | 8.419 | 0 |
| 10.000 | `main` | 348.676 | 5.608 | 93 | 181 | 111 | 928 | 67,1 (54,9–71,9) | 9.479 | 0 |

## Phụ lục C. Các cấu hình admission control đã thử

Mỗi dòng so với mốc không giới hạn trong cùng session, ở tải đăng ký (mục 5.2.2). Tên cấu hình ghi theo thứ tự đăng nhập / ghi / đọc. Ngày 02/12 đo sau khi đã nâng giới hạn kết nối Tomcat, ba ngày còn lại đo trước đó.

| Ngày | Cấu hình | VU | Enroll-201/s | Tới 201 p95 | p95 | Bị 429 (%) |
| --- | --- | ---: | --- | --- | --- | ---: |
| 25/11 | `2/16/32` | 3.000 | −57,4% (kém hơn) | +72,9% (kém hơn) | −82,6% (tốt hơn) | 56,3 |
| 25/11 | `2/16/32` | 10.000 | −41,4% (kém hơn) | +1,9% (trong sai lệch) | −77,5% (tốt hơn) | 58,7 |
| 25/11 | `3/24/32` | 3.000 | −42,0% (kém hơn) | +65,5% (kém hơn) | −80,7% (tốt hơn) | 55,6 |
| 25/11 | `3/24/32` | 10.000 | −22,2% (trong sai lệch) | +2,9% (trong sai lệch) | −76,8% (tốt hơn) | 57,5 |
| 25/11 | `4/32/64` | 3.000 | −44,9% (kém hơn) | +68,2% (kém hơn) | −81,8% (tốt hơn) | 55,8 |
| 25/11 | `4/32/64` | 10.000 | −27,0% (trong sai lệch) | +9,7% (trong sai lệch) | −76,4% (tốt hơn) | 56,5 |
| 26/11 | `3/32/32` | 3.000 | −29,5% (kém hơn) | +72,2% (kém hơn) | −85,0% (tốt hơn) | 56,9 |
| 26/11 | `3/32/32` | 10.000 | −6,5% (trong sai lệch) | +12,5% (trong sai lệch) | −75,1% (tốt hơn) | 61,0 |
| 26/11 | `3/40/32` | 3.000 | −23,6% (kém hơn) | +63,1% (kém hơn) | −85,3% (tốt hơn) | 60,3 |
| 26/11 | `3/40/32` | 10.000 | +14,5% (trong sai lệch) | −0,8% (trong sai lệch) | −78,1% (tốt hơn) | 65,4 |
| 26/11 | `3/48/32` | 3.000 | −17,2% (trong sai lệch) | +53,6% (kém hơn) | −82,8% (tốt hơn) | 62,3 |
| 26/11 | `3/48/32` | 10.000 | +28,6% (tốt hơn) | −2,0% (trong sai lệch) | −79,9% (tốt hơn) | 68,5 |
| 26/11 | `3/48/48` | 3.000 | −26,7% (kém hơn) | +73,0% (kém hơn) | −82,1% (tốt hơn) | 58,5 |
| 26/11 | `3/48/48` | 10.000 | +4,9% (trong sai lệch) | +3,4% (trong sai lệch) | −77,3% (tốt hơn) | 63,4 |
| 27/11 | `3/64/32` | 3.000 | −10,8% (kém hơn) | +30,7% (kém hơn) | −84,5% (tốt hơn) | 65,2 |
| 27/11 | `3/64/32` | 10.000 | +27,2% (tốt hơn) | −12,1% (trong sai lệch) | −73,8% (tốt hơn) | 70,4 |
| 27/11 | `3/96/32` | 3.000 | −7,8% (trong sai lệch) | +1,2% (trong sai lệch) | −80,5% (tốt hơn) | 65,7 |
| 27/11 | `3/96/32` | 10.000 | +44,2% (tốt hơn) | −18,6% (trong sai lệch) | −78,5% (tốt hơn) | 74,3 |
| 02/12 | `3/64/32` | 3.000 | −9,6% (kém hơn) | +18,1% (kém hơn) | −85,3% (tốt hơn) | 65,7 |
| 02/12 | `3/64/32` | 10.000 | +45,1% (trong sai lệch) | +35,8% (trong sai lệch) | −69,9% (tốt hơn) | 68,7 |
| 02/12 | `3/96/32` | 3.000 | −5,8% (kém hơn) | −6,3% (trong sai lệch) | −81,5% (tốt hơn) | 67,1 |
| 02/12 | `3/96/32` | 10.000 | +66,4% (tốt hơn) | +26,1% (trong sai lệch) | −74,0% (tốt hơn) | 72,4 |
