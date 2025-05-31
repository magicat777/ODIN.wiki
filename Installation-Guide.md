# ODIN Installation Guide

This guide provides step-by-step instructions for deploying the complete ODIN monitoring platform.

## 📋 **Prerequisites**

### System Requirements
- **OS**: Ubuntu 22.04.5 LTS
- **CPU**: 4+ cores (8+ recommended)
- **RAM**: 8GB minimum (16GB+ recommended)
- **Storage**: 50GB+ available disk space
- **GPU**: NVIDIA RTX GPU with drivers installed

### Software Dependencies
- **Kubernetes**: K3s v1.32.5+ or K8s cluster
- **kubectl**: Configured and working
- **NVIDIA Drivers**: 535.230.02 or newer
- **Container Runtime**: containerd with NVIDIA support

### Network Requirements
- Cluster network connectivity
- Internet access for image pulls
- Ports 31493-31495 available for NodePort services

## 🚀 **Quick Installation (5 Minutes)**

### Method 1: Single Command Deployment
```bash
# Clone repository and deploy everything
git clone https://github.com/magicat777/ODIN.git
cd ODIN
kubectl apply -f k8s/
```

### Method 2: Automated Script
```bash
# Download and run automated installer
curl -sSL https://raw.githubusercontent.com/magicat777/ODIN/main/scripts/quickstart.sh | bash
```

## 🔧 **Detailed Installation**

### Step 1: Prepare K3s Environment
```bash
# Install K3s (if not already installed)
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--disable traefik" sh -

# Configure kubectl
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config

# Verify cluster
kubectl get nodes
```

### Step 2: NVIDIA Container Runtime
```bash
# Install NVIDIA Container Toolkit
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit

# Configure containerd
sudo nvidia-ctk runtime configure --runtime=containerd
sudo systemctl restart k3s

# Test GPU access
kubectl run gpu-test --rm -it --image=nvidia/cuda:12.2-base-ubuntu22.04 --restart=Never -- nvidia-smi
```

### Step 3: Create Monitoring Namespace
```bash
# Create namespace
kubectl create namespace monitoring

# Label namespace for monitoring
kubectl label namespace monitoring name=monitoring
```

### Step 4: Deploy Core Infrastructure
```bash
# Clone ODIN repository
git clone https://github.com/magicat777/ODIN.git
cd ODIN

# Deploy in order (dependency-aware)
# 1. Storage and configuration
kubectl apply -f k8s/storage-class.yaml

# 2. Core monitoring stack
kubectl apply -f k8s/prometheus-config.yaml
kubectl apply -f k8s/prometheus-deployment.yaml
kubectl apply -f k8s/grafana-deployment.yaml
kubectl apply -f k8s/loki.yaml
kubectl apply -f k8s/alertmanager.yaml

# 3. Wait for core services
kubectl wait --for=condition=ready pod -l app=prometheus -n monitoring --timeout=300s
kubectl wait --for=condition=ready pod -l app=grafana -n monitoring --timeout=300s

# 4. Deploy exporters
kubectl apply -f k8s/node-exporter.yaml
kubectl apply -f k8s/cadvisor.yaml
kubectl apply -f k8s/power-exporter.yaml
kubectl apply -f k8s/promtail.yaml

# 5. Deploy ML anomaly detection
kubectl apply -f k8s/anomaly-detector-requirements-updated.yaml
kubectl apply -f k8s/anomaly-detector-v2.yaml
kubectl apply -f k8s/k8s-pod-anomaly-detector.yaml
kubectl apply -f k8s/process-anomaly-detector.yaml

# 6. Deploy dashboards
kubectl apply -f k8s/grafana-dashboards.yaml
kubectl apply -f k8s/system-overview-dashboard.yaml
kubectl apply -f k8s/anomaly-detection-dashboard.yaml
```

### Step 5: Verify Deployment
```bash
# Check all pods are running
kubectl get pods -n monitoring

# Expected output:
# NAME                                     READY   STATUS    RESTARTS
# prometheus-xxx                          1/1     Running   0
# grafana-xxx                             1/1     Running   0
# loki-xxx                                1/1     Running   0
# alertmanager-xxx                        1/1     Running   0
# node-exporter-xxx                       1/1     Running   0
# cadvisor-xxx                            1/1     Running   0
# power-exporter-xxx                      1/1     Running   0
# promtail-xxx                            1/1     Running   0
# anomaly-detector-v2-xxx                 1/1     Running   0
# k8s-pod-anomaly-detector-xxx            1/1     Running   0
# process-anomaly-detector-xxx            1/1     Running   0

# Check services
kubectl get svc -n monitoring

# Test external access
curl -s http://localhost:31493/api/v1/targets | jq '.data.activeTargets | length'
```

## 🎯 **Access and Initial Configuration**

### Access URLs
```bash
# Main interfaces
echo "Grafana:      http://localhost:31494 (admin/admin)"
echo "Prometheus:   http://localhost:31493"
echo "AlertManager: http://localhost:31495"
```

### Grafana Initial Setup
1. **Login**: Navigate to `http://localhost:31494`
   - Username: `admin`
   - Password: `admin`
   - Set new password when prompted

2. **Verify Data Sources**:
   - Go to Configuration > Data Sources
   - Confirm Prometheus and Loki are connected and working

3. **Import Dashboards**:
   - Dashboards should auto-import via ConfigMaps
   - Verify 15+ dashboards are available in dashboard list

### Prometheus Verification
```bash
# Check targets are being scraped
curl -s http://localhost:31493/api/v1/targets | jq '.data.activeTargets[] | select(.health != "up") | .scrapeUrl'

# Should return empty (all targets healthy)

# Test key metrics
curl -s http://localhost:31493/api/v1/query?query=up | jq '.data.result | length'
# Should return > 10 (number of active exporters)
```

### ML Anomaly Detection Verification
```bash
# Check anomaly detector health
kubectl exec -n monitoring $(kubectl get pod -n monitoring -l app=anomaly-detector-v2 -o jsonpath='{.items[0].metadata.name}') -- curl -s http://localhost:8080/health | jq

# Check anomaly scores are being generated
curl -s http://localhost:31493/api/v1/query?query=anomaly_score | jq '.data.result | length'
# Should return > 0 (anomaly scores being generated)
```

## 📧 **Email Alert Configuration**

### Gmail SMTP Setup
```bash
# Create AlertManager email configuration
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Secret
metadata:
  name: alertmanager-email-config
  namespace: monitoring
stringData:
  alertmanager.yml: |
    global:
      smtp_smarthost: 'smtp.gmail.com:587'
      smtp_from: 'your-email@gmail.com'
      smtp_auth_username: 'your-email@gmail.com'
      smtp_auth_password: 'your-app-password'
    
    route:
      group_by: ['alertname']
      group_wait: 10s
      group_interval: 10s
      repeat_interval: 15m
      receiver: 'email-notifications'
    
    receivers:
    - name: 'email-notifications'
      email_configs:
      - to: 'admin@yourdomain.com'
        subject: 'ODIN Alert: {{ .GroupLabels.alertname }}'
        body: |
          {{ range .Alerts }}
          Alert: {{ .Annotations.summary }}
          Description: {{ .Annotations.description }}
          {{ end }}
EOF

# Restart AlertManager to pick up new config
kubectl rollout restart deployment/alertmanager -n monitoring
```

### Test Alert Configuration
```bash
# Generate test alert
kubectl apply -f - <<EOF
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: test-alert
  namespace: monitoring
spec:
  groups:
  - name: test
    rules:
    - alert: TestAlert
      expr: up == 1
      for: 0m
      labels:
        severity: info
      annotations:
        summary: "Test alert for ODIN configuration"
        description: "This is a test alert to verify email delivery"
EOF
```

## 🔧 **Advanced Configuration**

### Custom Resource Limits
```bash
# Update resource limits for high-load environments
kubectl patch deployment prometheus -n monitoring -p '
{
  "spec": {
    "template": {
      "spec": {
        "containers": [
          {
            "name": "prometheus",
            "resources": {
              "requests": {"cpu": "1000m", "memory": "4Gi"},
              "limits": {"cpu": "2000m", "memory": "8Gi"}
            }
          }
        ]
      }
    }
  }
}'
```

### Storage Configuration
```bash
# Increase retention periods
kubectl patch deployment prometheus -n monitoring -p '
{
  "spec": {
    "template": {
      "spec": {
        "containers": [
          {
            "name": "prometheus",
            "args": [
              "--config.file=/etc/prometheus/prometheus.yml",
              "--storage.tsdb.path=/prometheus/data",
              "--storage.tsdb.retention.time=180d",
              "--storage.tsdb.retention.size=50GB",
              "--web.console.libraries=/etc/prometheus/console_libraries",
              "--web.console.templates=/etc/prometheus/consoles",
              "--web.enable-lifecycle"
            ]
          }
        ]
      }
    }
  }
}'
```

## 🚨 **Troubleshooting**

### Common Issues

#### GPU Metrics Not Available
```bash
# Check power-exporter logs
kubectl logs -n monitoring -l app=power-exporter

# Verify NVIDIA runtime
kubectl get runtimeclass nvidia -o yaml

# Test GPU access manually
kubectl run nvidia-test --rm -it --image=nvidia/cuda:12.2-base-ubuntu22.04 --restart=Never --overrides='{"spec":{"runtimeClassName":"nvidia"}}' -- nvidia-smi
```

#### Services Not Starting
```bash
# Check pod status and events
kubectl describe pod -n monitoring <pod-name>

# Check persistent volume availability
kubectl get pv,pvc -n monitoring

# Verify node resources
kubectl top nodes
kubectl describe node $(hostname)
```

#### Dashboard Import Issues
```bash
# Check ConfigMap status
kubectl get configmap -n monitoring | grep dashboard

# Restart Grafana to re-import
kubectl rollout restart deployment/grafana -n monitoring

# Check Grafana logs
kubectl logs -n monitoring -l app=grafana
```

#### Anomaly Detection Not Working
```bash
# Check ML detector health endpoints
for pod in $(kubectl get pods -n monitoring -l 'app in (anomaly-detector-v2,k8s-pod-anomaly-detector,process-anomaly-detector)' -o name); do
  echo "=== $pod ==="
  kubectl exec -n monitoring $pod -- curl -s http://localhost:8080/health | jq
done

# Verify Prometheus connectivity
kubectl exec -n monitoring $(kubectl get pod -l app=anomaly-detector-v2 -o jsonpath='{.items[0].metadata.name}') -- curl -s http://prometheus:9090/api/v1/targets | jq '.data.activeTargets | length'
```

### Health Check Script
```bash
#!/bin/bash
# ODIN Health Check Script

echo "=== ODIN Health Check ==="

# Check all pods
echo "Pod Status:"
kubectl get pods -n monitoring

# Check services
echo -e "\nService Status:"
kubectl get svc -n monitoring

# Check external access
echo -e "\nExternal Access:"
for port in 31493 31494 31495; do
  if curl -s --connect-timeout 5 http://localhost:$port > /dev/null; then
    echo "✅ Port $port: accessible"
  else
    echo "❌ Port $port: not accessible"
  fi
done

# Check metrics collection
echo -e "\nMetrics Collection:"
targets=$(curl -s http://localhost:31493/api/v1/targets | jq '.data.activeTargets | length' 2>/dev/null)
if [ "$targets" -gt 5 ]; then
  echo "✅ Prometheus targets: $targets active"
else
  echo "❌ Prometheus targets: $targets (expected >5)"
fi

# Check anomaly detection
echo -e "\nAnomaly Detection:"
anomalies=$(curl -s http://localhost:31493/api/v1/query?query=anomaly_score | jq '.data.result | length' 2>/dev/null)
if [ "$anomalies" -gt 0 ]; then
  echo "✅ Anomaly scores: $anomalies metrics"
else
  echo "❌ Anomaly scores: none detected"
fi

echo -e "\n=== Health Check Complete ==="
```

## 🎯 **Next Steps**

After successful installation:

1. **[Explore Dashboards](Dashboard-Overview)** - Learn about the 15+ available dashboards
2. **[Configure Alerts](Alert-Configuration)** - Set up email notifications and alert rules  
3. **[Understand ML Detection](ML-Anomaly-Detection)** - Learn about anomaly scoring and algorithms
4. **[Security Monitoring](Security-Monitoring)** - Configure threat detection and process monitoring
5. **[Performance Tuning](Performance-Tuning)** - Optimize for your specific environment

The ODIN platform is now ready for production monitoring of your infrastructure!