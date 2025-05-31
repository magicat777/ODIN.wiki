# ML Anomaly Detection

ODIN's machine learning anomaly detection system provides intelligent monitoring across three critical layers: hardware, containers, and security processes.

## 🧠 **Overview**

The ML detection system uses multiple algorithms to identify unusual patterns that traditional threshold-based monitoring might miss:

- **Isolation Forest**: For complex, multi-dimensional anomaly detection
- **Statistical Analysis**: For simple metrics with known distributions  
- **Pattern Matching**: For security threat detection
- **Percentile-Based Scoring**: Normalized 0-100 anomaly scores

## 🎯 **Detection Layers**

### Layer 1: GPU Hardware Anomaly Detection
**Port**: 9405 | **Algorithm**: Isolation Forest

Monitors NVIDIA RTX 4080 hardware for thermal and performance anomalies:

```python
# Monitored Metrics
nvidia_gpu_temperature_celsius    # GPU core temperature
nvidia_gpu_power_draw_watts      # Real-time power consumption  
nvidia_gpu_utilization_gpu       # GPU utilization percentage
nvidia_gpu_memory_used_bytes     # VRAM usage

# Feature Engineering
Features = [raw_value, hour_of_day, day_of_week]
# Time-aware detection accounts for usage patterns

# Algorithm Configuration
IsolationForest(
    contamination=0.05,     # 5% expected anomaly rate
    n_estimators=100,       # Ensemble size
    random_state=42         # Reproducible results
)

# Training Window: 7 days rolling
# Update Frequency: 6 hours
# Detection Frequency: 60 seconds
```

**Example Anomaly Scenarios**:
- GPU temperature spike during normal load
- Power consumption pattern deviation
- Thermal throttling behavior
- Cooling system degradation

### Layer 2: Kubernetes Pod Anomaly Detection  
**Port**: 9406 | **Algorithm**: Mixed (Isolation Forest + Statistical)

Monitors container lifecycle and resource usage patterns:

```python
# Container Resource Metrics
cpu_usage: rate(container_cpu_usage_seconds_total[5m])
memory_usage: container_memory_working_set_bytes  
network_rx_bytes: rate(container_network_receive_bytes_total[5m])
network_tx_bytes: rate(container_network_transmit_bytes_total[5m])

# Container Lifecycle Events
restart_rate: increase(kube_pod_container_status_restarts_total[1h])
pod_ready_time: time() - kube_pod_status_ready_time
oom_kills: increase(container_oom_events_total[1h])

# Per-Namespace Statistical Baselines
for namespace in namespaces:
    namespace_stats = {
        'mean': np.mean(namespace_data),
        'std': np.std(namespace_data),
        'p95': np.percentile(namespace_data, 95),
        'p99': np.percentile(namespace_data, 99)
    }
```

**Example Anomaly Scenarios**:
- Container memory leak detection
- Restart loop identification  
- Network error spikes
- Resource consumption deviations per namespace

### Layer 3: Process Security Anomaly Detection
**Port**: 9407 | **Algorithm**: Pattern Matching + Statistical

Detects security threats through process behavior analysis:

```python
# Security Threat Categories (7 types)
THREAT_PATTERNS = {
    'crypto_miners': [
        r'.*miner.*', r'.*xmrig.*', r'.*cryptonight.*',
        r'.*monero.*', r'.*bitcoin.*'
    ],
    'reverse_shells': [
        r'.*nc -l.*', r'.*bash -i.*', r'/dev/tcp/',
        r'.*socat.*', r'.*ncat.*'
    ],
    'privilege_escalation': [
        r'sudo.*NOPASSWD', r'.*setuid.*', r'pkexec',
        r'.*chmod.*4755', r'.*sudo su.*'
    ],
    'suspicious_network': [
        r'.*wget.*http.*', r'.*curl.*-o.*',
        r'.*netcat.*', r'.*telnet.*'
    ],
    'data_exfiltration': [
        r'.*scp.*', r'.*rsync.*', r'.*tar.*',
        r'.*gzip.*', r'.*7z.*'
    ],
    'system_modification': [
        r'.*crontab.*', r'.*systemctl.*enable',
        r'.*rc\.local.*', r'.*init\.d.*'
    ],
    'persistence_mechanisms': [
        r'.*\.bashrc.*', r'.*\.profile.*',
        r'.*startup.*', r'.*autostart.*'
    ]
}

# Severity Classification
SEVERITY_MAPPING = {
    'crypto_miners': 'critical',
    'reverse_shells': 'critical', 
    'privilege_escalation': 'high',
    'suspicious_network': 'medium',
    'data_exfiltration': 'high',
    'system_modification': 'medium',
    'persistence_mechanisms': 'high'
}
```

**Example Anomaly Scenarios**:
- Cryptocurrency mining detection
- Unauthorized privilege escalation attempts
- Reverse shell establishment
- Data exfiltration activities
- Persistence mechanism installation

## 📊 **Scoring System**

### Anomaly Score Scale (0-100)
```
 0-20: Normal Operation
   ├─ Expected baseline behavior
   ├─ Historical pattern match
   └─ No intervention needed

21-40: Slight Deviation  
   ├─ Minor pattern changes
   ├─ Worth monitoring
   └─ Log for trend analysis

41-60: Elevated Attention
   ├─ Moderate anomaly detected
   ├─ Investigate if persistent
   └─ Check for root cause

61-80: High Anomaly
   ├─ Significant deviation
   ├─ Likely requires action
   └─ Alert stakeholders

81-100: Critical Anomaly
   ├─ Severe abnormal behavior
   ├─ Immediate investigation
   └─ Potential system threat
```

### Score Calculation Methods

#### Isolation Forest Scoring
```python
def calculate_isolation_score(model, scaler, current_data):
    """Convert Isolation Forest decision_function to 0-100 scale"""
    
    # Prepare features with time context
    features = [current_data['value'], 
                current_data['hour'], 
                current_data['dayofweek']]
    
    # Scale features using trained scaler
    X_scaled = scaler.transform([features])
    
    # Get isolation score (typically -0.5 to +0.5 range)
    raw_score = model.decision_function(X_scaled)[0]
    
    # Convert to percentile-based 0-100 scale
    # Higher scores = more anomalous
    normalized_score = 50 + (raw_score * 50)
    anomaly_score = 100 - max(0, min(100, normalized_score))
    
    return anomaly_score
```

#### Statistical Scoring  
```python
def calculate_statistical_score(current_value, baseline_stats, z_threshold=3):
    """Convert statistical deviation to 0-100 anomaly scale"""
    
    # Calculate z-score deviation from baseline
    z_score = abs((current_value - baseline_stats['mean']) / 
                  (baseline_stats['std'] + 1e-10))
    
    # Convert to 0-100 scale based on z-threshold
    score = min(100, (z_score / z_threshold) * 100)
    
    return score
```

#### Pattern Matching Scoring
```python
def calculate_threat_score(process_info, threat_patterns):
    """Score security threats based on pattern matching"""
    
    max_score = 0
    detected_threats = []
    
    for category, patterns in threat_patterns.items():
        for pattern in patterns:
            if re.search(pattern, process_info['cmdline'], re.IGNORECASE):
                severity = SEVERITY_MAPPING[category]
                
                # Score based on severity
                threat_score = {
                    'critical': 95,
                    'high': 80, 
                    'medium': 60,
                    'low': 40
                }[severity]
                
                max_score = max(max_score, threat_score)
                detected_threats.append({
                    'category': category,
                    'severity': severity,
                    'pattern': pattern
                })
    
    return max_score, detected_threats
```

## 📈 **Model Training and Updates**

### Training Data Collection
```python
# Training window: 7 days rolling
training_data = prometheus_query(
    query=metric_config['query'],
    start_time=datetime.now() - timedelta(days=7),
    end_time=datetime.now(),
    step='60s'
)

# Minimum sample requirements
min_samples = {
    'isolation_forest': 100,  # Complex pattern detection
    'statistical': 50,        # Simple threshold analysis  
    'pattern_matching': 10    # Security threat patterns
}
```

### Model Persistence
```python
# Model storage structure
/models/
├── gpu_anomaly_detector.pkl          # GPU hardware model
├── k8s_pod_anomaly_detector.pkl      # Container lifecycle model  
├── process_anomaly_detector.pkl      # Security process model
└── model_metadata.json               # Training timestamps, versions

# Automatic model saving
def save_model(self, metric_name):
    model_data = {
        'model': self.models[metric_name],
        'scaler': self.scalers[metric_name], 
        'thresholds': self.thresholds[metric_name],
        'training_time': datetime.now(),
        'sample_count': len(training_data),
        'algorithm': metric_config['algorithm']
    }
    
    with open(f'/models/{metric_name}.pkl', 'wb') as f:
        pickle.dump(model_data, f)
```

### Update Scheduling
```python
# Model update frequency
UPDATE_INTERVALS = {
    'model_retraining': 21600,    # 6 hours
    'anomaly_detection': 60,      # 1 minute  
    'health_check': 30,           # 30 seconds
    'metrics_export': 15          # 15 seconds
}

# Adaptive retraining based on data drift
def should_retrain_model(self, metric_name):
    """Determine if model needs retraining based on performance"""
    
    recent_errors = self.get_recent_errors(metric_name, hours=6)
    data_drift = self.calculate_data_drift(metric_name)
    
    return (
        recent_errors > ERROR_THRESHOLD or
        data_drift > DRIFT_THRESHOLD or
        time_since_last_training > MAX_TRAINING_INTERVAL
    )
```

## 🔧 **Configuration and Tuning**

### Algorithm Parameters
```yaml
# GPU Anomaly Detector Configuration
gpu_anomaly_config:
  algorithm: isolation_forest
  contamination: 0.05      # 5% expected anomaly rate
  n_estimators: 100        # Ensemble size
  sensitivity: 0.05        # Detection sensitivity
  min_samples: 100         # Minimum training samples
  training_window: "7d"    # Training data window
  update_interval: "6h"    # Model update frequency

# K8s Pod Anomaly Detector Configuration  
k8s_anomaly_config:
  algorithm: mixed         # Isolation Forest + Statistical
  per_namespace: true      # Namespace-specific baselines
  z_threshold: 2.5         # Statistical significance threshold
  min_samples: 50          # Minimum samples per namespace
  
# Process Security Detector Configuration
process_anomaly_config:
  algorithm: pattern_matching
  threat_categories: 7     # Number of threat types
  severity_mapping: true   # Map threats to severity levels
  whitelist_enabled: true  # Known-good process whitelist
```

### Performance Tuning
```python
# Resource optimization
PERFORMANCE_SETTINGS = {
    'batch_size': 1000,           # Process metrics in batches
    'cache_duration': 300,        # Cache model predictions (5 min)
    'feature_cache_size': 10000,  # Cache preprocessed features
    'model_memory_limit': '1Gi',  # Memory limit per detector
    'concurrent_detection': 3     # Parallel detection threads
}

# Memory management
def optimize_memory_usage(self):
    """Optimize memory usage for long-running detection"""
    
    # Clear old training data
    if len(self.training_cache) > MAX_CACHE_SIZE:
        self.training_cache = self.training_cache[-MAX_CACHE_SIZE//2:]
    
    # Garbage collect model objects
    gc.collect()
    
    # Compress model storage
    self.compress_old_models()
```

## 📊 **Metrics and Monitoring**

### ML Detector Metrics
```prometheus
# Model performance metrics
anomaly_model_training_duration_seconds   # Time to train models
anomaly_model_updates_total                # Total model updates
anomaly_detection_errors_total             # Detection failures
anomaly_metrics_processed_total            # Metrics processed

# Health and status metrics  
anomaly_detector_health                    # Detector health status
model_accuracy_score                       # Model performance score
data_drift_detection                       # Data distribution changes
feature_importance_ranking                 # Most important features

# Anomaly scoring metrics
anomaly_score{metric_name, algorithm}      # Current anomaly scores
anomaly_threshold{metric_name, type}       # Dynamic thresholds
unusual_process_detected                   # Security threat indicators
```

### Dashboard Integration
```json
{
  "dashboard": {
    "title": "ODIN ML Anomaly Detection",
    "panels": [
      {
        "title": "Anomaly Score Heatmap",
        "type": "heatmap", 
        "targets": [
          {
            "expr": "anomaly_score",
            "format": "time_series"
          }
        ]
      },
      {
        "title": "Model Training Duration",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(anomaly_model_training_duration_seconds[5m])",
            "legendFormat": "Training Time"
          }
        ]
      },
      {
        "title": "Security Threat Detection",
        "type": "table",
        "targets": [
          {
            "expr": "unusual_process_detected > 0",
            "format": "table",
            "instant": true
          }
        ]
      }
    ]
  }
}
```

## 🚨 **Alerting Integration**

### Alert Rules for ML Detection
```yaml
groups:
- name: ml_anomaly_detection
  rules:
  - alert: HighAnomalyScore
    expr: anomaly_score > 80
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "High anomaly score detected"
      description: "{{ $labels.metric_name }} has anomaly score {{ $value }}"

  - alert: SecurityThreatDetected
    expr: unusual_process_detected > 0
    for: 0m
    labels:
      severity: critical
    annotations:
      summary: "Security threat detected"
      description: "Suspicious process activity: {{ $labels.threat_category }}"

  - alert: ModelTrainingFailure
    expr: increase(anomaly_detection_errors_total[1h]) > 5
    for: 0m
    labels:
      severity: warning
    annotations:
      summary: "ML model training failures"
      description: "Multiple model training failures detected"
```

The ML anomaly detection system provides intelligent, adaptive monitoring that learns your infrastructure's normal behavior patterns and identifies deviations that traditional threshold-based monitoring would miss.