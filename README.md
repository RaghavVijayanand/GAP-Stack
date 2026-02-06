# GAP Stack - Grafana, Alertmanager, Prometheus Learning Environment

A **complete, production-ready demo** of an observability stack with real-time data streaming, pre-configured dashboards, and active alerting.

## 🎯 What's Included

- **Prometheus** - Metrics collection and storage
- **Alertmanager** - Alert routing and management
- **Grafana** - Data visualization and dashboards (pre-configured!)
- **Node Exporter** - System metrics exporter (sample data source)
- **OpenTelemetry Collector** - Unified telemetry collection pipeline
- **Mock Application** - Generates realistic telemetry data for demonstration

## ⚡ Quick Start (Recommended)

**Just run this:**
```bash
.\start-demo.bat
```

Then open **Grafana at http://localhost:3000** (login: `raghav` / `admin`)

The dashboard will be **pre-loaded** with live data! See [QUICKSTART.md](QUICKSTART.md) for details.

## 🎁 What You Get Out of the Box

✅ **12-panel pre-configured dashboard** with real-time metrics  
✅ **10+ active alert rules** monitoring your stack  
✅ **Live data streaming** from mock application  
✅ **Complete OTEL pipeline** (App → Collector → Prometheus → Grafana)  
✅ **Host system metrics** (CPU, memory, disk, network)  
✅ **Automatic provisioning** - everything works instantly!  

## 📁 Project Structure

```
gap/
├── start-demo.bat              # 🚀 One-click demo launcher
├── QUICKSTART.md               # Quick start guide
├── README.md                   # This file
├── docker-compose.yml          # Main orchestration file
├── prometheus/
│   ├── prometheus.yml          # Prometheus configuration
│   └── alert_rules.yml         # 10+ alert definitions
├── alertmanager/
│   └── alertmanager.yml        # Alertmanager routing config
├── grafana/
│   └── provisioning/
│       ├── datasources/        # Auto-configure Prometheus
│       └── dashboards/
│           ├── dashboard.yml   # Dashboard provisioning
│           └── gap-complete-dashboard.json  # Pre-built dashboard
├── otel-collector/
│   └── otel-config.yml         # OpenTelemetry Collector config
└── mock-app/
    ├── app.py                  # Mock application generating metrics
    ├── Dockerfile              # Container for mock app
    └── requirements.txt        # Python dependencies
```

## 🚀 Quick Start

### 1. Start the Stack

```bash
cd gap
docker-compose up -d
```

### 2. Access the Services

- **Grafana**: http://localhost:3000
  - Username: `raghav`
  - Password: `admin`
  
- **Prometheus**: http://localhost:9090
  - Query interface and targets
  
- **Alertmanager**: http://localhost:9093
  - View and manage alerts
  
- **Node Exporter**: http://localhost:9100/metrics
  - Raw metrics endpoint

- **OpenTelemetry Collector**: http://localhost:8889/metrics
  - OTEL metrics endpoint

### 3. Stop the Stack

```bash
docker-compose down
```

### 4. Stop and Remove All Data

```bash
docker-compose down -v
```

## 📊 Learning Exercises

### Exercise 1: Explore Prometheus

1. Open Prometheus at http://localhost:9090
2. Go to **Status → Targets** to see monitored endpoints
3. Try these queries in the **Graph** tab:
   ```promql
   # Check if services are up
   up
   
   # CPU usage
   100 - (avg(irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
   
   # Memory usage percentage
   (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100
   
   # Disk usage
   (node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100
   
   # OpenTelemetry metrics - HTTP requests from mock app
   rate(otel_http_requests_total[1m])
   
   # Mock app response times (95th percentile)
   histogram_quantile(0.95, rate(otel_http_response_duration_seconds_bucket[5m]))
   
   # Active users in mock app
   otel_active_users
   
   # Host metrics from OTEL Collector
   otel_system_cpu_utilization
   otel_system_memory_utilization
   ```

### Exercise 2: View OpenTelemetry Data Flow

1. Check the mock app logs to see it generating metrics:
   ```bash
   docker-compose logs -f mock-app
   ```

2. View OTEL Collector metrics at http://localhost:8889/metrics

3. Query mock app metrics in Prometheus:
   ```promql
   # Request rate by endpoint
   sum by (endpoint) (rate(otel_http_requests_total[1m]))
   
   # Error rate
   sum(rate(otel_http_requests_total{status=~"5.."}[1m])) / sum(rate(otel_http_requests_total[1m]))
   ```

### Exercise 3: View Alerts

1. Open Prometheus at http://localhost:9090/alerts
2. See configured alert rules and their current states
3. Open Alertmanager at http://localhost:9093
4. View active alerts and silences

### Exercise 4: Create Grafana Dashboard

1. Log into Grafana (raghav/admin)
2. Click **+ → Dashboard → Add visualization**
3. Select **Prometheus** as data source
4. Try these queries:
   - `up` - Service uptime
   - `rate(node_cpu_seconds_total[5m])` - CPU usage
   - `node_memory_MemAvailable_bytes` - Available memory
   - `rate(otel_http_requests_total[1m])` - Request rate from mock app
   - `otel_system_cpu_utilization` - Host CPU from OTEL
   - `otel_system_memory_utilization` - Host memory from OTEL

### Exercise 5: Trigger an Alert

**Option A: Stop a service**
```bash
docker-compose stop node-exporter
```
Wait 1-2 minutes and check Prometheus alerts and Alertmanager.

**Option B: Modify alert threshold**
Edit `prometheus/alert_rules.yml` to trigger alerts more easily:
```yaml
- alert: HighCPUUsage
  expr: ... > 5  # Lower threshold
```
Then reload Prometheus config:
```bash
docker-compose restart prometheus
```

### Exercise 6: Customize Alerting

1. Edit `alertmanager/alertmanager.yml`
2. Add a Slack/Discord webhook or email configuration
3. Restart Alertmanager:
   ```bash
   docker-compose restart alertmanager
   ```

### Exercise 7: Explore OpenTelemetry Pipeline

1. View OTEL Collector configuration: `otel-collector/otel-config.yml`
2. See how metrics flow: **App → OTEL Collector → Prometheus → Grafana**
3. Check OTEL Collector logs:
   ```bash
   docker-compose logs -f otel-collector
   ```
4. Modify the mock app to generate different metrics
5. Restart and observe changes:
   ```bash
   docker-compose restart mock-app
   ```

## 🔍 Key Concepts to Learn

### OpenTelemetry Concepts
- **Receivers**: Collect telemetry (OTLP, hostmetrics, prometheus)
- **Processors**: Transform data (batch, resource attributes, sampling)
- **Exporters**: Send to backends (Prometheus, OTLP, logging)
- **Pipelines**: Connect receivers → processors → exporters
- **OTLP Protocol**: Standard for telemetry data exchange

### Prometheus Concepts
- **Metrics Types**: Counter, Gauge, Histogram, Summary
- **PromQL**: Prometheus Query Language
- **Scraping**: How Prometheus pulls metrics
- **Labels**: Key-value pairs for metric dimensions
- **Recording Rules**: Pre-computed queries
- **Alert Rules**: Conditions that trigger alerts

### Alertmanager Concepts
- **Routing**: Direct alerts to different receivers
- **Grouping**: Batch similar alerts together
- **Inhibition**: Suppress alerts based on others
- **Silencing**: Temporarily mute alerts
- **Receivers**: Notification channels (email, Slack, webhook)

### Grafana Concepts
- **Data Sources**: Where data comes from (Prometheus)
- **Dashboards**: Collections of visualizations
- **Panels**: Individual visualizations
- **Variables**: Dynamic dashboard parameters
- **Alerting**: Grafana's own alerting (in addition to Alertmanager)

## 📚 Useful PromQL Queries

```promql
# Rate of HTTP requests
rate(http_requests_total[5m])

# 95th percentile latency
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))

# Memory usage percentage
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)

# Disk I/O
rate(node_disk_io_time_seconds_total[5m])

# Network traffic
rate(node_network_receive_bytes_total[5m])

# OpenTelemetry - Request rate by endpoint
sum by (endpoint) (rate(otel_http_requests_total[1m]))

# OpenTelemetry - Error rate
sum(rate(otel_http_requests_total{status=~"5.."}[1m])) / sum(rate(otel_http_requests_total[1m]))

# OpenTelemetry - Average response time
rate(otel_http_response_duration_seconds_sum[5m]) / rate(otel_http_response_duration_seconds_count[5m])

# Host metrics from OTEL
otel_system_cpu_utilization
otel_system_memory_usage_bytes
```

## 🛠 Troubleshooting

### Prometheus not scraping targets
- Check `docker-compose logs prometheus`
- Verify targets at http://localhost:9090/targets
- Ensure services are on the same network

### Alerts not firing
- Check alert rules syntax: http://localhost:9090/alerts
- Verify evaluation interval in prometheus.yml
- Check Alertmanager config: http://localhost:9093/#/status

### Grafana not showing data
- Verify Prometheus data source is configured
- Test connection in **Configuration → Data Sources**
- Check if Prometheus has data (run queries in Prometheus UI)

## 🎓 Next Steps

1. **Add custom metrics**: Create a simple app that exposes metrics
2. **Import dashboards**: Browse https://grafana.com/grafana/dashboards/
3. **Set up real notifications**: Configure Slack, email, or PagerDuty
4. **Learn service discovery**: Replace static_configs with Docker/K8s discovery
5. **Implement recording rules**: Pre-compute expensive queries
6. **Add more exporters**: MySQL, Redis, or custom application metrics
7. **Instrument your own app**: Add OpenTelemetry SDK to your application
8. **Explore traces**: Add tracing pipeline to OTEL Collector
9. **Add logs**: Configure OTEL to collect and export logs
10. **Build dashboards**: Create comprehensive Grafana dashboards for the mock app

## 📖 Resources

- [Prometheus Documentation](https://prometheus.io/docs/)
- [Alertmanager Guide](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [Grafana Tutorials](https://grafana.com/tutorials/)
- [PromQL Basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Node Exporter Metrics](https://github.com/prometheus/node_exporter)
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
- [OTEL Collector Configuration](https://opentelemetry.io/docs/collector/configuration/)
- [OTEL Python SDK](https://opentelemetry.io/docs/instrumentation/python/)

## 🔒 Security Notes

⚠️ **This is a learning environment - NOT production-ready:**
- Default Grafana credentials (change in production)
- No authentication on Prometheus/Alertmanager
- No TLS/HTTPS configured
- Data volumes not backed up

For production use, implement proper security, authentication, and backup strategies.
