### Tổng hợp: trung vị (nhỏ nhất – lớn nhất)

| Biến thể | VU | Lần | req/s | p95 (ms) | p99 (ms) | Lỗi (%) | blocked p95 (ms) | Token p95 (ms) | Tới 201 p95 (ms) | Enroll-201/s | VU có token (%) | VU tới token p95 (ms) | Tỷ lệ 201 (%) | Bị từ chối (%) | Bất biến | Máy phát tải | Đạt D6 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| head | 3000 | 1 | 1,295.2 (1,295.2–1,295.2) | 2,787.9 (2,787.9–2,787.9) | 4,459.4 (4,459.4–4,459.4) | 0.0 (0.0–0.0) | 0.1 (0.1–0.1) | 82.0 (82.0–82.0) | 2,775.0 (2,775.0–2,775.0) | 270.5 (270.5–270.5) | 100.0 (100.0–100.0) | 237,584.2 (237,584.2–237,584.2) | 81.9 (81.9–81.9) | 0.0 (0.0–0.0) | PASS | ổn | ĐẠT |

### Lỗi 5xx theo biến thể và mức VU (cộng các lần lặp)

| Loại lượt | Biến thể | VU | Yêu cầu | 5xx (k6) | Không phản hồi (k6) | 5xx (app.log) | databaseFailure | internalFailure |
|---|---|---|---|---|---|---|---|---|
| run | head | 3000 | 119156 | 0 | 0 | 0 | 0 | 0 |

### Điểm nghẽn, biến thể head (trung vị)

| VU | req/s | Enroll-201/s | in_flight | p95 (ms) | CPU Java (%) | CPU PostgreSQL (%) | CPU k6 (%) | CPU máy (%) | Phiên DB chạy | Chờ khóa TB | Chờ khóa đỉnh | Enroll apiMs | Enroll dbMs | GET apiMs | GET dbMs | Cache hit (%) | k6 RSS đỉnh (MB) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3000 | 1295.2 | 270.5 | 1909.5 | 2787.9 | 170.6 | 105.4 | 57.3 | 87.8 | 10.8 | 6.4 | 13.0 | 286.4 | 19.2 | 3.7 | 2.3 | 100.0 | 1696.1 |
