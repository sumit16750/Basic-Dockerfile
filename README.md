# Basic Dockerfile

This project demonstrates how to create a simple Docker image using a Dockerfile.

## Project URL

https://roadmap.sh/projects/basic-dockerfile

## Requirements

- Use alpine:latest as base image
- Print "Hello, Captain!" to console
- Exit after printing

## Dockerfile

```dockerfile
FROM alpine:latest

CMD ["echo", "Hello, Captain!"]
```

## Build Image

```bash
docker build -t hello-captain .
```

## Run Container

```bash
docker run hello-captain
```

## Expected Output

```text
Hello, Captain!
```

## Skills Learned

- Dockerfile basics
- Docker images
- Docker containers
- CMD instruction
- Alpine Linux image
