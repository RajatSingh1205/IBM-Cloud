# Dockerizing a Node.js App and Pushing It to Docker Hub

This document covers building a Docker image for a small Express app, running it, pushing it to Docker Hub and pulling it back.

**Docker Hub repository:** [`rajat1205/rajat-singh`](https://hub.docker.com/r/rajat1205/rajat-singh)

## Prerequisites

- Docker Desktop, installed and running
- Node.js and npm
- Git
- A Docker Hub account

## Project files

| File | Purpose |
|---|---|
| `App.js` | Express server that returns `Hello docker` on port 7000 |
| `Dockerfile` | Instructions for building the image |
| `Images/` | Screenshots of the work |

## 1. Clone the repository

```bash
git clone https://github.com/RajatSingh1205/IBM-Cloud.git
cd IBM-Cloud/DOCPRAC
```

If `package.json` is not present, create it and add Express:

```bash
npm init -y
npm install express
```

## 2. The Dockerfile

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 7000
CMD ["node", "App.js"]
```

| Instruction | What it does |
|---|---|
| `FROM` | Starts from a lightweight Node.js 20 image |
| `WORKDIR` | Sets `/app` as the working directory |
| `COPY package*.json ./` | Copies the dependency files first, so Docker can cache the install step |
| `RUN npm install` | Installs dependencies |
| `COPY . .` | Copies the rest of the project |
| `EXPOSE` | Documents that the app listens on port 7000 |
| `CMD` | Starts the app |

## 3. Build the image

```bash
docker build -t rajatimg .
docker images
```

![Local images listed by docker images](Images/Screenshot%202026-12-29%20200556.png)

## 4. Run a container

```bash
docker run -d -p 7000:7000 --name rajat-container rajatimg
docker ps
```

Open <http://localhost:7000>. The page should show `Hello docker`.

To stop the container and start it again later:

```bash
docker stop rajat-container
docker start rajat-container
```

![Starting the container and checking it with docker ps](Images/Screenshot%202026-12-29%20201222.png)

![Container running in Docker Desktop](Images/Screenshot%202026-12-29%20201252.png)

## 5. Tag the image and push it to Docker Hub

```bash
docker login
docker tag rajatimg rajat1205/rajat-singh:latest
docker push rajat1205/rajat-singh:latest
```

The tag follows the format `username/repository:tag`. Tagging does not copy the image, so both names share the same image ID.

![Original and tagged images in Docker Desktop](Images/Screenshot%202026-12-29%20201311.png)

![Pushed image on Docker Hub](Images/Screenshot%202026-12-29%20203832.png)

## 6. Pull the image and run it

On any machine with Docker:

```bash
docker pull rajat1205/rajat-singh:latest
docker run -d -p 7000:7000 --name rajat-from-hub rajat1205/rajat-singh:latest
```

`docker pull` downloads the image, and `docker run` creates a container from it. If `rajat-container` is still running, stop it first to free port 7000:

```bash
docker stop rajat-container
```

## Useful commands

| Command | Purpose |
|---|---|
| `docker ps -a` | List all containers |
| `docker logs rajat-container` | View the app's output |
| `docker rm -f rajat-container` | Remove the container |
| `docker rmi rajatimg` | Remove the local `rajatimg` tag |
