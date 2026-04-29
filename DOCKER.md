# ClaraVerse Docker Guide

ClaraVerse can be run using Docker Compose for both development and production environments. This guide covers all the necessary commands and configurations.

## Prerequisites

- Docker Engine (v20.10.0+)
- Docker Compose (v2.0.0+)

## Quick Start with Docker Compose

1. **Clone the repository** (if you haven't already):
   ```bash
   git clone https://github.com/yourusername/ClaraVerse.git
   cd ClaraVerse
   ```

2. **Start the application**:
   ```bash
   docker-compose up --build
   ```
   This will:
   - Build both frontend and backend containers
   - Start all services
   - Mount volumes for development
   - Enable hot-reloading for both frontend and backend

3. **Access the application**:
   - Frontend: http://localhost:8070
   - Backend API: http://localhost:5001

## Development Workflow

### Start services in detached mode
```bash
docker-compose up -d
```

### View logs
View all services:
```bash
docker-compose logs -f
```

View specific service:
```bash
docker-compose logs -f frontend
docker-compose logs -f backend
```

### Stop services
```bash
docker-compose down
```

### Rebuild and restart services
```bash
docker-compose up -d --build
```

## Environment Variables

### Frontend
- `API_URL`: URL of the backend API (default: `http://backend:5001`)

### Backend
- `HOST`: Host to bind the server to (default: `0.0.0.0`)
- `PORT`: Port to run the backend server on (default: `5001`)
- `PYTHONUNBUFFERED`: Set to `1` for better logging

## Ports
- Frontend: 8070 (mapped to container port 80)
- Backend API: 5001 (exposed on container port 5001)

## Volumes
- Backend data: `./py_backend/data` is mounted to `/app/data` in the backend container

## Troubleshooting

### Port conflicts
If you encounter port conflicts, you can modify the port mappings in `docker-compose.yml`.

### Rebuilding containers
If you make changes to `Dockerfile` or `requirements.txt`, rebuild with:
```bash
docker-compose build --no-cache
```

### Cleaning up
To remove all containers, networks, and volumes:
```bash
docker-compose down -v --rmi all --remove-orphans
```
