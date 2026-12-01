# HighErrorRate

Meaning: more than 2% of requests return 5xx for one minute, with traffic above 0.5 requests/s. Users may not receive their orders.

1. Check `job:http_errors:ratio_rate1m{job="lab6-app"}` and `job:http_requests:rate1m{job="lab6-app"}` in Prometheus.
2. In Grafana Explore (Loki), run `{service="lab6-app"} | json | status >= 500` and inspect a failing request_id.
3. Check `docker compose logs --tail=50 lab6-app` for the cause.
4. For this lab, turn off the injected error with `curl -s -X POST 'http://localhost:8000/chaos?error_rate=0'`.
5. Verify that the error ratio drops and the webhook receives a resolved notification. Escalate persistent errors to the application owner.

## High latency

Check `job:http_request_duration_seconds:p95_1m{job="lab6-app"}` and the p95 by route panel. Inspect slow requests in Loki. In the lab, reset the delay with `curl -s -X POST 'http://localhost:8000/chaos?slow_ms=0'`. Verify p95 returns below 0.5 seconds. Escalate persistent delays to the application owner.
