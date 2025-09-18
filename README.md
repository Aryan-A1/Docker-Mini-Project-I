# 🚀 Full-Stack App + Docker Compose
## 🧩 Mini Project 1 – Full-Stack App Setup

### ✅ What I Did:
- Created **React frontend** with basic routing and UI
- Created **Node + Express backend** with REST API endpoints
- Configured backend to connect with **PostgreSQL database**
- Set up `.env` file for database credentials
- Verified full flow: React (Frontend) → Express (Backend) → PostgreSQL (DB)
- Tested with sample API calls in browser/Postman

---

## 🚀 Mini Project 2 – Full-Stack App with Docker Compose

This project builds on **Mini Project 1**, where we set up the full-stack app structure (React + Express + PostgreSQL).  
In this stage, we **containerize** the app using **Docker** and run everything together using **Docker Compose**.

---

## 📦 Project Overview
We have three main services running in containers:
- **Frontend:** React app (port `3000`)
- **Backend:** Node + Express API (port `5000`)
- **Database:** PostgreSQL (port `5432`)

All containers communicate via a shared Docker network.

---

## 🛠️ Tech Stack
- **Frontend:** React (Node 14-alpine image)
- **Backend:** Node + Express (Node 14-alpine image)
- **Database:** PostgreSQL 13
- **Containerization:** Docker & Docker Compose


