# 🐳 Docker — 5 Minute Revision Sheet (Backend Engineer Edition)

---

# 🎯 What Problem Does Docker Solve?

```text
Developer A
Windows + Java 21 + Kafka 4.3
        │
        │
        ▼
 Works

Developer B
Ubuntu + Java 17 + Kafka 4.2
        │
        ▼
 Doesn't Work ❌

──────────────────────────────────────

Docker

        ▼

Everyone Runs Exactly Same Environment

Java 21
Kafka 4.3
Redis
Postgres
Ubuntu
Spring Boot

──────────────────────────────────────

Result

"It works everywhere."
```

---

# 🧠 Mind Map

```text
                           🐳 Docker
                               │
     ┌───────────────┬──────────┼───────────────┬──────────────┐
     │               │          │               │              │
 Images         Containers   Volumes       Networks      Docker Compose
     │               │          │               │              │
 Blueprint      Running App  Persistent    Communication   Multiple Containers
```

---

# 🚢 Docker Terminology

| Term       | Meaning                | Java Analogy     |
| ---------- | ---------------------- | ---------------- |
| Image      | Blueprint / Template   | Class            |
| Container  | Running Instance       | Object           |
| Dockerfile | Recipe to create Image | Source Code      |
| Volume     | Persistent Storage     | Database Folder  |
| Network    | Communication Bridge   | LAN              |
| Registry   | Image Store            | Maven Central    |
| Docker Hub | Public Registry        | Maven Repository |

---

# 📦 Image vs Container

```text
               Image
        (Read Only Template)

             nginx

                │
      docker run nginx

                ▼

      Container (Running)

         nginx process
```

Java Analogy

```java
class Dog { }

Dog d1 = new Dog();
Dog d2 = new Dog();
```

Docker

```text
Image

↓

Container 1

↓

Container 2

↓

Container 3
```

One Image ➜ Many Containers

---

# 🔄 Docker Lifecycle

```text
docker pull

      │

      ▼

Download Image

      │

      ▼

docker run

      │

      ▼

Create Container

      │

      ▼

Running

      │

      ▼

docker stop

      │

      ▼

Stopped

      │

      ▼

docker start

      │

      ▼

Running Again
```

---

# ⚡ What Happens During `docker run`

```text
docker run nginx

        │

        ▼

Check Image

        │

        ▼

Download If Missing

        │

        ▼

Create NEW Container

        │

        ▼

Start nginx Process

        │

        ▼

Container Running
```

**Important:** Every `docker run` creates a **new** container.

---

# 🖥️ Foreground vs Detached Mode

## Foreground (Default)

```bash
docker run nginx
```

```text
Terminal

↓

Attached

↓

Logs Visible

↓

Ctrl+C Stops Container
```

Use For

✅ Debugging

---

## Detached Mode

```bash
docker run -d nginx
```

```text
Container

↓

Runs in Background

↓

Terminal Free
```

Use For

✅ Databases

✅ Kafka

✅ Redis

✅ Spring Boot

---

# 📂 Image → Container

```text
Docker Image

Postgres:17

        │

docker run

        ▼

Container

postgres-db

        │

docker stop

        ▼

Stopped Container

        │

docker start

        ▼

Running Again
```

---

# 🧱 Docker Architecture

```text
                    Your Laptop

-------------------------------------------------

Docker Engine

      │

 ┌──────────────┐
 │ Container 1  │
 │ Spring Boot  │
 └──────────────┘

 ┌──────────────┐
 │ Container 2  │
 │ Kafka        │
 └──────────────┘

 ┌──────────────┐
 │ Container 3  │
 │ PostgreSQL   │
 └──────────────┘
```

---

# 🌐 Port Mapping

```text
Host PC

localhost:9000

      │

      ▼

Docker

      │

      ▼

Container

8080
```

Command

```bash
docker run -p 9000:8080 myapp
```

Format

```text
HOST_PORT : CONTAINER_PORT
```

Example

| Host  | Container |
| ----- | --------- |
| 8081  | 8080      |
| 19092 | 9092      |
| 3307  | 3306      |

---

# 📁 Volumes

Without Volume

```text
Container

↓

Store Data

↓

Delete Container

↓

Data Lost ❌
```

With Volume

```text
Container

↓

Volume

↓

Delete Container

↓

Data Still Exists ✅
```

---

# 🌍 Network

```text
Spring Boot

      │

      ▼

Kafka

      │

      ▼

PostgreSQL

      │

      ▼

Redis
```

All containers communicate through Docker Network.

---

# 🛠 Docker Build Flow

```text
Source Code

      │

      ▼

Dockerfile

      │

docker build

      ▼

Docker Image

      │

docker run

      ▼

Container
```

---

# 📄 Dockerfile Example

```dockerfile
FROM eclipse-temurin:21-jre

COPY target/app.jar app.jar

ENTRYPOINT ["java","-jar","app.jar"]
```

Meaning

```text
Base Image

↓

Copy Application

↓

Run Application
```

---

# ⚙ Docker Compose

Instead of

```text
docker run postgres

docker run kafka

docker run redis

docker run app
```

Use

```yaml
services:
  postgres:
  kafka:
  redis:
  app:
```

Run Everything

```bash
docker compose up -d
```

---

# 🧩 Company Workflow

```text
Developer

↓

mvn clean install

↓

Test Locally

↓

Git Push

↓

CI/CD

↓

Build JAR

↓

Docker Build

↓

Docker Image

↓

Docker Registry

↓

Kubernetes

↓

Production
```

---

# 📌 Docker Commands Cheat Sheet

## 📥 Images

| Command                 | Function                    |
| ----------------------- | --------------------------- |
| `docker pull nginx`     | Download image              |
| `docker images`         | List images                 |
| `docker rmi nginx`      | Remove image                |
| `docker build -t app .` | Build image from Dockerfile |

---

## 📦 Containers

| Command                      | Function                   |
| ---------------------------- | -------------------------- |
| `docker run nginx`           | Create & run new container |
| `docker run -d nginx`        | Run in background          |
| `docker run -it ubuntu bash` | Interactive shell          |
| `docker ps`                  | Running containers         |
| `docker ps -a`               | All containers             |
| `docker stop <id>`           | Stop container             |
| `docker start <id>`          | Start existing container   |
| `docker restart <id>`        | Restart container          |
| `docker rm <id>`             | Remove container           |
| `docker rm -f <id>`          | Force remove               |

---

## 📋 Logs & Debugging

| Command                            | Function                |
| ---------------------------------- | ----------------------- |
| `docker logs <container>`          | Show logs               |
| `docker logs -f <container>`       | Live logs               |
| `docker exec -it <container> bash` | Open shell in container |
| `docker exec <container> ls`       | Execute command         |
| `docker inspect <container>`       | Full configuration      |
| `docker stats`                     | CPU & Memory usage      |
| `docker top <container>`           | Running processes       |

---

## 🌐 Networking

| Command                         | Function        |
| ------------------------------- | --------------- |
| `docker network ls`             | List networks   |
| `docker network inspect bridge` | Inspect network |

---

## 💾 Volumes

| Command                   | Function      |
| ------------------------- | ------------- |
| `docker volume ls`        | List volumes  |
| `docker volume rm <name>` | Remove volume |

---

## 📁 Copy Files

| Command                              | Function       |
| ------------------------------------ | -------------- |
| `docker cp app.jar container:/tmp`   | PC → Container |
| `docker cp container:/tmp/log.txt .` | Container → PC |

---

## 🧹 Cleanup

| Command                  | Function                              |
| ------------------------ | ------------------------------------- |
| `docker container prune` | Remove stopped containers             |
| `docker image prune`     | Remove unused images                  |
| `docker system prune`    | Remove unused Docker objects          |
| `docker system prune -a` | Remove all unused images & containers |

---

## 🐙 Docker Compose

| Command                     | Function               |
| --------------------------- | ---------------------- |
| `docker compose up`         | Start services         |
| `docker compose up -d`      | Start in background    |
| `docker compose down`       | Stop & remove services |
| `docker compose restart`    | Restart services       |
| `docker compose logs`       | Show logs              |
| `docker compose logs -f`    | Live logs              |
| `docker compose ps`         | List services          |
| `docker compose up --build` | Rebuild & start        |

---

# 🧠 30-Second Interview Revision

```text
Image
    ↓
docker run
    ↓
Container
    ↓
Running Process
    ↓
docker stop
    ↓
Stopped Container
    ↓
docker start
    ↓
Running Again
```

```text
docker run
Creates NEW Container

docker start
Starts EXISTING Container

docker rm
Removes Container

docker rmi
Removes Image
```

```text
Foreground
Logs in Terminal

Detached (-d)
Runs in Background

Interactive (-it)
Open Shell
```

```text
Host Port : Container Port

9000 : 8080
19092 : 9092
3307 : 3306
```

---

# ⭐ Golden Rules to Remember

* 📦 **Image = Blueprint (Class)**
* 🚀 **Container = Running Instance (Object)**
* ▶️ `docker run` **creates a new container every time**
* 🔄 `docker start` **restarts an existing container**
* 🗑️ `docker rm` removes a **container**
* 🗑️ `docker rmi` removes an **image**
* 📡 `-p HOST:CONTAINER` maps ports
* 💤 `-d` runs in the **background**
* 💻 `-it` gives you an **interactive terminal**
* 📝 `docker logs -f` is your first stop for troubleshooting
* 🛠️ `docker exec -it <container> bash` is your primary debugging command inside a running container
* 🐙 `docker compose up -d` is the standard way to start multi-service applications (Kafka, PostgreSQL, Redis, Spring Boot, etc.)

This sheet covers the concepts and commands you'll use most frequently as a backend engineer working with Docker.
