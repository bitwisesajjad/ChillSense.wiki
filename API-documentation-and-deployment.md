# Important information for Deadline 4

# RESTful API documentation

## API Documentation

The API is documented using OpenAPI 3.0.3. The `openapi.yaml` file lives in the project root and can be loaded into any OpenAPI viewer such as the Swagger Editor at https://editor.swagger.io to browse and test the API.

---

**[http://34.88.97.198:5001/api/shipments](http://34.88.97.198:5001/api/shipments)**

---

The documentation covers all endpoints, request/response schemas, error codes, authentication, and includes examples for every response variation. The `openapi.yaml` file lives in the project root.

# Web API deployment

## Deployment architecture

### Overview

The production setup has four components running inside Docker containers, all managed by Docker Compose. The client never talks directly to the Flask app. Instead, requests go through NGINX first and then NGINX forwards them to Gunicorn. After that, it runs the actual Flask code. PostgreSQL runs in its own container with a persistent volume so data survives restarts.

All of these run on the same Docker network that Docker Compose creates. NGINX and the Flask/Gunicorn container communicate on this internal network. Actuallt, only NGINX is exposed to the outside on port 80. PostgreSQL is not exposed at all outside the Docker network.

---

```
Client (HTTP)
     |
  [ NGINX container ]   host port 5001 → container port 80
     |   reverse proxy, forwards /api/ requests
     |   HTTP on Docker internal network
  [ Gunicorn + Flask container ]   port 5000
     |   WSGI server with multiple workers
     |   SQLAlchemy / TCP
  [ PostgreSQL container ]   port 5432
     |
  [ Docker volume ]   persistent data storage
```

![Architecture diagram](chillsense_architecture_fixed.svg)

### Tools description

**- Docker** is used to containerize each service so the environment is reproducible on different machines. Without containers, for deploying we have to manually instal the right Python version, database, and all dependencies on the target server and hope nothing conflicts. The alternative would be a Python virtual environment directly on the VM, but that's more risky and can also break. Docker solves this.

**- Docker Compose** orchestrates the multi-container setup. Instead of starting NGINX, the API, and PostgreSQL as three separate `docker run` commands with all the right flags, Compose reads a single `docker-compose.prod.yml` file and handles networking, volumes, and startup order automatically. The alternative would be Kubernetes, which is too much for a project of this size.

**- NGINX** acts as a reverse proxy sitting in front of Gunicorn. It handles incoming HTTP traffic on port 80 and forwards requests with the `/api/` prefix to the Flask app. It also handles things like request buffering so Gunicorn workers aren't sitting idle waiting for slow clients to finish sending their request. Alternatives are Apache and Caddy — Apache is the older standard, Caddy is simpler to configure for HTTPS, but NGINX is the most common choice for Flask deployments and what the course material uses.

**- Gunicorn** is the WSGI application server that actually runs the Flask code. Flask's built-in development server is single-threaded and not meant for real traffic — it's fine for `flask run` locally but will handle one request at a time in production. Gunicorn spawns multiple worker processes so the API can handle the ongoing requests. Alternatives are uWSGI and Waitress. uWSGI is more configurable but also more complex to set up. Waitress is simpler but less commonly used with Flask.

**- Flask** is the web framework the API is built on. It handles routing, request parsing, and response generation. We already covered it in the implementation deliverable.

**- PostgreSQL** is the production database. SQLite was used in development but it doesn't handle concurrent writes well, so PostgreSQL is the standard choice for anything that is toward production. Alternatives are MySQL/MariaDB. We chose PostgreSQL because it's what the course exercises used and it integrates cleanly with SQLAlchemy.

**- Flask-Caching** is used to cache the `GET /api/shipments` response. Without it every request hits the database even when nothing has changed. The cache is invalidated when a new shipment is created or an existing one is updated. Alternatives include Redis-based caching (more powerful, external service) or manual response caching.

## Deployment

### Monitor and control system

Process monitoring is handled by Docker Compose's built-in restart and health checks. There is no Supervisor running here because Docker already takes care of restarting containers if they crash.

The relevant part of `docker-compose.prod.yml`:

```yaml
services:
  api:
    restart: unless-stopped
    healthcheck:
      test:
        [
          "CMD",
          "python",
          "-c",
          "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/health', timeout=2)",
        ]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 15s
```

`restart: unless-stopped` means Docker will automatically restart the container if it stops for any reason, but not if it was manually stopped. The health check uses Python's built-in `urllib` to hit the `/health` endpoint every 10 seconds. If it fails 5 times in a row Docker marks the container as unhealthy.

In order to check the current status of all containers, run the following line:

```bash
docker compose -f docker-compose.prod.yml ps
```

To follow the live logs from the API container:

```bash
docker compose -f docker-compose.prod.yml logs -f api
```

To check the health status of a specific container:

```bash
docker inspect <container_name> --format='{{.State.Health.Status}}'
```

---

### Use of Web Server and Application Server

**Gunicorn** was chosen as the WSGI application server because it is the standard recommendation for Flask in production and is what the course exercises use. Flask's development server is not safe for production because it is single threaded and does not handle concurrent connections. Gunicorn uses a prefork worker model where a master process spawns multiple worker processes, so several requests can be handled at the same time. In our setup it runs with 3 workers which is reasonable for the expected load of this project.

**NGINX** was chosen as the web server and reverse proxy for a few reasons. First, non-root users on Linux cannot bind to port 80 or 443, so you need something in front of Gunicorn that can. Running Gunicorn as root is a bad idea. NGINX runs as root to bind the port and then drops privileges. Second, NGINX is much more efficient at handling things like slow clients since it buffers the full request before passing it to a Gunicorn worker, which means the worker is free to handle the next request faster.

The alternative is Apache. Both work fine for this use case. We chose NGINX because it is what the course material demonstrates and it is generally preferred for new deployments over Apache.

---

### VM/Docker documentation

The project has two Docker Compose files for different purposes.

**`docker-compose.yml`** is the development setup. It runs Flask's built-in dev server with a bind mount so code changes are reflected immediately without rebuilding the container. This is fine for local development but not for production.

**`docker-compose.prod.yml`** is the production setup. It uses NGINX as a reverse proxy and Gunicorn as the application server. The code is copied into the image at build time.

#### Dockerfile

```dockerfile
FROM python:3.11-slim AS base

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY src ./src
EXPOSE 5000

FROM base AS dev

FROM base AS prod
```

The image is based on python:3.11-slim. Dependencies are installed from `requirements.txt`. The Dockerfile has two build targets — `dev` for local development and `prod` for production. The actual run command is passed in via Docker Compose.

#### NGINX configuration

NGINX is configured to listen on port 80 and proxy all requests starting with `/api/` to the Flask container. NGINX is configured to listen on port 80 and proxy all requests starting with `/api/` to the Flask container.

The relevant part of `nginx/nginx.conf`:

```nginx
events {}

http {
  server {
    listen 80;

    location = / {
      default_type text/html;
      return 200 "<html><body><div>TODO: Serve static files or React app here.</div></body></html>";
    }

    location /api/ {
      proxy_http_version 1.1;
      proxy_set_header Host $host;
      proxy_redirect off;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto $scheme;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection 'upgrade';
      proxy_pass http://api:5000;
    }
  }
}
```

`api` in `proxy_pass http://api:5000` refers to the service name defined in Docker Compose. Docker's internal DNS resolves it to the container's IP automatically.

#### PostgreSQL container

PostgreSQL runs as a separate container. The data directory is mounted to a named Docker volume so the database persists if the container is recreated:

```yaml
postgres-db:
  image: postgres:15-alpine
  restart: unless-stopped
  container_name: postgres-db
  environment:
    POSTGRES_USER: user
    POSTGRES_PASSWORD: password
    POSTGRES_DB: coldchain
  volumes:
    - ./postgres/data:/var/lib/postgresql/data
    - ./postgres/init:/docker-entrypoint-initdb.d
  ports:
    - 5432:5432
```

The database files are persisted using a bind mount to `./postgres/data` on the host. This means the data survives container restarts but you need to manually delete that directory if you want a clean reset.

#### Building and running in production

```bash
# build and start all containers in the background
docker compose -f docker-compose.prod.yml up --build -d

# seed the database (first time only)
docker compose -f docker-compose.prod.yml exec api python db_init.py

# check everything is running
docker compose -f docker-compose.prod.yml ps
```

The API will be accessible on port 80 of the host machine.

---

# Use of AI

Claude was used during this deliverable to help proofread the documentation. The OpenAPI file, Dockerfile, docker-compose files, NGINX config, and Flask code were written by the team. AI was used to check whether they were complete and meet all the criteria of the deliverable 4.

# Resources allocation

| Task                                                     | Student            | Estimated Time |
| -------------------------------------------------------- | ------------------ | -------------- |
| OpenAPI documentation (openapi.yaml)                     | Sajjad Ghaeminejad | 16 hours       |
| Wiki documentation                                       | Sajjad Ghaeminejad | 3 hours        |
| Cloud deployment                                         | Sajjad Ghaeminejad | 4 hours        |
| Pre-deploy: Application server (Gunicorn, Nginx), Docker | Hieu Nguyen        | 10 hours       |
| Pre-deploy: Monitor and control system                   | Hieu nguyen        | 2 hours        |
| Review code and report, discuss issues                   | Hieu nguyen        | 4 hours        |
