# Assignment #4 - NGINX with Docker

**Student:** Abdul Hadi  
**Roll No:** SU92-BCSFM-S26-014  
**Repository:** https://github.com/aabdulhadi069-maker/Assignment-4-NGINX-Docker

## Objective
Create a public GitHub repository containing an HTML page for NGINX, a custom NGINX site configuration, and a Dockerfile based on `ubuntu:latest`.

## Files
- `index.html` - Website content served by NGINX.
- `mysite.conf` - NGINX server configuration listening on port 80.
- `Dockerfile` - Installs NGINX in Ubuntu, copies the website and configuration, and starts NGINX in the foreground as the container entrypoint.

## Build and run
Run these commands from the repository directory:

```bash
docker build -t assignment4-nginx .
docker run -d --name assignment4-nginx -p 8080:80 assignment4-nginx
```

Open http://localhost:8080 in a browser.

## Stop and remove the container
```bash
docker stop assignment4-nginx
docker rm assignment4-nginx
```

**Note:** These are the instructions to build and run the image. Actual Docker execution evidence should be captured from a real Docker environment.
