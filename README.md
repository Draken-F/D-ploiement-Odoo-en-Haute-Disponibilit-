# 🐳 High-Availability Odoo Deployment

> Production-grade Odoo ERP deployment with Docker — load balancing, auto-restart & monitoring.

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Odoo](https://img.shields.io/badge/Odoo-875A7B?style=flat&logo=odoo&logoColor=white)

---

## 📋 Overview

A containerized **high-availability infrastructure** for deploying Odoo ERP at scale. Uses Docker with health checks, restart policies, and persistent volumes to ensure zero-downtime in production environments.

## ✨ Features

- 🔄 Auto-restart on failure (Docker restart policies)
- 💾 Persistent data volumes (database & filestore)
- 🩺 Health checks for Odoo & PostgreSQL containers
- 🌐 Reverse proxy configuration (Nginx)
- 📋 PostgreSQL as the database backend

## 🚀 Getting Started

```bash
git clone https://github.com/FDD-io/D-ploiement-Odoo-en-Haute-Disponibilit-.git
cd D-ploiement-Odoo-en-Haute-Disponibilit-
docker-compose up -d
```

Access Odoo at `http://localhost:8069`

## 🛠️ Stack

| Component | Technology |
|-----------|-----------|
| ERP | Odoo 16 / 17 |
| Database | PostgreSQL 15 |
| Container | Docker + Docker Compose |
| Proxy | Nginx |
| OS | Ubuntu Server |

---

## 👨‍💻 Author

**Joslath ODJAGA** · DevOps & Full-Stack Developer · Yaoundé, Cameroon  
[![GitHub](https://img.shields.io/badge/GitHub-FDD--io-black?style=flat&logo=github)](https://github.com/FDD-io)
