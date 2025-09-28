# wardway-nginx-template.
Reseller-friendly Nginx + Certbot Docker template — simple, unbranded HTTPS reverse proxy setup for clients and resellers.
# Wardway Nginx Template

A reseller-friendly **Nginx + Certbot Docker template** for deploying secure reverse proxies with automatic HTTPS certificates.

This project is designed for **Wardway resellers and clients**, but it is completely **unbranded** and ready to adapt to any use case.

---

## 🚀 Features
- **Dockerized Nginx** – Lightweight, production-ready reverse proxy.
- **Automatic HTTPS** – Certbot handles SSL certificate generation and renewal.
- **Clean Config** – Minimal `default.conf` with sane defaults.
- **Reseller-Friendly** – No Wardway branding; ready to rebrand or extend.
- **Easy Setup** – Single `docker-compose.yml` spins up everything.

---

## 📂 Project Structure
wardway-nginx-template/
├── docker-compose.yml # Main Docker Compose file
├── Dockerfile # Base image for nginx
├── docs/
│ └── SETUP.md # Setup instructions
└── nginx/
├── certs/ # SSL certificates (managed by Certbot)
├── conf.d/ # Nginx configuration
│ └── default.conf
├── Dockerfile # Nginx container image
└── html/ # Webroot for ACME challenges


---

## 🛠️ Quick Start
1. Clone the repo:
   ```bash
   git clone https://github.com/ronlward/wardway-nginx-template.git
   cd wardway-nginx-template


Edit nginx/conf.d/default.conf and replace:

example.com with your domain name(s).

Run with Docker Compose:

docker-compose up -d --build


Certbot will automatically handle certificates.

🔄 Renewal

Certificates are auto-renewed by the certbot service. Logs can be checked with:

docker logs certbot

📖 Docs

See docs/SETUP.md
 for extended setup and troubleshooting.

⚖️ License

Licensed under the MIT License. Free to use, modify, and redistribute.
