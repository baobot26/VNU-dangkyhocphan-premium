# Profile rush ở 3.000 VU, ngày 08/12

Chép từ trang output của notebook trên Kaggle. Gói kết quả gốc chưa có trong repo. Hai lượt cùng commit `027a987`, mỗi session một lượt:

| Run | req/s | p95 (ms) | Enroll-201/s |
|---|---|---|---|
| 379499051 | 824 | 5166 | 178.8 |
| 379502290 | 1295.2 | 2787.9 | 270.5 |

### Tài nguyên, run 379502290

| VU | req/s | Enroll-201/s | in_flight | p95 (ms) | CPU Java (%) | CPU PostgreSQL (%) | CPU k6 (%) | CPU máy (%) | Phiên DB chạy | Chờ khóa TB | Chờ khóa đỉnh | Enroll apiMs | Enroll dbMs | GET apiMs | GET dbMs | Cache hit (%) | k6 RSS đỉnh (MB) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3000 | 1295.2 | 270.5 | 1909.5 | 2787.9 | 170.6 | 105.4 | 57.3 | 87.8 | 10.8 | 6.4 | 13.0 | 286.4 | 19.2 | 3.7 | 2.3 | 100.0 | 1696.1 |

### Java Flight Recorder, run 379502290

```text
run-head-3000-r1, chỉ mẫu sau cửa sổ đăng nhập:
samples 3779
group app        self   4.9 %  inclusive  81.2 %
group bcrypt     self   3.1 %  inclusive   3.1 %
group jdbc       self  10.6 %  inclusive  11.2 %
group jdk-only   self   0.1 %  inclusive   0.1 %
group json       self   8.0 %  inclusive  11.4 %
group jwt        self   5.2 %  inclusive   5.7 %
group log        self   2.3 %  inclusive   3.7 %
group pool       self   0.9 %  inclusive  12.0 %
group sha256     self   2.2 %  inclusive   2.2 %
group spring     self  38.8 %  inclusive  92.9 %
group tomcat     self  23.9 %  inclusive  99.7 %
method AbstractJackson2HttpMessageConverter.writeInternal inclusive   7.6 %
method ApiController.cached                               inclusive   3.5 %
method ApiSecurityFilter.doFilterInternal                 inclusive  68.9 %
method EnrollmentService.enroll                           inclusive  11.5 %
method JwtTokenGateway.verify                             inclusive   5.8 %
method MemoryRateLimiter.take                             inclusive   0.5 %
method SectionService.sections                            inclusive   0.9 %
method TransactionRunnerImpl.runInTransaction             inclusive  16.1 %
monitor ch.qos.logback.classic.pattern.LoggerConverter               33 waits, 1366 ms
monitor java.lang.Object                                             206 waits, 8189 ms
monitor java.util.ArrayDeque                                         68 waits, 2587 ms
monitor java.util.HashMap                                            125 waits, 8936 ms
monitor java.util.concurrent.ConcurrentHashMap$Node                  55 waits, 2446 ms
monitor org.apache.coyote.AbstractProtocol$RecycledProcessors        26 waits, 704 ms
monitor org.apache.tomcat.util.collections.SynchronizedQueue         21 waits, 484 ms
monitor sun.security.provider.SecureRandom                           82 waits, 2744 ms
monitor vn.edu.vnu.registration.api.MemoryRateLimiter                183 waits, 14845 ms
```

### pg_stat_statements, run 379502290

```text
 calls  total_ms   rows                                                                                                 query
 55276  587208.2  55276  SELECT s.id, s.course_code, s.term, s.lecturer, s.capacity, s.enrolled_count, s.session, c.name AS c
 33485    8604.9  30395  INSERT INTO idempotency_record (student_id, idempotency_key, request_hash, state, created_at, expire
 30395    7504.8  30395  UPDATE idempotency_record SET state = $5, response_status = $1, response_body = $2::jsonb WHERE stud
 24881    5228.6  24881  INSERT INTO enrollment (student_id, section_id, status) VALUES ($1, $2, $3) RETURNING id, section_id
 30395    2603.6  24881   UPDATE section SET enrolled_count = enrolled_count + $2 WHERE id = $1 AND enrolled_count < capacity
 58366    2443.9  58366                                                       SELECT id FROM account WHERE id = $1 FOR UPDATE
 24881    2414.5  24881         UPDATE section SET enrolled_count = enrolled_count - $2 WHERE id = $1 AND enrolled_count > $3
113788    1996.6 113788  SELECT term, login_opens_at, opens_at, closes_at, status, credit_limit FROM registration_period WHER
 24881    1268.6  24881 SELECT s.id, s.term FROM enrollment e JOIN section s ON s.id = e.section_id\nWHERE e.id = $1 AND e.st
 30395     776.2      0  SELECT s.id, s.course_code, s.term, s.lecturer, s.capacity, s.enrolled_count, s.session, c.name AS c
 24881     749.9  24881                              DELETE FROM enrollment WHERE id = $1 AND student_id = $2 AND status = $3
 58366     311.8      0                                                                      SHOW TRANSACTION ISOLATION LEVEL
  3090     140.6   3090 SELECT request_hash, state, response_status, response_body FROM idempotency_record\nWHERE student_id 
  3000     112.0   3000                                                                 SELECT * FROM account WHERE code = $1
 30395      63.8      0                                                                               SAVEPOINT "SAVEPOINT_1"
```
