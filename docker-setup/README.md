# 🐳 Docker Desktop Setup Guide (Windows 10/11 with WSL2)

A complete step-by-step guide to install and configure **Docker Desktop** on Windows using the WSL2 backend.

> ⚠️ **Prerequisite:** Complete the [Ubuntu WSL2 Setup Guide](../ubuntu-wsl2-setup/README.md) before following this guide. Docker Desktop requires WSL2 to be installed and working.

---

## 📋 Table of Contents

- [What is Docker?](#-what-is-docker)
- [System Requirements](#-system-requirements)
- [Step 1 — Download Docker Desktop](#step-1--download-docker-desktop)
- [Step 2 — Install Docker Desktop](#step-2--install-docker-desktop)
- [Step 3 — Restart Your Computer](#step-3--restart-your-computer)
- [Step 4 — First Time Docker Setup](#step-4--first-time-docker-setup)
- [Step 5 — Configure WSL2 Integration](#step-5--configure-wsl2-integration)
- [Step 6 — Move Docker Data to D: Drive](#step-6--move-docker-data-to-d-drive)
- [Step 7 — Verify Docker Installation](#step-7--verify-docker-installation)
- [Essential Docker Commands](#-essential-docker-commands)
- [Author](#-author)

---

## 🤔 What is Docker?

Docker is a tool that lets you run applications inside **containers** — isolated environments that have everything the app needs (code, runtime, libraries) bundled together.

Think of it like this:

| Concept | Real World Analogy |
|---------|-------------------|
| **Image** | A recipe / blueprint (e.g., `php:8.2`, `mysql:8.0`) |
| **Container** | A running instance made from that recipe |
| **Volume** | External hard drive — data persists even after container stops |
| **docker-compose** | A script that starts multiple containers together |

### Why use Docker as a Developer?

- No need to install PHP, MySQL, Nginx directly on your machine
- Every project can have its own isolated environment
- Works the same on every developer's machine — no "works on my machine" issues
- Easy to start, stop, and delete environments

---

## ✅ System Requirements

| Requirement | Minimum |
|-------------|---------|
| OS | Windows 10 version 21H2 (Build 19044) or higher |
| Processor | 64-bit with Virtualization enabled in BIOS |
| RAM | 4 GB minimum (8 GB recommended) |
| Disk Space | 6 GB free for Docker + more for images |
| WSL2 | Must be installed and working (see prerequisite above) |

---

## Step 1 — Download Docker Desktop

1. Go to the official Docker website:
   ```
   https://docs.docker.com/desktop/setup/install/windows-install/
   ```

2. Click on **"Docker Desktop for Windows - x86_64"**

3. The installer file will be downloaded (approximately 600 MB):
   ```
   Docker Desktop Installer.exe
   ```

> 💡 Always download from the official Docker website to get the latest stable version.

---

## Step 2 — Install Docker Desktop

1. Double-click on `Docker Desktop Installer.exe` to run it

2. The installer will show a configuration screen with the following options:

   ```
   ✅ Use WSL 2 instead of Hyper-V (recommended)
   ✅ Add shortcut to desktop
   ☐ Allow Windows Containers (leave this UNCHECKED)
   ```

   > ⚠️ Make sure **"Allow Windows Containers"** is **unchecked**. You only need Linux containers for Laravel/PHP development.

3. Click **OK** / **Install**

4. Wait for the installation to complete (approximately 2–5 minutes)

5. When you see **"Installation succeeded"**, click **Close and restart**

---

## Step 3 — Restart Your Computer

Your computer will restart automatically after clicking "Close and restart".

This restart is required to complete the Docker Desktop installation and apply WSL2 integration settings.

---

## Step 4 — First Time Docker Setup

After restarting, Docker Desktop will open automatically (or open it from the desktop shortcut).

### 4.1 — Accept the Terms

Docker Desktop will show a **Terms and Conditions** screen.

Read and click **Accept** to continue.

### 4.2 — Skip Login (Optional)

Docker Desktop will show a login/signup screen.

Click **"Continue without signing in"** — you do not need a Docker account to use Docker locally.

> 💡 You only need a Docker account if you want to push images to Docker Hub (public registry). For local development, no account is needed.

### 4.3 — Skip the Survey

Docker may show a short survey asking about your use case.

Click **Skip** to close it and go to the main Docker Desktop dashboard.

---

## Step 5 — Configure WSL2 Integration

This step ensures Docker can be used from inside your Ubuntu terminal.

1. Open Docker Desktop
2. Click the **Settings** icon (gear icon ⚙️) at the top right
3. Go to **Resources** → **WSL Integration**
4. You will see your installed WSL distros listed
5. Toggle **ON** for **Ubuntu**
6. Click **Apply & Restart**

After this, you can run Docker commands directly from your Ubuntu terminal.

---

## Step 6 — Move Docker Data to D: Drive

By default, Docker stores all images and container data on the **C: drive**, which can quickly fill up. It is recommended to move it to D: drive.

1. Open Docker Desktop
2. Go to **Settings** → **Resources** → **Advanced**
3. Find **"Disk image location"**
4. Change the path from:
   ```
   C:\Users\YourUsername\AppData\Local\Docker\wsl\disk
   ```
   To:
   ```
   D:\Docker\wsl\disk
   ```
5. Click **Apply & Restart**

> 💡 This is especially important if your C: drive has limited free space (less than 40 GB).

---

## Step 7 — Verify Docker Installation

### 7.1 — Check Docker Version

Open **PowerShell** or your **Ubuntu terminal** and run:

```bash
docker --version
```

Expected output:
```
Docker version 29.x.x, build xxxxxxx
```

### 7.2 — Run the Hello World Container

```bash
docker run hello-world
```

Expected output:
```
Hello from Docker!
This message shows that your installation appears to be working correctly.
...
```

If you see this message, Docker is fully installed and working. ✅

### 7.3 — Check Docker from Ubuntu Terminal

Open your Ubuntu terminal and run:

```bash
docker ps
```

Expected output:
```
CONTAINER ID   IMAGE   COMMAND   CREATED   STATUS   PORTS   NAMES
```

An empty list (no error) means Docker is accessible from inside Ubuntu. ✅

---

## 🐳 Essential Docker Commands

### Image Commands

```bash
# List all downloaded images
docker images

# Download an image from Docker Hub
docker pull mysql:8.0

# Remove an image
docker rmi image-name

# Search for an image
docker search php

# Build image from Dockerfile
docker build -t my-app-name .
```

### Container Commands

```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Run a container
docker run image-name

# Run container in background (detached mode)
docker run -d image-name

# Run container with a custom name
docker run --name my-container image-name

# Run container with port mapping (host-port:container-port)
docker run -p 8080:80 nginx

# Open terminal inside a running container
docker exec -it container-name bash

# View container logs
docker logs container-name

# View live logs
docker logs -f container-name

# Stop a running container
docker stop container-name

# Start a stopped container
docker start container-name

# Restart a container
docker restart container-name

# Remove a container
docker rm container-name

# Force remove a running container
docker rm -f container-name

# View container details
docker inspect container-name

# Live resource usage stats
docker stats
```

### Docker Compose Commands

```bash
# Start all services defined in docker-compose.yml
docker compose up

# Start in background
docker compose up -d

# Stop all services
docker compose down

# View running compose services
docker compose ps

# View logs of all services
docker compose logs

# Follow live logs of a specific service
docker compose logs -f service-name

# Run a command inside a service container
docker compose exec service-name bash

# Rebuild images
docker compose build

# Restart all services
docker compose restart
```

### Cleanup Commands

```bash
# Check Docker disk usage
docker system df

# Remove all unused containers, networks, images
docker system prune

# Remove all unused images as well
docker system prune -a

# Remove stopped containers only
docker container prune

# Remove unused images only
docker image prune -a

# Remove unused volumes only
docker volume prune
```

---

## 📄 Sample docker-compose.yml (PHP + MySQL + phpMyAdmin)

Create a file named `docker-compose.yml` in your project root:

```yaml
version: '3.8'

services:
  app:
    image: php:8.2-fpm
    container_name: php_app
    volumes:
      - .:/var/www/html
    networks:
      - app-network

  db:
    image: mysql:8.0
    container_name: mysql_db
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: myapp_db
      MYSQL_USER: myapp_user
      MYSQL_PASSWORD: myapp_password
    volumes:
      - db_data:/var/lib/mysql
    ports:
      - "3306:3306"
    networks:
      - app-network

  phpmyadmin:
    image: phpmyadmin
    container_name: phpmyadmin
    ports:
      - "8080:80"
    environment:
      PMA_HOST: db
      PMA_USER: root
      PMA_PASSWORD: root
    networks:
      - app-network

volumes:
  db_data:

networks:
  app-network:
    driver: bridge
```

Then run:

```bash
docker compose up -d
```

- **PHP app** → available at `http://localhost`
- **phpMyAdmin** → available at `http://localhost:8080`
- **MySQL** → port `3306`

---

## 👤 Author

**Taufik Khatik**
- 🌐 Portfolio: [taufikkhatik.netlify.app](https://taufikkhatik.netlify.app)
- 🐙 GitHub: [github.com/taufik-khatik](https://github.com/taufik-khatik)

---

> ✅ Docker is now fully set up and ready to use. You can now run any containerized application, use Laravel Sail, or set up custom development environments using `docker-compose.yml`.
