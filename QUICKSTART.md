# 🚀 GAP Stack - Quick Start Guide

## One-Command Launch

Simply run:

```bash
.\start-demo.bat
```

This will:
1. ✅ Stop any existing containers
2. 🔨 Build the mock application
3. 🚀 Start all services (Prometheus, Grafana, Alertmanager, OTEL Collector, Mock App)
4. 🌐 Open Grafana in your browser
5. 📊 Display service status

## What You Get

After running the script, you'll have a **fully functional observability stack** with:

### 📊 **Pre-configured Dashboard**
- Go to **Grafana → Dashboards → "GAP Complete Monitoring Dashboard"**
- 12 panels showing real-time metrics:
  - Request rates by endpoint
  - Error rates with gauges
  - Active user counts
  - Response time percentiles (p50, p95)
  - Request distribution by status code
  - System CPU & memory utilization
  - Service health status
  - Total requests per minute
  - Average response times

### 🚨 **Active Alerts** (10+ rules)
- **Critical Alerts:**
  - Instance down
  - High error rate (>5%)
  - No requests received
  - OTEL Collector down

- **Warning Alerts:**
  - High CPU usage
  - High memory usage
  - Slow response times
  - Request volume spikes
  - Low active users
  - Low disk space
  - Host system resource warnings

### 📈 **Live Data Streaming**
- Mock application generates realistic traffic patterns
- HTTP requests to multiple endpoints
- Varying response times
- Simulated user sessions
- Error injection (4xx, 5xx responses)
- Host system metrics collection

## Access Points

| Service | URL | Credentials |
|---------|-----|-------------|
| **Grafana** | http://localhost:3000 | raghav / admin |
| **Prometheus** | http://localhost:9090 | - |
| **Alertmanager** | http://localhost:9093 | - |
| **OTEL Metrics** | http://localhost:8889/metrics | - |

## How to Use the Demo

### 1. View the Dashboard
1. Open Grafana at http://localhost:3000
2. Login with `raghav` / `admin`
3. Go to **Dashboards** → **GAP Complete Monitoring Dashboard**
4. Watch real-time metrics update every 5 seconds

### 2. Explore Prometheus
1. Open http://localhost:9090
2. Go to **Status → Targets** to see all monitored services
3. Try queries like:
   ```promql
   rate(otel_http_requests_total[1m])
   otel_active_users
   ```

### 3. Check Alerts
1. In Prometheus: http://localhost:9090/alerts
2. In Alertmanager: http://localhost:9093
3. Trigger an alert by stopping a service:
   ```bash
   docker-compose stop mock-app
   ```
   Wait 2-3 minutes and see the `NoRequestsReceived` alert fire!

### 4. View Live Logs
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f mock-app
docker-compose logs -f otel-collector
docker-compose logs -f prometheus
```

### 5. Test the Pipeline
The data flows like this:
```
Mock App → OTLP Protocol → OTEL Collector → Prometheus Exporter → Prometheus → Grafana
                                ↓
                          Host Metrics Scraper
```

## Useful Commands

```bash
# Start everything
.\start-demo.bat

# View status
docker-compose ps

# Restart a service
docker-compose restart mock-app

# Stop everything
docker-compose down

# Stop and remove all data
docker-compose down -v

# Rebuild and restart
docker-compose up -d --build

# View resource usage
docker stats
```

## Troubleshooting

### Services not starting?
```bash
docker-compose down -v
docker-compose up -d
docker-compose logs
```

### Dashboard not showing data?
- Wait 1-2 minutes for data to accumulate
- Check if Prometheus is scraping: http://localhost:9090/targets
- Verify mock app is running: `docker-compose logs mock-app`

### Alerts not firing?
- Check alert rules: http://localhost:9090/alerts
- Lower thresholds in `prometheus/alert_rules.yml`
- Restart Prometheus: `docker-compose restart prometheus`

## Demo Scenarios

### Scenario 1: Normal Operation
- Watch the dashboard show healthy metrics
- See requests flowing at ~5-15 req/s
- Active users fluctuating between 10-50
- Error rate <5%

### Scenario 2: Service Failure
```bash
docker-compose stop mock-app
```
- Watch `NoRequestsReceived` alert fire after 3 minutes
- See metrics drop to zero in Grafana
- Check Alertmanager for the alert

### Scenario 3: High Error Rate
Edit `mock-app/app.py` to increase error probability:
```python
status_weights = [30, 5, 10, 20, 35]  # More errors!
```
Then:
```bash
docker-compose restart mock-app
```
Watch the `HighErrorRate` alert fire!

## What's Happening Behind the Scenes

1. **Mock App** continuously generates:
   - HTTP requests (GET, POST, PUT, DELETE)
   - Response times (50ms - 3s)
   - Status codes (200, 201, 400, 404, 500)
   - User sessions (joining/leaving)

2. **OTEL Collector** collects:
   - Application metrics via OTLP
   - Host system metrics (CPU, memory, disk, network)
   - Its own telemetry

3. **Prometheus** scrapes:
   - OTEL Collector metrics (port 8889)
   - Node Exporter metrics (port 9100)
   - Self-metrics
   - Evaluates alert rules every 15s

4. **Alertmanager** receives alerts and routes them based on:
   - Severity (critical vs warning)
   - Grouping labels
   - Inhibition rules

5. **Grafana** queries Prometheus and visualizes everything!

## Next Steps

- Customize the dashboard
- Add your own alert rules
- Modify the mock app to simulate your workload
- Integrate with Slack/email for real notifications
- Add more exporters (MySQL, Redis, etc.)
- Deploy to production with proper security

---

**Enjoy exploring the GAP stack!** 🎉
