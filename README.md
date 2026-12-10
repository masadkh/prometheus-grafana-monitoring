# Prometheus & Grafana Monitoring Stack

A self-hosted infrastructure and container monitoring platform built with Docker Compose, Prometheus, Grafana, Node Exporter, cAdvisor, and Alertmanager.

This portfolio project demonstrates monitoring architecture, container operations, alerting, security practices, and CI validation. It does not require AWS or paid cloud infrastructure.

## Architecture

```text
Linux host -- Node Exporter (:9100) --+
                                      |
Docker containers -- cAdvisor (:8080)-+--> Prometheus (:9090)
                                              |
                                              +--> Grafana (:3000)
                                              |
                                              +--> Alertmanager (:9093)
```

## Components

| Component | Purpose | Local URL |
|---|---|---|
| Prometheus | Metrics collection and storage | http://localhost:9090 |
| Grafana | Dashboards and visualization | http://localhost:3000 |
| Node Exporter | Linux host metrics | http://localhost:9100/metrics |
| cAdvisor | Container metrics | http://localhost:8080 |
| Alertmanager | Alert routing | http://localhost:9093 |

Web interfaces should bind to localhost by default, not the public internet.

## Prerequisites

- Linux host with Docker Engine and Docker Compose v2
- Git
- 2 CPU cores and 2 GB RAM recommended for a small demonstration
- Ports 3000, 8080, 9090, 9093, and 9100 available locally

## Quick start

```bash
git clone https://github.com/masadkh/prometheus-grafana-monitoring.git
cd prometheus-grafana-monitoring
cp .env.example .env
# Edit .env and set a strong Grafana password.
docker compose config
docker compose up -d
docker compose ps
```

Open Grafana at http://localhost:3000 and Prometheus targets at http://localhost:9090/targets.

## Useful commands

```bash
docker compose logs -f
docker compose logs -f prometheus
docker compose restart
docker compose down
# Destructive: also removes stored monitoring data.
docker compose down -v
```

## Security

- Never commit `.env`, passwords, tokens, or private configuration.
- Change the Grafana password before starting.
- Keep monitoring interfaces private; use a secured VPN or reverse proxy with TLS and authentication for remote access.
- Do not expose cAdvisor, Node Exporter, Prometheus, or the Docker socket to untrusted networks.
- Review container privileges and host mounts before production use.

## Repository layout

```text
.github/workflows/       CI validation
alertmanager/            Alertmanager configuration
grafana/provisioning/    Grafana data source and dashboard provisioning
prometheus/              Scrape configuration and alert rules
.env.example
.gitignore
docker-compose.yml
README.md
```

## Roadmap

- [ ] Docker Compose stack
- [ ] Prometheus scrape configuration and alert rules
- [ ] Grafana provisioning and dashboards
- [ ] Alertmanager receiver configuration
- [ ] GitHub Actions validation
- [ ] Security checks and documentation
- [ ] Screenshots from a verified running deployment

## License

MIT
