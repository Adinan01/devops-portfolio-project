# Containerized Portfolio Deployment & Server Monitoring

This project demonstrates deploying a personal portfolio website inside a Docker container on an AWS EC2 instance and monitoring its real-time performance using Prometheus, Node Exporter, and Grafana.

## Architecture Overview
* **Application Server (`portfolio-server`):** Ubuntu EC2 instance running the portfolio website via Docker on port `8000` and Node Exporter on port `9100`.
* **Monitoring Server (`moniter-portfolio`):** Ubuntu EC2 instance running Prometheus (`9090`) and Grafana (`3000`) to scrape and visualize server metrics via Private IP.

---

## Step-by-Step Commands Executed

### 1. Docker Setup & Container Deployment (`portfolio-server`)
```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl start docker && sudo systemctl enable docker
sudo usermod -aG docker ubuntu

# Build, Tag, Push & Run Container
docker build -t portfolio:v1 .
docker login -u adinan01
docker tag portfolio:v1 adinan01/portfolio:v1
docker push adinan01/portfolio:v1
docker run -d --name portfolio-container -p 8000:80 portfolio:v1
```

### 2. Node Exporter Setup (`portfolio-server`)
```bash
sudo apt update
sudo apt install prometheus-node-exporter -y
sudo systemctl start prometheus-node-exporter
sudo systemctl enable prometheus-node-exporter
```

### 3. Prometheus & Grafana Setup (`moniter-portfolio`)
```bash
# Install Prometheus
sudo apt update
sudo apt install prometheus -y
sudo systemctl start prometheus && sudo systemctl enable prometheus

# Install Grafana
sudo apt install -y apt-transport-https software-properties-common wget
sudo mkdir -p /etc/apt/keyrings/
wget -q -O - https://grafana.com | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt update && sudo apt install grafana -y
sudo systemctl start grafana-server && sudo systemctl enable grafana-server
```

---

## Project Screenshots

### 1. AWS EC2 Instances
![EC2 Instances](ec2-instances.png)

### 2. Live Containerized Portfolio Website
![Portfolio Website](portfolio-website.png)

### 3. Docker Hub Repository
![Docker Hub](dockerhub-image.png)

### 4. Prometheus Target Status (`UP`)
![Prometheus Targets](prometheus-targets.png)

### 5. Grafana Monitoring Dashboard (`1860`)
![Grafana Dashboard](grafana-dashboard.png)
