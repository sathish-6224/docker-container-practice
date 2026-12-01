
# Day 12 – Docker Hub Push

## Objective
To upload a custom Docker image to Docker Hub.

## Steps
1. Build a custom Docker image.
2. Login to Docker Hub using `docker login`.
3. Tag the local image with the Docker Hub username.
4. Push the image to Docker Hub.
5. Verify the uploaded image in Docker Hub.

## Commands

```bash
docker login
docker images
docker tag day11-nginx:v1 YOUR_USERNAME/day11-nginx:v1
docker push YOUR_USERNAME/day11-nginx:v1
```

## Learning
- Docker Hub is a cloud-based image registry.
- `docker tag` creates a new image tag.
- `docker push` uploads an image to Docker Hub.
- Never share Docker Hub passwords or access tokens.

## Status
In Progress – Push verification pending.
