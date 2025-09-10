# 🐍 DynaHydra
*"The AI-Powered, Self-Healing Load Balancer of the Future"*

---

## 🧠 What is DynaHydra?

DynaHydra is a next-gen AI-powered load balancer designed to make traffic management intelligent, self-healing, and attack-resilient.  
Instead of just round-robin routing, DynaHydra analyzes traffic, detects anomalies, mitigates attacks, and alerts users in real-time.

It’s perfect for developers, teams, and startups that want a smart gateway to their backend services without manual monitoring.

---

## 📸 Product Preview

Here are some snapshots of DynaHydra in action:

| ![img1](path/to/img1.jpg) | ![img2](path/to/img2.jpg) |
|:-------------------------:|:-------------------------:|
| Dashboard Overview        | Traffic Analytics         |
| ![img3](path/to/img3.jpg) | ![img4](path/to/img4.jpg) |
| Service Management        | Alert Notifications       |

---

## 🌟 Key Features

✅ **Dynamic Load Balancing** – Distributes traffic using round-robin or weighted algorithms.  
✅ **AI Traffic Analyzer** – Detects unusual patterns, DDoS spikes, or scraping attempts.  
✅ **Self-Healing Backends** – Automatically removes dead servers and reintegrates them when healthy.  
✅ **Multi-Tenant Ready** – Each user can create their own load balancer instance with a unique endpoint.  
✅ **Real-Time Dashboard** – Visualize traffic, request counts, error rates, and health status.  
✅ **Smart Alerts** – Sends email notifications when suspicious activity is detected.  
✅ **Scalable** – Easily handle 10+ load balancer instances running in parallel.

---

## 🛡️ What DynaHydra Protects You From

- **DDoS Attacks** – Detects spikes, throttles malicious IPs, keeps services online.  
- **Bot Scraping** – Identifies repetitive automated requests and blocks them.  
- **Backend Failures** – Reroutes traffic away from unhealthy servers automatically.

---

## 🗂 System Architecture

Here’s how DynaHydra works under the hood:

![System Architecture](path/to/systemarchitecture.jpg)

**Flow:**  
1. User Signup/Login →  
2. Service Creation →  
3. Go-based Load Balancer instances on dynamic ports →  
4. AI Spectator for monitoring →  
5. Django Dashboard with metrics & alerts

---

## 🛠 Tech Stack

| Layer                  | Technology                            |
|------------------------|--------------------------------------|
| Frontend               | React + TailwindCSS                   |
| Backend (Control Plane) | Django REST Framework                 |
| Load Balancer          | Go (high-performance routing engine) |
| Database               | PostgreSQL                            |
| Monitoring             | Prometheus + AI Analyzer (Python)    |
| Messaging/Alerts       | SMTP (Emails) / Webhooks             |
| Containerization       | Docker for isolated LB instances      |

---

## 🚀 Setup Instructions

### 1️⃣ Clone Repository
```bash
git clone https://github.com/yourusername/DynaHydra.git
cd DynaHydra
```

### 2️⃣ Backend Setup (Django)
```bash
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

### 3️⃣ Frontend Setup (React)
```bash
cd frontend
npm install
npm run dev
```

### 4️⃣ Go Load Balancer Setup
Compile the Go server:
```bash
cd go-loadbalancer
go build -o dynahydra-lb main.go
```

Launch an instance (manual test):
```bash
PORT=9001 ./dynahydra-lb
```

---

## 🎯 How to Use

1. Register/Login on the dashboard.  
2. Create a Load Balancer Service – add N backend servers.  
3. Get Your DynaHydra Endpoint – use it in your frontend instead of direct API.  
4. View Analytics in the dashboard.  
5. Receive Alerts if AI detects attacks or failures.

---

## 📌 Future Roadmap

- 🔮 Auto-Scaling based on traffic  
- 🛡 ML-based IP reputation scoring  
- 🧠 Smart routing based on latency & geography  
- 🌍 Multi-region load balancing

