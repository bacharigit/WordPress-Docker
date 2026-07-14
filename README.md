# WordPress Docker

A Dockerized WordPress environment built with a custom Ubuntu-based image running Apache and PHP, orchestrated with Docker Compose alongside a MariaDB database.

This project provides a simple, reproducible, and containerized WordPress deployment where the application and database run in separate containers following Docker best practices.

---

## Features

- Ubuntu 24.04 based custom WordPress image
- Apache HTTP Server
- PHP with required WordPress extensions
- Latest WordPress installation
- MariaDB 11 database
- Automatic WordPress configuration using environment variables
- Docker Compose orchestration
- Persistent database storage using Docker Volumes

---

## Project Structure

```text
wordpress-docker/
│
├── README.md
├── LICENSE
├── .gitignore
├── docker-compose.yml
│
└── wordpress/
    ├── Dockerfile
    ├── entrypoint.sh
    └── .dockerignore
```

---

## Architecture

```text
                 Browser
                     │
                     ▼
          http://localhost:8000
                     │
                     ▼
      +-------------------------+
      |      WordPress          |
      |-------------------------|
      | Ubuntu 24.04            |
      | Apache HTTP Server      |
      | PHP                     |
      | WordPress               |
      +-------------------------+
                     │
             Docker Network
                     │
                     ▼
      +-------------------------+
      |        MariaDB          |
      |-------------------------|
      | Database Server         |
      +-------------------------+
                     │
                     ▼
              Docker Volume
          (Persistent Storage)
```

---

## Prerequisites

Before running this project, ensure the following software is installed:

- Docker Engine
- Docker Compose

---

## Getting Started

Clone the repository:

```bash
git clone https://github.com/bacharigit/wordpress-docker.git
cd wordpress-docker
```

Build and start the containers:

```bash
docker compose up --build
```

Open your browser:

```
http://localhost:8000
```

The WordPress installation page will appear automatically.

---

## Default Database Configuration

| Variable | Value |
|----------|-------|
| Database | weblog |
| Username | webloguser |
| Password | mypassword |
| Host | mariadb |

---

## Stop the Application

```bash
docker compose down
```

---

## Remove Containers and Database Data

```bash
docker compose down -v
```

> **Warning:** This command permanently removes the MariaDB volume and all stored WordPress data.

---

## Docker Image

The custom WordPress image is available on Docker Hub.

```bash
docker pull bacharidocker/mywordpress:latest
```

---

## Technologies Used

- Docker
- Docker Compose
- Ubuntu 24.04
- Apache HTTP Server
- PHP
- WordPress
- MariaDB 11

---

## Future Improvements

- HTTPS support with Nginx Reverse Proxy
- Automatic SSL certificates using Let's Encrypt
- Health checks
- CI/CD using GitHub Actions
- Kubernetes deployment
- Image optimization and security hardening

---

## License

This project is licensed under the MIT License.

---

## Author

**Hossein Bachari**
