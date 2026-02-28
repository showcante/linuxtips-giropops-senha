# Giropops Senhas 🛡️

This repository contains the **Giropops-Senhas** project, developed as part of the **PICK (Programa Intensivo em Containers e Kubernetes)** training by **LINUXtips**.

The project is a web application designed to generate random, secure passwords. It focuses on the fundamental integration between a Python backend and a Redis database for persistence and global counting.

## 🚀 Features

- **Password Generation:** Instantly generate secure, random strings.
- **Global Counter:** Uses **Redis** to store and persist the total number of passwords generated across all sessions.
- **Clean Interface:** A simple, user-friendly UI built with Flask templates.

## 🛠️ Technologies

* **Language:** Python 3.x
* **Web Framework:** Flask
* **Database:** Redis (for session/counter persistence)

## 📂 File Structure

```text
.
├── app.py            # Main application logic and routes
├── requirements.txt  # Python dependencies (Flask, Redis, etc.)
├── static/           # Static assets (CSS and JavaScript)
└── templates/        # HTML templates for the User Interface
```

---

## ⚙️ How to Run the Project

Follow these steps to set up and run the application on your local machine.

### 1. Prerequisites
Ensure you have the following installed:
* **Python 3.10+**
* **Redis Server** (Running locally or via Docker)

### 2. Clone the Repository
```bash
git clone [https://github.com/showcante/linuxtips-giropops-senha.git](https://github.com/showcante/linuxtips-giropops-senha.git)
cd linuxtips-giropops-senha
```

### 3. Set Up a Virtual Environment (Recommended)
This keeps your global Python installation clean.
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate
```

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

### 5. Start Redis
The easiest way to run Redis without installing it directly is using Docker:
```bash
docker run -d --name redis-giropops -p 6379:6379 redis:latest
```

### 6. Run the Application
```bash
python app.py
```
Once the server starts, open your browser and go to: **http://localhost:5000**

---

## 👨‍💻 Author
**Dennis Cavalcante**
- [GitHub](https://github.com/showcante)

---
*PICK Student - LINUXtips*
