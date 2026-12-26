# Docker

## Images

```bash
# List images
docker images

# Pull image
docker pull <image-name>

# Build image
docker build -t <name>:<tag> .

# Remove image
docker rmi <image-id>
```

## Containers

```bash
# Run container
docker run <image>
docker run -d <image>           # detached mode
docker run -p 8080:80 <image>   # port mapping
docker run -it <image> /bin/bash  # interactive

# List running containers
docker ps

# List all containers
docker ps -a

# Stop container
docker stop <container-id>

# Remove container
docker rm <container-id>

# Remove all stopped containers
docker container prune
```

## Docker Compose

```bash
# Start services
docker-compose up

# Start in background
docker-compose up -d

# Stop services
docker-compose down

# View logs
docker-compose logs
docker-compose logs -f  # follow
```

## Useful Commands

```bash
# Execute command in running container
docker exec -it <container-id> /bin/bash

# View container logs
docker logs <container-id>
docker logs -f <container-id>  # follow

# Copy files
docker cp <container-id>:/path/in/container /local/path

# Clean up everything
docker system prune -a
```

## Common Workflows

Add your own workflows here...