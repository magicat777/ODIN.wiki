# ODIN Architecture

## System Overview

ODIN is built as a layered monitoring platform with clear separation of concerns across four distinct layers:

## 📊 **Functional Architecture**

```
                    ┌─── EXTERNAL INTERFACES ───┐
                    │                           │
     ┌─────────────┐│  ┌─────────────────────┐  │┌─────────────┐
     │   Browser   ││  │     Email SMTP      │  ││   Webhook   │
     │  :31494     ││  │   Notifications     │  ││  Receivers  │
     │  (Grafana)  ││  │    (Gmail)          │  ││  (External) │
     └─────────────┘│  └─────────────────────┘  │└─────────────┘
                    └───────────────────────────┘
                              │
    ┌─────────────────────────┼─────────────────────────┐
    │        VISUALIZATION & ALERTING LAYER            │
    ├─────────────────────────┼─────────────────────────┤
    │  ┌─────────────┐        │        ┌─────────────┐  │
    │  │   Grafana   │◄───────┼───────►│AlertManager │  │
    │  │   :3000     │        │        │   :9093     │  │
    │  │ 15+ Dashbds │        │        │ Email/Hooks │  │
    │  └─────────────┘        │        └─────────────┘  │
    │         │                │                │       │
    │         ▼                │                ▼       │
    │  ┌─────────────┐        │        ┌─────────────┐  │
    │  │ Prometheus  │◄───────┼───────►│    Loki     │  │
    │  │   :9090     │        │        │   :3100     │  │
    │  │ Metrics DB  │        │        │  Log Store  │  │
    │  └─────────────┘        │        └─────────────┘  │
    └─────────────────────────┼─────────────────────────┘
                              │
    ┌─────────────────────────┼─────────────────────────┐
    │         MACHINE LEARNING PROCESSING LAYER         │
    ├─────────────────────────┼─────────────────────────┤
    │                         │                         │
    │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐  │
    │  │ GPU Anomaly │ │ K8s Anomaly │ │Process Anom │  │
    │  │ Detector    │ │ Detector    │ │ Detector    │  │
    │  │   :9405     │ │   :9406     │ │   :9407     │  │
    │  │┌───────────┐│ │┌───────────┐│ │┌───────────┐│  │
    │  ││Isolation  ││ ││Statistical││ ││ Threat    ││  │
    │  ││Forest     ││ ││Analysis   ││ ││ Pattern   ││  │
    │  ││Algorithm  ││ ││Per-NS     ││ ││ Matching  ││  │
    │  │└───────────┘│ │└───────────┘│ │└───────────┘│  │
    │  └─────────────┘ └─────────────┘ └─────────────┘  │
    │         │                │                │       │
    │         └────────────────┼────────────────┘       │
    │                          │                        │
    └─────────────────────────┼─────────────────────────┘
                              │
    ┌─────────────────────────┼─────────────────────────┐
    │           DATA COLLECTION LAYER                   │
    ├─────────────────────────┼─────────────────────────┤
    │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐  │
    │  │    Node     │ │  cAdvisor   │ │   Power     │  │
    │  │  Exporter   │ │             │ │  Exporter   │  │
    │  │   :9100     │ │   :8080     │ │   :9402     │  │
    │  │ ┌─────────┐ │ │ ┌─────────┐ │ │ ┌─────────┐ │  │
    │  │ │CPU/Mem  │ │ │ │Container│ │ │ │nvidia   │ │  │
    │  │ │Network  │ │ │ │Metrics  │ │ │ │-smi     │ │  │
    │  │ │Disk I/O │ │ │ │cgroups  │ │ │ │GPU      │ │  │
    │  │ └─────────┘ │ │ └─────────┘ │ │ └─────────┘ │  │
    │  └─────────────┘ └─────────────┘ └─────────────┘  │
    │         │                │                │       │
    │  ┌─────────────┐        │        ┌─────────────┐  │
    │  │  Promtail   │        │        │  Process    │  │
    │  │   :9080     │        │        │  Exporter   │  │
    │  │ Log Collect │        │        │   :9256     │  │
    │  └─────────────┘        │        └─────────────┘  │
    └─────────────────────────┼─────────────────────────┘
                              │
    ┌─────────────────────────┼─────────────────────────┐
    │          INFRASTRUCTURE LAYER                     │
    ├─────────────────────────┼─────────────────────────┤
    │                         │                         │
    │  ┌─────────────────────────────────────────────┐  │
    │  │        Kubernetes (K3s) Orchestration       │  │
    │  │                                             │  │
    │  │ ┌─────────────┐ ┌─────────────┐ ┌─────────┐ │  │
    │  │ │   Service   │ │ ConfigMaps/ │ │  Pod    │ │  │
    │  │ │  Discovery  │ │  Secrets    │ │Manager  │ │  │
    │  │ │    DNS      │ │ Management  │ │ Health  │ │  │
    │  │ └─────────────┘ └─────────────┘ └─────────┘ │  │
    │  └─────────────────────────────────────────────┘  │
    │                         │                         │
    │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐  │
    │  │ Host System │ │   Network   │ │   Storage   │  │
    │  │             │ │             │ │             │  │
    │  │Ubuntu 22.04 │ │  CNI/Cilium │ │ LocalPath   │  │
    │  │ ┌─────────┐ │ │ ┌─────────┐ │ │ ┌─────────┐ │  │
    │  │ │systemd  │ │ │ │iptables │ │ │ │   PVC   │ │  │
    │  │ │kernel   │ │ │ │ Bridge  │ │ │ │ Models  │ │  │
    │  │ │NVIDIA   │ │ │ │ Routing │ │ │ │ Config  │ │  │
    │  │ └─────────┘ │ │ └─────────┘ │ │ └─────────┘ │  │
    │  └─────────────┘ └─────────────┘ └─────────────┘  │
    └─────────────────────────────────────────────────────┘

               Hardware: NVIDIA RTX 4080, 32GB RAM, SSD
```

## 🔄 **Data Flow Architecture**

### Metrics Pipeline
```
1. Hardware/OS → Exporters → Prometheus (15s intervals)
2. Prometheus → ML Detectors → Anomaly Scores (60s cycles)
3. Anomaly Scores → Prometheus → Grafana Dashboards
4. Alert Rules → AlertManager → Email/Webhook Notifications
```

### Logging Pipeline  
```
1. Pods/System Logs → Promtail → Loki (real-time)
2. Loki → Grafana → Live Log Streaming Dashboards
3. Log Patterns → Process Detector → Security Alerts
```

### ML Processing Pipeline
```
1. Raw Metrics → Feature Engineering → ML Models
2. Models → Decision Functions → Anomaly Scores (0-100)
3. Training Data (7-day window) → Model Updates (6h cycles)
4. Model State → Persistent Storage → Recovery on Restart
```

## 🧠 **Machine Learning Architecture**

### GPU Anomaly Detector (Port 9405)
```
┌─────────────────────────────────────────────────────────┐
│                GPU ANOMALY DETECTOR                     │
├─────────────────────────────────────────────────────────┤
│  Input Metrics:                                         │
│  • nvidia_gpu_temperature_celsius                       │
│  • nvidia_gpu_power_draw_watts                          │
│  • nvidia_gpu_utilization_gpu                           │
│                                                         │
│  Feature Engineering:                                   │
│  • Raw value + Hour of day + Day of week               │
│  • StandardScaler normalization                        │
│                                                         │
│  Algorithm: Isolation Forest                            │
│  • contamination=0.05 (5% anomaly rate)                │
│  • n_estimators=100 (ensemble size)                    │
│  • 7-day training window                               │
│                                                         │
│  Output: Anomaly score 0-100 scale                     │
│  • 0-40: Normal operation                              │
│  • 40-70: Elevated attention                           │
│  • 70-100: Anomalous behavior                          │
└─────────────────────────────────────────────────────────┘
```

### K8s Pod Anomaly Detector (Port 9406)
```
┌─────────────────────────────────────────────────────────┐
│               K8S POD ANOMALY DETECTOR                  │
├─────────────────────────────────────────────────────────┤
│  Container Lifecycle Monitoring:                        │
│  • CPU: rate(container_cpu_usage_seconds_total[5m])     │
│  • Memory: container_memory_working_set_bytes           │
│  • Restarts: kube_pod_container_status_restarts_total   │
│  • OOM Events: container_oom_events_total               │
│                                                         │
│  Per-Namespace Analysis:                                │
│  • Statistical thresholds per namespace                │
│  • Cross-pod behavior comparison                       │
│  • Resource usage pattern detection                    │
│                                                         │
│  Security Focus:                                        │
│  • Network errors (RX/TX)                              │
│  • Unusual ready times                                 │
│  • Resource consumption spikes                         │
└─────────────────────────────────────────────────────────┘
```

### Process Anomaly Detector (Port 9407)
```
┌─────────────────────────────────────────────────────────┐
│              PROCESS ANOMALY DETECTOR                   │
├─────────────────────────────────────────────────────────┤
│  Threat Categories (7 types):                           │
│  ┌─────────────────────────────────────────────────────┐ │
│  │ 1. Crypto Miners    │ 5. Data Exfiltration         │ │
│  │ 2. Reverse Shells   │ 6. System Modification       │ │
│  │ 3. Privilege Escal  │ 7. Persistence Mechanisms    │ │
│  │ 4. Suspicious Net   │                               │ │
│  └─────────────────────────────────────────────────────┘ │
│                                                         │
│  Pattern Matching:                                      │
│  • Regex-based command line analysis                   │
│  • Process name classification                         │
│  • Network behavior monitoring                         │
│  • Resource consumption anomalies                      │
│                                                         │
│  Severity Levels:                                       │
│  • Critical: Immediate threat (crypto miners)          │
│  • High: Security risk (privilege escalation)          │
│  • Medium: Suspicious activity (unusual network)       │
│  • Low: Monitoring (new processes)                     │
└─────────────────────────────────────────────────────────┘
```

## 🔧 **Service Communication**

### Internal Service Discovery
```
# Kubernetes DNS Resolution
prometheus.monitoring.svc.cluster.local:9090
grafana.monitoring.svc.cluster.local:3000
loki.monitoring.svc.cluster.local:3100
alertmanager.monitoring.svc.cluster.local:9093

# ML Detector Endpoints
anomaly-detector-v2.monitoring.svc.cluster.local:9405
k8s-pod-anomaly-detector.monitoring.svc.cluster.local:9406
process-anomaly-detector.monitoring.svc.cluster.local:9407
```

### External Access (NodePort)
```
# Production Access URLs
http://localhost:31494  # Grafana (NodePort)
http://localhost:31493  # Prometheus (NodePort)  
http://localhost:31495  # AlertManager (NodePort)
```

### Health Check Endpoints
```
# ML Detector Health Checks
GET /health   # Detailed JSON health status
GET /healthz  # Simple OK/Unhealthy for K8s
GET /ready    # Readiness for traffic routing

# Example Response:
{
  "status": "healthy",
  "k8s_available": true,
  "prometheus_available": true,
  "last_update": "2025-01-31T10:30:00Z"
}
```

## 📊 **Storage Architecture**

### Persistent Volume Claims
```
┌─────────────────────────────────────────────────────────┐
│                    STORAGE LAYOUT                       │
├─────────────────────────────────────────────────────────┤
│  /var/lib/odin/                                         │
│  ├── prometheus/           # 90-day metric retention    │
│  │   ├── data/            # Time series database       │
│  │   └── config/          # Rules and configuration    │
│  │                                                     │
│  ├── grafana/             # Dashboard and user data    │
│  │   ├── data/            # SQLite database            │
│  │   └── logs/            # Application logs           │
│  │                                                     │
│  ├── loki/                # Log storage                │
│  │   ├── chunks/          # Compressed log chunks      │
│  │   └── index/           # Log indexing data          │
│  │                                                     │
│  ├── alertmanager/        # Alert state and silences  │
│  │   ├── data/            # Notification history       │
│  │   └── templates/       # Email templates            │
│  │                                                     │
│  └── models/              # ML model persistence       │
│      ├── gpu_anomaly.pkl  # GPU detector model         │
│      ├── k8s_anomaly.pkl  # K8s detector model         │
│      └── proc_anomaly.pkl # Process detector model     │
└─────────────────────────────────────────────────────────┘
```

## 🔐 **Security Architecture**

### RBAC Configuration
```
# Service Account Permissions
monitoring-admin:
  - Full access to monitoring namespace
  - Read-only access to cluster resources

anomaly-detectors:
  - Read-only access to pods, nodes, namespaces
  - Metrics API access for kubernetes metrics
  - No write permissions to cluster state
```

### Network Policies
```
# Monitoring namespace isolation
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: monitoring-isolation
spec:
  podSelector: {}
  policyTypes: ["Ingress", "Egress"]
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: monitoring
```

### Secret Management
```
# Configuration secrets
- AlertManager SMTP credentials
- Grafana admin password
- TLS certificates (if enabled)
- Webhook authentication tokens
```

## ⚡ **Performance Characteristics**

### Resource Requirements
```
Component          CPU Request   Memory Request   CPU Limit   Memory Limit
prometheus         500m          2Gi              1000m       4Gi
grafana            100m          256Mi            500m        1Gi
loki               200m          512Mi            500m        2Gi
alertmanager       50m           128Mi            200m        512Mi
ml-detectors       250m          512Mi            500m        1Gi
exporters          100m          128Mi            200m        256Mi
```

### Scaling Characteristics
```
Metrics Collection:    15-second intervals
ML Detection Cycles:   60-second processing
Alert Evaluation:      30-second intervals
Dashboard Refresh:     5-30 second auto-refresh
Model Retraining:      6-hour cycles
Log Retention:         30 days (configurable)
Metric Retention:      90 days (configurable)
```

This architecture provides a robust, scalable foundation for comprehensive infrastructure monitoring with intelligent anomaly detection capabilities.