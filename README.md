# 📌 Scalable REST API Backend

A production-ready Node.js + Express + MongoDB backend system built with scalability, security, and deployment in mind.  
This project demonstrates backend engineering concepts including authentication, REST APIs, containerization using Docker, and cloud deployment.

---

# 🚀 Features

- 🔐 User Authentication (Register/Login with JWT)
- 🧾 Secure Password Hashing (bcrypt)
- 🏋️ Gym Management APIs
- 📍 Check-in / Check-out System
- 📊 Scalable REST API architecture
- 🐳 Dockerized backend for portability
- ☁️ Cloud deployment ready (Render / AWS / Railway)
- ⚙️ Environment-based configuration
- 🧱 Clean modular folder structure

---

# 🏗️ Tech Stack

| Layer | Technology |
|------|--------|
| Runtime | Node.js |
| Framework | Express.js |
| Database | MongoDB + Mongoose |
| Auth | JWT (JSON Web Token) |
| Security | bcrypt |
| Language | TypeScript / JavaScript |
| Containerization | Docker + Docker Compose |
| Deployment | Render / AWS EC2 / Railway |

---

# 📁 Project Structure

```
backend-project/
│
├── src/
│   ├── config/          # DB & environment config
│   ├── controllers/     # Request handlers
│   ├── services/        # Business logic
│   ├── routes/          # API routes
│   ├── middleware/      # Auth middleware
│   ├── models/          # Mongoose schemas
│   ├── utils/           # Helper functions
│   └── app.ts           # App entry point
│
├── dist/                # Compiled output (after build)
├── docker-compose.yml
├── Dockerfile
├── .env
├── package.json
└── README.md
```

---

# ⚙️ Installation & Setup

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

---

## 2️⃣ Install Dependencies

```bash
npm install
```

---

## 3️⃣ Setup Environment Variables

Create a `.env` file in root directory:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/gym-tracker
JWT_SECRET=your_super_secret_key
NODE_ENV=development
```

---

## 4️⃣ Run the Application

### Development Mode

```bash
npm run dev
```

### Production Mode

```bash
npm run build
npm start
```

---

# 🐳 Docker Setup

## 📦 Build Docker Image

```bash
docker build -t gym-backend .
```

---

## ▶️ Run Container

```bash
docker run -p 5000:5000 gym-backend
```

---

## 🧩 Docker Compose (Recommended)

```yaml
version: "3.8"

services:
  backend:
    build: .
    container_name: gym-backend
    ports:
      - "5000:5000"
    env_file:
      - .env
    depends_on:
      - mongo

  mongo:
    image: mongo
    container_name: mongo-db
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db

volumes:
  mongo-data:
```

---

## ▶️ Run with Docker Compose

```bash
docker-compose up --build
```

---

# 🔐 Authentication Flow

- User registers → password hashed using bcrypt  
- Login verifies credentials  
- JWT token generated  
- Token used for protected routes  
- Middleware validates token  

---

# 📡 API Endpoints

## 🔑 Auth Routes

| Method | Endpoint | Description |
|------|--------|-------------|
| POST | /api/auth/register | Register new user |
| POST | /api/auth/login | Login user |

---

## 🏋️ Gym Routes

| Method | Endpoint | Description |
|------|--------|-------------|
| GET | /api/gyms | Get all gyms |
| POST | /api/gyms | Create gym |
| GET | /api/gyms/:id | Get gym by ID |

---

## 📍 Check-in System

| Method | Endpoint | Description |
|------|--------|-------------|
| POST | /api/checkin | Check-in user |
| POST | /api/checkout | Check-out user |

---

# ☁️ Deployment Guide

## 🔵 Render Deployment

- Push code to GitHub  
- Go to Render dashboard  
- Create Web Service  
- Add environment variables  

**Build Command:**
```bash
npm install && npm run build
```

**Start Command:**
```bash
npm start
```

---

## 🟡 AWS EC2 Deployment

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
```

Clone repo:

```bash
git clone https://github.com/your-username/repo.git
cd repo
```

Run:

```bash
docker-compose up --build -d
```

---

# 🔐 Environment Variables Reference

| Variable | Description |
|--------|-------------|
| PORT | Server port |
| MONGO_URI | MongoDB connection string |
| JWT_SECRET | Secret key for authentication |
| NODE_ENV | Environment mode |

---

# 🧠 Key Concepts Used

- REST API Design Principles  
- MVC Architecture  
- Authentication & Authorization  
- Middleware Pattern  
- Database Modeling (MongoDB)  
- Containerization (Docker)  
- Deployment pipelines  

---

# 📈 Future Improvements

- Swagger API Documentation  
- Rate Limiting & Security Hardening  
- Redis caching layer  
- Role-based access control (RBAC)  
- CI/CD with GitHub Actions  
- Logging system (Winston / Morgan)  

---

# 👨‍💻 Author

**Product Pursuit**  
Backend Developer Intern Project  

---

# ⭐ Final Note

This project demonstrates:
- Real-world backend architecture  
- Production deployment skills  
- Docker knowledge  
- API design expertise  
```

---
