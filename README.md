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

![Multi-Environment Landing Page](image_bsn3n4.png)

#### 3.2 Development Tickets UI (`http://localhost:8080/dev`)

Displays the DEV Tickets view with Completed Tickets and Pending Tickets sections.

![DEV Tickets Page](image_1l4T-a.png)

#### 3.3 Production Tickets UI (`http://localhost:8080/prod`)

Displays the PROD Tickets view with Completed Tickets and Pending Tickets sections.

![PROD Tickets Page](image_Kd8xlP.png)

#### 3.4 Development Backend API (`http://localhost:3001/api/tickets`)

Returns the JSON response for the Development environment.

![DEV Backend API Response](image_y7qabz.png)

#### 3.5 Production Backend API (`http://localhost:3002/api/tickets`)

Returns the JSON response for the Production environment.

![PROD Backend API Response](image_3hTyTT.png)

## 6. Stop Services

```bash
docker compose down
```
