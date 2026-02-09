# Домашнее задание к занятию 14 «Средство визуализации Grafana»

## Задание 1

Самостоятельно развернул стек мониторинга на LXC-контейнере Proxmox (Ubuntu 24.04) через Docker Compose. В стек входят Grafana, Prometheus и Node Exporter.

Prometheus подключён как источник данных в Grafana с URL `http://prometheus:9090`.

### docker-compose.yml

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    ports:
      - "9090:9090"
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    environment:
      GF_SECURITY_ADMIN_USER: admin
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - grafana_data:/var/lib/grafana
    ports:
      - "3000:3000"
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    restart: unless-stopped

volumes:
  prometheus_data:
  grafana_data:
```

### prometheus.yml

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['prometheus:9090']

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']
```

### Скриншот подключённого Data Source

![Datasource](screenshots/01-datasource.png)

---

## Задание 2

Создал Dashboard с четырьмя панелями на основе метрик Node Exporter.

### PromQL-запросы

**CPU Utilization (%)** — утилизация процессора в процентах (100 минус idle):

```promql
100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

**CPU Load Average 1/5/15** — средняя нагрузка за 1, 5 и 15 минут (три запроса в одной панели):

```promql
node_load1
node_load5
node_load15
```

**Free Memory** — количество свободной оперативной памяти:

```promql
node_memory_MemFree_bytes
```

**Filesystem Available** — свободное место на файловой системе:

```promql
node_filesystem_avail_bytes{mountpoint="/etc/hostname"}
```

### Скриншот Dashboard

![Dashboard](screenshots/02-dashboard.png)

---

## Задание 3

Для каждой панели создал alert-правило с отправкой уведомлений в Telegram:

- **High CPU Usage** — срабатывает при загрузке CPU выше 80%
- **High Load Average** — срабатывает при LA1 выше 2
- **Low Free Memory** — срабатывает при свободной памяти менее 512 МБ
- **Low Filesystem Space** — срабатывает при свободном месте на диске менее 1 ГБ

### Скриншот Alert Rules

![Alert Rules](screenshots/03-alert-rules.png)

### Скриншот тестового уведомления в Telegram

![Telegram Alert](screenshots/03-alert-telegram.png)

---

## Задание 4

JSON-модель Dashboard сохранена в файле [dashboard.json](dashboard.json).
