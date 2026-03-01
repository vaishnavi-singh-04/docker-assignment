# Docker ELK + Filebeat Assignment

This project runs a simple log pipeline using Docker Compose:

- `nginx` generates web server logs.
- `filebeat` reads Nginx logs from a shared volume.
- `elasticsearch` stores the logs.
- `kibana` is used to explore and visualize the logs.

## Project Structure

```text
.
├── docker-compose.yml
├── filebeat/
│   └── filebeat.yml
├── images/
│   ├── 01-kibana-home.png
│   ├── 02-filebeat-data-view.png
│   ├── 03-nginx-home.png
│   └── 04-kibana-discover.png
└── logs/
    ├── access.log
    └── error.log
```

## Prerequisites

- Docker
- Docker Compose plugin (`docker compose`)

Verify:

```bash
docker --version
docker compose version
```

## Services and Ports

- Nginx: `http://localhost:80`
- Elasticsearch: `http://localhost:9200`
- Kibana: `http://localhost:5601`

## Configuration Summary

### `docker-compose.yml`
- Uses Elastic Stack version `8.11.0` for Elasticsearch, Kibana, and Filebeat.
- Elasticsearch runs in single-node mode with security disabled.
- Nginx logs are mounted from `./logs`.
- Filebeat config is mounted from `./filebeat/filebeat.yml`.

### `filebeat/filebeat.yml`
- Input path: `/var/log/nginx/*.log`
- Output: Elasticsearch at `http://elasticsearch:9200`


## How to Run

From the project root:

```bash
docker compose up -d
```

Check containers:

```bash
docker compose ps
```

## Generate Logs

Hit Nginx to produce entries:

```bash
curl http://localhost/
```

You can also refresh `http://localhost/` in a browser several times.

## Validate Data Flow

### 1) Confirm Elasticsearch is running

```bash
curl http://localhost:9200
```

### 2) Check for Filebeat indices

```bash
curl "http://localhost:9200/_cat/indices?v"
```

Look for indices similar to `filebeat-*`.

### 3) Open Kibana

- Go to `http://localhost:5601`
- Open **Discover**
- Create/select a data view for `filebeat-*`
- Confirm Nginx log events are visible

## Useful Commands

View service logs:

```bash
docker compose logs -f filebeat
docker compose logs -f nginx
docker compose logs -f elasticsearch
docker compose logs -f kibana
```

Stop services:

```bash
docker compose down
```

Stop and remove volumes (clean reset):

```bash
docker compose down -v
```

## Troubleshooting

- If `filebeat-*` index is missing:
  - Make sure `filebeat` container is running: `docker compose ps`
  - Check Filebeat logs: `docker compose logs filebeat`
  - Generate fresh Nginx traffic with `curl http://localhost/`
- If Kibana cannot connect to Elasticsearch:
  - Wait 30-60 seconds and refresh Kibana
  - Check Elasticsearch logs: `docker compose logs elasticsearch`
- If port conflicts occur (`80`, `5601`, or `9200`):
  - Stop local services using those ports or change mappings in `docker-compose.yml`

## Notes

- This setup is intended for local development/testing.
- Elasticsearch security is disabled in this assignment (`xpack.security.enabled=false`).

## Screenshots

### 1) Kibana Home
![Kibana Home](./images/01-kibana-home.png)

### 2) Filebeat Data View (`filebeat-*`)
![Filebeat Data View](./images/02-filebeat-data-view.png)

### 3) Nginx Running (`http://localhost`)
![Nginx Home](./images/03-nginx-home.png)

### 4) Kibana Discover Showing Logs
![Kibana Discover](./images/04-kibana-discover.png)
