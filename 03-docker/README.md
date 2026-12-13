# Task 3: Docker, containerise the whole web application

The Python (Flask) web application is packaged as a Docker image, run on an AWS server, pushed to Docker Hub and pulled again to prove the registry copy works.

## Files

| File | Purpose |
|---|---|
| [`Dockerfile`](Dockerfile) | Image recipe: `python:3.12-slim`, dependencies installed in their own cached layer, runs as a non-root user, health check, gunicorn with `--preload` |
| [`.dockerignore`](.dockerignore) | Keeps `.git`, tests, local databases and docs out of the image |

Both files live in the application repository root next to `app.py`; copies are kept here for reference.

## Server (AWS EC2)

An Ubuntu server with Docker installed. Security group: SSH and the app port open to my own IP only.

![Server](screenshots/00-server-instance.jpg)
![Security group](screenshots/00-server-security-group.jpg)

The server was launched as a 1 GB instance and later resized to 2 GB (see the Kubernetes task for why).

## 1. Install Docker and get the code

```bash
sudo apt update && sudo apt install -y docker.io docker-compose-v2 git
sudo systemctl enable --now docker
sudo usermod -aG docker ubuntu          # log out and back in afterwards
docker --version && docker run hello-world
git clone https://github.com/HemanthGHub/webapp-source.git
```

![Docker installed](screenshots/01-docker-installed.jpg)
![Clone](screenshots/02-clone-repo.jpg)

## 2. Build the image

```bash
docker build -t webapp:1.0 .
docker images
```

![First build](screenshots/03-first-build.jpg)

## 3. Run the container

```bash
docker run -d --name webapp -p 8000:8000 \
  -e SECRET_KEY=<long-random-value> \
  -e ADMIN_PASSWORD=<strong-password> \
  -e SEED_DEMO=1 \
  webapp:1.0
docker ps
```

The secrets are passed as environment variables at run time, never baked into the image. The container reports `healthy` through the Dockerfile health check.

![Running](screenshots/04-container-running.jpg)
![Home page](screenshots/05-site-home.jpg)
![Admin login](screenshots/06-admin-login.jpg)
![Dashboard](screenshots/07-admin-dashboard.jpg)

## 4. Push to Docker Hub

```bash
docker tag webapp:1.0 <dockerhub-user>/webapp:1.0
docker login -u <dockerhub-user>        # access token, not the account password
docker push <dockerhub-user>/webapp:1.0
```

![Push](screenshots/08-push-to-docker-hub.jpg)
![Docker Hub repository](screenshots/09-docker-hub-repository.jpg)

## 5. Pull it back and run it

All local copies were deleted first, so the container had to come from the registry:

```bash
docker rm -f webapp
docker rmi webapp:1.0 <dockerhub-user>/webapp:1.0
docker pull <dockerhub-user>/webapp:1.0
docker run -d --name webapp -p 8000:8000 ... <dockerhub-user>/webapp:1.0
```

The digest after the pull is the same one that was pushed.

![Pull and run](screenshots/10-pull-and-run.jpg)

## Troubleshooting: container crashed on first start

After the first build, the container started and exited at once (`Exited (3)`). The log ended with:

```
File "/app/app.py", line 45, in <module>
    database.init_db()
sqlite3.IntegrityError: UNIQUE constraint failed: admins.username
[ERROR] Worker failed to boot.
```

**Cause:** gunicorn started two workers at the same moment. Each imported the app, each saw "no admin user yet" in the new SQLite database, and both tried to create it. The second insert failed. (The PostgreSQL code path already takes a lock for this; the SQLite path did not.)

**Fix:** start gunicorn with `--preload`, so the application is loaded and initialised once in the master process before the workers are forked:

```dockerfile
CMD ["gunicorn", "app:app", "--preload", "--workers", "2", "--bind", "0.0.0.0:8000"]
```

The `03-first-build` screenshot shows the first build, before this fix; the image that was pushed and tested afterwards contains it.

## What this shows

- Dockerfile with layer caching, non-root user and a health check
- Secrets kept out of the image
- Build, run, tag, push, pull, verified end to end on a cloud server
- Reading container logs to find and fix a real startup race

Public IPs, account details and the application's brand name are hidden in the screenshots.
