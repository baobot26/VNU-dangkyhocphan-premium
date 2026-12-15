## 5.2. Kiểm soát tiếp nhận (Admission control)

### Mục tiêu và thiết kế

Trước khi tối ưu, toàn bộ 200 luồng của Tomcat nhận mọi yêu cầu đến mà không phân tách theo loại công việc trên máy chủ 4 vCPU. Khi lượng truy cập tăng mạnh, các yêu cầu đăng nhập (chạy thuật toán băm bcrypt tốn gần 100 ms CPU mỗi lượt), đăng ký hoặc hủy học phần và tra cứu lớp cùng tranh chấp CPU và 20 kết nối cơ sở dữ liệu. Hệ quả là hàng đợi phình lớn và độ trễ của toàn bộ hệ thống tăng theo.

Để kiểm soát tải ngay tại cổng vào, hệ thống bổ sung lớp kiểm soát tiếp nhận `AdmissionController` đặt trong bộ lọc bảo mật `ApiSecurityFilter`, chạy ngay sau bộ giới hạn theo địa chỉ IP và trước bước xác thực JWT cũng như mọi truy vấn cơ sở dữ liệu. Các yêu cầu tới `/api/v1/` được chia thành ba nhóm độc lập, mỗi nhóm gắn một `Semaphore` riêng:

- Nhóm đăng nhập: `POST /auth/login`.
- Nhóm ghi: `POST /enrollments` và `DELETE /enrollments/{enrollmentId}`.
- Nhóm đọc: mọi yêu cầu `GET` dưới `/api/v1/` trừ `/api/v1/health`.

Endpoint `/api/v1/health` và hai thao tác quản trị `PUT /admin/sections/{sectionId}`, `PUT /admin/registration` không bị giới hạn để đảm bảo khả năng giám sát và xử lý sự cố khi hệ thống bận. Khi một nhóm hết suất xử lý đồng thời, `tryAcquire()` từ chối ngay lập tức bằng mã HTTP 429 (`RATE_LIMITED`) kèm header `Retry-After` là 3 giây với đăng nhập và 1 giây với hai nhóm còn lại. Hệ thống chủ động không dùng hàng đợi chờ vì yêu cầu nằm chờ vẫn giữ luồng Tomcat, dễ làm một nhóm đang nghẽn kéo cạn luồng của hai nhóm kia. Giá trị cấu hình bằng 0 sẽ tắt giới hạn cho nhóm tương ứng thông qua ba biến môi trường `ADMIT_LOGIN`, `ADMIT_WRITE` và `ADMIT_READ`.

### Thử nghiệm giới hạn cả ba nhóm trên tải đăng ký

Nhóm đo trên cùng máy Kaggle 4 vCPU, 31,3 GB RAM (chạy chung backend OpenJDK 21, PostgreSQL 16 và k6 0.54.0). Dữ liệu mẫu gồm 10.000 sinh viên, 36 lớp học phần với tổng 2.332 chỗ. Mỗi biến thể chạy ba lần đan xen ở hai mức 3.000 VU và 10.000 VU, có warm-up 50 VU trong 20 giây. Tốc độ đăng nhập được rải ở mức 12 lượt mỗi giây, tương ứng cửa sổ đăng nhập 250 giây ở 3.000 VU và 834 giây ở 10.000 VU, sau đó toàn bộ VU đồng loạt bước vào giai đoạn đăng ký. Trong mọi phép đo của dự án, một thay đổi chỉ được coi là khác biệt thực sự khi khoảng cách giữa hai trung vị lớn hơn độ rộng min–max lớn nhất của hai biến thể và hai khoảng giá trị không chồng lên nhau.

Ba phiên đo ngày 25/11 (`2/16/32`, `3/24/32`, `4/32/64`), ngày 26/11 (`3/32/32`, `3/40/32`, `3/48/32`, `3/48/48`) và ngày 27/11 (`3/64/32`, `3/96/32`) đều chạy trên commit `7492507`, trước khi nâng giới hạn kết nối của Tomcat lên 20.000. Do Tomcat vẫn giữ ngưỡng mặc định 8.192 kết nối, ở mức 10.000 VU tất cả biến thể đều phát sinh từ 2.774 đến 3.556 yêu cầu không nhận được phản hồi và tỷ lệ lỗi kết nối 1,2–3,2%. Bảng dưới tóm tắt mốc không giới hạn và các cấu hình tiêu biểu từ ba phiên đo (giá trị là trung vị và khoảng min–max của ba lần chạy).

| Phiên đo và cấu hình | VU | req/s | Rush p95 (ms) | Enroll-201/s | Tới 201 p95 (ms) | Bị 429 (%) | Lỗi (%) | Bất biến |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 25/11 · Không giới hạn | 3.000 | 875,7 (848,7–885,1) | 5.103 (4.596–5.286) | 189,1 (178,5–191,5) | 5.242 (4.606–5.315) | 0,0 | 0,0 | PASS |
| 25/11 · `3/24/32` | 3.000 | 1.934,6 (1.824,2–2.027,8) | 987 (776–1.378) | 109,6 (108,6–111,7) | 8.674 (8.569–9.472) | 55,6 | 0,0 | PASS |
| 26/11 · Không giới hạn | 3.000 | 876,3 (860,6–1.020,5) | 4.826 (4.277–4.840) | 193,4 (182,4–224,6) | 4.714 (4.714–5.269) | 0,0 | 0,0 | PASS |
| 26/11 · `3/48/32` | 3.000 | 1.925,4 (1.894,9–1.970,0) | 828 (684–846) | 160,1 (149,3–166,0) | 7.239 (7.090–7.422) | 62,3 | 0,0 | PASS |
| 27/11 · Không giới hạn | 3.000 | 897,0 (838,7–902,9) | 4.803 (4.682–4.930) | 191,2 (176,6–196,2) | 4.884 (4.844–4.950) | 0,0 | 0,0 | PASS |
| 27/11 · `3/96/32` | 3.000 | 1.884,1 (1.648,8–1.945,1) | 936 (743–1.446) | 176,4 (144,2–188,3) | 4.942 (3.921–6.870) | 65,7 | 0,0 | PASS |
| 26/11 · Không giới hạn | 10.000 | 1.028,1 (997,1–1.127,4) | 14.724 (13.543–15.219) | 92,9 (89,6–101,5) | 18.832 (15.998–19.561) | 0,0 | 3,2 | PASS |
| 26/11 · `3/48/32` | 10.000 | 2.424,0 (2.281,6–2.518,9) | 2.953 (2.946–3.508) | 119,5 (112,7–119,7) | 18.463 (17.031–20.290) | 68,5 | 1,5 | PASS |
| 27/11 · Không giới hạn | 10.000 | 1.128,8 (1.096,7–1.182,3) | 12.626 (11.509–14.419) | 106,1 (104,9–109,1) | 20.074 (16.854–21.268) | 0,0 | 3,0 | PASS |
| 27/11 · `3/96/32` | 10.000 | 2.638,6 (2.452,3–2.684,2) | 2.710 (2.665–3.366) | 152,9 (147,6–160,4) | 16.345 (14.683–16.783) | 74,3 | 1,2 | PASS |

Ở mức 3.000 VU, giới hạn ba nhóm kéo rush p95 giảm khoảng 80–85% (vượt sai lệch) và tăng tổng `req/s` hơn gấp đôi. Tuy nhiên phần lớn lưu lượng tăng thêm đến từ các phản hồi 429 được trả về rất nhanh (chiếm 55,6–65,7% tổng yêu cầu). Khi tính từ góc nhìn người dùng, số lượt đăng ký thành công mỗi giây (`Enroll-201/s`) giảm 42,0–57,4% trong phiên 25/11 (vượt sai lệch) và vẫn thấp hơn 17,2% (trong sai lệch) khi nới nhóm ghi lên 48 suất ở phiên 26/11, đồng thời thời gian tới phản hồi 201 p95 tăng từ 4.714 lên 7.239 ms (+53,6%, vượt sai lệch) vì máy khách bị từ chối nhiều lần và phải đợi `Retry-After` cộng độ trễ ngẫu nhiên trước khi gửi lại. Khi tiếp tục nới nhóm ghi lên 64 và 96 suất trong phiên 27/11, `3/64/32` vẫn giảm `Enroll-201/s` 10,8% và tăng thời gian tới 201 p95 thêm 30,7% (đều vượt sai lệch); chỉ `3/96/32` đưa hai chỉ số này về trong sai lệch (-7,8% và +1,2%) nhưng vẫn không cải thiện được thời gian tới 201 p95.

Ở mức 10.000 VU, nới nhóm ghi giúp nâng rõ `Enroll-201/s` (+28,6% ở `3/48/32` ngày 26/11; +27,2% ở `3/64/32` và +44,2% ở `3/96/32` ngày 27/11, đều vượt sai lệch) cùng rush p95 giảm 73,8–79,9% (vượt sai lệch), chủ yếu nhờ giới hạn nhóm đọc (32 suất) dồn phần lớn tỷ lệ từ chối 429 (68,5–74,3%) sang các yêu cầu đọc để nhường tài nguyên cho đường ghi. Dù vậy, thời gian tới 201 p95 ở 10.000 VU vẫn không cải thiện vượt sai lệch ở bất kỳ cấu hình nào (`3/96/32` giảm 18,6% nhưng nằm trong sai lệch). Trong lượt `4/32/64` ở 10.000 VU ngày 25/11 có ghi nhận một lần `replay_mismatch`; bảy bất biến dữ liệu vẫn đạt, và nguyên nhân đến từ kịch bản kiểm thử cũ xem phản hồi mất kết nối (`status = 0` do chạm giới hạn kết nối Tomcat) là một lần phát lại không khớp. Các phép đo chi tiết hơn, bao gồm đủ cả ba phiên 25/11, 26/11 và 27/11, được ghi tại [báo cáo thử nghiệm kiểm soát tiếp nhận trên tải đăng ký](B-rush-report.md).

### Thử nghiệm chỉ giới hạn nhóm đăng nhập

Kết quả các phép đo đầu tháng 12 cho thấy lợi ích lớn nhất của kiểm soát tiếp nhận xuất hiện khi đăng nhập diễn ra song song với đăng ký. Vì giới hạn nhóm ghi và nhóm đọc làm giảm hiệu quả đăng ký trong lúc cao điểm, nhóm thực hiện thêm hai phiên đo ngày 08/12 trên nhánh `main` (commit `d596c3c`, đã bật giới hạn kết nối Tomcat, bộ nhớ đệm đọc 1 giây và tối ưu rút ngắn giao dịch đăng ký). Trong hai phiên này, nhóm ghi và đọc để bằng 0 (không giới hạn), chỉ đặt `ADMIT_LOGIN` bằng 3 hoặc 2.

Phiên thứ nhất đo tải đăng ký có rải đăng nhập (12 lượt/giây) ở 3.000 và 10.000 VU ([dữ liệu chi tiết](../load/results/2026-12-08-X1-rush/tables.md)):

| Cấu hình | VU | req/s | Rush p95 (ms) | Enroll-201/s | Tới 201 p95 (ms) | VU có token (%) | Bị 429 (%) | Lỗi (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Không giới hạn | 3.000 | 973,4 (853,1–1.015,8) | 4.243 (3.942–4.874) | 209,0 (181,8–211,7) | 4.564 (3.870–5.203) | 100,0 | 0,0 | 0,0 |
| `ADMIT_LOGIN=3` | 3.000 | 1.035,8 (1.027,6–1.053,9) | 3.819 (3.623–3.879) | 221,0 (214,4–221,2) | 3.820 (3.706–4.209) | 100,0 | 0,0 | 0,0 |
| `ADMIT_LOGIN=2` | 3.000 | 964,5 (882,3–1.026,3) | 4.101 (4.044–4.633) | 207,4 (187,4–216,2) | 4.505 (4.335–4.817) | 100,0 | 0,1 | 0,0 |
| Không giới hạn | 10.000 | 1.178,7 (1.171,2–1.238,1) | 14.726 (13.899–14.931) | 90,9 (89,4–101,6) | 16.578 (15.808–16.978) | 100,0 | 0,0 | 0,0 |
| `ADMIT_LOGIN=3` | 10.000 | 1.168,3 (1.001,6–1.278,5) | 15.729 (12.448–16.995) | 87,4 (76,4–102,2) | 17.238 (14.165–18.897) | 100,0 | 0,0 | 0,0 |
| `ADMIT_LOGIN=2` | 10.000 | 1.118,7 (1.036,8–1.202,4) | 16.539 (15.597–16.600) | 91,4 (79,5–99,9) | 18.576 (17.879–18.844) | 100,0 | 0,0–0,3 | 0,0 |

Trên toàn bộ 18 lượt chạy, tỷ lệ lỗi, số yêu cầu mất phản hồi và `replay_mismatch` đều bằng 0, bảy bất biến dữ liệu đều đạt. Với tốc độ 12 lượt đăng nhập mỗi giây và thời gian băm khoảng 98 ms, số lượt đăng nhập đồng thời trung bình chỉ xấp xỉ 1,2, nên mức 3 suất gần như không bị chạm trần (0 lượt từ chối ở 3.000 VU và 1–5 lượt ở 10.000 VU) và không làm xấu chỉ số nào vượt sai lệch. Ngược lại, mức 2 suất làm tăng thời gian tới 201 p95 thêm 12,0% và rush p95 thêm 12,3% ở 10.000 VU (cả hai đều vượt sai lệch), nên bị loại khỏi phương án giữ lại.

Phiên thứ hai đo kịch bản đăng nhập chồng lên đăng ký ở 3.000 VU: rút cửa sổ đăng nhập xuống 30 giây nhưng kéo dài thời gian giữ tải lên 450 giây (tổng thời gian chạy khoảng 512–520 giây) để theo dõi xem toàn bộ sinh viên có kịp lấy token và đăng ký thành công hay không. Phiên này đồng thời đo thêm cấu hình điều tiết đăng nhập từ phía máy phát tải (cửa sổ 250 giây, tắt mọi giới hạn phía máy chủ) trên cùng commit và cùng máy ([dữ liệu chi tiết](../load/results/2026-12-08-X1-overlap/tables.md)).

| Cấu hình (3.000 VU, giữ tải 450 giây) | req/s | Rush p95 (ms) | Rush p99 (ms) | Enroll-201/s | Tới 201 p95 (ms) | VU có token (%) | VU tới 201 p95 (s) | Không phản hồi | Bị 429 (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Không giới hạn (chồng tải 30 giây) | 1.158,5 (1.150,0–1.163,8) | 2.699 (2.686–2.734) | 6.273 (6.192–6.379) | 245,8 (244,6–246,6) | 2.798 (2.763–2.799) | 100,0 | 127,3 | 366 (223–770) | 0,0 |
| `ADMIT_LOGIN=3` (chồng tải 30 giây) | 1.128,1 (1.094,0–1.147,8) | 1.664 (1.643–1.702) | 2.223 (2.192–2.228) | 268,8 (261,2–273,5) | 1.876 (1.850–1.893) | 83,0 (80,4–84,7) | Chưa đạt 95% | 0 | 26,7 |
| `ADMIT_LOGIN=2` (chồng tải 30 giây) | 1.095,4 (1.094,8–1.121,2) | 1.248 (1.245–1.261) | 1.788 (1.768–1.812) | 264,9 (264,4–271,3) | 1.477 (1.464–1.489) | 64,2 (63,6–66,1) | Chưa đạt 95% | 0 | 33,0 |
| Điều tiết đăng nhập 250 giây (không giới hạn) | 1.364,9 (1.351,8–1.377,3) | 2.501 (2.462–2.566) | 3.496 (3.489–3.552) | 290,4 (287,4–292,8) | 2.696 (2.659–2.748) | 100,0 | 276,4 | 0 | 0,0 |

Khi đặt giới hạn 3 suất đăng nhập, nhóm VU đã lấy được token chạy ổn định hơn hẳn mốc không giới hạn: `Enroll-201/s` tăng 9,4%, rush p95 giảm 38,3%, rush p99 giảm 64,6%, thời gian tới 201 p95 giảm 33,0% (đều vượt sai lệch) và số yêu cầu không phản hồi giảm từ 366 về 0. Tuy vậy, sau gần 9 phút chạy liên tục, mới chỉ có 83,0% VU (2.411–2.541 trên 3.000) lấy được token và 82,7% VU có lượt đăng ký đầu tiên; con số này với mức 2 suất chỉ còn 64,2%. Trong khi đó ở mốc không giới hạn, toàn bộ 3.000 VU đều đăng nhập xong (p95 đạt ở giây thứ 96,9) và 95% VU hoàn thành lượt đăng ký đầu tiên ở giây 127,3.

Nguyên nhân nằm ở việc tranh chấp CPU dùng chung. Khi các VU đầu tiên có token và bắt đầu vòng lặp đăng ký – hủy mà không bị giới hạn nhóm ghi/đọc, CPU toàn máy lập tức chạm ngưỡng 96–97% (Java khoảng 179–183%, PostgreSQL khoảng 113–115%, k6 khoảng 80%). Ba luồng đăng nhập bị đói CPU nên thời gian xử lý mỗi lượt đăng nhập kéo dài từ 91 ms (khi không chồng tải) lên khoảng 610 ms. Theo định luật Little, 3 suất với thời gian xử lý 0,61 giây tạo ra trần thông lượng khoảng 4,9 lượt đăng nhập mỗi giây, tương đương khoảng 2.530 VU trong 516 giây, khớp trực tiếp với số đo thực tế. Giảm `Retry-After` không giải quyết được trần này vì cả 3 suất đã bão hòa liên tục suốt phiên đo (hơn 201.000 yêu cầu bị trả 429).

Ngược lại, phương án điều tiết đăng nhập từ phía máy phát tải (rải đều trong 250 giây) đạt toàn bộ ngưỡng chất lượng ở 3.000 VU với 100% VU có token và 100% VU đăng ký thành công, không có yêu cầu mất phản hồi và tăng `Enroll-201/s` thêm 18,1% so với kịch bản chồng tải. Đánh đổi là mốc thời gian để 95% VU đăng ký xong lùi từ 127,3 giây lên 276,4 giây do các lượt đăng nhập được giãn đều từ đầu.

### Đánh đổi và quyết định

Kiểm soát tiếp nhận bảo vệ được độ trễ và tránh sập tải cho nhóm yêu cầu được chấp nhận, nhưng đổi lại người dùng ngoài giới hạn phải nhận mã 429 và thử lại nhiều lần. Trên một máy đơn 4 vCPU, việc tách suất xử lý bằng semaphore chỉ là cơ chế cô lập bán phần vì các nhóm vẫn dùng chung CPU, 200 luồng Tomcat và 20 kết nối cơ sở dữ liệu; khi giới hạn quá chặt ở nhóm đăng nhập trong lúc nhóm ghi chạy hết công suất, chính nhóm bị giới hạn lại chịu chậm kéo dài và gây đói tài nguyên cho sinh viên đến sau.

Cả hai cấu hình (giới hạn ba nhóm và chỉ giới hạn đăng nhập) đều không đáp ứng đầy đủ tiêu chí chấp nhận khi xét đồng thời tốc độ đăng ký và độ bao phủ người dùng. Nhóm giữ nguyên mã nguồn kiểm soát tiếp nhận cùng ba biến môi trường `ADMIT_LOGIN`, `ADMIT_WRITE`, `ADMIT_READ` để có thể bật nhanh không cần build lại khi cần phòng vệ sự cố, nhưng đặt giá trị mặc định bằng 0 (tắt) trong cấu hình triển khai cuối cùng.

---

## 5.4. Ánh xạ lỗi cạn kết nối cơ sở dữ liệu sang HTTP 503

### Vấn đề và bằng chứng từ phép đo

Trong các lượt thử tải ở 10.000 VU (phiên nâng giới hạn kết nối Tomcat ngày 24/11 và phiên đo kiểm soát tiếp nhận ngày 26/11), log ứng dụng ghi nhận hiện tượng hai loại lỗi có cùng nguyên nhân gốc lại trả về hai mã HTTP khác nhau. Pool kết nối HikariCP có kích thước mặc định 20 kết nối và thời gian chờ tối đa 5 giây (`connection-timeout: 5000`). Khi cả 20 kết nối bận liên tục quá 5 giây:

- Với các truy vấn đọc chạy ngoài giao dịch, Spring JDBC ném `CannotGetJdbcConnectionException`. Ngoại lệ này kế thừa `DataAccessException` nên `ApiExceptionHandler` bắt được, ghi log `databaseFailure` và trả về HTTP 503 (`SERVICE_UNAVAILABLE`) để báo cho máy khách rằng dịch vụ tạm bận và có thể gửi lại.
- Với các thao tác ghi mở giao dịch (`POST /enrollments`, `DELETE /enrollments/{enrollmentId}`), `TransactionTemplate` ném `CannotCreateTransactionException`. Ngoại lệ này không kế thừa `DataAccessException` nên lọt xuống nhánh bắt `Exception` chung, ghi log `internalFailure=CannotCreateTransactionException` và trả về HTTP 500 (`INTERNAL_ERROR`).

Trả về 500 cho một lỗi cạn kết nối tạm thời làm lệch ngữ nghĩa HTTP: máy khách không phân biệt được lỗi quá tải có thể thử lại an toàn với lỗi lập trình nội bộ, đồng thời làm sai lệch thống kê sự cố ở phía vận hành.

### Thay đổi và kiểm thử

Nhóm bổ sung `CannotCreateTransactionException` vào cùng trình xử lý lỗi cơ sở dữ liệu trong `ApiExceptionHandler` để trả về HTTP 503 với mã `SERVICE_UNAVAILABLE`, thông điệp hướng dẫn thử lại và ghi log thống nhất dưới nhãn `databaseFailure` (không in chi tiết ngoại lệ JDBC ra log hay phản hồi để tránh lộ thông tin kết nối).

Để kiểm chứng đúng cơ chế định tuyến ngoại lệ của Spring MVC, nhóm viết bài kiểm thử `ApiExceptionHandlerTest` dùng `MockMvcBuilders.standaloneSetup(...).setControllerAdvice(new ApiExceptionHandler())` kèm một controller nhỏ giả lập việc ném `CannotCreateTransactionException` và `DataAccessResourceFailureException`. Cách kiểm thử này đi qua trọn vẹn cơ chế ánh xạ `@ExceptionHandler` (khác với gọi trực tiếp hàm Java vốn không kiểm tra được cấu hình annotation). Trước khi sửa, bài kiểm thử thất bại với mã 500; sau khi sửa, toàn bộ bộ kiểm thử Maven (42 bài kiểm thử đơn vị và tích hợp) đều đạt.

### Kết quả thực tế và đánh đổi

Trong phiên đo chồng tải ngày 08/12 (3.000 VU, giữ tải 450 giây, hơn 6,9 triệu yêu cầu trên bốn cấu hình), xảy ra ba lần cạn thời gian chờ kết nối: hai lần ở cấu hình rải đăng nhập và một lần ở cấu hình giới hạn 3 suất đăng nhập ([bảng ngoại lệ](../load/results/2026-12-08-X1-overlap/failures.csv)). Cả ba lần đều được ghi log là `databaseFailure=CannotCreateTransactionException` và trả về HTTP 503, số lỗi `internalFailure` bằng 0.

Thay đổi này không phát sinh thêm chi phí hiệu năng hay đánh đổi nghiệp vụ. Lợi ích đạt được là tính nhất quán khi hệ thống gặp quá tải tạm thời: giao dịch chưa kịp mở nên không làm thay đổi dữ liệu, và máy khách có thể gửi lại yêu cầu đăng ký an toàn với cùng `Idempotency-Key`.
