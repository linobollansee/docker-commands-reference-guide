# Docker Commands Reference Guide

A comprehensive guide to all Docker CLI commands, their variants, and typical usage examples.

## Table of Contents

- [Container Management](#container-management)
- [Image Management](#image-management)
- [Network Management](#network-management)
- [Volume Management](#volume-management)
- [Docker Compose](#docker-compose)
- [System Management](#system-management)
- [Registry & Repository](#registry--repository)
- [Build Commands](#build-commands)
- [Swarm & Orchestration](#swarm--orchestration)

---

## Container Management

### `docker run`

Create and start a container from an image.

**Syntax:** `docker run [OPTIONS] IMAGE [COMMAND] [ARG...]`

**Common Options:**

```bash
# Basic run
docker run ubuntu:22.04

# Run with name
docker run --name my-container nginx:latest

# Run in detached mode (background)
docker run -d nginx:latest

# Run with interactive terminal
docker run -it ubuntu:22.04 /bin/bash

# Run with port mapping
docker run -p 8080:80 nginx:latest
docker run -p 127.0.0.1:8080:80 nginx:latest

# Run with volume mount
docker run -v /host/path:/container/path nginx:latest
docker run -v my-volume:/data postgres:15

# Run with environment variables
docker run -e MYSQL_ROOT_PASSWORD=secret mysql:8.0
docker run --env-file .env node:18

# Run with resource limits
docker run --memory="512m" --cpus="1.5" nginx:latest

# Run with network
docker run --network my-network nginx:latest

# Run and remove after exit
docker run --rm ubuntu:22.04 echo "Hello"

# Run with restart policy
docker run --restart=always nginx:latest
docker run --restart=on-failure:5 nginx:latest

# Run with user
docker run --user 1000:1000 node:18

# Run with working directory
docker run -w /app node:18

# Run with hostname
docker run --hostname my-host ubuntu:22.04

# Run privileged
docker run --privileged ubuntu:22.04

# Complete example
docker run -d \
  --name my-app \
  --restart=unless-stopped \
  -p 3000:3000 \
  -v $(pwd):/app \
  -e NODE_ENV=production \
  --memory="1g" \
  --cpus="2" \
  node:18 npm start
```

### `docker ps`

List containers.

```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# List with custom format
docker ps --format "table {{.ID}}\t{{.Names}}\t{{.Status}}"

# List only container IDs
docker ps -q

# List with size
docker ps -s

# Filter containers
docker ps --filter "status=exited"
docker ps --filter "name=my-app"
docker ps --filter "ancestor=nginx:latest"

# List last n containers
docker ps -n 5
```

### `docker start`

Start stopped containers.

```bash
# Start single container
docker start my-container

# Start multiple containers
docker start container1 container2

# Start and attach
docker start -a my-container

# Start and interactive
docker start -i my-container
```

### `docker stop`

Stop running containers.

```bash
# Stop single container
docker stop my-container

# Stop multiple containers
docker stop container1 container2 container3

# Stop with timeout (default 10s)
docker stop -t 30 my-container

# Stop all running containers
docker stop $(docker ps -q)
```

### `docker restart`

Restart containers.

```bash
# Restart single container
docker restart my-container

# Restart with timeout
docker restart -t 5 my-container

# Restart all running containers
docker restart $(docker ps -q)
```

### `docker kill`

Force stop containers immediately.

```bash
# Kill container
docker kill my-container

# Kill with signal
docker kill --signal=SIGTERM my-container
docker kill -s SIGKILL my-container
```

### `docker rm`

Remove containers.

```bash
# Remove stopped container
docker rm my-container

# Force remove running container
docker rm -f my-container

# Remove multiple containers
docker rm container1 container2

# Remove with volumes
docker rm -v my-container

# Remove all stopped containers
docker rm $(docker ps -a -q -f status=exited)

# Remove all containers
docker rm -f $(docker ps -a -q)
```

### `docker exec`

Execute command in running container.

```bash
# Basic exec
docker exec my-container ls /app

# Interactive exec
docker exec -it my-container /bin/bash
docker exec -it my-container sh

# Execute as user
docker exec -u root my-container apt-get update

# Execute with environment variable
docker exec -e VAR=value my-container env

# Execute in working directory
docker exec -w /app my-container npm test

# Detached exec
docker exec -d my-container /app/background-task.sh
```

### `docker logs`

Fetch container logs.

```bash
# View logs
docker logs my-container

# Follow logs (real-time)
docker logs -f my-container

# Show timestamps
docker logs -t my-container

# Show last n lines
docker logs --tail 100 my-container

# Show logs since timestamp
docker logs --since 2023-12-01 my-container
docker logs --since 1h my-container

# Show logs until timestamp
docker logs --until 2023-12-01T12:00:00 my-container

# Combined options
docker logs -f --tail 50 --since 30m my-container
```

### `docker inspect`

Display detailed information about containers.

```bash
# Inspect container
docker inspect my-container

# Inspect with format
docker inspect --format='{{.State.Status}}' my-container
docker inspect --format='{{.NetworkSettings.IPAddress}}' my-container
docker inspect --format='{{json .Config}}' my-container

# Inspect multiple containers
docker inspect container1 container2
```

### `docker stats`

Display live resource usage statistics.

```bash
# Stats for all containers
docker stats

# Stats for specific containers
docker stats my-container another-container

# Stats without streaming
docker stats --no-stream

# Stats with custom format
docker stats --format "table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```

### `docker top`

Display running processes in container.

```bash
# View processes
docker top my-container

# View with custom ps options
docker top my-container aux
```

### `docker attach`

Attach to running container.

```bash
# Attach to container
docker attach my-container

# Attach without signal proxying
docker attach --no-stdin my-container

# Detach: Ctrl+P, Ctrl+Q
```

### `docker cp`

Copy files between container and host.

```bash
# Copy from container to host
docker cp my-container:/app/data.txt ./data.txt
docker cp my-container:/app/logs /host/backup/

# Copy from host to container
docker cp ./config.json my-container:/app/config.json
docker cp ./files my-container:/app/

# Copy and follow symlinks
docker cp -L my-container:/app/link.txt ./
```

### `docker commit`

Create image from container.

```bash
# Basic commit
docker commit my-container my-image:tag

# Commit with author and message
docker commit -a "John Doe" -m "Added configuration" my-container my-image:v1.2

# Commit with changes
docker commit --change='CMD ["nginx", "-g", "daemon off;"]' my-container my-nginx:custom
```

### `docker export`

Export container filesystem as tar archive.

```bash
# Export container
docker export my-container > container-backup.tar
docker export -o container-backup.tar my-container
```

### `docker port`

List port mappings for container.

```bash
# Show all port mappings
docker port my-container

# Show specific port mapping
docker port my-container 80
```

### `docker rename`

Rename container.

```bash
# Rename container
docker rename old-name new-name
```

### `docker pause / unpause`

Pause/unpause container processes.

```bash
# Pause container
docker pause my-container

# Unpause container
docker unpause my-container
```

### `docker wait`

Block until container stops.

```bash
# Wait for container to stop
docker wait my-container

# Wait for multiple containers
docker wait container1 container2
```

---

## Image Management

### `docker images`

List images.

```bash
# List all images
docker images

# List images with specific name
docker images nginx

# List all images (including intermediate)
docker images -a

# List only image IDs
docker images -q

# List with custom format
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}"

# Filter images
docker images --filter "dangling=true"
docker images --filter "before=nginx:latest"
docker images --filter "since=ubuntu:20.04"

# List with digests
docker images --digests
```

### `docker pull`

Pull image from registry.

```bash
# Pull latest tag
docker pull ubuntu
docker pull nginx:latest

# Pull specific tag
docker pull node:18.16.0
docker pull postgres:15-alpine

# Pull from specific registry
docker pull docker.io/library/nginx:latest
docker pull ghcr.io/owner/repo:tag

# Pull all tags
docker pull -a ubuntu

# Pull with platform
docker pull --platform linux/amd64 nginx:latest
```

### `docker push`

Push image to registry.

```bash
# Push to Docker Hub
docker push username/image:tag

# Push to private registry
docker push registry.example.com:5000/myimage:v1

# Push all tags
docker push -a username/image
```

### `docker build`

Build image from Dockerfile.

```bash
# Build from current directory
docker build .

# Build with tag
docker build -t myapp:latest .
docker build -t myapp:v1.0 -t myapp:latest .

# Build with specific Dockerfile
docker build -f Dockerfile.prod -t myapp:prod .

# Build with build arguments
docker build --build-arg VERSION=1.0 --build-arg ENV=production -t myapp:prod .

# Build without cache
docker build --no-cache -t myapp:latest .

# Build with cache from image
docker build --cache-from myapp:latest -t myapp:v2 .

# Build specific target (multi-stage)
docker build --target production -t myapp:prod .

# Build with context from URL
docker build https://github.com/user/repo.git#main

# Build with labels
docker build --label version=1.0 --label maintainer=dev@example.com -t myapp:latest .

# Build with progress output
docker build --progress=plain -t myapp:latest .

# Build with platform
docker build --platform linux/amd64 -t myapp:latest .

# Complete example
docker build \
  --file Dockerfile.prod \
  --tag myapp:v1.0 \
  --tag myapp:latest \
  --build-arg NODE_VERSION=18 \
  --build-arg API_URL=https://api.example.com \
  --no-cache \
  --progress=plain \
  .
```

### `docker tag`

Tag image.

```bash
# Tag local image
docker tag myapp:v1.0 myapp:latest

# Tag for registry
docker tag myapp:latest username/myapp:v1.0
docker tag myapp:latest registry.example.com:5000/myapp:latest
```

### `docker rmi`

Remove images.

```bash
# Remove single image
docker rmi nginx:latest

# Remove multiple images
docker rmi image1 image2 image3

# Force remove
docker rmi -f myapp:old

# Remove dangling images
docker rmi $(docker images -f "dangling=true" -q)

# Remove all images
docker rmi $(docker images -q)
```

### `docker save`

Save images to tar archive.

```bash
# Save single image
docker save nginx:latest > nginx.tar
docker save -o nginx.tar nginx:latest

# Save multiple images
docker save -o images.tar nginx:latest ubuntu:22.04 postgres:15
```

### `docker load`

Load images from tar archive.

```bash
# Load image
docker load < nginx.tar
docker load -i nginx.tar

# Load with quiet output
docker load -q -i images.tar
```

### `docker import`

Import tarball to create image.

```bash
# Import from file
docker import container-backup.tar myimage:imported

# Import from URL
docker import https://example.com/image.tar myimage:imported

# Import with message
docker import -m "Imported from backup" container-backup.tar myimage:v1
```

### `docker history`

Show image history.

```bash
# Show history
docker history nginx:latest

# Show without truncation
docker history --no-trunc nginx:latest

# Show human-readable sizes
docker history -H nginx:latest

# Show with custom format
docker history --format "table {{.ID}}\t{{.CreatedBy}}" nginx:latest
```

### `docker search`

Search Docker Hub for images.

```bash
# Search for image
docker search nginx

# Search with filter
docker search --filter stars=100 nginx
docker search --filter is-official=true nginx

# Limit results
docker search --limit 10 ubuntu

# Show full description
docker search --no-trunc nginx
```

### `docker image prune`

Remove unused images.

```bash
# Remove dangling images
docker image prune

# Remove all unused images
docker image prune -a

# Force without confirmation
docker image prune -f

# Filter by time
docker image prune -a --filter "until=24h"
```

---

## Network Management

### `docker network ls`

List networks.

```bash
# List all networks
docker network ls

# List with custom format
docker network ls --format "table {{.ID}}\t{{.Name}}\t{{.Driver}}"

# Filter networks
docker network ls --filter driver=bridge
docker network ls --filter name=my-net

# Show only IDs
docker network ls -q
```

### `docker network create`

Create network.

```bash
# Create basic network
docker network create my-network

# Create with driver
docker network create --driver bridge my-bridge
docker network create --driver overlay my-overlay

# Create with subnet
docker network create --subnet=172.20.0.0/16 my-network

# Create with gateway
docker network create --subnet=172.20.0.0/16 --gateway=172.20.0.1 my-network

# Create with IP range
docker network create --subnet=172.20.0.0/16 --ip-range=172.20.10.0/24 my-network

# Create with labels
docker network create --label environment=production my-network

# Create attachable overlay
docker network create --driver overlay --attachable my-overlay

# Complete example
docker network create \
  --driver bridge \
  --subnet=172.25.0.0/16 \
  --gateway=172.25.0.1 \
  --ip-range=172.25.1.0/24 \
  --label purpose=backend \
  my-custom-network
```

### `docker network connect`

Connect container to network.

```bash
# Connect container to network
docker network connect my-network my-container

# Connect with alias
docker network connect --alias db my-network postgres-container

# Connect with static IP
docker network connect --ip 172.20.0.10 my-network my-container

# Connect with link (legacy)
docker network connect --link other-container my-network my-container
```

### `docker network disconnect`

Disconnect container from network.

```bash
# Disconnect container
docker network disconnect my-network my-container

# Force disconnect
docker network disconnect -f my-network my-container
```

### `docker network inspect`

Display network details.

```bash
# Inspect network
docker network inspect my-network

# Inspect with format
docker network inspect --format='{{json .Containers}}' my-network

# Inspect multiple networks
docker network inspect network1 network2
```

### `docker network rm`

Remove networks.

```bash
# Remove single network
docker network rm my-network

# Remove multiple networks
docker network rm network1 network2

# Remove all unused networks
docker network prune
docker network prune -f
```

---

## Volume Management

### `docker volume ls`

List volumes.

```bash
# List all volumes
docker volume ls

# List with custom format
docker volume ls --format "table {{.Name}}\t{{.Driver}}\t{{.Mountpoint}}"

# Filter volumes
docker volume ls --filter dangling=true
docker volume ls --filter name=my-vol

# Show only names
docker volume ls -q
```

### `docker volume create`

Create volume.

```bash
# Create basic volume
docker volume create my-volume

# Create with driver
docker volume create --driver local my-volume

# Create with labels
docker volume create --label environment=dev my-volume

# Create with options
docker volume create --opt type=nfs --opt o=addr=192.168.1.1,rw --opt device=:/path/to/dir my-nfs-volume

# Create with driver options
docker volume create --driver local --opt type=none --opt device=/host/path --opt o=bind my-bind-volume
```

### `docker volume inspect`

Display volume details.

```bash
# Inspect volume
docker volume inspect my-volume

# Inspect with format
docker volume inspect --format='{{.Mountpoint}}' my-volume

# Inspect multiple volumes
docker volume inspect volume1 volume2
```

### `docker volume rm`

Remove volumes.

```bash
# Remove single volume
docker volume rm my-volume

# Remove multiple volumes
docker volume rm volume1 volume2

# Force remove
docker volume rm -f my-volume
```

### `docker volume prune`

Remove unused volumes.

```bash
# Remove all unused volumes
docker volume prune

# Force without confirmation
docker volume prune -f

# Filter by label
docker volume prune --filter "label!=keep"
```

---

## Docker Compose

### `docker-compose up`

Create and start containers defined in compose file.

```bash
# Start in foreground
docker-compose up

# Start in background (detached)
docker-compose -f docker-compose.yml up -d

# Build images before starting
docker-compose up --build

# Force recreate containers
docker-compose up --force-recreate

# Don't recreate containers
docker-compose up --no-recreate

# Scale services
docker-compose up -d --scale web=3

# Remove orphan containers
docker-compose up --remove-orphans

# Specify compose file
docker-compose -f docker-compose.prod.yml up -d

# Multiple compose files
docker-compose -f docker-compose.yml -f docker-compose.override.yml up -d

# Specify project name
docker-compose -p myproject up -d
```

### `docker-compose down`

Stop and remove containers, networks.

```bash
# Stop and remove containers
docker-compose down

# Remove volumes as well
docker-compose down -v

# Remove images as well
docker-compose down --rmi all
docker-compose down --rmi local

# Remove orphans
docker-compose down --remove-orphans

# Specify timeout
docker-compose down -t 30
```

### `docker-compose start / stop`

Start or stop existing containers.

```bash
# Start services
docker-compose start

# Start specific service
docker-compose start web

# Stop services
docker-compose stop

# Stop specific service
docker-compose stop web

# Stop with timeout
docker-compose stop -t 30
```

### `docker-compose restart`

Restart services.

```bash
# Restart all services
docker-compose restart

# Restart specific service
docker-compose restart web

# Restart with timeout
docker-compose restart -t 5 web
```

### `docker-compose ps`

List containers.

```bash
# List all containers
docker-compose ps

# List specific service
docker-compose ps web

# List all (including stopped)
docker-compose ps -a

# Show services only
docker-compose ps --services
```

### `docker-compose logs`

View service logs.

```bash
# View all logs
docker-compose logs

# Follow logs
docker-compose logs -f

# Logs for specific service
docker-compose logs web

# Show timestamps
docker-compose logs -t

# Tail logs
docker-compose logs --tail=100 web

# Multiple services
docker-compose logs -f web db
```

### `docker-compose exec`

Execute command in running container.

```bash
# Execute command
docker-compose exec web bash

# Execute as specific user
docker-compose exec -u root web apt-get update

# Execute without TTY
docker-compose exec -T web npm test

# Set environment variable
docker-compose exec -e DEBUG=1 web node app.js
```

### `docker-compose build`

Build or rebuild services.

```bash
# Build all services
docker-compose build

# Build specific service
docker-compose build web

# Build without cache
docker-compose build --no-cache

# Build with pull
docker-compose build --pull

# Build in parallel
docker-compose build --parallel

# Build with build arguments
docker-compose build --build-arg VERSION=1.0 web
```

### `docker-compose pull`

Pull service images.

```bash
# Pull all images
docker-compose pull

# Pull specific service
docker-compose pull web

# Pull without parallel
docker-compose pull --no-parallel

# Pull with quiet output
docker-compose pull -q
```

### `docker-compose push`

Push service images.

```bash
# Push all images
docker-compose push

# Push specific service
docker-compose push web
```

### `docker-compose config`

Validate and view compose file.

```bash
# Validate and view config
docker-compose config

# View services only
docker-compose config --services

# View volumes only
docker-compose config --volumes

# Resolve image digests
docker-compose config --resolve-image-digests

# Quiet mode (validation only)
docker-compose config -q
```

### `docker-compose run`

Run one-off command in service container.

```bash
# Run command
docker-compose run web bash

# Run without dependencies
docker-compose run --no-deps web npm test

# Run and remove container
docker-compose run --rm web python manage.py migrate

# Run with different entrypoint
docker-compose run --entrypoint /bin/sh web

# Run and publish ports
docker-compose run -p 3000:3000 web npm start

# Run with environment variable
docker-compose run -e DEBUG=1 web npm test
```

### `docker-compose scale`

Scale services (deprecated, use up --scale).

```bash
# Scale service
docker-compose scale web=3 worker=2
```

### `docker-compose top`

Display running processes.

```bash
# Show processes for all services
docker-compose top

# Show processes for specific service
docker-compose top web
```

### `docker-compose pause / unpause`

Pause/unpause services.

```bash
# Pause services
docker-compose pause

# Pause specific service
docker-compose pause web

# Unpause services
docker-compose unpause

# Unpause specific service
docker-compose unpause web
```

---

## System Management

### `docker info`

Display system-wide information.

```bash
# Show system info
docker info

# Show info with format
docker info --format '{{.ServerVersion}}'
docker info --format '{{json .}}'
```

### `docker version`

Show Docker version information.

```bash
# Show version
docker version

# Show version with format
docker version --format '{{.Server.Version}}'
```

### `docker system df`

Show disk usage.

```bash
# Show disk usage
docker system df

# Show verbose output
docker system df -v

# Show with format
docker system df --format "table {{.Type}}\t{{.Size}}"
```

### `docker system prune`

Remove unused data.

```bash
# Prune all unused data
docker system prune

# Force without confirmation
docker system prune -f

# Prune everything including volumes
docker system prune -a --volumes

# Prune with time filter
docker system prune -a --filter "until=24h"
docker system prune --filter "until=168h"

# Prune with label filter
docker system prune --filter "label=temporary"
```

### `docker system events`

Get real-time events from server.

```bash
# Monitor events
docker system events

# Filter by type
docker system events --filter type=container

# Filter by event
docker system events --filter event=start

# Filter by time
docker system events --since '2023-12-01T00:00:00'
docker system events --since 1h

# Filter by container
docker system events --filter container=my-container

# Combined filters
docker system events --filter type=container --filter event=start
```

### `docker login`

Login to registry.

```bash
# Login to Docker Hub
docker login

# Login with username
docker login -u username

# Login with username and password
docker login -u username -p password

# Login to private registry
docker login registry.example.com:5000

# Login with password from stdin
echo $PASSWORD | docker login -u username --password-stdin
```

### `docker logout`

Logout from registry.

```bash
# Logout from Docker Hub
docker logout

# Logout from private registry
docker logout registry.example.com:5000
```

---

## Registry & Repository

### `docker registry`

Commands for Docker registry (v2).

```bash
# Run local registry
docker run -d -p 5000:5000 --name registry registry:2

# Run with volume
docker run -d -p 5000:5000 --name registry \
  -v $(pwd)/registry-data:/var/lib/registry \
  registry:2

# Run with authentication
docker run -d -p 5000:5000 --name registry \
  -e REGISTRY_AUTH=htpasswd \
  -e REGISTRY_AUTH_HTPASSWD_REALM="Registry Realm" \
  -e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd \
  -v $(pwd)/auth:/auth \
  registry:2
```

### `docker trust`

Manage trust on Docker images.

```bash
# Sign image
docker trust sign myimage:tag

# Inspect signatures
docker trust inspect myimage:tag

# Revoke trust
docker trust revoke myimage:tag

# Generate key
docker trust key generate keyname

# Load key
docker trust key load keyfile.pem --name keyname
```

### `docker manifest`

Manage multi-architecture images.

```bash
# Create manifest
docker manifest create myimage:tag myimage:amd64 myimage:arm64

# Inspect manifest
docker manifest inspect myimage:tag

# Push manifest
docker manifest push myimage:tag

# Annotate manifest
docker manifest annotate myimage:tag myimage:arm64 --arch arm64
```

---

## Build Commands

### `docker buildx`

Extended build capabilities with BuildKit.

```bash
# Create builder
docker buildx create --name mybuilder --use

# List builders
docker buildx ls

# Inspect builder
docker buildx inspect mybuilder

# Build for multiple platforms
docker buildx build --platform linux/amd64,linux/arm64 -t myimage:latest .

# Build and push
docker buildx build --platform linux/amd64,linux/arm64 -t myimage:latest --push .

# Build with output
docker buildx build -o type=docker -t myimage:latest .
docker buildx build -o type=tar,dest=output.tar .

# Build with cache
docker buildx build --cache-from type=registry,ref=myimage:cache \
  --cache-to type=registry,ref=myimage:cache \
  -t myimage:latest .

# Build with secrets
docker buildx build --secret id=mysecret,src=./secret.txt -t myimage:latest .

# Build with SSH
docker buildx build --ssh default -t myimage:latest .

# Remove builder
docker buildx rm mybuilder

# Prune build cache
docker buildx prune
docker buildx prune -a
```

---

## Swarm & Orchestration

### `docker swarm init`

Initialize swarm.

```bash
# Initialize swarm
docker swarm init

# Initialize with advertise address
docker swarm init --advertise-addr 192.168.1.100

# Initialize with listen address
docker swarm init --listen-addr 0.0.0.0:2377
```

### `docker swarm join`

Join swarm as worker or manager.

```bash
# Join as worker
docker swarm join --token SWMTKN-1-xxx 192.168.1.100:2377

# Join as manager
docker swarm join --token SWMTKN-1-xxx --advertise-addr 192.168.1.101 192.168.1.100:2377
```

### `docker swarm leave`

Leave swarm.

```bash
# Leave swarm
docker swarm leave

# Force leave
docker swarm leave --force
```

### `docker node ls`

List swarm nodes.

```bash
# List nodes
docker node ls

# List with format
docker node ls --format "table {{.ID}}\t{{.Hostname}}\t{{.Status}}"

# Filter nodes
docker node ls --filter role=manager
docker node ls --filter name=node-1
```

### `docker node inspect`

Inspect node.

```bash
# Inspect node
docker node inspect node-1

# Inspect with format
docker node inspect --format '{{.Status.State}}' node-1
```

### `docker node update`

Update node.

```bash
# Add label to node
docker node update --label-add environment=production node-1

# Set node availability
docker node update --availability drain node-1
docker node update --availability active node-1

# Set node role
docker node update --role manager node-1
```

### `docker node rm`

Remove node from swarm.

```bash
# Remove node
docker node rm node-1

# Force remove
docker node rm --force node-1
```

### `docker service create`

Create service.

```bash
# Create basic service
docker service create --name web nginx:latest

# Create with replicas
docker service create --name web --replicas 3 nginx:latest

# Create with ports
docker service create --name web -p 8080:80 nginx:latest

# Create with environment variables
docker service create --name db -e POSTGRES_PASSWORD=secret postgres:15

# Create with mounts
docker service create --name db \
  --mount type=volume,source=db-data,target=/var/lib/postgresql/data \
  postgres:15

# Create with network
docker service create --name web --network my-overlay nginx:latest

# Create with constraints
docker service create --name web \
  --constraint node.role==worker \
  --constraint node.labels.environment==production \
  nginx:latest

# Create with update config
docker service create --name web \
  --replicas 3 \
  --update-delay 10s \
  --update-parallelism 1 \
  nginx:latest

# Create with restart policy
docker service create --name web \
  --restart-condition on-failure \
  --restart-max-attempts 3 \
  nginx:latest

# Complete example
docker service create \
  --name my-web-app \
  --replicas 5 \
  --publish 8080:80 \
  --network my-overlay \
  --env NODE_ENV=production \
  --mount type=volume,source=app-data,target=/data \
  --constraint node.role==worker \
  --update-delay 10s \
  --update-parallelism 2 \
  --restart-condition any \
  myapp:latest
```

### `docker service ls`

List services.

```bash
# List services
docker service ls

# List with format
docker service ls --format "table {{.ID}}\t{{.Name}}\t{{.Replicas}}"

# Filter services
docker service ls --filter name=web
```

### `docker service ps`

List service tasks.

```bash
# List tasks for service
docker service ps web

# Show all tasks (including shutdown)
docker service ps -a web

# Filter tasks
docker service ps --filter desired-state=running web
```

### `docker service inspect`

Inspect service.

```bash
# Inspect service
docker service inspect web

# Inspect with format
docker service inspect --format '{{.Spec.Mode.Replicated.Replicas}}' web
```

### `docker service logs`

Fetch service logs.

```bash
# View service logs
docker service logs web

# Follow logs
docker service logs -f web

# Show timestamps
docker service logs -t web

# Tail logs
docker service logs --tail 100 web
```

### `docker service update`

Update service.

```bash
# Update image
docker service update --image nginx:1.21 web

# Scale service
docker service update --replicas 5 web

# Add port
docker service update --publish-add 9090:90 web

# Update environment variable
docker service update --env-add NEW_VAR=value web

# Update with rollback
docker service update --rollback web

# Force update
docker service update --force web
```

### `docker service scale`

Scale services.

```bash
# Scale single service
docker service scale web=5

# Scale multiple services
docker service scale web=3 api=2 worker=5
```

### `docker service rollback`

Rollback service to previous version.

```bash
# Rollback service
docker service rollback web
```

### `docker service rm`

Remove services.

```bash
# Remove service
docker service rm web

# Remove multiple services
docker service rm web api worker
```

### `docker stack deploy`

Deploy stack from compose file.

```bash
# Deploy stack
docker stack deploy -c docker-compose.yml mystack

# Deploy with multiple compose files
docker stack deploy -c docker-compose.yml -c docker-compose.prod.yml mystack

# Deploy with prune
docker stack deploy -c docker-compose.yml --prune mystack
```

### `docker stack ls`

List stacks.

```bash
# List stacks
docker stack ls

# List with format
docker stack ls --format "table {{.Name}}\t{{.Services}}"
```

### `docker stack ps`

List stack tasks.

```bash
# List tasks in stack
docker stack ps mystack

# Show all tasks
docker stack ps -a mystack

# Filter tasks
docker stack ps --filter desired-state=running mystack
```

### `docker stack services`

List stack services.

```bash
# List services in stack
docker stack services mystack

# List with format
docker stack services --format "table {{.Name}}\t{{.Replicas}}" mystack
```

### `docker stack rm`

Remove stack.

```bash
# Remove stack
docker stack rm mystack

# Remove multiple stacks
docker stack rm stack1 stack2
```

### `docker config`

Manage Docker configs.

```bash
# Create config
docker config create my-config ./config.json
echo "config data" | docker config create my-config -

# List configs
docker config ls

# Inspect config
docker config inspect my-config

# Remove config
docker config rm my-config
```

### `docker secret`

Manage Docker secrets.

```bash
# Create secret
docker secret create my-secret ./secret.txt
echo "secret data" | docker secret create my-secret -

# List secrets
docker secret ls

# Inspect secret
docker secret inspect my-secret

# Remove secret
docker secret rm my-secret
```

---

## Additional Commands

### `docker checkpoint`

Manage checkpoints (experimental).

```bash
# Create checkpoint
docker checkpoint create my-container checkpoint1

# List checkpoints
docker checkpoint ls my-container

# Remove checkpoint
docker checkpoint rm my-container checkpoint1
```

### `docker context`

Manage contexts.

```bash
# List contexts
docker context ls

# Create context
docker context create my-context --docker "host=ssh://user@remote"

# Use context
docker context use my-context

# Inspect context
docker context inspect my-context

# Remove context
docker context rm my-context

# Export context
docker context export my-context

# Import context
docker context import my-context context.tar
```

### `docker plugin`

Manage plugins.

```bash
# List plugins
docker plugin ls

# Install plugin
docker plugin install grafana/loki-docker-driver:latest

# Enable plugin
docker plugin enable my-plugin

# Disable plugin
docker plugin disable my-plugin

# Remove plugin
docker plugin rm my-plugin

# Inspect plugin
docker plugin inspect my-plugin

# Create plugin
docker plugin create my-plugin ./plugin-root

# Push plugin
docker plugin push my-plugin:latest
```

---

## Common Command Combinations

### Cleanup Commands

```bash
# Remove all stopped containers
docker container prune -f

# Remove all unused images
docker image prune -a -f

# Remove all unused volumes
docker volume prune -f

# Remove all unused networks
docker network prune -f

# Complete cleanup
docker system prune -a --volumes -f

# Remove specific pattern
docker ps -a | grep "pattern" | awk '{print $1}' | ForEach-Object { docker rm $_ }
docker images | grep "pattern" | awk '{print $3}' | ForEach-Object { docker rmi $_ }
```

### Debugging Commands

```bash
# Check container logs
docker logs -f --tail 100 my-container

# Execute shell in container
docker exec -it my-container /bin/bash
docker exec -it my-container sh

# Check container processes
docker top my-container

# Check container stats
docker stats my-container

# Inspect container details
docker inspect my-container

# Check container port mappings
docker port my-container

# View container filesystem changes
docker diff my-container
```

### Monitoring Commands

```bash
# Monitor events
docker events

# Monitor resource usage
docker stats

# Check system info
docker info

# Check disk usage
docker system df -v

# Watch running containers
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

---

## Environment Variables

Common environment variables used with Docker commands:

```bash
# Docker host
DOCKER_HOST=tcp://192.168.1.100:2376

# TLS verification
DOCKER_TLS_VERIFY=1
DOCKER_CERT_PATH=/path/to/certs

# Default config directory
DOCKER_CONFIG=/path/to/config

# Build kit
DOCKER_BUILDKIT=1
COMPOSE_DOCKER_CLI_BUILD=1

# Compose file
COMPOSE_FILE=docker-compose.yml:docker-compose.override.yml
COMPOSE_PROJECT_NAME=myproject

# Logging
DOCKER_LOG_DRIVER=json-file
```

---

## Best Practices

1. **Always tag your images** with meaningful versions instead of relying on `latest`
2. **Use `.dockerignore`** to exclude unnecessary files from build context
3. **Run containers with resource limits** to prevent resource exhaustion
4. **Use health checks** for better container monitoring
5. **Prefer specific base images** (e.g., `node:18-alpine`) over generic ones
6. **Clean up regularly** using prune commands to free disk space
7. **Use multi-stage builds** to reduce final image size
8. **Store secrets properly** using Docker secrets or environment variables
9. **Use docker-compose** for multi-container applications
10. **Always review logs** after starting containers to ensure they're running correctly

---

## Quick Reference Tables

### Container States

| State | Description |
|-------|-------------|
| `created` | Container has been created but not started |
| `running` | Container is currently running |
| `paused` | Container processes are paused |
| `restarting` | Container is being restarted |
| `exited` | Container has exited |
| `dead` | Container is in an error state |

### Restart Policies

| Policy | Description |
|--------|-------------|
| `no` | Do not automatically restart (default) |
| `on-failure[:max-retries]` | Restart on failure with optional max retries |
| `always` | Always restart the container if it stops |
| `unless-stopped` | Always restart unless explicitly stopped |

### Network Drivers

| Driver | Description |
|--------|-------------|
| `bridge` | Default network driver (isolated network) |
| `host` | Remove network isolation, use host network |
| `overlay` | Multi-host networking for swarm |
| `macvlan` | Assign MAC address to container |
| `none` | Disable networking |

### Volume Drivers

| Driver | Description |
|--------|-------------|
| `local` | Default driver (local filesystem) |
| `nfs` | Network File System |
| `cifs` | Common Internet File System |

---

This reference guide covers all major Docker commands with their most common variants and typical values. For the most up-to-date information, always refer to the official Docker documentation at https://docs.docker.com/.
