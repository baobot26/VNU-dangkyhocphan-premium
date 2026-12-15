# Kịch bản demo trên Swagger UI và terminal

Kịch bản trình diễn các luồng chính (pha 1 và pha 2) trong khoảng 18–20 phút, bắt đầu từ cơ sở dữ liệu vừa seed. Địa chỉ Swagger UI: `http://localhost:8080/swagger-ui.html`. Phần lớn bước chạy trên Swagger UI; riêng bước 6b (ETag) và bước 12 (admission control) chạy trong terminal.

## Chuẩn bị (không tính vào thời gian demo)

Khởi động hệ thống, kiểm tra `postgres` ở trạng thái healthy và `api` đang chạy (dùng `--build` nếu mới kéo code pha 2 về hoặc image cũ hơn code trên `main`):

```bash
docker compose up -d --build
docker compose ps
```

Nạp dữ liệu mẫu:

```bash
docker compose exec -T postgres \
  psql -U dkhp_app -d dkhp \
  -v pw='<mat-khau-sinh-vien>' \
  -f - < docker/seed/seed_dev.sql
```

Seed thành công khi kết quả cuối có `students=1000, admins=1, courses=20, sections=36, period_status=OPEN`. Nếu cơ sở dữ liệu đã có dữ liệu cũ, chạy `docker compose down -v`, `docker compose up -d` rồi seed lại.

Mở sẵn Swagger UI trên trình duyệt.

## Luồng demo

### 1. Mở Swagger UI (30 giây)

Swagger UI hiển thị 10 endpoint: đăng nhập, `/me`, `/registration`, `/sections`, ba endpoint `/enrollments` (xem, đăng ký, hủy), hai endpoint `/admin` và `/health`. Bước này chưa cần JWT.

### 2. Đăng nhập (1 phút)

Mở `POST /api/v1/auth/login`, chọn Try it out, nhập body:

```json
{ "code": "SV00001", "password": "<mat-khau>" }
```

Kết quả 200:

```json
{ "accessToken": "eyJhbGciOiJIUzI1NiJ9...", "tokenType": "Bearer", "expiresIn": 3600 }
```

Sao chép giá trị `accessToken`.

### 3. Authorize (30 giây)

Chọn Authorize ở góc trên bên phải, dán token vào ô `bearerAuth` (không cần thêm tiền tố `Bearer `), chọn Authorize rồi Close. Các request sau sẽ tự gửi kèm token.

### 4. Xem tài khoản (30 giây)

Gọi `GET /api/v1/me`, kết quả 200:

```json
{ "id": ..., "code": "SV00001", "fullName": "Sinh viên 00001", "role": "STUDENT", "creditLimit": 20 }
```

`role` là `STUDENT` cho thấy token hợp lệ.

### 5. Xem đợt đăng ký (30 giây)

Gọi `GET /api/v1/registration`, kết quả 200, trong đó `registration` có `"status": "OPEN"` và `"term": "2026-1"`. Sinh viên chỉ đăng ký được khi đợt ở trạng thái `OPEN`.

### 6. Xem danh sách lớp (1 phút)

Gọi `GET /api/v1/sections` không có bộ lọc, kết quả là 20 lớp đầu tiên (mặc định `limit=20`) kèm `nextCursor` để lấy trang tiếp theo. Thêm `hasSeats=true` để chỉ lấy lớp còn chỗ.

Lưu ý lớp `id=11` (ENG1001) có `capacity` bằng 2; bước 9 sẽ dùng lớp này.

### 6b. Gọi lại danh sách lớp với ETag (1 phút)

Bước này chạy trong terminal PowerShell, không chạy trên Swagger UI: Swagger UI không có ô nhập header `If-None-Match`, còn trình duyệt tự gửi lại ETag nên luôn hiện 200. Phải làm bước này trước bước 7, vì đăng ký ở bước 7 làm đổi số chỗ của lớp 3, ETag đổi theo và kết quả sẽ là 200.

Gọi `GET /api/v1/sections` lần 1, kết quả 200 kèm header `ETag`. Lệnh sau lưu ETag vào biến `$etag` (không cần JWT):

```powershell
$etag = (curl.exe -si http://localhost:8080/api/v1/sections | Select-String '^ETag:').Line.Split(' ')[1]
$etag
```

Gọi lần 2 kèm `If-None-Match`, kết quả `HTTP/1.1 304` và không có body:

```powershell
curl.exe -si -H "If-None-Match: $($etag -replace '"','\"')" http://localhost:8080/api/v1/sections
```

Dữ liệu không đổi nên máy chủ chỉ trả header, client dùng lại bản đã có. ETag là hash SHA-256 của nội dung trả về, nên khi số chỗ của một lớp thay đổi thì ETag cũng đổi.

Giữ nguyên phần `-replace`: Windows PowerShell 5.1 bỏ dấu ngoặc kép của ETag khi truyền cho curl, máy chủ không khớp và trả 200.

### 7. Đăng ký lớp (1 phút)

Gọi `POST /api/v1/enrollments` với header `Idempotency-Key: demo-sv00001-001` và body:

```json
{ "sectionIds": [3] }
```

Phản hồi lần đầu trả 201 và có header `X-Idempotent-Replay: false`.

```json
{ "items": [ { "enrollmentId": 1, "sectionId": 3, "createdAt": "2026-..." } ] }
```

Ghi lại `enrollmentId` để dùng ở bước 10.

### 8. Gửi lại cùng key (1 phút)

Giữ nguyên header và body của bước 7, chọn Execute lần nữa. Phản hồi vẫn trả 201 với body giống bước 7 và giá trị `X-Idempotent-Replay: true`. Hệ thống trả kết quả đã lưu cho lượt đăng ký đó.

### 9. Lớp đầy (2 phút)

Lớp 11 có 2 chỗ. Lần lượt đăng ký lớp 11 bằng ba tài khoản, mỗi lần dùng một key khác nhau:

1. SV00001, key `demo-sv00001-sec11`: 201.
2. SV00002 (đăng nhập và Authorize lại), key `demo-sv00002-001`: 201, lớp đã đủ sĩ số.
3. SV00003, key `demo-sv00003-001`: 409.

```json
{ "code": "SECTION_FULL", "message": "...", "details": ... }
```

Để rút ngắn thời gian, có thể sửa seed để lớp 11 có `capacity` bằng 1.

### 10. Hủy đăng ký (30 giây)

Đăng nhập lại bằng SV00001. Gọi `DELETE /api/v1/enrollments/{enrollmentId}` với id ở bước 7. Kết quả 204, body rỗng, lớp 3 được hoàn lại một chỗ.

### 11. Hủy lần hai (30 giây)

Gửi lại đúng request ở bước 10. Kết quả 404 `ENROLLMENT_NOT_FOUND`; số chỗ của lớp không thay đổi.

### 12. Kiểm soát tiếp nhận — Admission control (2–3 phút)

Bước này đặt cuối luồng vì bật/tắt `ADMIT_*` sẽ khởi động lại container `api` (~5–10 giây), không ảnh hưởng dữ liệu PostgreSQL đã seed. Chạy trong terminal Bash (Git Bash/WSL) hoặc PowerShell.

**Mục tiêu trình diễn:**
- Bật kiểm soát tiếp nhận bằng biến môi trường (`ADMIT_*`) mà không cần build lại image hay nạp lại dữ liệu.
- Chứng minh cơ chế **Throttling** (từ chối sớm bằng `429` + `Retry-After` ngay tại `ApiSecurityFilter`, không vào bcrypt/DB) và **Bulkhead một phần** (bão hòa nhóm `LOGIN` không chặn nhóm `READ`).
- Khôi phục hệ thống về cấu hình mặc định (`ADMIT_* = 0`) sau khi trình diễn.

#### Bước 1. Bật `ADMIT_*` cỡ nhỏ và chờ API sẵn sàng

Mặc định `ADMIT_LOGIN`, `ADMIT_WRITE`, `ADMIT_READ` đều bằng `0` (tắt). Khởi động lại riêng container `api` với hạn mức nhỏ:

```bash
ADMIT_LOGIN=1 ADMIT_WRITE=2 ADMIT_READ=2 docker compose up -d api

# Chờ API khởi động lại xong (trả 200)
until [ "$(curl -s -o /dev/null -w '%{http_code}' http://localhost:8080/v3/api-docs)" = "200" ]; do
  sleep 1
done

# Xác nhận biến môi trường đã áp dụng trong container
docker compose exec api printenv | grep '^ADMIT_'
```

*(Nếu chạy trên PowerShell Windows: `$env:ADMIT_LOGIN=1; $env:ADMIT_WRITE=2; $env:ADMIT_READ=2; docker compose up -d api`, chờ `while ((curl.exe -s -o NUL -w '%{http_code}' http://localhost:8080/v3/api-docs) -ne '200') { Start-Sleep 1 }`, rồi kiểm tra bằng `docker compose exec api printenv | Select-String '^ADMIT_'`.)*

Kết quả kiểm tra biến môi trường:

```text
ADMIT_LOGIN=1
ADMIT_WRITE=2
ADMIT_READ=2
```

#### Bước 2. Bắn tải ngắn để thấy `429` + `Retry-After`

Bắn đồng thời 8 yêu cầu `POST /api/v1/auth/login` bằng 8 tài khoản sinh viên khác nhau (`SV00001`–`SV00008`, tránh chạm giới hạn `RATE_LIMIT_LOGIN=10` lượt/phút/tài khoản của `MemoryRateLimiter`) kèm 1 yêu cầu đọc `GET /api/v1/sections?limit=1` (dùng `/sections?limit=1` thay vì `/health` vì qua Docker bridge mặc định `/health` chỉ mở cho `HEALTH_ALLOWED_IPS=127.0.0.1`):

```bash
PW='<mat-khau-sinh-vien>'

for i in 01 02 03 04 05 06 07 08; do
  (
    out=$(curl -s -i -X POST http://localhost:8080/api/v1/auth/login \
      -H 'Content-Type: application/json' \
      -d "{\"code\":\"SV000${i}\",\"password\":\"${PW}\"}" \
      | tr -d '\r' \
      | grep -iE '^(HTTP/|retry-after:|\{)')
    printf '--- LOGIN SV000%s ---\n%s\n' "$i" "$out"
  ) &
done

(
  code=$(curl -s -o /dev/null -w '%{http_code}' 'http://localhost:8080/api/v1/sections?limit=1')
  printf '--- READ /sections ---\nHTTP %s\n' "$code"
) &

wait
```

*(Nếu chạy trên PowerShell Windows 5.1:)*

```powershell
[System.Net.ServicePointManager]::DefaultConnectionLimit = 16
Add-Type -AssemblyName System.Net.Http
$pw = '<mat-khau-sinh-vien>'
$client = [System.Net.Http.HttpClient]::new()
$tasks = 1..8 | ForEach-Object {
  $code = "SV000{0:D2}" -f $_
  $body = [System.Net.Http.StringContent]::new("{`"code`":`"$code`",`"password`":`"$pw`"}", [Text.Encoding]::UTF8, 'application/json')
  [pscustomobject]@{ Name = "LOGIN $code"; Task = $client.PostAsync('http://localhost:8080/api/v1/auth/login', $body) }
}
$tasks += [pscustomobject]@{ Name = 'READ /sections'; Task = $client.GetAsync('http://localhost:8080/api/v1/sections?limit=1') }
[Threading.Tasks.Task]::WaitAll($tasks.Task)
foreach ($t in $tasks) {
  $r = $t.Task.Result
  $ra = if ($r.Headers.RetryAfter) { " Retry-After: $($r.Headers.RetryAfter)" } else { '' }
  Write-Output "--- $($t.Name) ---`nHTTP $([int]$r.StatusCode)$ra"
  if ($t.Name -like 'LOGIN*') { Write-Output $r.Content.ReadAsStringAsync().Result }
}
$client.Dispose()
```

**Kết quả mong đợi (mẫu đầu ra):**

```text
--- LOGIN SV00001 ---
HTTP/1.1 200
{"accessToken":"eyJhbGciOiJIUzI1NiJ9...","tokenType":"Bearer","expiresIn":3600}
--- LOGIN SV00002 ---
HTTP/1.1 429
Retry-After: 3
{"code":"RATE_LIMITED","message":"Máy chủ đang bận, vui lòng thử lại sau.","details":{"retryAfter":3}}
...
--- READ /sections ---
HTTP 200
```

**Ba điểm cần chỉ rõ khi trình bày:**
1. **Đúng từ `AdmissionController` chứ không phải rate limiter pha 1:** Mỗi lượt đăng nhập chạy bcrypt (cost 10, mất ~100 ms), nên khi `ADMIT_LOGIN=1`, chỉ 1 yêu cầu giữ suất tại một thời điểm; các yêu cầu đến cùng lúc bị từ chối ngay với `Retry-After: 3` và thông điệp `"Máy chủ đang bận, vui lòng thử lại sau."` (khác với `MemoryRateLimiter` pha 1 vốn trả `Retry-After` gần 60 giây và thông điệp `"Vượt giới hạn yêu cầu, vui lòng thử lại sau."`).
2. **Tách nhóm (Bulkhead một phần):** `GET /api/v1/sections?limit=1` vẫn trả `200` dù nhóm `LOGIN` đang đầy suất.
3. **Từ chối ngay tại cổng vào, không tốn DB (tùy chọn xem log trong 10 giây):**

```bash
docker compose logs --tail=20 api | grep -E 'status=(200|429)'
```

*(PowerShell Windows: `docker compose logs --tail=20 api | Select-String 'status=(200|429)'`.)*

Log sẽ cho thấy các request `status=429` có `apiMs=0` (hoặc `1`) và `dbMs=0`, trong khi request đăng nhập lọt qua (`status=200`) tốn `apiMs` ~90–120 ms cho bcrypt.

#### (Tùy chọn) Minh họa client tự thử lại theo `Retry-After` bằng k6

Nếu muốn trình diễn thêm cơ chế **Retry + jitter** ở phía client (`load/k6/auth.js`), nới `RATE_LIMIT_*` để không bị rate limiter theo phút chặn, giữ `ADMIT_LOGIN=1`, rồi chạy `login.js` (~60 giây):

```bash
RATE_LIMIT_IP=100000 RATE_LIMIT_ACCOUNT=100000 RATE_LIMIT_LOGIN=100000 \
  ADMIT_LOGIN=1 docker compose up -d api

k6 run -e BASE_URL=http://localhost:8080/api/v1 \
  -e STUDENT_PASSWORD='<mat-khau-sinh-vien>' \
  -e VUS=20 load/k6/login.js
```

Trong bảng tổng kết k6 sẽ thấy metric `rejected{group:login}` tăng mạnh trong khi `http_req_failed` vẫn bằng `0%` (vì `429` được xem là tín hiệu từ chối tải dự kiến và k6 tự đợi `Retry-After` + jitter tối đa 5 lần).

#### Bước 3. Tắt lại về cấu hình mặc định

Đưa các biến `ADMIT_*` về `0` (cấu hình chốt của pha 2):

```bash
ADMIT_LOGIN=0 ADMIT_WRITE=0 ADMIT_READ=0 docker compose up -d api
```

*(Nếu dùng PowerShell Windows: `Remove-Item Env:ADMIT_LOGIN, Env:ADMIT_WRITE, Env:ADMIT_READ, Env:RATE_LIMIT_IP, Env:RATE_LIMIT_ACCOUNT, Env:RATE_LIMIT_LOGIN -ErrorAction SilentlyContinue; docker compose up -d api`.)*

## Tóm tắt

| Bước | Request | Kết quả |
| --- | --- | --- |
| 2 | `POST /auth/login` | 200, lấy JWT |
| 4 | `GET /me` | 200, `role=STUDENT` |
| 5 | `GET /registration` | 200, `status=OPEN` |
| 6 | `GET /sections` | 200, lọc `hasSeats` |
| 6b | `GET /sections` kèm `If-None-Match` | 304, không có body |
| 7 | `POST /enrollments` | 201, `X-Idempotent-Replay: false` |
| 8 | `POST /enrollments` cùng key | 201, `X-Idempotent-Replay: true` |
| 9 | `POST /enrollments` lớp 11 | 409 `SECTION_FULL` |
| 10 | `DELETE /enrollments/{id}` | 204 |
| 11 | `DELETE /enrollments/{id}` lần hai | 404 `ENROLLMENT_NOT_FOUND` |
| 12 | 8× `POST /auth/login` đồng thời (`ADMIT_LOGIN=1`) + `GET /sections` | 1–2 trả `200`; phần còn lại trả `429`, `Retry-After: 3`; `GET /sections` vẫn `200` |

## Xử lý sự cố

| Hiện tượng | Cách xử lý |
| --- | --- |
| Không mở được Swagger UI | Chạy `docker compose ps`, kiểm tra `api` |
| Đăng nhập trả 401 | Kiểm tra mật khẩu đã truyền qua `pw` khi seed |
| Đăng nhập trả 403 `LOGIN_NOT_OPEN` | Đợt chưa `OPEN` hoặc đang ngoài giờ đăng nhập |
| Endpoint trả 401 | Token hết hạn hoặc chưa Authorize; đăng nhập lại |
| Lần gọi thứ hai vẫn trả 200 | Đã chạy bước 7 trước, hoặc lệnh curl thiếu phần `-replace` |
| Lớp 11 không còn đủ 2 chỗ | Chạy `docker compose down -v`, `docker compose up -d` rồi seed lại |
| 409 xuất hiện sớm hơn dự kiến | Đã có lượt đăng ký trước đó; kiểm tra cơ sở dữ liệu đã được làm sạch |
| Cả 8 request đăng nhập đều trả 200, không thấy 429 | Kiểm tra `docker compose exec api printenv ADMIT_LOGIN` (phải bằng `1`) và chắc chắn image `api` đã build từ code pha 2 (`docker compose up -d --build api`); nếu CPU quá nhanh, tăng số request song song lên 12 (`SV00001`–`SV00012`) |
| Thấy 429 nhưng `Retry-After` gần 60 và message `"Vượt giới hạn yêu cầu..."` | Đang chạm `MemoryRateLimiter` thay vì `AdmissionController`; đảm bảo dùng mã sinh viên khác nhau (`SV00001`–`SV00008`) hoặc chờ qua cửa sổ 60 giây |
| Container `api` chưa phản hồi ngay sau `docker compose up -d api` | Chờ vòng lặp kiểm tra `/v3/api-docs` trả `200` (~5–10 giây) rồi mới bắn tải |
