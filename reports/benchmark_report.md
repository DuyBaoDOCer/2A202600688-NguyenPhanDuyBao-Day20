# Benchmark Report: Single-Agent vs Multi-Agent

**Runs compared:** 2

---

## Results Table

| Run | Latency (s) | Cost (USD) | Quality (0-10) | Notes |
|---|---:|---:|---:|---|
| single-agent-baseline | 7.87 | N/A | 6.0 | words=495, errors=0 |
| multi-agent-workflow | 21.81 | $0.0027 | 8.4 | words=753, errors=0 |

---

## Analysis

- **Latency:** Multi-agent is 13.93s (177%) slower than baseline.
- **Quality:** multi-agent wins by 2.4 points (baseline=6.0, multi=8.4).

### Verdict

Multi-agent provides **higher quality** at the cost of higher **latency and cost** because each specialist agent (Researcher → Analyst → Writer) takes an additional LLM call. For simple queries, the baseline single-agent may be sufficient. For complex research tasks requiring synthesis, multi-agent wins on quality.

---

## Agent Route Traces

### single-agent-baseline

- Iterations: 0
- Sources found: 0
- Errors: none

### multi-agent-workflow

Route: `START → researcher → analyst → writer → done`
- Iterations: 4
- Sources found: 5
- Errors: none

---

## Failure Modes Observed

| Mode | Description | Mitigation |
|---|---|---|
| Empty search results | Tavily returns 0 results for niche topics | Retry with broader query |
| LLM timeout | Mistral API slow under load | Tenacity retry with backoff (3 attempts) |
| Hallucinated citations | Writer invents source titles | Critic agent flags unsupported claims |
| Max iterations hit | Supervisor loops if agents fail silently | Hard guardrail at `MAX_ITERATIONS` |

---

## Recommendations

1. Use **multi-agent** for queries requiring deep research and synthesis (> 2 sub-topics).
2. Use **single-agent baseline** for quick factual lookups where latency matters.
3. Always run the **Critic agent** in production to catch citation gaps.
4. Enable **LangSmith tracing** (`LANGSMITH_API_KEY`) for per-step debugging.

---

## Exit Ticket

1. **What did you learn today?**
   - Học được cách xây dựng hệ thống Multi-Agent Research System sử dụng LangGraph.
   - Hiểu được kiến trúc Supervisor - Worker, trong đó Supervisor điều phối công việc cho các agent chuyên biệt (Researcher, Analyst, Writer).
   - Biết cách đánh giá benchmark giữa single-agent (baseline) và multi-agent workflow để thấy được sự trade-off giữa chi phí/thời gian và chất lượng.
   - Củng cố việc quản lý dependencies và môi trường python bằng `pip`, `ruff`, `mypy`, `pytest` trong dự án có setup chuẩn.

2. **What was the most challenging part?**
   - Việc xử lý luồng dữ liệu (State) chia sẻ chung giữa các Agent trong LangGraph, đặc biệt là khi truyền input/output cho các node khác nhau.
   - Khắc phục các lỗi liên quan đến môi trường conda và setup dependencies.
   - Xử lý lỗi encoding khi in kết quả benchmark trên terminal Windows (cần set `PYTHONIOENCODING=utf-8`).

3. **What questions do you still have?**
   - Làm thế nào để scale mô hình Multi-Agent này lên với số lượng agent lớn mà không bị limit timeout hoặc context length của LLM?
   - Cách setup cấu hình chi tiết LangSmith trace khi triển khai production?
