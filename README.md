# Netdata Monitoring with Docker

Monitor and visualize system and application performance metrics in real time using **Netdata** running in Docker.

---

## 🚀 Objective

Install **Netdata** in Docker to monitor and visualize system and application performance metrics in real time.

## 🛠️ Tools Used

- **Netdata** (Free, open-source monitoring tool)
- **Docker**

---

## 📝 Steps to Run Netdata

### 1. Pull and Run Netdata Container

```bash
docker run -d \
  --name=netdata \
  -p 19999:19999 \
  --cap-add SYS_PTRACE \
  --security-opt apparmor=unconfined \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v /etc/passwd:/host/etc/passwd:ro \
  -v /etc/group:/host/etc/group:ro \
  netdata/netdata
```

**Flags Explanation:**

- `-d` : Run container in detached mode
- `--name=netdata` : Container name
- `-p 19999:19999` : Map Netdata’s port to local machine
- `--cap-add SYS_PTRACE` & `--security-opt apparmor=unconfined` : Required for certain metrics collection
- `-v /var/run/docker.sock:/var/run/docker.sock:ro` : Enables Docker metrics collection

---

### 2. Access the Dashboard

Open your browser and go to: [http://localhost:19999](http://localhost:19999)

---

### 3. Explore Metrics

- **System Overview:** CPU, Memory, Disk usage
- **Network:** Data in/out
- **Applications:** Process resource usage
- **Docker:** Per-container metrics

---

### 4. View Alerts

Netdata comes with preconfigured alerts for:

- High CPU usage
- Memory thresholds
- Disk space usage

Check the **Alerts** tab in the dashboard.

---

### 5. View Logs

```bash
docker exec -it netdata bash
cat /var/log/netdata/error.log
```

---

### 6. Stop/Remove Container

```bash
docker stop netdata
docker rm netdata
```

---


## 📸 Example Screenshots

Below are example screenshots from the Netdata dashboard:

### System Overview Dashboard
![System Overview](./screenshots/dashboard.png)

### Docker Metrics
![Docker Metrics](./screenshots/docker_metrics.png)

### Alerts
![Alerts](./screenshots/alerts.png)

---

## 📦 Deliverables

1. System Overview Dashboard (see screenshot above)
2. Docker Metrics (see screenshot above)
3. Alerts (see screenshot above)

---

## 📁 Folder Structure

```
netdata-monitoring-docker/
│── README.md
└── screenshots/
  ├── dashboard.png         # System Overview screenshot
  ├── docker_metrics.png    # Docker metrics screenshot
  └── alerts.png            # Alerts screenshot
```
