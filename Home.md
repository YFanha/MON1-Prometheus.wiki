# Infrastructure Schema
![Infrastructure Prometheus AWS](https://raw.githubusercontent.com/CPNV-ES-MON1/Prometheus/main/Documentation/MON1-AWS.svg)

# Service - Port listening
| Service           | Port | Protocol|
|-------------------|------|---------|
| Nginx             | 8080 | HTTP |
| Prometheus        | 9090 | HTTP |
| Grafana           | 3000 | HTTP |
| Alertmanager      | 9093 | HTTP |
| service_restarter | 5001 | HTTP (in), SSH (out) |
| node_exporter     | 9100 | HTTP |
| mysqld_exporter   | 9104 | HTTP |
| windows_exporter  | 9182 | HTTP |