# Docker Learning Notes --- Lessons 1--6

**Environment:** Windows, VS Code, PowerShell, Docker Desktop\
**Progress:** Lessons 1--5 completed. Lesson 6 (Docker networking)
introduced; practice exercise is the next step.

------------------------------------------------------------------------

## Table of Contents

1.  [What Is Docker?](#1-what-is-docker)
2.  [Core Docker Concepts](#2-core-docker-concepts)
3.  [Docker Architecture](#3-docker-architecture)
4.  [Essential Docker Commands](#4-essential-docker-commands)
5.  [Docker Container Lifecycle](#5-docker-container-lifecycle)
6.  [Building a Custom Image with a
    Dockerfile](#6-building-a-custom-image-with-a-dockerfile)
7.  [Docker Compose with Node.js and
    MongoDB](#7-docker-compose-with-nodejs-and-mongodb)
8.  [Docker Networking](#8-docker-networking)
9.  [Volumes and Data Persistence](#9-volumes-and-data-persistence)
10. [Environment Variables and
    Secrets](#10-environment-variables-and-secrets)
11. [Troubleshooting Guide](#11-troubleshooting-guide)
12. [Practice Progress and Next
    Steps](#12-practice-progress-and-next-steps)
13. [Quick Command Cheat Sheet](#13-quick-command-cheat-sheet)

------------------------------------------------------------------------

## 1. What Is Docker?

Docker is a platform for packaging and running applications in
containers.

It helps an application run consistently across different environments
by packaging the application code and its required dependencies.

### Why use Docker?

Without Docker, an application may work on one computer but fail on
another because of differences in runtime versions, dependencies,
configuration, or operating systems.

Docker helps by allowing developers to define a repeatable environment.

### Example

A Node.js backend might require: - A compatible Node.js runtime -
Express and other npm packages - Application source code - Environment
configuration - Access to MongoDB

A Docker image can package the application and its runtime dependencies
so it can be run in a consistent way.

**Important:** Docker does not automatically make an application secure
or production-ready. Configuration, secrets, permissions, networking,
and monitoring still matter.

------------------------------------------------------------------------

## 2. Core Docker Concepts

### 2.1 Image

A Docker image is a packaged, read-only template used to create
containers.

Examples: - `nginx` - `node:22-alpine` - `mongo:7` - A custom image such
as `docker-node-demo`

### 2.2 Container

A container is a running or stopped instance of an image. It has its own
isolated process and filesystem view.

One image can be used to create multiple containers.

### 2.3 Dockerfile

A Dockerfile is a text file containing instructions used to build an
image.

For example, it can specify the base image, working directory,
dependencies, files, and startup command.

### 2.4 Registry

A registry stores and distributes images. Docker Hub is a commonly used
public registry.

For example, when you run `docker pull nginx`, Docker downloads the
image from a registry if it is not already available locally.

### 2.5 Docker Compose

Docker Compose lets you define and manage a multi-service application in
a YAML file, commonly named `compose.yaml`.

For example, one Compose project can run: - A Node.js API - MongoDB -
Redis

### 2.6 Volume

A volume stores data outside a container's writable layer. Named volumes
are commonly used for persistent database data.

### 2.7 Network

A Docker network allows containers to communicate. Compose normally
creates a project network and makes service names resolvable within it.

### Remember the difference

  -----------------------------------------------------------------------
  Concept                             Simple explanation
  ----------------------------------- -----------------------------------
  Dockerfile                          Instructions for building an image

  Image                               Packaged template

  Container                           Instance of an image

  Registry                            Place to store and download images

  Compose                             Configuration and lifecycle
                                      management for multiple services

  Volume                              Persistent storage

  Network                             Communication between containers
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 3. Docker Architecture

### Docker Client / CLI

The Docker CLI is the command-line interface used to send commands, such
as:

``` powershell
docker run nginx
```

The client sends requests to the Docker daemon.

### Docker Daemon

The daemon (`dockerd`) manages Docker resources, including images,
containers, networks, and volumes.

### Docker Engine

Docker Engine is the technology that provides the Docker API and runtime
functionality. The client communicates with the engine through its API.

### Registry

A registry stores images that Docker can download or upload.

### Typical workflow

1.  You type a command in the Docker CLI.
2.  The CLI sends the request to Docker Engine.
3.  The daemon performs the requested operation.
4.  If an image is missing locally, Docker may pull it from a registry.
5.  Docker creates or starts the container.

**Common quiz point:** The Docker **client** sends your command; the
**daemon** manages the Docker resources; a **registry** stores images.

------------------------------------------------------------------------

## 4. Essential Docker Commands

Run these commands in the VS Code integrated PowerShell terminal.

### 4.1 Check Docker

``` powershell
docker --version
docker info
docker run hello-world
```

-   `docker --version` displays the CLI version.
-   `docker info` displays information about the Docker installation and
    engine.
-   `docker run hello-world` downloads the image if needed, runs the
    test container, and prints a confirmation message.

### 4.2 List containers

``` powershell
docker ps
docker ps -a
```

-   `docker ps` shows running containers.
-   `docker ps -a` shows all containers, including stopped ones.

### 4.3 List images

``` powershell
docker images
```

This displays locally available images.

### 4.4 View logs

``` powershell
docker logs my-nginx
docker logs -f my-nginx
```

-   `docker logs` displays container output.
-   `docker logs -f` follows new output as it appears.
-   Press `Ctrl+C` to stop following logs. This does not stop the
    container.

### 4.5 Inspect a container

``` powershell
docker inspect my-nginx
```

This displays detailed configuration, state, networking, mounts, and
other metadata.

### 4.6 Run a command inside a container

``` powershell
docker exec -it my-nginx sh
```

Inside the container, you can run commands such as:

``` sh
nginx -v
exit
```

`docker exec` runs a new command inside an already-running container.
`-it` makes the shell interactive.

### 4.7 Pull and remove images

``` powershell
docker pull nginx
docker images
```

Remove an image when it is no longer needed and no container depends on
it:

``` powershell
docker rmi nginx
```

Docker may refuse to remove an image if a container still references it.

------------------------------------------------------------------------

## 5. Docker Container Lifecycle

A typical container lifecycle is:

**Create/run → Inspect → Stop → Start → Remove**

### Run Nginx

``` powershell
docker run -d -p 8080:80 --name my-nginx nginx
```

Explanation:

-   `docker run`: creates and starts a container.
-   `-d`: runs it in the background.
-   `-p 8080:80`: maps host port 8080 to container port 80.
-   `--name my-nginx`: assigns a convenient container name.
-   `nginx`: image used to create the container.

Open `http://localhost:8080` in your browser. You should see the Nginx
welcome page.

If port 8080 is already occupied, use a different host port:

``` powershell
docker run -d -p 8081:80 --name my-nginx nginx
```

Then visit `http://localhost:8081`.

### Inspect and manage it

``` powershell
docker ps
docker logs my-nginx
docker inspect my-nginx
docker stop my-nginx
docker ps -a
docker start my-nginx
docker ps
```

### Remove it

``` powershell
docker stop my-nginx
docker rm my-nginx
```

Stopping a container does not remove it. Removing a container does not
automatically remove its image.

### Port mapping

The syntax is:

``` text
HOST_PORT:CONTAINER_PORT
```

For example, `-p 8080:80` means requests sent to port 8080 on your
computer are forwarded to port 80 inside the container.

------------------------------------------------------------------------

## 6. Building a Custom Image with a Dockerfile

In Lesson 4, a small Express API was packaged into a custom image.

### 6.1 Project structure

Create a project folder named `docker-node-demo` with these files:

``` text
docker-node-demo/
├── server.js
├── package.json
├── Dockerfile
└── .dockerignore
```

### 6.2 `server.js`

``` javascript
const express = require("express");

const app = express();
const PORT = process.env.PORT || 3000;

app.get("/", (req, res) => {
  res.json({
    message: "Hello from my Dockerized Node.js backend!",
    status: "success",
  });
});

app.get("/health", (req, res) => {
  res.json({ status: "healthy" });
});

app.listen(PORT, "0.0.0.0", () => {
  console.log(`Server running on port ${PORT}`);
});
```

**Why `0.0.0.0`?** It allows the server to listen on the container's
network interfaces so that published-port traffic can reach it.
Listening only on `127.0.0.1` inside the container can prevent access
through the published port.

### 6.3 `package.json`

``` json
{
  "name": "docker-node-demo",
  "version": "1.0.0",
  "description": "My first Dockerized Node.js backend",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^5.1.0"
  }
}
```

### 6.4 `Dockerfile`

The filename should be exactly `Dockerfile`, with no file extension.

``` dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install --omit=dev

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

### 6.5 Dockerfile instructions

  -----------------------------------------------------------------------
  Instruction                         Meaning
  ----------------------------------- -----------------------------------
  `FROM node:22-alpine`               Starts from an image containing
                                      Node.js on a lightweight Alpine
                                      Linux base.

  `WORKDIR /app`                      Sets the working directory inside
                                      the image.

  `COPY package*.json ./`             Copies package manifests into the
                                      image.

  `RUN npm install --omit=dev`        Installs production dependencies
                                      during the build.

  `COPY . .`                          Copies remaining build-context
                                      files into the image.

  `EXPOSE 3000`                       Documents the port the application
                                      uses; it does not publish the port.

  `CMD ["npm", "start"]`              Sets the default command when a
                                      container starts.
  -----------------------------------------------------------------------

**Important distinction:** - `RUN` executes while the image is being
built. - `CMD` specifies the default command when a container starts.

### 6.6 `.dockerignore`

``` text
node_modules
npm-debug.log
.git
.env
```

This prevents unnecessary files from being included in the build
context. Excluding `.env` helps avoid accidentally copying local secrets
into the image.

### 6.7 Build the image

Run these commands from inside the project folder:

``` powershell
docker build -t docker-node-demo .
docker images
```

-   `-t docker-node-demo` names/tags the image.
-   `.` specifies the current directory as the build context.

### 6.8 Run the API container

``` powershell
docker run -d -p 3000:3000 --name node-api docker-node-demo
```

Test these endpoints:

-   `http://localhost:3000/` --- returns a JSON welcome message.
-   `http://localhost:3000/health` --- returns the health status.

If host port 3000 is busy, use `-p 3001:3000` and visit
`http://localhost:3001`.

### 6.9 Inspect and remove the API container

``` powershell
docker ps
docker logs node-api
docker exec -it node-api sh
```

Inside the container:

``` sh
node --version
pwd
ls
exit
```

Then stop and remove the container:

``` powershell
docker stop node-api
docker rm node-api
```

The `docker-node-demo` image remains available after the container is
removed.

------------------------------------------------------------------------

## 7. Docker Compose with Node.js and MongoDB

In Lesson 5, the project was extended to use MongoDB.

### 7.1 Project structure

``` text
docker-node-demo/
├── server.js
├── package.json
├── Dockerfile
├── .dockerignore
└── compose.yaml
```

### 7.2 Add Mongoose

Update the dependencies in `package.json`:

``` json
"dependencies": {
  "express": "^5.1.0",
  "mongoose": "^8.0.0"
}
```

The version ranges shown here are examples. A lockfile generated by
`npm install` helps make dependency resolution repeatable.

### 7.3 `server.js` for the Compose exercise

``` javascript
const express = require("express");
const mongoose = require("mongoose");

const app = express();
const PORT = process.env.PORT || 3000;
const MONGO_URI = process.env.MONGO_URI;

app.use(express.json());

const itemSchema = new mongoose.Schema({
  name: { type: String, required: true },
});

const Item = mongoose.model("Item", itemSchema);

app.get("/", (req, res) => {
  res.json({ message: "Node.js API running with Docker Compose" });
});

app.get("/health", (req, res) => {
  res.json({
    status: "healthy",
    database: mongoose.connection.readyState === 1
      ? "connected"
      : "disconnected",
  });
});

app.post("/items", async (req, res) => {
  try {
    const item = await Item.create({ name: req.body.name });
    res.status(201).json(item);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

app.get("/items", async (req, res) => {
  try {
    const items = await Item.find();
    res.json(items);
  } catch (error) {
    res.status(500).json({ error: "Failed to fetch items" });
  }
});

async function startServer() {
  try {
    await mongoose.connect(MONGO_URI);
    console.log("Connected to MongoDB");

    app.listen(PORT, "0.0.0.0", () => {
      console.log(`Server running on port ${PORT}`);
    });
  } catch (error) {
    console.error("Failed to start:", error.message);
    process.exit(1);
  }
}

startServer();
```

This is a learning example. A production API should also validate
request bodies carefully, handle errors consistently, and implement
appropriate authentication and security controls.

### 7.4 `compose.yaml`

``` yaml
services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      PORT: 3000
      MONGO_URI: mongodb://mongo:27017/docker_demo
    depends_on:
      mongo:
        condition: service_healthy

  mongo:
    image: mongo:7
    volumes:
      - mongo_data:/data/db
    healthcheck:
      test:
        [
          "CMD",
          "mongosh",
          "--quiet",
          "--eval",
          "db.adminCommand('ping').ok"
        ]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  mongo_data:
```

### 7.5 Understand the Compose file

  -----------------------------------------------------------------------
  Setting                             Meaning
  ----------------------------------- -----------------------------------
  `services`                          Declares the application's
                                      services.

  `api`                               The Node.js API service.

  `build: .`                          Builds the API image from the
                                      current folder's Dockerfile.

  `ports`                             Publishes the API port to the host.

  `environment`                       Provides configuration to the API
                                      container.

  `MONGO_URI`                         MongoDB connection string used by
                                      the API.

  `mongo`                             The MongoDB service name.

  `depends_on` with `service_healthy` Waits for MongoDB's health check to
                                      pass before starting the dependent
                                      API service.

  `healthcheck`                       Checks whether MongoDB responds to
                                      a ping.

  `mongo_data:/data/db`               Mounts a named volume at MongoDB's
                                      data directory.
  -----------------------------------------------------------------------

Compose normally creates a default network for the project. Services can
discover one another using service names, such as `mongo`.

### 7.6 Start the services

Run from the folder containing `compose.yaml`:

``` powershell
docker compose up --build -d
```

-   `up` creates and starts the services.
-   `--build` builds images before starting.
-   `-d` runs them in the background.

Check status and logs:

``` powershell
docker compose ps
docker compose logs
docker compose logs -f
```

Press `Ctrl+C` to stop following logs; the containers continue running.

### 7.7 Test the API and database

Open: - `http://localhost:3000/` - `http://localhost:3000/health`

The health endpoint should report that the database is connected.

Create an item in PowerShell:

``` powershell
Invoke-RestMethod `
  -Uri "http://localhost:3000/items" `
  -Method Post `
  -ContentType "application/json" `
  -Body '{"name":"First Docker Compose item"}'
```

Retrieve the items:

``` powershell
Invoke-RestMethod -Uri "http://localhost:3000/items"
```

The created item should appear in the response.

### 7.8 Restart services and verify persistence

``` powershell
docker compose restart
Invoke-RestMethod -Uri "http://localhost:3000/items"
```

The item should still exist because MongoDB stores its data in the named
volume.

### 7.9 Stop and remove Compose containers

``` powershell
docker compose down
```

This removes the Compose containers and project network, but normally
preserves the named volume.

To start the project again:

``` powershell
docker compose up --build -d
```

To intentionally remove the Compose-managed named volumes too:

``` powershell
docker compose down -v
```

**Warning:** `docker compose down -v` deletes the named volume and the
database data stored in it. Do not use it when you need to preserve
data.

------------------------------------------------------------------------

## 8. Docker Networking

Networking was introduced in Lesson 6. The hands-on inspection exercise
is the next step.

### 8.1 Why networking matters

An application can consist of multiple containers, such as: - An API
container - A MongoDB container - A Redis container

These services need to communicate over a network.

### 8.2 Understand `localhost`

`localhost` refers to the current network namespace.

-   From your Windows browser, `localhost:3000` reaches the API through
    its published host port.
-   Inside the API container, `localhost` refers to the API container
    itself.
-   Inside the API container, `localhost` does not refer to the MongoDB
    container.

Therefore, the Compose API uses:

``` text
mongodb://mongo:27017/docker_demo
```

Here, `mongo` is the Compose service name, resolved by Docker's internal
DNS on the Compose network.

### 8.3 Port publishing

``` yaml
ports:
  - "3000:3000"
```

The format is:

``` text
HOST_PORT:CONTAINER_PORT
```

Port publishing exposes a container port through the host. It is not
required for every container-to-container connection. For example, the
API can reach MongoDB over the internal Compose network without
publishing MongoDB's port to the host.

### 8.4 Inspect Docker networks

Start the project:

``` powershell
docker compose up --build -d
```

List networks:

``` powershell
docker network ls
```

Find the network associated with your project. Its name is often similar
to `docker-node-demo_default`, but the actual name may differ.

Inspect it using the name you found:

``` powershell
docker network inspect docker-node-demo_default
```

Look at the `Containers` section to see which containers are attached.

### 8.5 Test service-name DNS from the API container

``` powershell
docker compose exec api node -e "require('dns').lookup('mongo', console.log)"
```

This runs a Node.js DNS lookup inside the running API container. It
should resolve `mongo` to an IP address on the Compose network.

The address can change when containers or networks are recreated. Prefer
service names over hardcoded container IP addresses.

### 8.6 Verify the database connection

Open:

``` text
http://localhost:3000/health
```

Expected response:

``` json
{
  "status": "healthy",
  "database": "connected"
}
```

If the API cannot connect, inspect logs:

``` powershell
docker compose logs api
docker compose logs mongo
```

**Lesson 6 status:** Networking concepts have been introduced. Complete
the network listing, network inspection, DNS lookup, and health-check
exercise to finish the practical work.

------------------------------------------------------------------------

## 9. Volumes and Data Persistence

Containers are replaceable. Data that must survive container removal
should be stored in a volume or another persistent storage system.

### Without a persistent volume

Data written only to a container's writable layer may be lost when the
container is removed.

### With a named volume

The Compose configuration mounts `mongo_data` at `/data/db` inside the
MongoDB container:

``` yaml
volumes:
  - mongo_data:/data/db
```

And declares the named volume:

``` yaml
volumes:
  mongo_data:
```

The database files are stored in the named volume rather than only in
the container's writable layer.

### Key commands

``` powershell
docker volume ls
docker volume inspect mongo_data
```

The actual volume name may include a Compose project prefix. Use
`docker volume ls` to find its exact name.

### Important distinction

-   `docker compose restart` restarts the existing services.
-   `docker compose down` removes the containers and network but usually
    preserves named volumes.
-   `docker compose down -v` also removes the Compose-managed named
    volumes.

Do not remove a volume unless deleting its data is intentional.

------------------------------------------------------------------------

## 10. Environment Variables and Secrets

Environment variables let an application receive configuration without
hardcoding it in source code.

In the Compose example:

``` yaml
environment:
  PORT: 3000
  MONGO_URI: mongodb://mongo:27017/docker_demo
```

The application reads these values with:

``` javascript
const PORT = process.env.PORT || 3000;
const MONGO_URI = process.env.MONGO_URI;
```

### Why this is useful

The same application image can be used in different environments by
providing different configuration values.

### Security basics

-   Do not commit passwords, API keys, or production secrets to Git.
-   Do not copy `.env` files into images accidentally; use
    `.dockerignore`.
-   Avoid baking secrets into Dockerfile instructions or image layers.
-   For real deployments, use the hosting platform's secret manager or
    an appropriate secrets-management solution.
-   Treat environment variables as configuration, not as a guarantee
    that a secret is protected from anyone who can inspect the
    container.

The current practice project uses a local MongoDB service and does not
need a database password. A real production deployment should use
suitable authentication, access controls, backups, and secret handling.

------------------------------------------------------------------------

## 11. Troubleshooting Guide

### 11.1 Docker daemon is unavailable

Try:

``` powershell
docker info
```

If the client cannot reach the daemon, verify that Docker Desktop is
running and that its engine has finished starting.

### 11.2 Port is already allocated

If Docker reports that a port is already in use, change the host side of
the mapping.

For example:

``` powershell
docker run -d -p 8081:80 --name my-nginx nginx
```

The container still listens on port 80; your computer uses port 8081.

For Compose, change the host port, such as:

``` yaml
ports:
  - "3001:3000"
```

Then use `http://localhost:3001`.

### 11.3 Container exits immediately

Inspect the container and its logs:

``` powershell
docker ps -a
docker logs <container-name>
```

A container normally stops when its main process exits. Check for
startup errors, missing dependencies, invalid configuration, or
application crashes.

### 11.4 API cannot connect to MongoDB

Check service status and logs:

``` powershell
docker compose ps
docker compose logs api
docker compose logs mongo
```

Check that: - Both services are running. - `MONGO_URI` uses the service
hostname `mongo`. - The MongoDB health check passes. - The API and
database are attached to the same Compose network.

Inside the API container, `localhost:27017` would refer to the API
container, not MongoDB.

### 11.5 A container name is already in use

List all containers:

``` powershell
docker ps -a
```

If an old container is no longer needed, stop and remove it:

``` powershell
docker stop <container-name>
docker rm <container-name>
```

Be sure the container is safe to remove before doing so.

### 11.6 Changes to application code are not reflected

If the image contains your application code, rebuild the image and
recreate the container:

``` powershell
docker compose up --build -d
```

If necessary, recreate the service:

``` powershell
docker compose up --build -d --force-recreate api
```

### 11.7 Check Compose configuration

``` powershell
docker compose config
```

This validates and displays the resolved Compose configuration. Avoid
sharing its output publicly if it includes sensitive values.

------------------------------------------------------------------------

## 12. Practice Progress and Next Steps

### Completed lessons

-   [x] **Lesson 1 --- Docker fundamentals:** understood images,
    containers, and Docker's purpose.
-   [x] **Lesson 2 --- Docker architecture:** learned about the client,
    daemon, engine, and registry.
-   [x] **Lesson 3 --- Essential commands:** ran Nginx, opened it in the
    browser, inspected logs and status, stopped/restarted it, and
    removed it. **5/5 tasks completed.**
-   [x] **Lesson 4 --- Dockerfile and custom image:** created all four
    project files, built the image, ran the API container, tested
    endpoints, inspected logs and entered the container, then stopped
    and removed it. **6/6 tasks completed.**
-   [x] **Lesson 5 --- Docker Compose:** configured API and MongoDB,
    started services, inspected logs, tested database connectivity,
    created/retrieved an item, verified persistence after restart, and
    confirmed the volume remained after `docker compose down`. **7/7
    tasks completed.**
-   [ ] **Lesson 6 --- Docker networking practice:** inspect networks,
    inspect the Compose network, test DNS resolution for `mongo`, and
    verify the health endpoint.

### Recommended next topics

After completing Lesson 6, continue in this order:

1.  **Volumes in depth:** named volumes versus bind mounts; backup and
    restore basics.
2.  **Environment variables:** local configuration, `.env` files, and
    secret-handling practices.
3.  **Docker image optimization:** dependency caching, smaller images,
    and `.dockerignore`.
4.  **Production Docker basics:** non-root users, health checks, restart
    policies, and logs.
5.  **Multi-service backend:** Node.js API, MongoDB, Redis, and a
    background worker with Compose.
6.  **Deployment:** how images are built, tagged, pushed to a registry,
    and run on a server or hosting platform.

------------------------------------------------------------------------

## 13. Quick Command Cheat Sheet

### Images

``` powershell
docker images
docker pull nginx
docker build -t docker-node-demo .
docker rmi nginx
```

### Containers

``` powershell
docker ps
docker ps -a
docker run -d -p 8080:80 --name my-nginx nginx
docker logs my-nginx
docker inspect my-nginx
docker exec -it my-nginx sh
docker stop my-nginx
docker start my-nginx
docker rm my-nginx
```

### Compose

``` powershell
docker compose up --build -d
docker compose ps
docker compose logs
docker compose logs -f
docker compose exec api sh
docker compose restart
docker compose down
```

### Networks

``` powershell
docker network ls
docker network inspect <network-name>
```

### Volumes

``` powershell
docker volume ls
docker volume inspect <volume-name>
```

### Test the API

``` powershell
Invoke-RestMethod -Uri "http://localhost:3000/health"
Invoke-RestMethod -Uri "http://localhost:3000/items"
```

### Key reminders

1.  **Image ≠ container:** an image is the template; a container is an
    instance.
2.  **`RUN` vs `CMD`:** `RUN` executes during the build; `CMD` runs when
    the container starts.
3.  **Ports:** `HOST_PORT:CONTAINER_PORT`.
4.  **Container networking:** use Compose service names, such as
    `mongo`, for service-to-service communication.
5.  **Persistence:** use volumes for data that must survive container
    removal.
6.  **`docker compose down` vs `down -v`:** the latter also removes
    Compose-managed named volumes.
7.  **Logs:** check logs early when a container or application fails.
8.  **Secrets:** never commit credentials or bake production secrets
    into images.

------------------------------------------------------------------------

**Current learning status:** Docker fundamentals, container lifecycle,
custom image creation, and a Node.js + MongoDB Compose setup are
complete. Finish the Lesson 6 networking practice before moving on to
deeper volume and production topics.
