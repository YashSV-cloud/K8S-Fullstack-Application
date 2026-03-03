# K8S Fullstack Application
## Multi-Container Pod Deployment using Kubernetes

---

## Project Overview

This project demonstrates deployment of a full-stack web application using Kubernetes Multi-Container Pod architecture.

The application consists of:

- frontend
- backend
- k8s configuration

Both frontend and backend containers run inside the same Kubernetes Pod. Since containers in the same Pod share the same network namespace, they communicate using `localhost`.

---

## Project Structure

k8s-fullstack/
 frontend/
 backend/
 k8s/


---

## Frontend

The frontend is built using React and served using Nginx.

Responsibilities:
- Display user interface
- Send API requests to backend
- Use relative path for API calls:

fetch("/api/message")

Nginx is configured as a reverse proxy to forward `/api` requests to the backend container:

location /api/ {
    proxy_pass http://localhost:5000;
}

This ensures communication between frontend and backend inside the same Pod.

---

## Backend

The backend is built using Node.js and Express.

API Endpoint:

GET /api/message

Sample Response:

{
  "message": "Hello from Backend"
}

The backend runs on port 5000 inside the container.

---

## Docker Implementation

Two Docker images are created:

1. Frontend image
2. Backend image

Steps followed:

- Build frontend image
- Build backend image
- Push both images to DockerHub
- Update the image names in the Kubernetes YAML file

Example inside pod.yaml:

image: <dockerhub-username>/frontend:latest
image: <dockerhub-username>/backend:latest

---

## Kubernetes Deployment

The application is deployed using:

- One multi-container Pod
- One Service (NodePort)
- Port forwarding for local access

Pod Architecture:

Pod
 frontend container (Port 80)
 backend container (Port 5000)

Since both containers are inside the same Pod:
- They share the same IP address
- They share the same network namespace
- They can communicate using localhost

---

## Service Exposure

The frontend is exposed using a Kubernetes Service.

To access the application:

kubectl port-forward service/<service-name> 8080:80

Then open:

http://localhost:8080

---

## Request Flow

Browser
   ↓
Kubernetes Service
   ↓
Frontend (Nginx)
   ↓
Proxy to localhost:5000
   ↓
Backend (Express)
   ↓
JSON Response

---

## Learning Outcomes

This class project demonstrates:

- Containerization using Docker
- Creating multiple images
- Multi-container Pod architecture
- Reverse proxy configuration
- Internal container communication
- Kubernetes Service exposure
- Port forwarding
- Debugging networking issues in Kubernetes

---

## Conclusion

This project successfully implements a full-stack application deployed using Kubernetes multi-container Pod architecture.

It demonstrates practical understanding of Docker image creation, Kubernetes Pod networking, reverse proxy routing, and full deployment workflow as part of an academic class project.