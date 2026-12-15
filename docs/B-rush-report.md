# Kiểm soát tiếp nhận (Admission control) trên tải đăng ký và tải chồng

Tài liệu tổng hợp toàn bộ các phiên đo kiểm soát tiếp nhận của backend trên cùng phần cứng Kaggle (4 vCPU, 31,3 GB RAM, chạy chung OpenJDK 21, PostgreSQL 16 và k6 0.54.0). Mọi bảng số liệu ghi trung vị cùng khoảng nhỏ nhất–lớn nhất của ba lần chạy đan xen trong cùng phiên đo. Một chỉ số chỉ được tính là cải thiện hoặc kém đi thực sự khi khoảng cách giữa hai trung vị lớn hơn độ rộng min–max lớn nhất của hai cấu hình và hai khoảng giá trị không chồng nhau.

Các cấu hình ba nhóm được ký hiệu theo bộ `đăng nhập / ghi / đọc` (tương ứng ba biến môi trường `ADMIT_LOGIN`, `ADMIT_WRITE`, `ADMIT_READ`). Đặt bằng 0 tương đương tắt giới hạn cho nhóm đó.

## 1. Thử nghiệm giới hạn ba nhóm ngày 25/11

### Thiết lập

Phiên đo so sánh cấu hình không giới hạn (`0/0/0`) với ba bộ giới hạn `2/16/32`, `3/24/32` và `4/32/64` trên cùng commit `749250759218d1800f7c1b84c5dd49a142c51a0b`. Kịch bản dùng `full_scenario.js` với dữ liệu mẫu 10.000 sinh viên, 36 lớp học phần và 2.332 chỗ; mỗi lượt có warm-up 50 VU trong 20 giây. Tốc độ đăng nhập đặt ở 12 lượt/giây, tương ứng cửa sổ đăng nhập 250 giây ở 3.000 VU và 834 giây ở 10.000 VU. Dữ liệu đầy đủ lưu tại [load/results/2026-11-25-B-rush/](../load/results/2026-11-25-B-rush/).

Phiên đo này và hai phiên ngày 26/11, 27/11 chạy trước khi nâng giới hạn kết nối của Tomcat (không cấu hình `SERVER_TOMCAT_*`, nên Tomcat giữ ngưỡng mặc định 8.192 kết nối và hàng đợi accept 100). Vì vậy, ở mức 10.000 VU số yêu cầu không nhận được phản hồi và tỷ lệ lỗi 1,2–3,2% phát sinh chủ yếu từ trần kết nối của Tomcat chứ không phải do ứng dụng sập.

### Kết quả ở 3.000 VU

| Cấu hình | req/s | Rush p95 (ms) | Enroll-201/s | Tới 201 p95 (ms) | Bị 429 (%) | 5xx | Bất biến |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Không giới hạn | 875,7 (848,7–885,1) | 5.103 (4.596–5.286) | 189,1 (178,5–191,5) | 5.242 (4.606–5.315) | 0,0 | 0 | PASS |
| `2/16/32` | 2.025,3 (1.972,2–2.046,5) | 888 (880–963) | 80,6 (77,3–82,2) | 9.063 (9.022–9.227) | 56,3 (56,0–57,7) | 0 | PASS |
| `3/24/32` | 1.934,6 (1.824,2–2.027,8) | 987 (776–1.378) | 109,6 (108,6–111,7) | 8.674 (8.569–9.472) | 55,6 (55,4–56,3) | 0 | PASS |
| `4/32/64` | 1.972,0 (1.771,2–1.975,9) | 929 (887–1.406) | 104,3 (94,2–110,7) | 8.815 (8.767–9.633) | 55,8 (54,7–56,8) | 0 | PASS |

### Kết quả ở 10.000 VU

| Cấu hình | req/s | Rush p95 (ms) | Rush p99 (ms) | Enroll-201/s | Tới 201 p95 (ms) | Lỗi (%) | Bị 429 (%) | Không phản hồi | Bất biến |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Không giới hạn | 992,7 (923,4–1.124,0) | 16.780 (12.281–17.404) | 19.547 (15.148–20.300) | 92,9 (80,0–105,3) | 21.118 (19.689–24.011) | 3,2 (3,0–4,0) | 0,0 | 3.442 (2.857–3.565) | PASS |
| `2/16/32` | 2.192,2 (1.866,8–2.415,4) | 3.779 (3.257–4.892) | 4.648 (4.105–5.962) | 54,5 (53,4–54,8) | 21.520 (19.665–21.555) | 1,5 (1,2–1,7) | 58,7 (56,9–59,1) | 3.085 (2.597–3.691) | PASS |
| `3/24/32` | 2.080,8 (1.989,4–2.100,2) | 3.891 (3.700–4.019) | 5.822 (5.129–6.175) | 72,3 (71,9–77,0) | 21.723 (20.970–23.298) | 1,3 (1,0–1,5) | 57,5 (55,8–58,3) | 2.774 (2.023–2.838) | PASS |
| `4/32/64` | 1.929,2 (1.898,3–2.089,1) | 3.952 (3.853–3.979) | 4.846 (4.328–5.200) | 67,8 (64,9–70,0) | 23.162 (22.631–25.456) | 1,7 (1,4–1,9) | 56,5 (55,7–56,8) | 3.556 (2.644–3.632) | PASS |

Cả ba cấu hình đều giảm sâu rush p95 (giảm 80,7–82,6% ở 3.000 VU và 76,4–77,5% ở 10.000 VU, vượt sai lệch) nhờ từ chối sớm hơn một nửa lượng yêu cầu. Ngược lại, ở 3.000 VU cả ba đều làm `Enroll-201/s` giảm 42,0–57,4% và thời gian tới 201 p95 tăng 65,5–72,9% (đều vượt sai lệch). Ở 10.000 VU, `2/16/32` làm giảm `Enroll-201/s` 41,4% (vượt sai lệch), còn hai cấu hình kia giảm trong sai lệch và không cấu hình nào cải thiện được thời gian tới 201 p95.

Trong lượt chạy `run-B-4-32-64-10000-r1` có ghi nhận 1 trường hợp `replay_mismatch` trên tổng 1.301 lượt phát lại, trong khi bảy bất biến dữ liệu sau lượt chạy vẫn đạt. Nguyên nhân đến từ điều kiện `again.status !== 429 && again.status < 500` trong kịch bản `full_scenario.js`: khi một yêu cầu phát lại bị rớt kết nối do trần 8.192 kết nối của Tomcat (`status = 0`, lượt này có 2.644 yêu cầu không phản hồi), điều kiện trên vẫn cho là phản hồi hợp lệ nhưng thiếu header `X-Idempotent-Replay` nên cộng nhầm 1 lần không khớp. Ngoài ra, nhóm không giới hạn ở 10.000 VU ghi nhận 1 ngoại lệ `internalFailure=CannotCreateTransactionException` khi pool 20 kết nối hết thời gian chờ.

## 2. Nới giới hạn nhóm ghi ngày 26/11

### Thiết lập

Để kiểm tra liệu mức giới hạn ghi 16–32 có quá chặt hay không, phiên đo ngày 26/11 giữ nguyên commit `749250759218d1800f7c1b84c5dd49a142c51a0b`, dữ liệu mẫu và kịch bản, chỉ nới số suất ghi lên 32, 40 và 48 (`3/32/32`, `3/40/32`, `3/48/32`, `3/48/48`). Phiên này vẫn chưa bật giới hạn kết nối Tomcat 20.000. Dữ liệu đầy đủ lưu tại [load/results/2026-11-26-B-rush/](../load/results/2026-11-26-B-rush/).

### Kết quả ở 3.000 VU

| Cấu hình | req/s | Rush p95 (ms) | Rush p99 (ms) | Enroll-201/s | Tới 201 p95 (ms) | Bị 429 (%) | 5xx | Bất biến |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Không giới hạn | 876,3 (860,6–1.020,5) | 4.826 (4.277–4.840) | 6.032 (5.318–6.433) | 193,4 (182,4–224,6) | 4.714 (4.714–5.269) | 0,0 | 0 | PASS |
| `3/32/32` | 1.992,5 (1.920,9–2.021,1) | 724 (615–906) | 1.526 (1.364–1.701) | 136,5 (126,2–137,1) | 8.119 (7.924–8.354) | 56,9 (56,2–58,1) | 0 | PASS |
| `3/40/32` | 1.984,2 (1.841,9–2.019,8) | 707 (675–920) | 1.159 (1.086–1.417) | 147,8 (131,1–156,7) | 7.689 (7.478–8.058) | 60,3 (58,6–62,7) | 0 | PASS |
| `3/48/32` | 1.925,4 (1.894,9–1.970,0) | 828 (684–846) | 1.373 (1.297–1.410) | 160,1 (149,3–166,0) | 7.239 (7.090–7.422) | 62,3 (61,1–64,1) | 0 | PASS |
| `3/48/48` | 1.927,0 (1.874,8–1.957,8) | 863 (793–929) | 1.301 (1.182–1.540) | 141,8 (125,7–142,6) | 8.154 (7.969–8.267) | 58,5 (58,3–61,8) | 0 | PASS |

### Kết quả ở 10.000 VU

| Cấu hình | req/s | Rush p95 (ms) | Rush p99 (ms) | Enroll-201/s | Tới 201 p95 (ms) | Lỗi (%) | Bị 429 (%) | Không phản hồi | Bất biến |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Không giới hạn | 1.028,1 (997,1–1.127,4) | 14.724 (13.543–15.219) | 18.450 (18.272–31.261) | 92,9 (89,6–101,5) | 18.832 (15.998–19.561) | 3,2 (2,9–3,4) | 0,0 | 3.114 (2.803–3.680) | PASS |
| `3/32/32` | 2.099,4 (1.876,6–2.234,4) | 3.671 (3.564–4.546) | 5.017 (4.341–5.103) | 86,8 (84,9–92,3) | 21.186 (20.889–23.321) | 1,6 (1,1–1,7) | 61,0 (56,8–61,2) | 3.256 (2.233–3.535) | PASS |
| `3/40/32` | 2.335,7 (2.161,5–2.395,6) | 3.219 (2.944–4.104) | 3.896 (3.497–5.193) | 106,4 (98,3–112,2) | 18.676 (18.576–20.097) | 1,5 (1,2–1,5) | 65,4 (64,3–65,5) | 3.474 (2.662–3.513) | PASS |
| `3/48/32` | 2.424,0 (2.281,6–2.518,9) | 2.953 (2.946–3.508) | 3.721 (3.475–4.176) | 119,5 (112,7–119,7) | 18.463 (17.031–20.290) | 1,5 (1,2–1,6) | 68,5 (65,9–69,0) | 3.506 (2.922–3.619) | PASS |
| `3/48/48` | 2.223,2 (2.129,1–2.290,1) | 3.340 (3.305–3.840) | 4.632 (4.609–5.032) | 97,5 (97,1–100,0) | 19.475 (19.218–20.186) | 1,5 (1,4–1,7) | 63,4 (61,0–64,5) | 3.322 (3.195–3.463) | PASS |

Nới nhóm ghi giúp `3/48/32` trở thành cấu hình tốt nhất trong phiên đo này. Tại 10.000 VU, `3/48/32` tăng `Enroll-201/s` thêm 28,6% (vượt sai lệch) và giảm rush p95 79,9% (vượt sai lệch). Tại 3.000 VU, `Enroll-201/s` giảm 17,2% (trong sai lệch) nhưng thời gian tới 201 p95 vẫn tăng 53,6% (từ 4.714 lên 7.239 ms, vượt sai lệch). Ở mốc không giới hạn tại 10.000 VU, log tiếp tục ghi nhận 1 lần `internalFailure=CannotCreateTransactionException` và 1 lần `databaseFailure=CannotGetJdbcConnectionException`. Toàn bộ lượt chạy có `replay_mismatch = 0` và bảy bất biến đều đạt.

## 3. Nới nhóm ghi lên 64 và 96 suất ngày 27/11

### Thiết lập

Do `3/48/32` ở phiên 26/11 vẫn còn làm tăng thời gian tới 201 p95 tại 3.000 VU, phiên đo ngày 27/11 tiếp tục nới nhóm ghi lên 64 và 96 suất (`3/64/32` và `3/96/32`) trên cùng commit `749250759218d1800f7c1b84c5dd49a142c51a0b`, giữ nguyên dữ liệu mẫu, kịch bản và chưa bật giới hạn kết nối Tomcat 20.000. Dữ liệu đầy đủ lưu tại [load/results/2026-11-27-B-rush/](../load/results/2026-11-27-B-rush/).

### Kết quả ở 3.000 VU

| Cấu hình | req/s | Rush p95 (ms) | Rush p99 (ms) | Enroll-201/s | Tới 201 p95 (ms) | Bị 429 (%) | 5xx | Bất biến |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Không giới hạn | 897,0 (838,7–902,9) | 4.803 (4.682–4.930) | 6.455 (5.686–6.529) | 191,2 (176,6–196,2) | 4.884 (4.844–4.950) | 0,0 | 0 | PASS |
| `3/64/32` | 1.917,5 (1.896,8–1.952,5) | 745 (621–814) | 1.204 (958–1.316) | 170,5 (165,6–173,3) | 6.384 (6.200–6.612) | 65,2 (64,8–65,8) | 0 | PASS |
| `3/96/32` | 1.884,1 (1.648,8–1.945,1) | 936 (743–1.446) | 1.581 (1.213–2.232) | 176,4 (144,2–188,3) | 4.942 (3.921–6.870) | 65,7 (64,9–68,6) | 0 | PASS |

### Kết quả ở 10.000 VU

| Cấu hình | req/s | Rush p95 (ms) | Rush p99 (ms) | Enroll-201/s | Tới 201 p95 (ms) | Lỗi (%) | Bị 429 (%) | Không phản hồi | Bất biến |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Không giới hạn | 1.128,8 (1.096,7–1.182,3) | 12.626 (11.509–14.419) | 15.183 (14.726–16.383) | 106,1 (104,9–109,1) | 20.074 (16.854–21.268) | 3,0 (3,0–3,2) | 0,0 | 3.272 (3.154–3.571) | PASS |
| `3/64/32` | 2.380,1 (2.374,0–2.425,4) | 3.303 (3.059–3.570) | 4.299 (3.612–5.255) | 134,9 (129,5–138,0) | 17.635 (16.600–18.086) | 1,2 (1,2–1,5) | 70,4 (69,1–70,5) | 2.918 (2.837–3.538) | PASS |
| `3/96/32` | 2.638,6 (2.452,3–2.684,2) | 2.710 (2.665–3.366) | 3.705 (3.660–5.221) | 152,9 (147,6–160,4) | 16.345 (14.683–16.783) | 1,2 (1,1–1,4) | 74,3 (73,1–74,3) | 2.891 (2.854–3.570) | PASS |

Tiếp tục nới nhóm ghi giúp `3/96/32` đạt mức cao nhất trong nhóm thử nghiệm ba tham số: tại 10.000 VU, `Enroll-201/s` tăng từ 106,1 lên 152,9 (+44,2%, vượt sai lệch) và rush p95 giảm từ 12.626 xuống 2.710 ms (-78,5%, vượt sai lệch), còn ở `3/64/32` là +27,2% và -73,8%. Tuy vậy, thời gian tới 201 p95 ở 10.000 VU chỉ giảm trong sai lệch (-12,1% ở `3/64/32` và -18,6% ở `3/96/32`). Tại 3.000 VU, `3/64/32` vẫn kém hơn vượt sai lệch ở cả `Enroll-201/s` (-10,8%) lẫn thời gian tới 201 p95 (+30,7%); còn `3/96/32` đưa hai chỉ số này về trong sai lệch (-7,8% và +1,2%, dải tới 201 p95 trải rộng 3.921–6.870 ms) nên không cải thiện được thời gian tới 201 p95. Khi nới nhóm ghi lên 96 suất nhưng giữ nhóm đọc ở 32, phần lớn phản hồi 429 chuyển sang nhóm đọc (chiếm khoảng 72–90% tổng số lượt bị từ chối ở `3/96/32`), đẩy tỷ lệ 429 chung lên 65,7–74,3%. Toàn bộ 18 lượt chạy có 0 lỗi 5xx, `replay_mismatch = 0` và bảy bất biến dữ liệu đều đạt.

## 4. Thử nghiệm chỉ giới hạn nhóm đăng nhập ngày 08/12

Sau khi gộp các cải tiến nâng giới hạn kết nối Tomcat lên 20.000, bật bộ nhớ đệm đọc 1 giây mặc định, ánh xạ `CannotCreateTransactionException` sang mã 503 và rút ngắn thời gian giữ khóa trong giao dịch đăng ký (commit `d596c3c3f9727cfac88548d3fbfd741a50e9631d`), nhóm đo riêng hai cấu hình chỉ giới hạn nhóm đăng nhập (`3/0/0` và `2/0/0`, tắt hoàn toàn giới hạn ghi và đọc).

### Tải đăng ký có rải đăng nhập (3.000 và 10.000 VU)

Cửa sổ đăng nhập đặt 250 giây ở 3.000 VU và 834 giây ở 10.000 VU (tốc độ 12 lượt/giây). Dữ liệu đầy đủ lưu tại [gói kết quả ngày 08/12 cho tải đăng ký](../load/results/2026-12-08-X1-rush/).

| Cấu hình | VU | req/s | Rush p95 (ms) | Rush p99 (ms) | Enroll-201/s | Tới 201 p95 (ms) | VU có token (%) | Bị 429 (%) | Lỗi (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Không giới hạn | 3.000 | 973,4 (853,1–1.015,8) | 4.243 (3.942–4.874) | 5.748 (5.677–6.380) | 209,0 (181,8–211,7) | 4.564 (3.870–5.203) | 100,0 | 0,0 | 0,0 |
| `3/0/0` | 3.000 | 1.035,8 (1.027,6–1.053,9) | 3.819 (3.623–3.879) | 5.475 (5.370–6.136) | 221,0 (214,4–221,2) | 3.820 (3.706–4.209) | 100,0 | 0,0 | 0,0 |
| `2/0/0` | 3.000 | 964,5 (882,3–1.026,3) | 4.101 (4.044–4.633) | 5.861 (5.324–6.292) | 207,4 (187,4–216,2) | 4.505 (4.335–4.817) | 100,0 | 0,1 | 0,0 |
| Không giới hạn | 10.000 | 1.178,7 (1.171,2–1.238,1) | 14.726 (13.899–14.931) | 17.064 (16.551–17.459) | 90,9 (89,4–101,6) | 16.578 (15.808–16.978) | 100,0 | 0,0 | 0,0 |
| `3/0/0` | 10.000 | 1.168,3 (1.001,6–1.278,5) | 15.729 (12.448–16.995) | 19.152 (14.945–19.457) | 87,4 (76,4–102,2) | 17.238 (14.165–18.897) | 100,0 | 0,0 | 0,0 |
| `2/0/0` | 10.000 | 1.118,7 (1.036,8–1.202,4) | 16.539 (15.597–16.600) | 18.617 (18.102–18.968) | 91,4 (79,5–99,9) | 18.576 (17.879–18.844) | 100,0 | 0,0–0,3 | 0,0 |

Ở cả 18 lượt chạy, tỷ lệ lỗi, số 5xx, số yêu cầu không phản hồi và `replay_mismatch` đều bằng 0; bảy bất biến dữ liệu đều đạt. Với cấu hình `3/0/0`, tốc độ đăng nhập 12 lượt/giây chỉ cần trung bình khoảng 1,2 suất xử lý đồng thời (mỗi lượt băm bcrypt mất khoảng 98 ms), nên giới hạn 3 suất gần như không bao giờ từ chối (0 lượt ở 3.000 VU, 1–5 lượt ở 10.000 VU) và không làm kém đi chỉ số nào vượt sai lệch. Ngược lại, `2/0/0` bị đánh giá kém hơn vượt sai lệch tại 10.000 VU ở rush p95 (+12,3%), rush p99 (+9,1%) và thời gian tới 201 p95 (+12,0%).

### Tải đăng nhập chồng lên đăng ký (3.000 VU, giữ tải 450 giây)

Kịch bản ép cửa sổ đăng nhập xuống 30 giây nhưng kéo dài giai đoạn giữ tải lên 450 giây (tổng thời lượng khoảng 512–520 giây) để theo dõi tỷ lệ VU lấy xong token và thời gian để 95% VU hoàn thành lượt đăng ký đầu tiên. Phiên đo kèm thêm biến thể điều tiết đăng nhập từ phía k6 (cửa sổ 250 giây, tắt mọi giới hạn phía máy chủ). Dữ liệu đầy đủ lưu tại [gói kết quả ngày 08/12 cho tải chồng](../load/results/2026-12-08-X1-overlap/).

| Cấu hình | req/s | Rush p95 (ms) | Rush p99 (ms) | Enroll-201/s | Tới 201 p95 (ms) | VU có token (%) | VU tới 201 p95 (s) | Không phản hồi | Bị 429 (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Không giới hạn (chồng 30 giây) | 1.158,5 (1.150,0–1.163,8) | 2.699 (2.686–2.734) | 6.273 (6.192–6.379) | 245,8 (244,6–246,6) | 2.798 (2.763–2.799) | 100,0 | 127,3 | 366 (223–770) | 0,0 |
| `3/0/0` (chồng 30 giây) | 1.128,1 (1.094,0–1.147,8) | 1.664 (1.643–1.702) | 2.223 (2.192–2.228) | 268,8 (261,2–273,5) | 1.876 (1.850–1.893) | 83,0 (80,4–84,7) | Chưa đạt 95% | 0 | 26,7 |
| `2/0/0` (chồng 30 giây) | 1.095,4 (1.094,8–1.121,2) | 1.248 (1.245–1.261) | 1.788 (1.768–1.812) | 264,9 (264,4–271,3) | 1.477 (1.464–1.489) | 64,2 (63,6–66,1) | Chưa đạt 95% | 0 | 33,0 |
| Rải đăng nhập 250 giây (không giới hạn) | 1.364,9 (1.351,8–1.377,3) | 2.501 (2.462–2.566) | 3.496 (3.489–3.552) | 290,4 (287,4–292,8) | 2.696 (2.659–2.748) | 100,0 | 276,4 | 0 | 0,0 |

Ở cấu hình `3/0/0`, nhóm VU đã vào được giai đoạn đăng ký cải thiện rõ rệt so với không giới hạn: `Enroll-201/s` tăng 9,4%, rush p95 giảm 38,3%, rush p99 giảm 64,6%, thời gian tới 201 p95 giảm 33,0% (đều vượt sai lệch) và số yêu cầu không phản hồi giảm từ 366 về 0. Tuy nhiên sau 516 giây, chỉ có 83,0% VU (2.411–2.541 trên 3.000) lấy được token và 82,7% có phản hồi 201 (ở `2/0/0` là 64,2%), trong khi cấu hình không giới hạn đã đưa 100% VU qua bước đăng nhập và 95% VU có lượt đăng ký đầu tiên từ giây 127,3.

Nguyên nhân là hiện tượng thiếu CPU ở nhóm đăng nhập. Khi các VU đầu tiên có token và chạy liên tục `POST /enrollments` và `DELETE` mà không bị giới hạn ghi/đọc, CPU toàn máy lên tới 96–97%. Ba luồng đăng nhập chia sẻ chung 4 nhân CPU nên thời gian xử lý mỗi lượt đăng nhập tăng từ 91 ms (khi không chồng tải) lên khoảng 610 ms, làm tốc độ đăng nhập tối đa tụt xuống còn khoảng 4,9 lượt/giây (`3 / 0,61`). Trong suốt phiên đo có 201.546–209.149 yêu cầu đăng nhập bị từ chối 429; 3 suất luôn đầy kín nên giảm `Retry-After` không làm tăng tốc độ đăng nhập mà chỉ tăng lượng yêu cầu 429.

Ngoài ra, phiên này phát sinh 3 lần hết thời gian chờ kết nối DB (`2` lần ở biến thể rải đăng nhập, `1` lần ở `3/0/0`). Cả 3 lần đều được ánh xạ sang HTTP 503 và ghi log `databaseFailure=CannotCreateTransactionException` (`internalFailure = 0`), xác nhận cơ chế xử lý lỗi 503 hoạt động đúng dưới tải thực tế.

## Nhận xét và quyết định

Nhóm đánh giá kiểm soát tiếp nhận theo đủ hai nhóm tiêu chí:
- Với cấu hình ba nhóm: không làm giảm `Enroll-201/s`, đồng thời cải thiện thời gian tới 201 p95 và rush p95.
- Với cấu hình chỉ giới hạn đăng nhập: trên tải rush không làm xấu `Enroll-201/s` và thời gian tới 201 p95; trên tải chồng cải thiện `Enroll-201/s` và thời gian tới 201 p95 đồng thời thời điểm 95% VU có phản hồi 201 đầu tiên không chậm hơn mốc không giới hạn.

Đối chiếu toàn bộ kết quả đo:
- Không cấu hình ba nhóm nào đạt đủ tiêu chí ở mức 3.000 VU: các cấu hình từ `2/16/32` tới `3/64/32` làm tăng thời gian tới 201 p95 thêm 30,7–72,9% (vượt sai lệch), còn `3/96/32` chỉ đưa chỉ số này về ngang mốc không giới hạn (+1,2%, trong sai lệch) và vẫn không cải thiện được thời gian tới 201 p95 vượt sai lệch ở cả 3.000 lẫn 10.000 VU trong khi từ chối tới 65,7–74,3% yêu cầu.
- Cấu hình chỉ giới hạn 2 suất đăng nhập trượt ngay trên tải rush ở 10.000 VU (+12,0% thời gian tới 201 p95, vượt sai lệch).
- Cấu hình chỉ giới hạn 3 suất đăng nhập an toàn trên tải rush nhưng trượt điều kiện độ phủ trên tải chồng: sau 516 giây vẫn còn khoảng 17% sinh viên chưa đăng nhập được, chậm hơn gấp hơn bốn lần mốc 127,3 giây của cấu hình không giới hạn.

Vì vậy, nhóm quyết định giữ nguyên mã nguồn kiểm soát tiếp nhận và các biến môi trường `ADMIT_LOGIN`, `ADMIT_WRITE`, `ADMIT_READ` để chủ động bật khi cần ứng phó bão tải, nhưng đặt mặc định tất cả bằng 0 trong `application.yml` và `docker-compose.yml`. Các kết quả trên đại diện cho cấu hình một máy Kaggle 4 vCPU chạy chung backend, PostgreSQL và k6; bảy bất biến dữ liệu đều đạt ở mọi lượt đo.
