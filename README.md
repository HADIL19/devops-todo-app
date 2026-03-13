# 🐳 Docker Todo App

A simple **containerized full-stack Todo application** demonstrating how to use Docker to build, run, and manage multi-container applications.

This project shows how developers can package applications and their dependencies using Docker and share them through Docker Hub.

---

# 📦 What is Docker?

Docker is an open platform used to **build, ship, and run applications inside containers**.

A **container** packages:

* the application
* its dependencies
* runtime
* system libraries

This allows the application to run **consistently across different environments**.

### Benefits of Docker

* Environment consistency
* Fast deployment
* Lightweight compared to virtual machines
* Easy scaling
* Simplified DevOps workflows

---

# ☁️ What is Docker Hub?

Docker Hub is a **cloud-based container registry** used to store and distribute Docker images.

It allows developers to:

* Upload images
* Share images publicly or privately
* Pull images to run containers anywhere

Think of Docker Hub like **GitHub, but for Docker images**.

---

# 🏗️ Project Architecture

This project uses **multiple containers** managed with Docker Compose.

Components:

* **Frontend** → React application
* **Backend** → Node.js API
* **Database** → MySQL
* **Admin Tool** → phpMyAdmin

```
Client (React)
      ↓
Backend API (Node.js)
      ↓
Database (MySQL)
```

All services run inside Docker containers.

---

# 🧰 Technologies Used

* Docker
* Docker Compose
* Node.js
* React
* MySQL
* phpMyAdmin

---

# ⚙️ Installation

### 1️⃣ Install Docker

Download and install Docker Desktop.

Verify installation:

```
docker --version
```

---

# 🚀 Running the Application

Start the containers using Docker Compose:

```
docker compose up -d
```

This will start all services.

Check running containers:

```
docker ps
```

Stop the containers:

```
docker compose down
```

---

# 🧪 Building the Docker Images

To build images manually:

```
docker build -t todo-app .
```

---

# 📤 Pushing Images to Docker Hub

### 1️⃣ Login to Docker Hub

```
docker login
```

### 2️⃣ Tag the image

```
docker tag todo-app username/todo-app:latest
```

### 3️⃣ Push the image

```
docker push username/todo-app:latest
```

Your image will now appear in Docker Hub.

---

# 📥 Pulling the Image

Anyone can pull the image using:

```
docker pull username/todo-app
```

Then run it:

```
docker run -p 3000:3000 username/todo-app
```

---

# 📂 Project Structure

```
docker-todo-app
│
├── backend
├── client
├── docker-compose.yml
├── Dockerfile
└── README.md
```

---

# 🐳 Useful Docker Commands

Build image:

```
docker build -t myimage .
```

Run container:

```
docker run -p 3000:3000 myimage
```

List containers:

```
docker ps
```

Stop container:

```
docker stop <container_id>
```

Remove container:

```
docker rm <container_id>
```

---

# 📚 Learning Resources

Docker Documentation
https://docs.docker.com/

Docker Hub
https://hub.docker.com/

---

# 👨‍💻 Author

DevOps learning project demonstrating containerization using Docker and Docker Hub.
