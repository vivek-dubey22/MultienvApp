# MultiEnv Ticket Management System

A full-stack application using Flask for both frontend and backend services, demonstrating environment-specific ticket management with Docker and Docker Compose.

## 1. Project Structure

```text
multienv/
├── docker-compose.yml
├── backend/
│   ├── dev/
│   │   ├── app.py
│   │   ├── requirements.txt
│   │   ├── Dockerfile
│   │   └── .env
│   └── prod/
│       ├── app.py
│       ├── requirements.txt
│       ├── Dockerfile
│       └── .env
└── frontend/
    ├── app.py
    ├── requirements.txt
    ├── nginx.conf
    ├── Dockerfile
    └── .env
```

## 2. Prerequisites

Make sure the following tools are installed and running:

- Docker Desktop
- Docker Compose
- Python (optional, for local development)
- `curl` or a web browser for testing endpoints

## 3. Environment Configuration

Configure separate environment variables for Development and Production environments.

### 3.1 Backend Development Environment (`backend/dev/.env`)

```env
PORT=3001
MONGO_URI=your_dev_mongodb_uri
```

### 3.2 Backend Production Environment (`backend/prod/.env`)

```env
PORT=3002
MONGO_URI=your_prod_mongodb_uri
```

## 4. Python Dependencies

Use the following dependencies in the respective `requirements.txt` files:

```text
flask==2.0.1
flask-cors==3.0.10
python-dotenv==0.19.0
pymongo==3.12.0
requests==2.26.0
```

## 5. Implementation Steps & Verification Screenshots

### Step 1: Create MongoDB Databases and Update `.env` Files

1. Created two separate databases in the MongoDB cluster: `backend-dev` and `backend-prod`.
2. Added the database connection references in `backend/dev/.env` and `backend/prod/.env`.

### Step 2: Create Dockerfiles, Nginx Config, and Frontend Dependencies

1. Created `Dockerfile` files for `backend/dev`, `backend/prod`, and `frontend`.
2. Created `nginx.conf` inside `frontend/` to serve the web UI and route API traffic to the Development (`3001`) and Production (`3002`) backend services.
3. Created `requirements.txt` for the `frontend` service.

### Step 3: Create Docker Compose File, Build, and Run on Port `8080`

1. Created `docker-compose.yml` connecting `frontend`, `backend-dev`, `backend-prod`, and `mongo`, mapping Nginx to host port `8080` (`8080:80`).
2. Built and started the containers:

```bash
docker compose build
docker compose up -d
```

#### 3.1 Landing Page (`http://localhost:8080`)

Displays the environment selector with Development Environment and Production Environment buttons.

<img width="1912" height="622" alt="main app" src="https://github.com/user-attachments/assets/3bd19e91-7d23-4bd1-b9ab-71766700f26a" />



#### 3.2 Development Tickets UI (`http://localhost:8080/dev`)

Displays the DEV Tickets view with Completed Tickets and Pending Tickets sections.

<img width="1916" height="497" alt="devtickets" src="https://github.com/user-attachments/assets/24e25caa-7933-4fa3-b2cc-b08bb80bdf2d" />


#### 3.3 Production Tickets UI (`http://localhost:8080/prod`)

Displays the PROD Tickets view with Completed Tickets and Pending Tickets sections.

<img width="1882" height="425" alt="prod tickets" src="https://github.com/user-attachments/assets/0d69fbfd-b2a5-4320-90bc-2c1a88f60d7f" />


#### 3.4 Development Backend API (`http://localhost:3001/api/tickets`)

Returns the JSON response for the Development environment.

<img width="1919" height="487" alt="apiendpoint2" src="https://github.com/user-attachments/assets/3165b3e3-3a93-40d4-b433-9147daaf04b3" />


#### 3.5 Production Backend API (`http://localhost:3002/api/tickets`)

Returns the JSON response for the Production environment.

<img width="1913" height="740" alt="api tickets" src="https://github.com/user-attachments/assets/bd55bd74-e4e2-4116-b6b4-a701e4c1e019" />

### containers running 
<img width="1639" height="382" alt="containers running" src="https://github.com/user-attachments/assets/cc5f2806-99b5-4e3d-bef3-e46e987c5877" />



## 6. Stop Services

```bash
docker compose down
```
