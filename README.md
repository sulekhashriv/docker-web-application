# Docker Web Application Project

## Project Overview
Created and deployed a simple HTML website inside a Docker container using Nginx.

## Technologies Used
- Docker Desktop
- Docker
- Nginx
- HTML
- Windows 11
- PowerShell

## Project Implementation
1. Installed Docker Desktop on Windows.
2. Verified Docker installation using Docker commands.
3. Created a simple HTML website.
4. Created a Dockerfile using the Nginx Alpine image.
5. Built a Docker image named `my-docker-website`.
6. Created and ran a Docker container.
7. Mapped port 8080 on the host to port 80 in the container.
8. Accessed the website using localhost.

## Docker Commands Used

```bash
docker --version
docker run hello-world
docker build -t my-docker-website .
docker run -d -p 8080:80 --name my-website-container my-docker-website
docker ps
docker images
```

## Project Outcome
Successfully built a Docker image and deployed a working web application inside a Docker container.

## Author
Cloud Support Engineer Portfolio Project