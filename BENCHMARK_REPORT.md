# Benchmark & Observability Report — Day 14

> Mọi con số dưới đây đều lấy trực tiếp từ các file JSON trong `reports/` và CSV trong `benchmark-results/` chạy thực tế.

**Họ tên:** Nguyen Quang Huy - 2A202603768
**Ngày chạy:** 2026-11-26
**Môi trường:** Windows + WSL2 (Ubuntu, Python 3.12.3), Docker Desktop

---

## 1. SLO của agent

| SLI | SLO | Lý do chọn ngưỡng này |
|---|---|---|
| p95 latency `/ask` | < 500 ms | Đảm bảo ít nhất 95% người dùng nhận phản hồi dưới nửa giây, kiểm soát được tail latency thay vì bị che giấu bởi average. |
| Error rate `/ask` | < 2.0 % | Tạo error budget 2% để dung sai các lỗi upstream LLM ngẫu nhiên (~1%) mà không gây báo động giả liên tục. |
| Accuracy trên golden dataset | ≥ 85 % | Đảm bảo chất lượng câu trả lời của agent v2 đạt chuẩn tối thiểu và dùng làm ngưỡng quality gate chặn merge trong CI khi có regression. |

---

## 2. Benchmark hiệu năng (develop, `load_test.py`)

### 2.1 Concurrency vs latency (agent v2)

| Concurrency | RPS | p50 (ms) | p95 (ms) | p99 (ms) | Error rate | SLO |
|---|---|---|---|---|---|---|
| 1 | 4.20 | 189.2 | 222.8 | 1702.6 | 2.00% | PASS |
| 10 | 45.06 | 194.7 | 244.7 | 1670.4 | 0.67% | PASS |
| 50 | 36.86 | 544.8 | 4151.4 | 5990.5 | 1.00% | FAIL (p95 > 500ms) |
| 100 | 40.08 | 1809.8 | 5572.2 | 6856.6 | 0.33% | FAIL (p95 > 500ms) |

**Nhận xét:** RPS có tăng tuyến tính theo concurrency không? Vì sao?

RPS **không** tăng tuyến tính theo concurrency trên toàn dải:
- Từ `concurrency=1` lên `10`, RPS tăng gần tuyến tính từ **4.20** lên **45.06 req/s** trong khi `p95` giữ ổn định (**222.8 ms → 244.7 ms**) vì mỗi request chủ yếu chờ I/O (`asyncio.sleep` mô phỏng LLM) nên 1 worker async có thể xử lý song song tốt 10 request.
- Từ `concurrency=50` và `100`, RPS **bão hòa** quanh **36.86–40.08 req/s** và không tăng thêm được nữa do event loop / CPU / giới hạn socket trên 1 process bị nghẽn hàng đợi, kéo theo `p50` tăng lên `544.8 → 1809.8 ms` và `p95` tăng vọt lên **4151.4 ms** và **5572.2 ms** (vi phạm SLO `p95 ≤ 500 ms`).

### 2.2 Tail latency

*(Đo ở `requests=300`, `concurrency=20` trên agent v2 với 3 mức `MOCK_SLOW_RATE`)*

| `MOCK_SLOW_RATE` | avg (ms) | p95 (ms) | p99 (ms) |
|---|---|---|---|
| 0 | 209.0 | 266.4 | 301.4 |
| 0.03 (mặc định) | 254.2 | 334.6 | 1709.6 |
| 0.1 | 336.5 | 1695.5 | 1790.9 |

**Nhận xét:** Chỉ số nào nhạy nhất với request chậm? Vì sao SLO không nên đặt theo average?

- **p99** nhạy nhất với tail latency: khi `MOCK_SLOW_RATE` tăng từ `0` lên `0.03` (chỉ 3% request chậm), `avg` chỉ tăng nhẹ `+45.2 ms` (`209.0 → 254.2 ms`) và `p95` vẫn ở `334.6 ms`, nhưng **p99 nhảy vọt gần 6 lần** từ `301.4 ms` lên **`1709.6 ms`**.
- Khi `MOCK_SLOW_RATE=0.1` (10% request chậm, vượt ngưỡng 5%), cả **p95 cũng nhảy vọt lên `1695.5 ms`**, trong khi `avg` mới chỉ là `336.5 ms` (nhìn vẫn có vẻ dưới 500 ms).
- Do đó **không nên đặt SLO theo average** vì số đông request nhanh sẽ kéo trung bình xuống và che giấu nhóm người dùng đang phải chờ gần 2 giây; SLO phải đặt theo **p95/p99**.

---

## 3. Benchmark chất lượng (develop, `eval/run_eval.py`)

| Chỉ số | Agent v1 | Agent v2 | Agent v2 (sau khi sửa KB) |
|---|---|---|---|
| Accuracy | 4.3% (1/23) | 91.3% (21/23) | 100.0% (23/23) |
| Avg tokens / câu | 57.7 | 109.0 | 113.7 |
| Tổng cost (USD) | $0.000412 | $0.000759 | $0.000790 |
| Cost / câu đúng (USD) | $0.00041175 | $0.00003616 | $0.00003436 |
| Quality gate | FAIL | PASS | PASS |

**Những câu v2 trả lời sai ban đầu và cách bạn sửa:**

| ID | Keyword bị thiếu | Bạn đã sửa gì |
|---|---|---|
| `scaling-03` | `cpu`, `memory`, `custom metrics` | Thêm entry về Kubernetes HPA (`["hpa", "kubernetes", "autoscal"]`) vào cuối `KNOWLEDGE_BASE` trong `develop/utils/mock_llm.py` (và đồng bộ sang `production/utils/mock_llm.py`). |
| `security-02` | `token`, `hết hạn`, `chữ ký` | Thêm entry so sánh JWT vs API key (`["jwt"]`) vào cuối `KNOWLEDGE_BASE` trong `develop/utils/mock_llm.py` (và đồng bộ sang `production/utils/mock_llm.py`). |

**Nhận xét về trade-off chất lượng / chi phí / latency giữa v1 và v2:**

- Agent **v2** thêm bước retrieval (RAG) nên prompt dài hơn, khiến `Avg tokens / câu` tăng gần gấp đôi (`57.7 → 109.0 → 113.7`) và tổng chi phí tăng gần 2 lần (`$0.000412 → $0.000790`), đồng thời latency tăng thêm ~20 ms cho bước retrieval.
- Tuy nhiên, accuracy tăng vượt trội từ **4.3% (1/23)** lên **91.3% (21/23)** và **100.0% (23/23)** (không có câu nào bị regression so với baseline). Xét theo chỉ số **cost / câu đúng**, v2 sau khi sửa chỉ tốn **$0.00003436**, **rẻ hơn ~12 lần** so với v1 (**$0.00041175**).
- **Quality gate trong CI:** Đã tạo workflow [.github/workflows/eval.yml](.github/workflows/eval.yml) chạy tự động trên mỗi `pull_request` bằng lệnh `python eval/run_eval.py --url http://localhost:8000 --min-accuracy 0.85`. Khi accuracy dưới ngưỡng hoặc có regression so với baseline, `run_eval.py` thoát với **exit code 1**, làm job CI fail và chặn merge PR vào nhánh chính.

---

## 4. Observability stack (production)

### 4.1 Screenshot

- [x] Dashboard Grafana khi đang có tải (thấy rõ Golden Signals): [grafana-dashboard.png](screenshots/grafana-dashboard.png)
- [x] Một trace chậm trong Jaeger (thấy span nào chiếm thời gian): [jaeger-slow-trace.png](screenshots/jaeger-slow-trace.png)
- [x] Một trace lỗi trong Jaeger (có event `exception`): [jaeger-error-trace.png](screenshots/jaeger-error-trace.png)
- [x] Trang Alerts của Prometheus với ≥ 2 alert cùng đang **firing**: [prometheus-alert-firing.png](screenshots/prometheus-alert-firing.png)

**Trả lời câu hỏi Exercise 7.4 (Grafana & Nginx):**
1. **p95 và avg:** Dưới tải ổn định 30 users (2 replicas), `avg` đạt **239.9 ms** trong khi `p95` là **296.6 ms** (và khi có tail latency / tăng tải, p95/p99 tăng vọt lên ~1700 ms). Khoảng cách này phản ánh tail latency từ ~3% request LLM chậm bất thường mà chỉ số trung bình che giấu.
2. **Requests/s theo instance:** Nginx (dùng Docker DNS `server agent:8000 resolve`) phân tán tải khá đều giữa 2 instance agent.
3. **Vì sao input tokens/s lớn hơn output tokens/s?** Vì agent v2 chạy RAG: mỗi prompt gửi vào LLM gồm `SYSTEM_PROMPT` + tài liệu context lấy từ `KNOWLEDGE_BASE` + câu hỏi của user, nên số input tokens (~95 tokens) lớn hơn câu trả lời ngắn gọn ở output (~55 tokens).
4. **`curl http://localhost:8080/metrics` trả về gì? Vì sao?** Trả về **`HTTP/1.1 404 Not Found`** (đã kiểm chứng thực tế) vì `nginx.conf` chặn `location = /metrics { return 404; }` để không lộ thông tin nội bộ (route, lưu lượng, chi phí, version) ra bên ngoài; chỉ Prometheus trong mạng nội bộ Docker (`obs_net`) mới scrape trực tiếp `agent:8000/metrics`.

### 4.2 Thí nghiệm "phá hệ thống"

*(Unit test alert rules bằng `promtool test rules /p/alert_rules_test.yml`: **`SUCCESS`**)*

| # | Thay đổi | Alert nào firing | Thời gian từ lúc đổi → firing | Panel nào phản ánh rõ nhất |
|---|---|---|---|---|
| A | `MOCK_ERROR_RATE=0.2` | `AgentHighErrorRate` | ~1 phút 37 giây (`97s`, `pending` từ `47s`) | Error rate & Requests/s theo status (5xx) |
| B | `MOCK_SLOW_RATE=0.3` | `AgentHighLatencyP95` | ~2 phút 37 giây (`pending` từ `37s`, `for: 2m`) | Latency p50/p95/p99/avg & LLM p95 |
| C | Tải cao / `LLM_MODEL=mock-llm-large` | `LLMCostBurnRateHigh` | Đang `firing` (vượt $2/giờ, `for: 2m`) | Cost USD/giờ & LLM p95 |
| D | `docker pause` 1 instance | `AgentInstanceDown` | ~30–45 giây (`for: 30s`) | Instances up (giảm từ 2 xuống 1) |
| E | `AGENT_VERSION=v1` | Không có | Không firing | Retrieval hit ratio mất, tokens/s giảm, bảng version đổi sang `v1` |

**Thí nghiệm E không làm alert nào firing. Bạn sẽ phát hiện loại sự cố này trong production bằng cách nào?**

- Các alert hạ tầng (error rate, latency, instance up) vẫn xanh vì agent v1 vẫn trả `HTTP 200` nhanh hơn, dù chất lượng tụt mạnh (accuracy giảm từ 100% xuống 4.3%).
- Trong production cần kết hợp: (1) **chạy eval tự động trên golden dataset trong CI/CD** trước khi deploy (quality gate `.github/workflows/eval.yml` chặn merge khi accuracy giảm hoặc có regression), (2) **online evaluation / LLM-as-judge** chấm mẫu traffic thật định kỳ, và (3) **theo dõi business/RAG metrics** như `retrieval_hit_ratio` và tỉ lệ người dùng retry/thumbs-down để đặt alert khi chất lượng giảm đột ngột.
- *(Ghi chú thêm cho thí nghiệm D: lỗi `504` xảy ra tại tầng Nginx khi chờ quá `proxy_read_timeout`, request chưa hoàn tất tại agent nên không xuất hiện trên metric của agent — cần giám sát thêm tầng load balancer hoặc synthetic check từ bên ngoài.)*

### 4.3 Debug bằng trace

Chọn 1 trace chậm nhất tìm được trong phiên chạy thực tế:

- `trace_id`: `4bb5c617266fbd3dca7ee6607207ed39`
- Tổng thời gian: `1713.9` ms
- Span chiếm nhiều thời gian nhất: `chat mock-llm-small` (`1698.4` ms, `99.1%`)
- Dòng log tương ứng (grep theo `trace_id`):

```json
{"ts": "2026-11-26T14:52:31.605818+00:00", "level": "INFO", "service": "observable-agent", "instance": "989ab171d3eb", "event": "llm_call", "trace_id": "4bb5c617266fbd3dca7ee6607207ed39", "span_id": "00cee7182967b559", "request_id": "504b8294364b", "model": "mock-llm-small", "agent_version": "v2", "input_tokens": 95, "output_tokens": 55, "cost_usd": 4.7e-05, "llm_ms": 1698.4}
{"ts": "2026-11-26T14:52:31.606253+00:00", "level": "INFO", "service": "observable-agent", "instance": "989ab171d3eb", "event": "http_request", "trace_id": "4bb5c617266fbd3dca7ee6607207ed39", "span_id": "00cee7182967b559", "request_id": "504b8294364b", "method": "POST", "route": "/ask", "status": 200, "ms": 1713.9}
```

---

## 5. Benchmark scaling (production, Locust headless, 100 users, 2 phút)

*(Số liệu endpoint `POST /ask` lấy trực tiếp từ `benchmark-results/scale_1_stats.csv` và `benchmark-results/scale_3_stats.csv`)*

| Số instance | RPS | p50 (ms) | p95 (ms) | p99 (ms) | Failures |
|---|---|---|---|---|---|
| 1 | 53.13 (Aggregated: 58.69) | 200 | 1100 | 1900 | 67 / 6790 (0.99%) |
| 3 | 54.61 (Aggregated: 60.13) | 200 | 360 | 1700 | 77 / 7029 (1.10%) |

**Giải thích kết quả:** Scale có cải thiện p95 không? Nút thắt nằm ở đâu?

- **Có cải thiện rõ rệt ở `p95`:** Khi chạy 100 users đồng thời trên **1 instance**, hàng đợi trên 1 container bị quá tải khiến `p95` của `/ask` lên tới **1100 ms** (và `GET /health` cũng bị kéo lên `p95 = 170 ms`). Khi scale lên **3 instances**, tải được chia đều qua Nginx nên `p95` của `/ask` giảm mạnh hơn 3 lần từ **1100 ms xuống còn 360 ms** (đạt SLO < 500 ms), `avg` giảm từ `298.1 ms` xuống `244.9 ms`, và `GET /health` giảm `p95` từ `170 ms` xuống `31 ms`.
- **Nút thắt còn lại nằm ở đâu?** `p50` giữ nguyên **200 ms** và `p99` vẫn ở **1700 ms** vì nút thắt cốt lõi là **latency của upstream LLM call** (base ~120–180 ms + ~3% tail latency +1500 ms). Nhân bản instance agent loại bỏ được queueing nội bộ và tăng năng lực chịu tải đồng thời, nhưng không thể làm upstream LLM phản hồi nhanh hơn; còn tỉ lệ lỗi ~1% là lỗi `503` cố tình giả lập từ `MOCK_ERROR_RATE=0.01`.

---

## 6. Kết luận

- 3 điều bạn học được về benchmark & observability:
  1. Không dùng latency trung bình để đặt SLO; phải dùng **p95/p99** để phát hiện tail latency.
  2. Metric hạ tầng (4 Golden Signals) không phát hiện được suy giảm chất lượng câu trả lời (như đổi từ v2 về v1) — bắt buộc phải có **eval trên golden dataset** và **quality gate trong CI**.
  3. 3 trụ cột **Metrics (Prometheus/Grafana) – Traces (OpenTelemetry/Jaeger) – Structured Logs (`trace_id`)** bổ trợ cho nhau, giúp đi thẳng từ triệu chứng trên dashboard tới span gây chậm và dòng log chi tiết.
- Nếu đưa agent này lên production thật, bạn sẽ thêm metric / alert nào nữa?
  - Kết nối **Alertmanager** để đẩy cảnh báo tới Slack/PagerDuty; thu thập **Nginx/LB metrics** (bắt lỗi 502/504 và saturation ở tầng proxy); thêm **online quality eval / user feedback ratio** và **alert khi `retrieval_hit_ratio` tụt mạnh**; áp dụng **tail-based trace sampling** (giữ 100% trace lỗi/chậm và lấy mẫu 10% trace bình thường) để tối ưu chi phí lưu trữ khi traffic lớn.
