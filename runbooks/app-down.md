# AppDown

Meaning: Prometheus cannot scrape the application for 30 seconds. Users may not be able to open the orders API.

1. Check `up{job="lab6-app"}` in Prometheus and open Target health.
2. Run `docker compose ps -a` and `docker compose logs --tail=50 lab6-app`.
3. Check the application with `curl -fsS http://localhost:8000/healthz`.
4. If the service was stopped, run `docker compose start lab6-app`. If it crashed, investigate logs and configuration before restarting.
5. Confirm that the target is UP, the endpoint responds, and the alert resolves. Escalate to the application or platform owner if it does not recover.
