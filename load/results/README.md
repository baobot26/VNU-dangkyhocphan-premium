# Kết quả thử tải

Bảng tóm tắt các lượt đo pha 2, chạy bằng `load/notebooks/loadtest_kaggle_phase2.ipynb`. Nội dung từng lượt đo được giải thích trong [báo cáo pha 2](../../docs/phase-2-report.md). Cách chạy k6 bằng tay xem [load/README.md](../README.md).

## Các gói

Số admission control ghi theo thứ tự đăng nhập / ghi / đọc.

| Thư mục | Đo gì | Mức VU |
| --- | --- | --- |
| `2026-11-24-stage1/` | Bản pha 1, đăng nhập và bcrypt, lượt thử k6 | 100 đến 10.000 |
| `2026-11-24-A/` | Giới hạn kết nối Tomcat trên bản pha 1 | 10.000 |
| `2026-11-25-B-rush/` | Admission control 2/16/32, 3/24/32, 4/32/64 | 3.000, 10.000 |
| `2026-11-26-B-rush/` | Admission control 3/32/32 đến 3/48/48 | 3.000, 10.000 |
| `2026-11-27-B-rush/` | Admission control 3/64/32, 3/96/32 | 3.000, 10.000 |
| `2026-11-29-C/` | Cache đọc 1 giây | 1.000, 3.000 |
| `2026-11-29-noise/` (*) | Hai bản giống hệt nhau, để biết độ nhiễu | 1.000, 3.000 |
| `2026-11-29-combo/` (*) | Giới hạn kết nối Tomcat cùng admission control | 3.000, 10.000 |
| `2026-11-29-pool/` (*) | Cỡ pool, số luồng, thời gian chờ kết nối | 1.000, 3.000 |
| `2026-12-01-B-login/` | Admission control 3/48/32, chỉ đăng nhập | 500 |
| `2026-12-01-B-overlap/` | Admission control 3/48/32, đăng nhập chồng lên đăng ký | 3.000 |
| `2026-12-02-B-rush/` (*) | Đo lại 3/64/32, 3/96/32 sau khi nâng giới hạn kết nối Tomcat | 3.000, 10.000 |
| `2026-12-03-final/` | Lượt thử trước lượt đo cuối | 100 đến 10.000 |
| `2026-12-07-E/` | Rút ngắn giao dịch đăng ký | 1.000, 3.000 |
| `2026-12-08-X1-rush/` | Chỉ giới hạn đăng nhập, tải đăng ký | 3.000, 10.000 |
| `2026-12-08-X1-overlap/` | Chỉ giới hạn đăng nhập, đăng nhập chồng lên đăng ký | 3.000 |
| `2026-12-08-profile/` (*) | Java Flight Recorder và `pg_stat_statements` | 3.000 |
| `2026-12-10-final-s1/` (*) | Lượt đo cuối, session 1 | 100 đến 10.000 |
| `2026-12-10-final-s2/` | Lượt đo cuối, session 2 | 100 đến 10.000 |

Gói có dấu (*) chỉ có `tables.md`, chép từ trang output của notebook trên Kaggle.

## Nội dung một gói

| Tệp | Nội dung |
| --- | --- |
| `tables.md` | Các bảng tổng hợp, so sánh, lỗi và điểm nghẽn |
| `runs.csv` | Mỗi lượt đo một dòng, đủ mọi chỉ số |
| `summary.csv` | Trung vị, nhỏ nhất, lớn nhất theo biến thể và mức VU |
| `compare.csv` | So sánh từng biến thể với mốc của session |
| `failures.csv` | Các lỗi 5xx trong log ứng dụng, đếm theo loại ngoại lệ |
| `bottleneck.csv` | CPU theo tiến trình, chờ khóa, `apiMs` và `dbMs` của biến thể mốc |
| `env.json` | Máy, phiên bản, commit và tham số của session |
| `charts/` | Biểu đồ tổng hợp |

## Dữ liệu thô

Repo không giữ đầu ra k6, mẫu tài nguyên mỗi giây và log của từng lượt vì chúng rất lớn. Những gói đã từng đưa lên vẫn xem được trong lịch sử Git, tại [commit d9c8006](https://github.com/baobot26/VNU-dangkyhocphan-premium/tree/d9c8006/load/results). Khi thêm gói mới, chỉ commit các tệp trong bảng trên.

## Khi nào một kết quả được tính

1. Mốc và biến thể nằm trong cùng một session Kaggle.
2. Đủ số lần lặp, không lượt nào có `error`.
3. Bảy bất biến PASS ở mọi lượt (`invariants = True`).
4. Máy phát tải không phải giới hạn (`generator_limited = False`).
