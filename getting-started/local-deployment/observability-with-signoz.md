---
description: >-
  Send CREDEBL telemetry to a local SigNoz and build a baseline metrics
  dashboard
icon: chart-line
---

# Observability with SigNoz

This guide runs SigNoz on your machine, points the CREDEBL API gateway at it, and builds a dashboard with the baseline metrics: availability, CPU, memory, and request and error rates.

## What CREDEBL sends

* The **API gateway** starts the OpenTelemetry SDK when `IS_ENABLE_OTEL=true`. It exports **traces** and **logs** over OTLP/HTTP, and **metrics** to a separate endpoint when `OTEL_METRICS_OTLP_ENDPOINT` is set (see step 2).
* The other services do not start the SDK, so request and error data covers the gateway only.
* CPU, memory and availability of every service come from the container layer. Locally this guide uses a small collector that reads Docker statistics; on AWS, ECS Container Insights plays that role.

## 1. Run SigNoz

SigNoz is installed with its `foundryctl` tool. Check the [SigNoz Docker installation guide](https://signoz.io/docs/install/docker/) for the current steps, then use a folder of your own:

```bash
mkdir -p ~/signoz && cd ~/signoz
curl -fsSL https://signoz.io/foundry.sh -o foundry.sh   # read the script before running it
bash foundry.sh -d "$PWD"                               # installs foundryctl into this folder
cat > casting.yaml <<'EOF'
apiVersion: v1alpha1
kind: Installation
metadata:
  name: signoz
spec:
  deployment:
    flavor: compose
    mode: docker
EOF
./foundryctl forge
```

`forge` writes the compose files to `pours/deployment/`. The SigNoz UI listens on host port **8080**, which Keycloak already uses in the local CREDEBL stack. Change the mapping to another port, for example 8090, before starting:

```bash
sed -i.bak 's/^    - 8080:8080$/    - 8090:8080/' pours/deployment/compose.yaml
cd pours/deployment && docker compose -p signoz up -d
```

The collector listens on **4317** (gRPC) and **4318** (HTTP). Open `http://localhost:8090` and create the first admin account. **The collector only accepts data after this first account exists.**

## 2. Configure the API gateway

Add these to the gateway's environment (see `.env.demo`):

```env
IS_ENABLE_OTEL=true
OTEL_SERVICE_NAME=CREDEBL-PLATFORM-SERVICE
OTEL_TRACES_OTLP_ENDPOINT=http://localhost:4318/v1/traces
OTEL_LOGS_OTLP_ENDPOINT=http://localhost:4318/v1/logs
# optional: where metrics go (HTTP request counts and durations)
OTEL_METRICS_OTLP_ENDPOINT=http://localhost:4318/v1/metrics
OTEL_METRICS_EXPORT_INTERVAL_MS=15000
OTEL_HEADERS_KEY=local
OTEL_LOGGER_NAME=credebl-platform-logger
```

When the gateway runs in a container, use `http://host.docker.internal:4318/...` instead of `localhost`. A self-hosted SigNoz does not check the `Authorization: Api-Key` header the gateway sends; it only matters for SigNoz Cloud.

{% hint style="info" %}
`OTEL_METRICS_OTLP_ENDPOINT` is available in releases that include [credebl/platform#1933](https://github.com/credebl/platform/pull/1933). Without it the SDK uses its default metrics endpoint (`localhost:4318`).
{% endhint %}

Restart the gateway and send a few requests. In the SigNoz **Traces** and **Logs** views you should see the service named by `OTEL_SERVICE_NAME`.

## 3. Collect container CPU and memory

Save this as `dockerstats.yaml`:

```yaml
receivers:
  docker_stats:
    endpoint: unix:///var/run/docker.sock
    collection_interval: 10s
processors:
  batch: {}
exporters:
  otlp:
    endpoint: signoz-ingester:4317
    tls: { insecure: true }
service:
  pipelines:
    metrics:
      receivers: [docker_stats]
      processors: [batch]
      exporters: [otlp]
```

Run it on the SigNoz network with the SigNoz collector image (which includes this receiver). It reads the Docker socket read-only:

```bash
docker run -d --name dockerstats-collector --network signoz-network --user root \
  -v "$PWD/dockerstats.yaml:/etc/c.yaml:ro" -v /var/run/docker.sock:/var/run/docker.sock:ro \
  signoz/signoz-otel-collector:latest --config /etc/c.yaml
```

After about a minute the metrics `container.memory.percent`, `container.cpu.utilization` and others appear in **Metrics Explorer**, one series per container, labelled `container.name`.

## 4. Build the dashboard

In SigNoz open **Dashboards**, choose **New dashboard**, then add a panel for each row below (**New Panel**, chart type _Time series_). Each panel is a query-builder query.

| Panel                                 | Data source | Query                                                                                                                         |
| ------------------------------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Availability: containers reporting    | Metrics     | metric `container.memory.percent`, time aggregation _latest_, space aggregation _count_, no group by                          |
| Memory % by container                 | Metrics     | metric `container.memory.percent`, avg, avg, group by `container.name`, legend `{{container.name}}`, unit _percent_           |
| CPU utilization by container          | Metrics     | metric `container.cpu.utilization`, avg, avg, group by `container.name`, legend `{{container.name}}`, unit _percent_          |
| Gateway request rate by status code   | Traces      | aggregation `count()`, filter `serviceName = '<OTEL_SERVICE_NAME>' AND kind_string = 'Server'`, group by `responseStatusCode` |
| Gateway error responses (4xx and 5xx) | Traces      | same as above, and `responseStatusCode >= '400'` added to the filter                                                          |
| Gateway p95 latency                   | Traces      | aggregation `p95(durationNano)`, same service filter, unit _ns_                                                               |

Replace `<OTEL_SERVICE_NAME>` with the value you set in step 2. Save the dashboard.

To check it, send a few requests to the gateway, including some to a path that does not exist, and set the time range to the last 30 minutes. You should see containers reporting, memory and CPU lines per container, and the gateway's status codes (200 and 404) in the request panels.

{% hint style="info" %}
You can also build the panels from the metrics the gateway exports with `OTEL_METRICS_OTLP_ENDPOINT` (`http.server.request.duration`, grouped by `http.response.status_code`) instead of the trace-based queries.
{% endhint %}

## Clean up

```bash
docker rm -f dockerstats-collector
cd ~/signoz/pours/deployment && docker compose -p signoz down -v
```
