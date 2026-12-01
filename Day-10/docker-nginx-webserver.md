# Docker Day 10 – Nginx Web Server Practical

## Objective
Deploy an Nginx web server using a Docker container and host a custom HTML webpage.

## 1. Create Nginx Container

```powershell
docker run -d --name day10-web -p 8080:80 nginx
```

## 2. Verify Container

```powershell
docker ps
```

Result: Container running successfully.

## 3. Access Website

Open in browser:

`http://localhost:8080`

Result: Welcome to nginx page displayed.

## 4. Create Custom Webpage

```powershell
docker exec day10-web sh -c "echo '<h1>My Docker Day 10 Project</h1><p>Running with Nginx Docker Container</p>' > /usr/share/nginx/html/index.html"
```

Result: Custom webpage displayed successfully.

## 5. Restart Container

```powershell
docker restart day10-web
```

Result: Container restarted and custom webpage remained available.

## 6. Check Container Logs

```powershell
docker logs day10-web
```

Result: Nginx startup messages and HTTP request logs displayed.

## Key Learnings

- Running Nginx using Docker
- Port mapping (8080:80)
- Executing commands inside a container
- Editing HTML inside a container
- Restarting containers
- Checking container logs

**Status: Completed**
