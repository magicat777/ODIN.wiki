# ODIN - Omnipresent Diagnostics and Intelligence Network

Welcome to the ODIN project wiki! This comprehensive monitoring and anomaly detection platform provides production-ready observability for Ubuntu 22.04 systems with NVIDIA RTX GPUs.

## 🚀 **What is ODIN?**

ODIN is a Kubernetes-based monitoring platform that combines traditional observability with advanced machine learning for intelligent infrastructure monitoring. It evolved from a failed Docker Compose approach to a production-ready K8s deployment through 5 critical development phases.

## 📊 **Key Capabilities**

- **Real-time Monitoring**: 15+ Grafana dashboards with sub-minute data collection
- **ML Anomaly Detection**: 3-layer anomaly detection using Isolation Forest algorithms
- **Security Monitoring**: Threat pattern detection with 7 security categories
- **GPU Optimization**: Native NVIDIA RTX 4080 monitoring and thermal protection
- **Self-Healing**: Automatic recovery with health checks and model persistence

## 🏗️ **Architecture Overview**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           ODIN MONITORING PLATFORM                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                            VISUALIZATION LAYER                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐      │
│  │   Grafana   │  │ AlertManager│  │  Prometheus │  │    Loki     │      │
│  │  :31494     │  │   :31495    │  │   :31493    │  │   :3100     │      │
│  │ Dashboards  │  │   Alerts    │  │   Queries   │  │    Logs     │      │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘      │
├─────────────────────────────────────────────────────────────────────────────┤
│                        ML ANOMALY DETECTION LAYER                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐      │
│  │ GPU Anomaly │  │ K8s Pod     │  │  Process    │  │    Disk     │      │
│  │ Detector    │  │ Anomaly     │  │  Anomaly    │  │  Anomaly    │      │
│  │   :9405     │  │ Detector    │  │  Detector   │  │ Detector    │      │
│  │             │  │   :9406     │  │   :9407     │  │   :9408     │      │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘      │
├─────────────────────────────────────────────────────────────────────────────┤
│                            DATA COLLECTION LAYER                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐      │
│  │    Node     │  │   cAdvisor  │  │   Power     │  │  Promtail   │      │
│  │  Exporter   │  │            │  │  Exporter   │  │             │      │
│  │   :9100     │  │   :8080     │  │   :9402     │  │   :9080     │      │
│  │ Host Metrics│  │ Containers  │  │ GPU/nvidia  │  │ Log Collect │      │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘      │
├─────────────────────────────────────────────────────────────────────────────┤
│                             INFRASTRUCTURE LAYER                           │
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │                    Kubernetes (K3s) Cluster                            │ │
│  │                                                                         │ │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │ │
│  │  │ Host System │  │   Network   │  │   Storage   │  │   NVIDIA    │   │ │
│  │  │             │  │             │  │             │  │     GPU     │   │ │
│  │  │ Ubuntu 22.04│  │   CNI/DNS   │  │ Local Path  │  │ RTX 4080    │   │ │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘   │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘

Data Flow: Hardware → Exporters → Prometheus → ML Detectors → Grafana/Alerts
Log Flow:  Pods/System → Promtail → Loki → Grafana Dashboards
```

## 📚 **Wiki Navigation**

### Core Documentation
- **[Architecture](Architecture)**: Detailed system architecture and component relationships
- **[Installation Guide](Installation-Guide)**: Complete deployment instructions
- **[ML Anomaly Detection](ML-Anomaly-Detection)**: Machine learning algorithms and scoring
- **[Security Monitoring](Security-Monitoring)**: Threat detection and process analysis

### Operational Guides
- **[Dashboard Overview](Dashboard-Overview)**: Guide to all 15+ Grafana dashboards
- **[Alert Configuration](Alert-Configuration)**: Email setup and alert rules
- **[Troubleshooting](Troubleshooting)**: Common issues and solutions
- **[Performance Tuning](Performance-Tuning)**: Optimization and scaling

### Development
- **[Project Phases](Project-Phases)**: Complete development timeline and lessons learned
- **[API Reference](API-Reference)**: Metrics endpoints and health checks
- **[Contributing](Contributing)**: Development setup and contribution guidelines

## 🔗 **Quick Links**

| Component | Access URL | Purpose |
|-----------|------------|---------|
| **Grafana** | `http://localhost:31494` | Main dashboards (admin/admin) |
| **Prometheus** | `http://localhost:31493` | Metrics and queries |
| **AlertManager** | `http://localhost:31495` | Alert management |
| **GitHub Repository** | `https://github.com/magicat777/ODIN` | Source code and manifests |

## 🎯 **Current Status: OPERATIONAL**

- ✅ **Core Monitoring**: All services healthy and collecting data
- ✅ **ML Detection**: 3 anomaly detectors active with 60-second cycles
- ✅ **GPU Monitoring**: RTX 4080 thermal and power monitoring operational
- ✅ **Security Alerts**: 7 threat categories actively monitored
- ✅ **Email Notifications**: SMTP alerting configured and functional

## 🚀 **Getting Started**

1. **[Install ODIN](Installation-Guide)** - Deploy the complete stack in under 10 minutes
2. **[Access Grafana](Dashboard-Overview)** - View real-time dashboards and metrics
3. **[Configure Alerts](Alert-Configuration)** - Set up email notifications
4. **[Monitor Anomalies](ML-Anomaly-Detection)** - Understand ML-based detection

---

*Last updated: January 31, 2025 | Version: Production Ready*
