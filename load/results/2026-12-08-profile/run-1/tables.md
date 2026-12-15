### Tổng hợp: trung vị (nhỏ nhất – lớn nhất)

| Biến thể | VU | Lần | req/s | p95 (ms) | p99 (ms) | Lỗi (%) | blocked p95 (ms) | Token p95 (ms) | Tới 201 p95 (ms) | Enroll-201/s | VU có token (%) | VU tới token p95 (ms) | Tỷ lệ 201 (%) | Bị từ chối (%) | Bất biến | Máy phát tải | Đạt D6 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| head | 3000 | 1 | 824.4 (824.4–824.4) | 5,166.2 (5,166.2–5,166.2) | 6,557.7 (6,557.7–6,557.7) | 0.0 (0.0–0.0) | 0.4 (0.4–0.4) | 115.0 (115.0–115.0) | 5,557.5 (5,557.5–5,557.5) | 178.8 (178.8–178.8) | 100.0 (100.0–100.0) | 237,605.3 (237,605.3–237,605.3) | 85.9 (85.9–85.9) | 0.0 (0.0–0.0) | PASS | ổn | KHÔNG ĐẠT (p95_ms, p99_ms, enroll201_p95_ms) |

### Lỗi 5xx theo biến thể và mức VU (cộng các lần lặp)

| Loại lượt | Biến thể | VU | Yêu cầu | 5xx (k6) | Không phản hồi (k6) | 5xx (app.log) | databaseFailure | internalFailure |
|---|---|---|---|---|---|---|---|---|
| run | head | 3000 | 75642 | 1.0 | 0 | 1 | 1 | 0 |

### Ngoại lệ trong app.log

| Loại lượt | Biến thể | VU | Dòng log | Số lần |
|---|---|---|---|---|
| run | head | 3000 | databaseFailure=CannotCreateTransactionException | 1 |

### Điểm nghẽn, biến thể head (trung vị)

| VU | req/s | Enroll-201/s | in_flight | p95 (ms) | CPU Java (%) | CPU PostgreSQL (%) | CPU k6 (%) | CPU máy (%) | Phiên DB chạy | Chờ khóa TB | Chờ khóa đỉnh | Enroll apiMs | Enroll dbMs | GET apiMs | GET dbMs | Cache hit (%) | k6 RSS đỉnh (MB) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3000 | 824.4 | 178.8 | 2156.0 | 5166.2 | 176.1 | 111.7 | 49.8 | 89.5 | 10.0 | 6.2 | 12.0 | 446.6 | 33.6 | 12.3 | 8.2 | 100.0 | 1529.0 |
