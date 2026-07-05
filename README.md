# Syncthing Fleet Manager

A centralized management, monitoring, and reporting platform for Syncthing deployments.

Syncthing Fleet Manager provides a single pane of glass for managing hundreds of Syncthing nodes across servers, virtual machines, containers, branch offices, and remote systems.

Instead of logging into dozens of individual Syncthing web interfaces, administrators can view synchronization status, manage devices and folders, monitor health, and receive alerts from a unified dashboard.

---

## Why This Project Exists

Syncthing is an outstanding decentralized file synchronization platform, but operational visibility becomes difficult as deployments grow.

Common challenges include:

* Managing dozens or hundreds of Syncthing instances
* Tracking disconnected devices
* Identifying out-of-sync folders
* Auditing configuration changes
* Monitoring transfer performance
* Understanding storage growth
* Troubleshooting synchronization issues

Syncthing Fleet Manager solves these challenges by providing centralized visibility and control while preserving Syncthing's decentralized architecture.

---

## Key Features

### Centralized Dashboard

View all Syncthing nodes from a single interface.

Monitor:

* Online/offline status
* Connected devices
* Folder synchronization status
* Transfer rates
* Version information
* Last contact times
* Storage utilization

---

### Fleet Monitoring

Real-time monitoring of:

* Device connectivity
* Folder health
* Synchronization backlog
* Transfer performance
* Error conditions
* Discovery status

---

### Configuration Management

Manage multiple Syncthing nodes from one location.

Capabilities:

* Add devices
* Remove devices
* Create folders
* Modify folder settings
* Update labels
* Configure sharing relationships
* Push changes to selected nodes

---

### Change Tracking

Maintain an audit history of:

* Configuration changes
* Device additions
* Folder modifications
* User actions
* Synchronization events

---

### Alerting

Receive alerts when:

* Nodes become unreachable
* Synchronization falls behind
* Folders enter error states
* Storage thresholds are exceeded
* Devices disconnect unexpectedly

Alerting methods:

* Email
* Slack
* Microsoft Teams
* Webhooks

---

### Reporting

Generate reports showing:

* Synchronization health
* Device inventory
* Storage growth trends
* Transfer statistics
* Error history
* Compliance summaries

---

### Prometheus Integration

Export fleet-wide metrics for:

* Prometheus
* Grafana
* OpenTelemetry
* Enterprise monitoring systems

---

## Architecture

```text
+---------------------------------------------------+
|                Fleet Manager UI                   |
+---------------------------------------------------+
                       |
                       v
+---------------------------------------------------+
|                 API Backend                       |
|                 FastAPI                           |
+---------------------------------------------------+
                       |
          +------------+------------+
          |            |            |
          v            v            v
+---------------+ +---------------+ +---------------+
| Syncthing A   | | Syncthing B   | | Syncthing C   |
| REST API      | | REST API      | | REST API      |
+---------------+ +---------------+ +---------------+

                       |
                       v

+---------------------------------------------------+
|                 PostgreSQL                        |
+---------------------------------------------------+

                       |
                       v

+---------------------------------------------------+
|              Prometheus / Grafana                |
+---------------------------------------------------+
```

---

## Technology Stack

### Backend

* Python
* FastAPI
* SQLAlchemy
* Pydantic

### Database

* PostgreSQL

### Frontend

* React
* TypeScript
* Material UI

### Monitoring

* Prometheus
* Grafana

### Deployment

* Docker
* Docker Compose

Optional:

* Kubernetes

---

## Future Features

### Auto Discovery

Automatically locate Syncthing instances across a network.

---

### Topology Mapping

Generate visual diagrams showing:

* Devices
* Folder relationships
* Synchronization paths
* Replication dependencies

---

### AI Assistant

Ask questions such as:

* "Which nodes are out of sync?"
* "What would be affected if Node A goes offline?"
* "Which folders have experienced the most errors?"
* "Why is synchronization delayed?"

---

### Predictive Analytics

Forecast:

* Storage growth
* Capacity requirements
* Synchronization bottlenecks
* Device reliability

---

## Security

Designed with enterprise environments in mind.

Features include:

* Role-based access control (RBAC)
* API key encryption
* Audit logging
* TLS support
* Secrets management
* Multi-user administration

---

## Project Status

Early development.

The initial goal is to provide:

* Node inventory
* Fleet dashboard
* Health monitoring
* Synchronization visibility

Future releases will expand into configuration management, alerting, reporting, and automation.

---

## Example Use Cases

### Home Lab

Monitor Syncthing running on:

* NAS devices
* Linux servers
* Raspberry Pi systems
* Desktop computers

---

### Managed Service Providers

Monitor customer environments from a single dashboard.

---

### Enterprise File Synchronization

Provide operational visibility for large Syncthing deployments spanning multiple sites and datacenters.

---

## Inspiration

This project aims to provide a management experience similar to:

* VMware vCenter
* Ubiquiti UniFi Controller
* Grafana
* Kubernetes Dashboard

But specifically for Syncthing environments.

---

## License

MIT License

---

## Contributing

Contributions, feature requests, bug reports, and architectural suggestions are welcome.

If you're running Syncthing at scale and have ideas for fleet management, please open an issue or discussion.
