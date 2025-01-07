# docker-compose.yaml

```
# root@banghui:~/docker/grafana# cat docker-compose.yaml 
version: "3.0"
services:
  grafana:
    container_name: grafana
    image: grafana/grafana
    environment:
      - GF_DATABASE_TYPE=mysql
      - GF_DATABASE_HOST=grafana-mysql:3306
      - GF_DATABASE_NAME=grafana
      - GF_DATABASE_USER=grafana
      - GF_DATABASE_PASSWORD=grafana
    volumes:
      - ./grafana:/var/lib/grafana
      - /etc/localtime:/etc/localtime
    ports:
      - 3000:3000
    depends_on:
      mysql:
        condition: service_healthy
    links:
      - influxdb
    restart:
      always

  mysql:
    container_name: grafana-mysql
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: sunbanghui
      MYSQL_DATABASE: grafana
      MYSQL_USER: grafana
      MYSQL_PASSWORD: grafana
    volumes:
      - ./mysql:/var/lib/mysql
      - /etc/localtime:/etc/localtime
    restart:
      always
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-uroot", "-psunbanghui"]
      interval: 10s
      timeout: 5s
      retries: 3

```

# _______________ grafana+prometheus _______________ #
1. 下载并安装 Prometheus：
```
wget https://github.com/prometheus/prometheus/releases/download/v2.43.0/prometheus-2.43.0.linux-amd64.tar.gz
tar -xvzf prometheus-2.43.0.linux-amd64.tar.gz
cd prometheus-2.43.0.linux-amd64
```

2. 启动 Prometheus：
```
./prometheus --config.file=prometheus.yml

```
也可以采用服务的方式 `# root@banghui:~/tools/prometheus-2.43.0.linux-amd64# cat /etc/systemd/system/prometheus.service `
```
[Unit]
Description=Prometheus Monitoring
Wants=network-online.target
After=network-online.target

[Service]
User=root
Group=root
ExecStart=/root/tools/prometheus-2.43.0.linux-amd64/prometheus \
    --config.file=/root/tools/prometheus-2.43.0.linux-amd64/prometheus.yml
Restart=always
RestartSec=5s
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target

```


```shell
# prometheus.yml配置

scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: "prometheus"

    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.

    static_configs:
      - targets: ["10.13.4.16:9090"]

  # 抓取 Node Exporter 指标
  - job_name: "node_exporter"
    static_configs:
      - targets:
          - "10.13.4.16:9100"  # 假设 Node Exporter 在 9100 端口

  # 抓取 MySQL Exporter 指标（可选）
  - job_name: "mysql"
    static_configs:
      - targets:
          - "10.13.4.16:9104"  # 假设 MySQL Exporter 在 9104 端口

  # 抓取其他服务的指标
  - job_name: "custom_service"
    metrics_path: "/custom_metrics"  # 自定义服务的 metrics 路径
    static_configs:
      - targets:
          - "10.13.4.17:8080"  # 自定义服务的地址和端口
```


3. 安装 Node Exporter：
```
wget https://github.com/prometheus/node_exporter/releases/download/v1.6.1/node_exporter-1.6.1.linux-amd64.tar.gz
tar -xvzf node_exporter-1.6.1.linux-amd64.tar.gz
cd node_exporter-1.6.1.linux-amd64
```

4. 启动 Node Exporter：
```
./node_exporter &
```
也可以采用服务 `root@tipu-node11:~# cat /etc/systemd/system/node_exporter.service `
```

[Unit]
Description=Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=root
Group=root
ExecStart=/root/banghui/tools/node_exporter-1.6.1.linux-amd64/node_exporter
Restart=always
RestartSec=5s

[Install]
WantedBy=multi-user.target

```

5. Node Exporter Full - dashboard
用途：监控主机的 CPU、内存、网络、磁盘等资源利用情况。
Dashboard ID: 1860
