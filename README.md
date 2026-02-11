# Docker Sample: Dockerizing a Node.js Application

## Overview

This repository demonstrates how to **dockerize a Node.js application** using Docker.

The process includes cloning a GitHub repository, creating a Dockerfile, building a Docker image, and running the application inside a Docker container.

## Objective

Containerize a Node.js application so it can run **consistently across different environments**.

## Environment & Tools Used

- Ubuntu VM (via VS Code Remote SSH)
- Docker
- Node.js
- Git & GitHub

---

## Project Setup

### Step 1: Open Ubuntu VM in VS Code

1. Open **VS Code**.
2. Connect to the Ubuntu VM using **Remote SSH**.

### Step 2: Clone the Git Repository

```bash
gitclone https://github.com/jagadeeshkanna97/docker_sample/
```

### Step 3: Navigate to the Project Folder

```bash
cd docker_sample
```

---

## Dockerfile Creation

Create a file named `Dockerfile` (no extension) inside the project directory and add the following content:

```docker
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

### Dockerfile Explanation

- **`FROM node:18-alpine`**
    - Uses **Node.js version 18** as the base image.
    - `alpine` is a lightweight Linux distribution.
    - Includes Node.js, npm, and a minimal OS.
- **`WORKDIR /app`**
    - Creates `/app` inside the container and sets it as the working directory.
- **`COPY package*.json ./`**
    - Copies `package.json` and `package-lock.json` into the container.
    - Done separately to **leverage Docker layer caching**.
- **`RUN npm install`**
    - Installs all dependencies listed in `package.json`.
    - Creates `node_modules` inside `/app`.
- **`COPY . .`**
    - Copies the entire project source code (`app.js`, etc.) into `/app`.
- **`EXPOSE 3000`**
    - Declares that the application runs on port 3000.
    - **Note:** This does not expose the port to the host; mapping is done at runtime.
- **`CMD ["npm", "start"]`**
    - Executes when the container starts.
    - Runs `npm start` (internally runs `node app.js`).

---

### Why Copy `package.json` Separately?

Docker builds images in **layers**:

1. Base image (Node.js)
2. Copy `package.json`
3. Run `npm install`
4. Copy application source code

**Benefit:** If only `app.js` changes, Docker **reuses cached dependency layers**, speeding up builds.

---

## Build Docker Image

```bash
docker build -t docker-node-app .
```

**Build Process:**

1. Docker reads the `Dockerfile`.
2. Downloads Node.js Alpine base image.
3. Copies `package.json`.
4. Installs dependencies.
5. Copies application code.
6. Creates the final Docker image.

---

## Run Docker Container

```bash
docker run -p 3000:3000 docker-node-app
```

**Explanation:**

- `p 3000:3000` maps **host port 3000** to **container port 3000**.
- `docker-node-app` is the Docker image name.

**Runtime Flow:**

1. Container is created from the image.
2. `npm start` is executed.
3. Node.js app runs inside the container.
4. Port 3000 is accessible from the host system.

---

## Test the Application

- **Local system:** [http://localhost:3000](http://localhost:3000/)
- **VM environment:** `http://<VM-IP>:3000`

**Expected Output:**

```bash
Hello from Docker!
```

---

## Application Flow

```
Project Files
     ↓
DockerImage Build
     ↓
DockerContainer Runs
     ↓
Application Available on Port3000
```

---

## Directory Structure

**Before Docker Build (Host Machine):**

```
/home/username/docker_sample
```

**After Docker Build (Inside Container):**

```
/app
├── node_modules
├── package.json
├── app.js
```

---

## Conclusion

In this project, a Node.js application was successfully **dockerized using Docker**.

By creating a Dockerfile, building a Docker image, and running a container, the application becomes:

- **Portable**
- **Consistent**
- **Easy to deploy** across different environments