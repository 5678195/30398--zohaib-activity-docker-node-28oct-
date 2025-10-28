# Dockerized Node.js Web Application

This project demonstrates how to dockerize a Node.js + PostgreSQL app using Docker and Docker Compose.

Perfect 👍 here’s a **simpler, cleaner version** of your **README.md (Project Report)** — short, easy to understand, and ready to paste into GitHub or Word:

---

## 🧩 Activity – Docker Containerization (Node.js App)

**Name:** Zohaib Abbasi
**SAP ID:** 30398
**Date:** 28 October 2025

---

### 📘 Project Overview

In this activity, a simple **Node.js application** was created and then **containerized using Docker**.
The main goal was to learn how to run applications inside containers for easy deployment.

---

### ⚙️ Tools & Technologies

* Node.js
* Express.js
* Docker

---

### 🧱 Steps Done

1. Created a simple Node.js app using Express.
2. Wrote a **Dockerfile** to define the container setup.
3. Built the Docker image using:

   ```
   docker build -t node-docker-app .
   ```
4. Ran the container with:

   ```
   docker run -p 3000:3000 node-docker-app
   ```
5. Opened **[http://localhost:3000](http://localhost:3000)** to check the running app.
6. Uploaded the full project on GitHub.

---

### 🧾 Dockerfile Example

```Dockerfile
FROM node:18
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

---

### 🧠 Key Learning

* How Docker containers work.
* How to build and run Docker images.
* How to deploy Node.js apps using Docker.

---

### ✅ Conclusion

The Node.js app was successfully containerized and executed in Docker.
This activity helped in understanding **containerization**, **port mapping**, and **Docker commands**.

---

