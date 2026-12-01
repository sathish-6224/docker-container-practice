
# Docker Day 11 – Dockerfile and Custom Image

## Objective
Create a custom Docker image using a Dockerfile.

## 1. Dockerfile

```dockerfile
FROM nginx:latest
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

## 2. Build Docker Image

```bash
docker build -t day11-nginx:v1 .
```

## 3. Run Container

```bash
docker run -d --name day11-web -p 8081:80 day11-nginx:v1
```

## 4. Browser Verification

Open: `http://localhost:8081`

Verified the custom webpage successfully.

## Dockerfile Instructions

- FROM – Selects the base image.
- COPY – Copies files into the image.
- EXPOSE – Documents the container listening port.

## RUN vs CMD

- RUN – Executes commands during image build.
- CMD – Defines the default command when the container starts.

## Result

Successfully created a custom Nginx Docker image using a Dockerfile and verified it in the browser.
