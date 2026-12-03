# Lab 5: Docker & Docker Compose Command Reference

Run these commands inside your project directory (`docker-compose-lab`) after creating `app.py`, `requirements.txt`, `Dockerfile`, and `compose.yaml`.

---

## 1. Build and Test the Standalone Container

Build the Docker image from the `Dockerfile`:
```powershell
docker build -t flask-docker-app .
```

Verify the newly created image:
```powershell
docker images
```

Run the container in detached mode with port mapping (`5000:5000`):
```powershell
docker run -d -p 5000:5000 --name flask-container flask-docker-app
```

Confirm the container is running:
```powershell
docker ps
```

> **Browser Check:** Open `http://localhost:5000` in your browser and confirm `"Welcome to Docker Containerization Lab!"` is displayed.

Stop and remove the standalone container before using Docker Compose:
```powershell
docker stop flask-container
docker rm flask-container
```

---

## 2. Run and Inspect with Docker Compose

Build and start the `web` service in the background:
```powershell
docker compose up -d
```

Check the running Compose service status:
```powershell
docker compose ps
```

View the Flask application logs:
```powershell
docker compose logs
```

> **Browser Check:** Open `http://localhost:5000` again in your browser to verify the Compose service responds.

---

## 3. Clean Up Containers and Images

Stop and remove the Compose-managed container and network:
```powershell
docker compose down
```

Verify no leftover containers remain:
```powershell
docker ps -a
```

Remove the Docker images built during the lab:
```powershell
docker rmi flask-docker-app docker-compose-lab-web
```

Confirm the images have been removed:
```powershell
docker images
```