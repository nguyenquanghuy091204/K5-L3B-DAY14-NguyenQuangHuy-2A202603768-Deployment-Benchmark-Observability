# Day 14 Lab - Mission Answers

## Part 1: Localhost vs Production

### Exercise 1.1: Anti-patterns found

Các anti-pattern phát hiện được trong `01-localhost-vs-production/develop/app.py`:

1. **Hardcode secrets trong source code** (dòng 17–18): `OPENAI_API_KEY = "sk-hardcoded-fake-key-never-do-this"` và `DATABASE_URL = "postgresql://admin:password123@localhost:5432/mydb"`. Nếu push lên GitHub public, bot quét sẽ lấy key/mật khẩu ngay lập tức.
2. **Không quản lý cấu hình qua environment variables & bật cứng `DEBUG = True`** (dòng 21–22): `DEBUG = True`, `MAX_TOKENS = 500` bị gắn cứng trong code, muốn đổi giữa môi trường dev/staging/production phải sửa code và deploy lại.
3. **Dùng `print()` thay cho structured logging và in thẳng secret ra log** (dòng 33–34, 38): `print(f"[DEBUG] Using key: {OPENAI_API_KEY}")` làm lộ API key trong hệ thống log và không thể parse/tìm kiếm tự động trên log aggregator.
4. **Không có health check / readiness endpoint** (dòng 42–43): Thiếu `GET /health` và `GET /ready`, nên nền tảng cloud/orchestrator không biết container còn sống hay đã sẵn sàng nhận traffic để tự động restart hoặc route traffic.
5. **Bind `host="localhost"`, hardcode `port=8000` và bật `reload=True`** (dòng 49–54):
   - `host="localhost"` chỉ nhận kết nối nội bộ, không truy cập được từ ngoài container.
   - `port=8000` cố định, không đọc biến `PORT` do nền tảng cloud (Railway/Render/Cloud Run) cấp.
   - `reload=True` tốn tài nguyên và không an toàn trên production.
6. **Không xử lý graceful shutdown**: Không có `lifespan` hay xử lý tín hiệu `SIGTERM`, khi container dừng đột ngột sẽ cắt ngang các request đang xử lý và không đóng kết nối tài nguyên sạch sẽ.

### Exercise 1.2: Chạy bản develop (kết quả thực tế)

Lệnh chạy:
```bash
cd 01-localhost-vs-production/develop
python3 app.py
# Terminal khác (bản develop nhận question qua query param):
curl -i -X POST "http://localhost:8000/ask?question=Hello"
```

Kết quả thực tế nhận được:
```text
HTTP/1.1 200 OK
date: Thu, 26 Nov 2026 08:27:32 GMT
server: uvicorn
content-length: 95
content-type: application/json

{"answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé."}
```

**Nhận xét:** Bản `develop` chạy được trên máy cá nhân, nhưng không sẵn sàng cho production vì lộ API key ngay cả trong code lẫn log console (`[DEBUG] Using key: ...`), bind `localhost`, cố định port `8000`, bật `reload=True`, thiếu `/health` và không có graceful shutdown.

### Exercise 1.3: Comparison table

| Feature | Develop | Production | Why Important? |
|---------|---------|------------|----------------|
| **Config & Secrets** | Hardcode trực tiếp trong `app.py` (`OPENAI_API_KEY`, `DATABASE_URL`, `DEBUG = True`, `MAX_TOKENS = 500`) | Đọc tập trung từ environment variables qua `config.py` (`Settings` dùng `os.getenv(...)` + `validate()` fail-fast) và có `.env.example` | Không làm lộ secret lên Git; dễ thay đổi cấu hình giữa dev/staging/prod mà không cần sửa code; phát hiện sớm khi thiếu biến bắt buộc ở production. |
| **Host, Port & Reload** | `host="localhost"`, `port=8000`, `reload=True` | `host=settings.host` (`0.0.0.0`), `port=settings.port` (đọc `PORT`), `reload=settings.debug` | `0.0.0.0` cho phép container nhận traffic từ bên ngoài; đọc `PORT` để tương thích Railway/Render/Cloud Run; tắt `reload` giúp ổn định và tiết kiệm tài nguyên. |
| **Health check** | ❌ Không có | ✅ `GET /health` (liveness) và `GET /ready` (readiness, trả `503` khi chưa sẵn sàng) | Cloud platform và load balancer dựa vào `/health` để tự restart container bị treo, và `/ready` để chỉ gửi traffic khi app đã khởi tạo xong. |
| **Logging** | `print("[DEBUG] ...")` và in luôn cả `OPENAI_API_KEY` | Structured JSON logging (`logging` + `json.dumps`), chỉ log metadata (`question_length`, `client_ip`), không log secret | Log dạng JSON dễ thu thập, lọc và phân tích trên Datadog/Loki/ELK; tránh rò rỉ thông tin nhạy cảm qua log. |
| **Shutdown** | Tắt đột ngột | Graceful shutdown với FastAPI `lifespan` (`is_ready = False`, chờ hoàn thành in-flight requests) và đăng ký `signal.SIGTERM` | Khi deploy bản mới hoặc scale down, các request đang chạy vẫn hoàn tất bình thường, không làm mất dữ liệu hay trả lỗi 502 cho người dùng. |
| **API Input & CORS** | Nhận `question` qua query param, không cấu hình CORS | Nhận JSON body, validate trả `422` khi thiếu `question`, cấu hình `CORSMiddleware` theo `ALLOWED_ORIGINS` | Chuẩn hóa REST API, tránh lộ dữ liệu câu hỏi trên URL/access log, và kiểm soát nguồn gọi API hợp lệ. |

**Ví dụ cụ thể anti-pattern trong `develop/app.py` đã được sửa trong `production/` (kèm dòng code):**
- **Hardcode secret & config:**
  - `01-localhost-vs-production/develop/app.py` (dòng 17): `OPENAI_API_KEY = "sk-hardcoded-fake-key-never-do-this"`
  - Đã sửa tại `01-localhost-vs-production/production/config.py` (dòng 27): `openai_api_key: str = field(default_factory=lambda: os.getenv("OPENAI_API_KEY", ""))`
- **Bind host/port cố định & debug reload:**
  - `01-localhost-vs-production/develop/app.py` (dòng 51–53): `host="localhost"`, `port=8000`, `reload=True`
  - Đã sửa tại `01-localhost-vs-production/production/app.py` (dòng 196–198): `host=settings.host`, `port=settings.port`, `reload=settings.debug`
- **Thiếu health check:**
  - `01-localhost-vs-production/develop/app.py`: không có endpoint `/health` hay `/ready`.
  - Đã sửa tại `01-localhost-vs-production/production/app.py` (dòng 135–161): bổ sung `@app.get("/health")` và `@app.get("/ready")`.

---

## Part 2: Docker

### Exercise 2.1: Dockerfile questions

Đọc `02-docker/develop/Dockerfile`:

1. **Base image là gì?** `python:3.11` (full Python distribution, dung lượng lớn vì chứa sẵn nhiều công cụ hệ thống và build tools).
2. **Working directory là gì?** `/app` (`WORKDIR /app`), là thư mục làm việc mặc định bên trong container nơi `requirements.txt` và source code được copy vào.
3. **Tại sao `COPY requirements.txt` trước `COPY` source code?** Để tận dụng **Docker layer cache**. `requirements.txt` ít thay đổi hơn source code (`app.py`). Khi chỉ sửa code mà không đổi thư viện, Docker tái sử dụng cache layer `RUN pip install`, giúp build nhanh hơn rất nhiều. Nếu copy source trước, sửa 1 dòng code cũng làm mất cache và phải cài lại toàn bộ dependencies.
4. **`CMD` vs `ENTRYPOINT` khác nhau thế nào?**
   - `CMD` định nghĩa lệnh (hoặc tham số mặc định) khi container khởi chạy và **có thể bị ghi đè** khi truyền lệnh mới lúc chạy `docker run <image> <new-cmd>`.
   - `ENTRYPOINT` định nghĩa **lệnh thực thi cố định** của container; mọi tham số truyền thêm ở `docker run` sẽ được nối vào làm argument cho `ENTRYPOINT` (chỉ đổi được khi dùng cờ `--entrypoint`).

### Exercise 2.2: Build và run container `develop`

Build từ gốc repo và test container `my-agent:develop` (endpoint `/ask` nhận `question` qua query param):

```bash
docker build -f 02-docker/develop/Dockerfile -t my-agent:develop .
docker run -d --rm --name cp2-dev -p 8000:8000 my-agent:develop
curl -sS -i http://localhost:8000/health
curl -sS -i -X POST "http://localhost:8000/ask?question=What+is+Docker%3F"
docker stop cp2-dev
```

Kết quả gọi container thực tế:
```http
HTTP/1.1 200 OK
date: Thu, 26 Nov 2026 08:58:22 GMT
server: uvicorn
content-length: 53
content-type: application/json

{"status":"ok","uptime_seconds":0.2,"container":true}
```

```http
HTTP/1.1 200 OK
date: Thu, 26 Nov 2026 08:58:22 GMT
server: uvicorn
content-length: 103
content-type: application/json

{"answer":"Container là cách đóng gói app để chạy ở mọi nơi. Build once, run anywhere!"}
```

### Exercise 2.3: Multi-stage build & Image size comparison

Phân tích `02-docker/production/Dockerfile`:
- **Stage 1 (`builder` — `FROM python:3.11-slim AS builder`):** Cài đặt build tools (`gcc`, `libpq-dev`) và cài Python packages vào `/root/.local` bằng `pip install --no-cache-dir --user -r requirements.txt`. Stage này không dùng để deploy.
- **Stage 2 (`runtime` — `FROM python:3.11-slim AS runtime`):** Bắt đầu từ image `python:3.11-slim` sạch, tạo non-root user `appuser`, chỉ `COPY --from=builder /root/.local /home/appuser/.local`, copy `main.py` và `utils/mock_llm.py`, cấu hình `HEALTHCHECK` và chạy `uvicorn` bằng user `appuser`.
- **Tại sao image nhỏ hơn?** Vì image cuối cùng dùng base `python:3.11-slim` thay cho `python:3.11` full và **loại bỏ hoàn toàn** compiler (`gcc`), header libraries (`libpq-dev`), apt cache cùng các file trung gian từ stage `builder`.

Kết quả đo thực tế bằng `docker images my-agent` và `docker image inspect`:
```text
IMAGE               ID             DISK USAGE   CONTENT SIZE   EXTRA
my-agent:advanced   5144a9421dfe        240MB         57.4MB
my-agent:develop    e6aa38b67b56       1.67GB          426MB

[my-agent:develop]  1667776039 bytes (~1667.8 MB)
[my-agent:advanced]  239815460 bytes (~239.8 MB)
```

- Develop (`my-agent:develop`): **1.67 GB (1667.8 MB)**
- Production (`my-agent:advanced`): **240 MB (239.8 MB)**
- Difference: giảm **85.6%** (`(1667.8 - 239.8) / 1667.8 × 100% = 85.62%`)

### Exercise 2.4: Docker Compose stack

Đọc `02-docker/production/docker-compose.yml` và `02-docker/production/nginx/nginx.conf`:

**Các services được start và cách giao tiếp:**
1. **`nginx`** (`nginx:alpine`, mở cổng `80:80`, `443:443` ra host): Reverse proxy & load balancer, áp dụng rate limit (`10r/s`), thêm security headers (`X-Frame-Options`, `X-Content-Type-Options`, `X-XSS-Protection`) và forward request tới `agent:8000`.
2. **`agent`** (build từ `02-docker/production/Dockerfile` target `runtime`, cổng nội bộ `8000`, không expose trực tiếp ra host): Nhận request từ Nginx, kết nối tới `redis` (`redis://redis:6379/0`) và `qdrant` (`http://qdrant:6333`), chỉ khởi động sau khi `redis` và `qdrant` đạt trạng thái `service_healthy`.
3. **`redis`** (`redis:7-alpine`, cổng nội bộ `6379`, volume `redis_data`): Cache cho session và rate limiting.
4. **`qdrant`** (`qdrant/qdrant:v1.9.0`, cổng nội bộ `6333`, volume `qdrant_data`): Vector database cho RAG.
- Cả 4 services giao tiếp qua Docker bridge network nội bộ tên `internal` bằng service name (`agent`, `redis`, `qdrant`).

**Architecture Diagram:**
```text
                    ┌─────────────────────────────────────────────────────┐
                    │               Docker Network: internal              │
                    │                                                     │
┌────────┐  :80     │  ┌─────────────┐  :8000   ┌───────────┐  :6379  ┌───────┐
│ Client │─────────▶│  │ Nginx (LB)  │─────────▶│   Agent   │────────▶│ Redis │
└────────┘          │  │ nginx:alpine│          │ (FastAPI) │         └───────┘
                    │  └─────────────┘          └─────┬─────┘
                    │                                 │ :6333
                    │                                 ▼
                    │                           ┌───────────┐
                    │                           │  Qdrant   │
                    │                           │ (VectorDB)│
                    │                           └───────────┘
                    └─────────────────────────────────────────────────────┘
```

**Kết quả test thực tế qua Nginx (`docker compose -p k5-day14-docker up -d --build`):**
```text
NAME                       IMAGE                   COMMAND                  SERVICE   CREATED          STATUS                           PORTS
k5-day14-docker-agent-1    k5-day14-docker-agent   "uvicorn main:app --…"   agent     13 seconds ago   Up 1 second (health: starting)   8000/tcp
k5-day14-docker-nginx-1    nginx:alpine            "/docker-entrypoint.…"   nginx     13 seconds ago   Up 1 second                      0.0.0.0:80->80/tcp, [::]:80->80/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp
k5-day14-docker-qdrant-1   qdrant/qdrant:v1.9.0    "./entrypoint.sh"        qdrant    13 seconds ago   Up 12 seconds (healthy)          6333-6334/tcp
k5-day14-docker-redis-1    redis:7-alpine          "docker-entrypoint.s…"   redis     13 seconds ago   Up 12 seconds (healthy)          6379/tcp
```

```http
HTTP/1.1 200 OK
Server: nginx
Date: Thu, 26 Nov 2026 09:03:59 GMT
Content-Type: application/json
Content-Length: 95
Connection: keep-alive
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block

{"status":"ok","uptime_seconds":0.8,"version":"2.0.0","timestamp":"2026-11-26T09:03:59.233686"}
```

```http
HTTP/1.1 200 OK
Server: nginx
Date: Thu, 26 Nov 2026 09:03:59 GMT
Content-Type: application/json
Content-Length: 95
Connection: keep-alive
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block

{"answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé."}
```

Sau khi test xong đã dọn sạch stack bằng `docker compose -p k5-day14-docker down`.

---

## Part 3: Cloud Deployment

### Exercise 3.1: Railway deployment (Agent Part 6 — `06-lab-complete/`)

- **Platform:** Railway (Docker build từ `06-lab-complete/` + Railway Redis)
- **URL:** https://day14-production-b24d3c44.up.railway.app
- **Chi tiết triển khai & lệnh test:** [DEPLOYMENT.md](DEPLOYMENT.md)
- **Screenshots:**
  - [Deployment dashboard](screenshots/dashboard.png)
  - [Service running](screenshots/running.png)
  - [Test results](screenshots/test.png)
- **Kết quả chạy 4 lệnh tự kiểm CP6:**
  - `GET /health` → `200`
  - `GET /ready` → `200` (xác nhận agent kết nối thành công tới Redis trên Railway)
  - `POST /ask` (không có header `X-API-Key`) → `401`
  - `POST /ask` (có header `X-API-Key` hợp lệ) → `200`

### Exercise 3.2: So sánh `railway.toml` với `render.yaml`

Đối chiếu `03-cloud-deployment/railway/railway.toml`, `06-lab-complete/railway.toml` và `03-cloud-deployment/render/render.yaml`:

| Tiêu chí | `railway.toml` | `render.yaml` | Vì sao khác nhau? |
|---|---|---|---|
| **Định dạng & Phạm vi** | TOML, cấu hình **từng service riêng lẻ** (`[build]`, `[deploy]`). | YAML (Blueprint — Infrastructure as Code), khai báo **nhiều service cùng lúc** (`services:` gồm cả `web` và `redis`) trong 1 file. | Railway ưu tiên cấu hình gọn nhẹ cho từng service qua CLI/UI; Render dùng Blueprint để quản lý đồng bộ toàn bộ stack từ Git. |
| **Build & Runtime** | Chọn `builder = "DOCKERFILE"` hoặc `"NIXPACKS"`, `dockerfilePath`, `startCommand`. | Khai báo `runtime: python` hoặc `docker`, `buildCommand`, `startCommand`, `region`, `plan` (`free`/`starter`...). | Render yêu cầu khai báo tường minh region, gói tài nguyên và lệnh build/start ngay trong file Blueprint. |
| **Health check & Restart** | `healthcheckPath = "/health"`, `healthcheckTimeout = 30`, `restartPolicyType = "ON_FAILURE"`, `restartPolicyMaxRetries = 3`. | `healthCheckPath: /health`, `autoDeploy: true`. | Railway cho cấu hình chi tiết chính sách retry khi crash; Render tự quản lý health check và auto-deploy từ GitHub. |
| **Biến môi trường & Secrets** | Không khai báo biến/secret trong `railway.toml` — quản lý qua Railway Dashboard hoặc `railway variables set`. | Khai báo danh sách `envVars:` trực tiếp trong YAML; secret dùng `sync: false` (nhập tay trên dashboard) hoặc `generateValue: true` (Render tự sinh), không ghi giá trị thật. | Cả hai đều tuân thủ 12-Factor (không commit secret vào Git), riêng Render cho phép định nghĩa luôn liên kết service (`fromService`) trong file IaC. |

### Exercise 3.3: GCP Cloud Run CI/CD Pipeline (`03-cloud-deployment/production-cloud-run/`)

Đọc `cloudbuild.yaml` và `service.yaml`:
- Khi có commit push lên nhánh `main`, **Google Cloud Build** (`cloudbuild.yaml`) tự động chạy pipeline 4 bước tuần tự (`waitFor`):
  1. **`test`**: dùng image `python:3.11-slim` cài `requirements.txt` + `pytest` và chạy bộ test (`pytest tests/`).
  2. **`build`**: build Docker image có tận dụng layer cache (`--cache-from`), gắn 2 tag `:$COMMIT_SHA` và `:latest`.
  3. **`push`**: đẩy toàn bộ tag lên Container Registry (`gcr.io/$PROJECT_ID/ai-agent`).
  4. **`deploy`**: chạy `gcloud run deploy` triển khai image `:$COMMIT_SHA` lên Cloud Run (`asia-southeast1`), mở public endpoint, đặt `min-instances=1` (tránh cold start), `max-instances=10`, `512Mi` RAM / `1 CPU` và nạp secret từ **Secret Manager** (`--set-secrets`).
- File **`service.yaml`** khai báo service Cloud Run theo chuẩn Knative IaC (`serving.knative.dev/v1`), bổ sung `containerConcurrency: 80`, tham chiếu secret qua `secretKeyRef`, cùng `livenessProbe` (`/health`) và `startupProbe` (`/ready`).

---

## Part 4: API Security

### Exercise 4.1: API Key authentication (`04-api-gateway/develop/app.py`)

**Phân tích code:**
- **API key được check ở đâu?** Trong dependency `verify_api_key` (dòng 36–54) dùng `APIKeyHeader(name="X-API-Key", auto_error=False)`, và gắn vào endpoint `POST /ask` qua `_key: str = Depends(verify_api_key)` (dòng 70). Các endpoint public (`/`, `/health`) không gắn dependency này.
- **Điều gì xảy ra nếu thiếu hoặc sai key?**
  - Thiếu header `X-API-Key` → `HTTP 401 Unauthorized` (`Missing API key. Include header: X-API-Key: <your-key>`).
  - Sai giá trị key → `HTTP 403 Forbidden` (`Invalid API key.`).
- **Làm sao rotate key?** Tạo key mới, cập nhật biến môi trường `AGENT_API_KEY` (trong production nên hỗ trợ đồng thời cả key cũ và key mới trong giai đoạn chuyển tiếp để không gây downtime), phân phối key mới cho client, sau đó thu hồi/xóa key cũ khỏi cấu hình.

**Kết quả test thực tế (`AGENT_API_KEY=secret-key-123 python3 app.py`):**

- Không có key (`401`):
```http
HTTP/1.1 401 Unauthorized
date: Thu, 26 Nov 2026 09:18:03 GMT
server: uvicorn
content-length: 67
content-type: application/json

{"detail":"Missing API key. Include header: X-API-Key: <your-key>"}
```

- Sai key (`403`):
```http
HTTP/1.1 403 Forbidden
date: Thu, 26 Nov 2026 09:18:03 GMT
server: uvicorn
content-length: 29
content-type: application/json

{"detail":"Invalid API key."}
```

- Có key hợp lệ (`200`):
```http
HTTP/1.1 200 OK
date: Thu, 26 Nov 2026 09:18:03 GMT
server: uvicorn
content-length: 145
content-type: application/json

{"question":"Hello","answer":"Đây là câu trả lời từ AI agent (mock). Trong production, đây sẽ là response từ OpenAI/Anthropic."}
```

### Exercise 4.2 & 4.3: JWT authentication & Rate limiting (`04-api-gateway/production/`)

**Phân tích JWT flow (`auth.py`):**
1. Client gửi `POST /auth/token` với `{"username": "student", "password": "demo123"}`.
2. Server xác thực qua `authenticate_user()`, ký JWT bằng thuật toán `HS256` (`create_token`) chứa `sub` (username), `role`, `iat`, `exp` (hết hạn sau 60 phút).
3. Client gửi token qua header `Authorization: Bearer <token>` khi gọi `POST /ask`.
4. `verify_token()` xác minh chữ ký và hạn dùng của token (stateless, không cần truy vấn DB mỗi request). Thiếu hoặc hết hạn → `401`, token không hợp lệ → `403`.

**Phân tích Rate Limiting (`rate_limiter.py` & `app.py`):**
- **Algorithm:** **Sliding Window** — lưu `deque` các timestamp request của từng `user_id` trong cửa sổ `window_seconds = 60` giây; mỗi request mới loại bỏ các timestamp cũ hơn `now - 60` (`popleft()`), nếu `len(window) >= max_requests` thì trả `HTTP 429 Too Many Requests` kèm headers `Retry-After`, `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`.
- **Limit:** `user` (`student`) = **10 requests/phút** (`rate_limiter_user`); `admin` (`teacher`) = **100 requests/phút** (`rate_limiter_admin`).
- **Cách nâng / bypass limit cho admin:** Trong `app.py` (dòng 141), chọn limiter theo role: `limiter = rate_limiter_admin if role == "admin" else rate_limiter_user` (hoặc bỏ qua bước gọi `limiter.check()` nếu `role == "admin"` để bypass hoàn toàn).

**Kết quả test thực tế (đã che JWT token):**

- Không có token (`401`):
```http
HTTP/1.1 401 Unauthorized
date: Thu, 26 Nov 2026 09:18:06 GMT
server: uvicorn
www-authenticate: Bearer
content-length: 76
content-type: application/json
x-content-type-options: nosniff
x-frame-options: DENY
x-xss-protection: 1; mode=block
referrer-policy: strict-origin-when-cross-origin

{"detail":"Authentication required. Include: Authorization: Bearer <token>"}
```

- Lấy token (`POST /auth/token` với `student` / `demo123`): `eyJhbGciOiJIUzI1NiIs...<REDACTED>`
- Gọi `POST /ask` với Bearer token hợp lệ (`200`, request 1/10):
```http
HTTP/1.1 200 OK
date: Thu, 26 Nov 2026 09:18:06 GMT
server: uvicorn
content-length: 192
content-type: application/json
x-content-type-options: nosniff
x-frame-options: DENY
x-xss-protection: 1; mode=block
referrer-policy: strict-origin-when-cross-origin

{"question":"Explain JWT","answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận.","usage":{"requests_remaining":9,"budget_remaining_usd":1.9e-05}}
```

- Vòng lặp test rate limit (requests 2..11):
```text
Request 2 -> HTTP 200
Request 3 -> HTTP 200
Request 4 -> HTTP 200
Request 5 -> HTTP 200
Request 6 -> HTTP 200
Request 7 -> HTTP 200
Request 8 -> HTTP 200
Request 9 -> HTTP 200
Request 10 -> HTTP 200
Request 11 -> HTTP 429
```

- Response `429 Too Many Requests` thực tế khi vượt giới hạn 10 req/phút:
```http
HTTP/1.1 429 Too Many Requests
date: Thu, 26 Nov 2026 09:18:07 GMT
server: uvicorn
x-ratelimit-limit: 10
x-ratelimit-remaining: 0
x-ratelimit-reset: 1795684747
retry-after: 59
content-length: 98
content-type: application/json
x-content-type-options: nosniff
x-frame-options: DENY
x-xss-protection: 1; mode=block
referrer-policy: strict-origin-when-cross-origin

{"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}
```

### Exercise 4.4: Cost guard implementation

**Cơ chế trong `04-api-gateway/production/cost_guard.py`:**
- Mỗi user có `UsageRecord` theo ngày (`YYYY-MM-DD`) theo dõi `input_tokens`, `output_tokens`, `request_count` và tính `total_cost_usd` theo đơn giá token (`$0.00015 / 1K input`, `$0.0006 / 1K output`).
- **Trước khi gọi LLM (`check_budget`):**
  - Nếu tổng chi phí toàn hệ thống `_global_cost >= global_daily_budget_usd` (`$10/ngày`) → trả `503 Service Unavailable`.
  - Nếu chi phí của user `>= daily_budget_usd` (`$1/ngày`) → trả **`402 Payment Required`**.
  - Nếu đạt ngưỡng `80%` (`warn_at_pct = 0.8`) → ghi cảnh báo `logger.warning`.
- **Sau khi gọi LLM (`record_usage`):** Cộng dồn token thực tế và chi phí USD vào cả bản ghi user lẫn `_global_cost`.

**Triển khai production với Redis (stateless):**
- Thay vì lưu dict trong RAM (mất khi restart và không dùng chung giữa nhiều worker/instance), lưu chi tiêu trong Redis theo key chu kỳ như `budget:{user_id}:{YYYY-MM}` (hoặc `budget:{YYYY-MM-DD}`).
- Trước khi gọi LLM: đọc `current = float(r.get(key) or 0)`, nếu `current + estimated_cost > limit` thì chặn bằng `HTTP 402`.
- Sau khi gọi LLM: cộng atomic bằng `r.incrbyfloat(key, actual_cost)` và đặt `r.expire(key, 32 * 24 * 3600)` (cho budget tháng) để tự reset sang chu kỳ mới.

**Vì sao cần cả Rate Limit lẫn Cost Guard?**
- **Rate limit** bảo vệ **tốc độ & tài nguyên hệ thống** (chống spam/DDoS, giới hạn số request/phút).
- **Cost guard** bảo vệ **ngân sách (tiền)**. Một user vẫn có thể gọi chậm dưới rate limit (vd < 10 req/phút) nhưng gửi prompt rất dài hoặc gọi model đắt tiền để tiêu cạn budget LLM; ngược lại, chỉ có cost guard mà không có rate limit thì hệ thống vẫn có thể bị quá tải bởi burst traffic. Do đó production bắt buộc cần cả hai.

---

## Part 5: Scaling & Reliability

### Exercise 5.1 & 5.2: Health checks & Graceful shutdown (`05-scaling-reliability/develop/app.py`)

**Phân biệt Liveness (`/health`) vs Readiness (`/ready`):**
- **`GET /health` (Liveness probe):** Kiểm tra *process còn sống không*. Trả `200 OK` kèm `status`, `uptime_seconds`, `version`, `checks.memory`. Nếu fail hoặc timeout → nền tảng (Docker/K8s/Railway/Render) sẽ **restart container**.
- **`GET /ready` (Readiness probe):** Kiểm tra *instance đã sẵn sàng nhận traffic chưa* (kiểm tra cờ `_is_ready` và kết nối dependencies như Redis/DB). Trả `503 Service Unavailable` khi đang khởi động, đang shutdown hoặc mất kết nối dependency để load balancer **ngừng gửi traffic mới** vào instance đó (nhưng không restart container).

**Cơ chế Graceful shutdown (`app.py`):**
- Middleware `track_requests` (dòng 72–81) đếm `_in_flight_requests` cho mỗi request.
- Khi nhận `SIGTERM`, `handle_sigterm` ghi log và uvicorn kích hoạt phần shutdown của `lifespan` (dòng 54–66): đặt `_is_ready = False` (để `/ready` trả `503`), chờ `_in_flight_requests == 0` (tối đa `timeout_graceful_shutdown=30` giây) rồi mới thoát sạch với exit code `0`, không cắt ngang request đang xử lý.

**Kết quả test thực tế (`05-scaling-reliability/develop/app.py` trong WSL2):**

- `GET /health` và `GET /ready`:
```http
HTTP/1.1 200 OK
date: Thu, 26 Nov 2026 09:30:58 GMT
server: uvicorn
content-length: 195
content-type: application/json

{"status":"ok","uptime_seconds":0.4,"version":"1.0.0","environment":"development","timestamp":"2026-11-26T09:30:58.965199+00:00","checks":{"memory":{"status":"ok","note":"psutil not installed"}}}
```

```http
HTTP/1.1 200 OK
date: Thu, 26 Nov 2026 09:30:58 GMT
server: uvicorn
content-length: 37
content-type: application/json

{"ready":true,"in_flight_requests":1}
```

- Test graceful shutdown (gửi `POST /ask?question=Long+task` song song với `kill -TERM <PID>`):
```http
HTTP/1.1 200 OK
date: Thu, 26 Nov 2026 09:30:58 GMT
server: uvicorn
content-length: 126
content-type: application/json

{"answer":"Đây là câu trả lời từ AI agent (mock). Trong production, đây sẽ là response từ OpenAI/Anthropic."}
```

Log server thực tế chứng minh request vẫn hoàn tất `200 OK` sau khi nhận `SIGTERM`:
```text
INFO:     Shutting down
INFO:     127.0.0.1:58788 - "POST /ask?question=Long+task HTTP/1.1" 200 OK
INFO:     Waiting for application shutdown.
2026-11-26 16:31:02,081 INFO 🔄 Graceful shutdown initiated...
2026-11-26 16:31:02,081 INFO ✅ Shutdown complete
INFO:     Application shutdown complete.
INFO:     Finished server process [6883]
2026-11-26 16:31:02,082 INFO Received signal 15 — uvicorn will handle graceful shutdown
```

### Exercise 5.3: Stateless design (`05-scaling-reliability/production/app.py`)

**Vì sao state lưu trong RAM bị hỏng khi chạy nhiều instance?**
- Khi chạy nhiều instance phía sau load balancer, mỗi instance có bộ nhớ RAM riêng biệt. Nếu lưu conversation history trong dict trên RAM của Instance 1, request tiếp theo của cùng user khi Nginx chuyển sang Instance 2 sẽ **không thấy lịch sử cũ** (mất ngữ cảnh hội thoại) và toàn bộ state cũng mất khi container restart.

**Cách thiết kế stateless trong `production/app.py`:**
- Lưu toàn bộ session và conversation history tập trung trong **Redis** (`save_session` dùng `_redis.setex(f"session:{session_id}", 3600, serialized)` với TTL 1 giờ; `load_session` đọc qua `_redis.get(...)`; `append_to_history` giữ tối đa 20 messages).
- Nhờ đó bất kỳ instance nào cũng có thể phục vụ mọi request của mọi user mà không mất dữ liệu.

### Exercise 5.4 & 5.5: Load balancing & Test stateless (`k5-day14-scaling`)

**Kiến trúc stack (`05-scaling-reliability/production/`):**
- `nginx` (cổng host `8080` → `80`): dùng Docker DNS `resolver 127.0.0.11` để round-robin tới `agent:8000`, thêm header `X-Served-By`, và cấu hình `proxy_next_upstream error timeout http_503` để tự failover nếu 1 instance gặp lỗi.
- `agent` (`--scale agent=3`): 3 instance độc lập (`instance-097f95`, `instance-561d7d`, `instance-62349f`), cùng kết nối `redis://redis:6379/0`.
- `redis` (`redis:7-alpine`): lưu trữ session chung cho cả 3 agent instances.

**Kết quả chạy thực tế (`docker compose -p k5-day14-scaling up -d --build --scale agent=3` và `python3 test_stateless.py`):**
```text
============================================================
Stateless Scaling Demo
============================================================

Session ID: a1644f13-38ca-450b-808e-79a30f312743

Request 1: [instance-097f95]
  Q: What is Docker?
  A: Container là cách đóng gói app để chạy ở mọi nơi. Build once, run anywhere!...

Request 2: [instance-62349f]
  Q: Why do we need containers?
  A: Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé....

Request 3: [instance-097f95]
  Q: What is Kubernetes?
  A: Đây là câu trả lời từ AI agent (mock). Trong production, đây sẽ là response từ O...

Request 4: [instance-561d7d]
  Q: How does load balancing work?
  A: Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận....

Request 5: [instance-62349f]
  Q: What is Redis used for?
  A: Đây là câu trả lời từ AI agent (mock). Trong production, đây sẽ là response từ O...

------------------------------------------------------------
Total requests: 5
Instances used: {'instance-561d7d', 'instance-097f95', 'instance-62349f'}
✅ All requests served despite different instances!

--- Conversation History ---
Total messages: 10
  [user]: What is Docker?...
  [assistant]: Container là cách đóng gói app để chạy ở mọi nơi. Build once...
  [user]: Why do we need containers?...
  [assistant]: Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đ...
  [user]: What is Kubernetes?...
  [assistant]: Đây là câu trả lời từ AI agent (mock). Trong production, đây...
  [user]: How does load balancing work?...
  [assistant]: Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã đư...
  [user]: What is Redis used for?...
  [assistant]: Đây là câu trả lời từ AI agent (mock). Trong production, đây...

✅ Session history preserved across all instances via Redis!
```

**Giải thích kết quả:**
- 5 request trong cùng một session (`a1644f13-38ca-450b-808e-79a30f312743`) được Nginx phân tán đều cho **cả 3 instance khác nhau** (`instance-097f95`, `instance-62349f`, `instance-561d7d`), xác nhận cả trong output `test_stateless.py` lẫn `docker compose -p k5-day14-scaling logs agent`.
- Khi gọi `GET /chat/{session_id}/history`, hệ thống vẫn trả về đủ **10 messages** (5 câu user + 5 câu assistant) nhờ state được lưu tập trung trong Redis (stateless design).
- Sau khi test xong đã dọn sạch stack bằng `docker compose -p k5-day14-scaling down` để giải phóng cổng `8080`.

---

## Part 6: Final Project

Kết quả chạy `python3 check_production_ready.py` đầy đủ (có Docker, trên WSL2 `posix`) tại `06-lab-complete/` (image `297 MB`, `docker stop` exit code `0` trong `1.4s`, `41/41 checks passed`):

```text
================================================================
  📋 Checklist Deliverable
     ✅ Dockerfile (multi-stage, < 500 MB)
     ✅ docker-compose.yml (agent + redis)
     ✅ .dockerignore
     ✅ Health check endpoint (GET /health)
     ✅ Readiness endpoint (GET /ready)
     ✅ API Key authentication
     ✅ Rate limiting
     ✅ Cost guard
     ✅ Config từ environment variables
     ✅ Structured logging
     ✅ Graceful shutdown
     ✅ Public URL ready (Railway / Render config)
----------------------------------------------------------------
  Result: 12/12 tiêu chí đạt · 41/41 checks passed
  🎉 PASS 12/12 — PRODUCTION READY! Deploy nào!
================================================================
```

---

## AI Log

*(Cập nhật mỗi lần dùng AI hỗ trợ câu trả lời hoặc code Part 6 theo `RULES.md`: hỏi gì, nhận gì, tự sửa và tự kiểm tra thế nào.)*

- **CP1:** Hỏi đối chiếu các anti-pattern giữa `develop/app.py` và `production/app.py`. Đã tự chạy cả hai bản trên WSL2, gọi `curl` kiểm chứng trực tiếp và tự đối chiếu từng dòng code trong repo trước khi ghi câu trả lời.
- **CP2:** Dùng AI để hướng dẫn quy trình CP2, build thật 2 image (`my-agent:develop` = `1.67 GB`, `my-agent:advanced` = `240 MB`, giảm `85.6%`), chạy container `develop` và Docker Compose stack `k5-day14-docker` (4 services: `nginx`, `agent`, `redis`, `qdrant`), test trực tiếp qua Nginx và cập nhật kết quả thực tế vào `MISSION_ANSWERS.md`.
- **CP3:** Dùng AI để hướng dẫn quy trình CP3, chạy thật cả 2 bản `04-api-gateway/develop/app.py` (`AGENT_API_KEY=secret-key-123`) và `04-api-gateway/production/app.py` (`POST /auth/token` với `student`/`demo123`) trên WSL2, thu thập output `curl -i` thực tế cho các mã `401`, `403`, `200`, `429` (đã che token) và cập nhật vào `MISSION_ANSWERS.md`.
- **CP4:** Dùng AI để hướng dẫn quy trình CP4, chạy thật `05-scaling-reliability/develop/app.py` (test `/health`, `/ready` và graceful shutdown với `SIGTERM` trên WSL2) và chạy stack 3 instance `k5-day14-scaling` + `python3 test_stateless.py` (cả 3 instance `instance-097f95`, `instance-62349f`, `instance-561d7d` phục vụ cùng session và giữ đủ 10 messages qua Redis), sau đó ghi kết quả thực tế vào `MISSION_ANSWERS.md`.
- **CP5:** Dùng AI để triển khai các TODO trong `06-lab-complete/` (`app/config.py`, `redis_client.py`, `auth.py`, `rate_limiter.py`, `cost_guard.py`, `main.py`, `Dockerfile`, `docker-compose.yml`, `.dockerignore`, `.env.example`, `railway.toml`), không sửa `check_production_ready.py`. Đã chạy thật `python3 check_production_ready.py` chế độ đầy đủ trên WSL2 với Docker đạt `PASS 12/12` (`41/41 checks passed`, image `297 MB`, `docker stop` `1.4s` exit code `0`) và dán kết quả vào `MISSION_ANSWERS.md`.
- **CP6:** Dùng AI để hướng dẫn quy trình deploy `06-lab-complete/` lên Railway kèm Redis, chuẩn hóa `DEPLOYMENT.md`, so sánh `railway.toml` vs `render.yaml` và phân tích `cloudbuild.yaml`/`service.yaml`. Đã tự deploy lên Railway (`https://day14-production-b24d3c44.up.railway.app`), cấu hình biến môi trường trên Dashboard, kiểm tra 4 lệnh tự kiểm (`200/200/401/200`) và chụp đủ 3 ảnh trong `screenshots/`.
- **CP7:** Dùng AI để thêm metric `agent_question_length_chars` vào `develop/app.py`, tạo workflow CI `.github/workflows/eval.yml`, chạy thật 7 bài load test (4 mức concurrency + 3 mức `MOCK_SLOW_RATE`) và 3 bài eval, và điền chính xác số liệu từ 10 file JSON vào `BENCHMARK_REPORT.md`.
- **CP8:** Dùng AI để sửa lỗi thiếu `ENV PYTHONUSERBASE=/home/agent/.local` trong `production/Dockerfile`, chạy `promtool test rules` (`SUCCESS`), chạy thật Locust headless scaling 1 vs 3. Tự chụp 4 ảnh Part 7 trên trình duyệt và dọn stack sau khi chụp.