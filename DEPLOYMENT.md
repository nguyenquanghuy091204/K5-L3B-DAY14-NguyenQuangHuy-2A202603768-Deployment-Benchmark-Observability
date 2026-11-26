# Deployment Information

## Public URL
https://day14-production-b24d3c44.up.railway.app

## Platform
Railway (Docker deployment từ thư mục `06-lab-complete/` + Railway Redis)

## Test Commands

### 1. Health Check
```bash
curl -sS -i https://day14-production-b24d3c44.up.railway.app/health
# Expected: HTTP 200 {"status": "ok", "environment": "production"}
```

### 2. Readiness Check
```bash
curl -sS -i https://day14-production-b24d3c44.up.railway.app/ready
# Expected: HTTP 200 {"status": "ready"}
```

### 3. API Test
```bash
curl -sS -i -X POST https://day14-production-b24d3c44.up.railway.app/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "Hello"}'
# Expected: HTTP 401 {"detail": "Invalid or missing API key"}
```

### 4. API Test
```bash
curl -sS -i -X POST https://day14-production-b24d3c44.up.railway.app/ask \
  -H "X-API-Key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "test", "question": "Hello"}'
# Expected: HTTP 200 {"question": "Hello", "answer": "...", "cost_usd": ...}
```

## Environment Variables Set
*(Toàn bộ được cấu hình trực tiếp trên Railway Dashboard, không lưu trong source code)*
- `PORT` (`${PORT:-8000}`)
- `REDIS_URL` (trỏ tới Railway Redis service)
- `AGENT_API_KEY` (secret đặt trên Railway)
- `ENVIRONMENT` (`production`)
- `RATE_LIMIT_PER_MINUTE` (`10`)
- `DAILY_BUDGET_USD` (`1.0`)
- `LOG_LEVEL` (`INFO`)

## Screenshots
- [Deployment dashboard](screenshots/dashboard.png)
- [Service running](screenshots/running.png)
- [Test results](screenshots/test.png)