# Homelab Network Monitoring Stack

A containerized monitoring stack built with Docker Compose to track network performance and router metrics.

## Architecture
* **Exporter (`snmp-exporter`):** Collects hardware and network interface metrics from the router or other network devices.
* **Prometheus:** Scrapes and stores time-series metrics from the exporter.
* **Grafana:** Connects to Prometheus to visualize bandwidth, CPU, and memory usage on a live dashboard.
* **Ansible:** Ansible playbook to automate the deployment of the network-monitoring stack.  

## Quick Start
1. Clone this repository to your Linux host.
2. Update any placeholder credentials and IP addresses in the `.yml` files.
3. Run `docker compose up -d` to deploy the stack.
