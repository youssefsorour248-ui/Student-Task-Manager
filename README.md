
# Student Task Manager

A simple web application for managing student tasks, built using HTML, CSS, and JavaScript, and deployed using Docker and Kubernetes.

## Project Description

Student Task Manager allows users to:
- Add new tasks.
- Mark tasks as completed.
- Delete tasks.

## Technologies Used

- HTML
- CSS
- JavaScript
- Docker
- Nginx
- Kubernetes

## Project Structure

```text
Student-Task-Manager/
│
├── app/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── k8s/
│   └── deployment.yaml
│
└── Dockerfile
```

## Docker

### Build Docker Image

```bash
docker build -t student-task-manager:1.0 .
```

### Run Docker Container

```bash
docker run -d --name student-app -p 8080:80 student-task-manager:1.0
```

Open the application:

http://localhost:8080

## Docker Hub

The Docker image is available here:

https://hub.docker.com/r/youssefen/student-task-manager

Pull the image:

```bash
docker pull youssefen/student-task-manager:1.0
```

## Kubernetes Deployment

The Kubernetes configuration is available in:

`k8s/deployment.yaml`

It includes:
- Deployment with 3 replicas.
- A container running the Docker Hub image.
- A ClusterIP Service to expose the application inside the cluster.

### Apply Kubernetes Configuration

```bash
kubectl apply -f k8s/deployment.yaml
```

### Check Deployment

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

### Access the Application

```bash
kubectl port-forward service/student-task-manager-service 8080:80
```

Open:

http://localhost:8080

## Author

Student Task Manager Project
