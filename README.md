# Stock RAVA - Docker Deployment

Complete Docker setup for **Stock RAVA** (Risk And Volatility Analysis Dashboard) - a web application for comprehensive stock volatility and risk analysis.

## Table of Contents

### For End Users 👥
1. [Quick Start](#quick-start) 🚀
2. [Prerequisites](#prerequisites)
3. [Running the Application](#running-the-application)
4. [Accessing the Application](#accessing-the-application)
5. [Troubleshooting](#troubleshooting)

### For Developers 👨‍💻
6. [Docker Build Process](#docker-build-process)
7. [Configuration](#configuration)
8. [Development Mode](#development-mode)
9. [Customization](#customization)
10. [Deployment](#deployment)

---

## Quick Start 🚀

**Get Stock RAVA running in 3 commands:**

### Step 1: Clone the Repository

**Using Git:**
```bash
git clone <repository-url>
cd stock_rava_docker
```

**Or download as ZIP:**
- Click "Download ZIP" from the repository
- Extract the archive
- Navigate to the `stock_rava_docker` directory

### Step 2: Start the Application

```bash
docker-compose up -d
```

**Note:** On first run, this will automatically build the Docker image (takes 2-5 minutes). Subsequent starts are instant.

### Step 3: Access the Application

Open your browser and navigate to:
```
http://localhost:8501
```

**That's it!** The application is now running in a Docker container.

**To stop:**
```bash
docker-compose down
```

### First-Time Setup

If this is your first time running the application:

1. **Ensure Docker is running:**
   ```bash
   docker ps
   # Should not show errors
   ```

2. **Start the application (builds automatically on first run):**
   ```bash
   docker-compose up -d
   ```
   This will automatically build the Docker image on first run, which downloads the base Python image and installs dependencies. This may take 2-5 minutes.

3. **Check if it's running:**
   ```bash
   docker-compose ps
   # Should show "Up" status
   ```

4. **View logs to verify:**
   ```bash
   docker-compose logs -f
   # Press Ctrl+C to exit log view
   ```

**Alternative:** If you prefer to build explicitly before starting:
```bash
docker-compose build  # Build first
docker-compose up -d  # Then start
```

---

## Project Structure

After cloning/downloading, your directory structure will be:

```
stock_rava_docker/
├── Dockerfile              # Docker image configuration
├── docker-compose.yml      # Docker Compose configuration
├── Stock_RAVA.py           # Main application file
├── requirements_app.txt    # Python dependencies
├── .dockerignore          # Files excluded from Docker build
└── README.md              # This file
```

**Required files for Docker deployment:**
- ✅ `Dockerfile` - Builds the container image
- ✅ `docker-compose.yml` - Orchestrates the container
- ✅ `Stock_RAVA.py` - Application code
- ✅ `requirements_app.txt` - Python package dependencies

**Optional files:**
- `.dockerignore` - Optimizes build context (recommended)
- `README.md` - Documentation (you're reading it!)

---

## Prerequisites

### Required Software

Before you begin, ensure you have:

- **Docker** (version 20.10 or higher)
- **Docker Compose** (version 2.0 or higher)
- **Git** (optional, only if cloning via git)
- **Internet connection** (for downloading Docker images and Python packages)

### System Requirements

- **Operating System:** Linux, macOS, or Windows (with WSL2 for Windows)
- **RAM:** Minimum 512 MB (1 GB recommended)
- **Disk Space:** ~1 GB for Docker images and dependencies
- **Network:** Internet access for initial setup

### Installing Docker

**Ubuntu/Debian:**
```bash
sudo apt-get update
sudo apt-get install docker.io docker-compose
sudo systemctl start docker
sudo systemctl enable docker
```

**macOS:**
- Download [Docker Desktop](https://www.docker.com/products/docker-desktop)

**Windows:**
- Download [Docker Desktop](https://www.docker.com/products/docker-desktop)

**Verify installation:**
```bash
docker --version
docker-compose --version
```

---

## Running the Application

### Method 1: Docker Compose (Recommended)

**Start the application:**
```bash
docker-compose up -d
```

**View logs:**
```bash
docker-compose logs -f
```

**Stop the application:**
```bash
docker-compose down
```

**Restart the application:**
```bash
docker-compose restart
```

**Check status:**
```bash
docker-compose ps
```

**Check container health:**
```bash
docker-compose ps
# Look for "healthy" status

# Or check health directly
docker inspect stock-rava | grep -A 10 Health
```

**Access container shell (for debugging):**
```bash
docker-compose exec stock-rava bash
# Or
docker exec -it stock-rava bash
```

**Monitor resource usage:**
```bash
docker stats stock-rava
```

### Method 2: Manual Docker Build

**Build the image:**
```bash
docker build -t stock-rava .
```

**Run the container:**
```bash
docker run -d \
  --name stock-rava \
  -p 8501:8501 \
  --restart unless-stopped \
  stock-rava
```

**View logs:**
```bash
docker logs -f stock-rava
```

**Stop the container:**
```bash
docker stop stock-rava
docker rm stock-rava
```

---

## Accessing the Application

Once the container is running:

1. **Open your web browser**
2. **Navigate to:** `http://localhost:8501`
3. **You should see** the Stock RAVA dashboard

### What You'll See

- **Risk And Volatility Analysis Dashboard**
- Stock ticker analysis interface
- Charts and metrics for financial data
- Interactive Streamlit web interface

### Network Access

By default, the application is accessible on:
- **Local machine:** `http://localhost:8501`
- **Network:** `http://<your-ip>:8501` (if firewall allows)

---

## Troubleshooting

### Container won't start

**Check Docker is running:**
```bash
docker ps
```

**Check logs:**
```bash
docker-compose logs
# or
docker logs stock-rava
```

**Check port availability:**
```bash
# Check if port 8501 is in use
netstat -tuln | grep 8501
# or
ss -tuln | grep 8501
```

**Kill process using port (if needed):**
```bash
# Linux
sudo lsof -ti :8501 | xargs kill -9

# Or change port in docker-compose.yml
```

### Application not accessible

**Verify container is running:**
```bash
docker-compose ps
# Should show "Up" status
```

**Check container logs:**
```bash
docker-compose logs stock-rava
```

**Test connection:**
```bash
curl http://localhost:8501
# Should return HTML
```

**Check firewall:**
- Ensure port 8501 is not blocked
- For local access, firewall usually not needed

### Container keeps restarting

**Check logs for errors:**
```bash
docker-compose logs --tail=50 stock-rava
```

**Check container status:**
```bash
docker-compose ps
# Look for restart count and status
```

**Common issues:**
- Port conflict (change port in docker-compose.yml)
- Memory issues (check `docker stats stock-rava`)
- Application errors (check logs)
- Health check failures (check health status)
- Insufficient disk space (check `docker system df`)

**Debug restart loop:**
```bash
# View last 100 lines of logs
docker-compose logs --tail=100 stock-rava

# Check container exit code
docker inspect stock-rava | grep -A 5 State

# Run container interactively to see errors
docker-compose run --rm stock-rava bash
```

### Rebuild after changes

**Rebuild the image:**
```bash
docker-compose build --no-cache
docker-compose up -d
```

**Update application code:**

**If you cloned from git:**
```bash
# 1. Pull latest changes
git pull

# 2. Rebuild and restart
docker-compose up -d --build
```

**If you made local changes:**
```bash
# 1. Make changes to Stock_RAVA.py or requirements_app.txt
# 2. Rebuild the image
docker-compose build
# 3. Restart the container
docker-compose up -d
# Or in one command:
docker-compose up -d --build
```

**Clean up old images and containers:**
```bash
# Remove stopped containers
docker-compose down

# Remove unused images
docker image prune

# Remove all unused Docker resources
docker system prune

# Remove specific image
docker rmi stock-rava:latest
```

---

## Docker Build Process

### Understanding the Dockerfile

The Dockerfile creates a lightweight, secure container:

1. **Base Image:** `python:3.12-slim` (minimal Python 3.12)
2. **System Dependencies:** Installs `gcc` (required for some Python packages)
3. **Python Dependencies:** Installs from `requirements_app.txt`
4. **Security:** Runs as non-root user (`appuser` with UID 1000)
5. **Optimization:** Multi-layer caching for faster rebuilds
6. **Environment Variables:** 
   - `PYTHONUNBUFFERED=1` - Ensures Python output is not buffered
   - `PYTHONDONTWRITEBYTECODE=1` - Prevents creation of .pyc files
   - Streamlit server configuration variables
7. **Health Check:** Built-in health monitoring (checks every 30s)

### Build Options

**Standard build:**
```bash
docker build -t stock-rava .
```

**Build without cache:**
```bash
docker build --no-cache -t stock-rava .
```

**Build with specific tag:**
```bash
docker build -t stock-rava:v1.0.0 .
```

### Build Context and .dockerignore

The `.dockerignore` file excludes unnecessary files from the Docker build context, making builds faster and images smaller.

**Excluded from build:**
- Git files (`.git`, `.gitignore`)
- Documentation files (`*.md`, `README.md`)
- Logs and runtime files (`*.log`, `*.pid`, `__pycache__/`)
- Virtual environments (`venv/`, `.venv/`, `fintech_env/`)
- IDE files (`.vscode/`, `.idea/`)
- Docker files themselves (`Dockerfile`, `docker-compose.yml`, `.dockerignore`)
- Linux-specific files (`*.sh`, `*.service`, `*.desktop`)
- Images and test files

**Only included in image:**
- `Stock_RAVA.py` (main application)
- `requirements_app.txt` (dependencies)

**View what's being sent to Docker:**
```bash
# See build context size
du -sh .

# Test .dockerignore
docker build --no-cache -t test-build . 2>&1 | head -20
```

---

## Configuration

### Port Configuration

**Change port in docker-compose.yml:**
```yaml
services:
  stock-rava:
    ports:
      - "8502:8501"  # Host:Container
```

Then access at: `http://localhost:8502`

**Change port via environment variable:**
```yaml
services:
  stock-rava:
    environment:
      - STREAMLIT_SERVER_PORT=8502
    ports:
      - "8502:8502"
```

### Environment Variables

Available environment variables:

- `STREAMLIT_SERVER_PORT` - Port number (default: 8501)
- `STREAMLIT_SERVER_ADDRESS` - Bind address (default: 0.0.0.0)
- `STREAMLIT_SERVER_HEADLESS` - Headless mode (default: true)
- `PYTHONUNBUFFERED` - Python output buffering (default: 1, unbuffered)
- `PYTHONDONTWRITEBYTECODE` - Prevent .pyc files (default: 1)

**Set in docker-compose.yml:**
```yaml
services:
  stock-rava:
    environment:
      - STREAMLIT_SERVER_PORT=8501
      - STREAMLIT_SERVER_ADDRESS=0.0.0.0
      - STREAMLIT_SERVER_HEADLESS=true
```

### Network Configuration

The docker-compose.yml creates a custom bridge network (`stock-rava-network`) for container isolation. This is automatically configured and doesn't require manual setup.

**View network details:**
```bash
docker network inspect stock-rava-network
```

**Connect additional containers to the same network:**
```yaml
services:
  another-service:
    networks:
      - stock-rava-network
```

### Restart Policy

The container uses `restart: unless-stopped` policy:
- ✅ Automatically restarts on system reboot
- ✅ Automatically restarts if container crashes
- ❌ Won't restart if manually stopped with `docker stop`

**Change restart policy in docker-compose.yml:**
```yaml
services:
  stock-rava:
    restart: always  # Always restart (even if manually stopped)
    # or
    restart: on-failure  # Only restart on failure
```

### Health Check

The container includes a built-in health check that monitors the Streamlit application:

- **Interval:** Checks every 30 seconds
- **Timeout:** 10 seconds per check
- **Retries:** 3 attempts before marking unhealthy
- **Start Period:** 10 seconds grace period on startup

**Check health status:**
```bash
docker inspect stock-rava | grep -A 10 Health
# Or
docker-compose ps
```

**Health check endpoint:** `http://localhost:8501/_stcore/health`

### Resource Limits

**Set memory/CPU limits:**
```yaml
services:
  stock-rava:
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
        reservations:
          cpus: '0.5'
          memory: 256M
```

---

## Development Mode

### Volume Mounting for Development

**Mount source code for live editing:**
```yaml
services:
  stock-rava:
    volumes:
      - ./Stock_RAVA.py:/app/Stock_RAVA.py
    environment:
      - STREAMLIT_SERVER_RUN_ON_SAVE=true
```

**Run with volume mount:**
```bash
docker-compose up
```

Changes to `Stock_RAVA.py` will be reflected after Streamlit auto-reloads.

### Debug Mode

**Run with debug logging:**
```yaml
services:
  stock-rava:
    environment:
      - STREAMLIT_LOGGER_LEVEL=debug
```

**View detailed logs:**
```bash
docker-compose logs -f stock-rava
```

---

## Customization

### Custom Streamlit Configuration

Create `.streamlit/config.toml` in the project directory:

```toml
[server]
port = 8501
address = "0.0.0.0"
headless = true

[browser]
gatherUsageStats = false
```

**Mount config in docker-compose.yml:**
```yaml
services:
  stock-rava:
    volumes:
      - ./.streamlit:/app/.streamlit
```

### Adding Dependencies

**Update requirements_app.txt:**
```txt
streamlit>=1.28.0
pandas>=2.0.0
# ... add your package
new-package>=1.0.0
```

**Rebuild:**
```bash
docker-compose build
docker-compose up -d
```

---

## Deployment

### Production Deployment

**Recommended settings:**
```yaml
services:
  stock-rava:
    restart: always
    deploy:
      resources:
        limits:
          memory: 1G
        reservations:
          memory: 512M
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

### Docker Hub Publishing

**Build and tag:**
```bash
docker build -t yourusername/stock-rava:latest .
```

**Push to Docker Hub:**
```bash
docker login
docker push yourusername/stock-rava:latest
```

**Others can pull and run:**
```bash
docker pull yourusername/stock-rava:latest
docker run -d -p 8501:8501 yourusername/stock-rava:latest
```

### Cloud Deployment

**Docker Compose on cloud:**
- AWS ECS
- Google Cloud Run
- Azure Container Instances
- DigitalOcean App Platform

**Kubernetes:**
- Create deployment from Docker image
- Use service to expose port 8501
- Configure ingress for external access

---

## Architecture

### Container Structure

```
Container (stock-rava)
├── Python 3.12 Runtime
├── Application Dependencies
│   ├── streamlit
│   ├── pandas
│   ├── numpy
│   ├── matplotlib
│   ├── yfinance
│   ├── ffn
│   └── quantstats
├── Stock_RAVA.py (Application)
└── Port 8501 (Exposed)
```

### Network Flow

```
Browser Request
    ↓
Host Port 8501
    ↓
Container Port 8501
    ↓
Streamlit Server
    ↓
Stock_RAVA.py Application
    ↓
Response to Browser
```

---

## Best Practices

### Security

- ✅ Runs as non-root user
- ✅ Minimal base image (slim)
- ✅ No unnecessary packages
- ✅ Health checks enabled

### Performance

- ✅ Layer caching for faster builds
- ✅ Multi-stage builds (if needed)
- ✅ Resource limits configured
- ✅ Log rotation enabled

### Maintenance

- ✅ Auto-restart on failure
- ✅ Health checks for monitoring
- ✅ Log aggregation ready
- ✅ Easy updates (rebuild image)

---

## Common Commands Reference

| Task | Command |
|------|---------|
| **Start** | `docker-compose up -d` |
| **Stop** | `docker-compose down` |
| **Restart** | `docker-compose restart` |
| **View logs** | `docker-compose logs -f` |
| **Check status** | `docker-compose ps` |
| **Rebuild** | `docker-compose build` |
| **Remove everything** | `docker-compose down -v` |
| **Shell access** | `docker-compose exec stock-rava bash` |
| **Check health** | `docker inspect stock-rava | grep Health` |
| **Resource usage** | `docker stats stock-rava` |
| **Clean up** | `docker system prune` |
| **Update app** | `docker-compose up -d --build` |

---

## Support

### Getting Help

If you encounter issues:

- **Check logs:** `docker-compose logs stock-rava`
- **Verify container:** `docker-compose ps`
- **Test connection:** `curl http://localhost:8501`
- **Check Docker:** `docker ps`
- **View detailed logs:** `docker-compose logs --tail=100 stock-rava`
- **Check health status:** `docker inspect stock-rava | grep -A 10 Health`

### Known Issues

1. **Port already in use:** Change port in docker-compose.yml
2. **Permission errors:** Ensure Docker daemon is running and user is in docker group
3. **Build failures:** Check internet connection for package downloads
4. **Health check failures:** Container may need more time to start (increase start_period)
5. **Out of memory:** Check available memory with `docker stats` and adjust resource limits
6. **Container user issues:** Container runs as `appuser` (UID 1000) - ensure proper permissions if mounting volumes
7. **Git clone issues:** If cloning fails, ensure you have git installed and proper repository access
8. **File permissions after git clone:** All files should have correct permissions automatically, but if issues occur: `chmod +x` is not needed (no executable scripts in this repo)

### Container Details

**Container Name:** `stock-rava` (set in docker-compose.yml)

**Container User:** `appuser` (non-root, UID 1000) for security

**Working Directory:** `/app` inside container

**Network:** `stock-rava-network` (bridge network, automatically created)

**Image Size:** Approximately 500-800 MB (depending on dependencies)

---

## Frequently Asked Questions (FAQ)

### Q: Do I need to install Python on my system?
**A:** No! Python runs inside the Docker container. You only need Docker installed.

### Q: Can I run this without Docker?
**A:** This repository is specifically for Docker deployment. For non-Docker deployment, see the main Stock RAVA project.

### Q: How do I update to the latest version?
**A:** If you cloned from git: `git pull && docker-compose up -d --build`

### Q: Where is the data stored?
**A:** Data is downloaded on-demand from Yahoo Finance. No persistent storage is required.

### Q: Can I modify the application code?
**A:** Yes! Edit `Stock_RAVA.py`, then rebuild: `docker-compose up -d --build`

### Q: What if I get "port already in use" error?
**A:** Change the port in `docker-compose.yml` (e.g., `"8502:8501"`) or stop the process using port 8501.

### Q: How do I completely remove everything?
**A:** 
```bash
docker-compose down -v  # Remove container and volumes
docker rmi stock-rava  # Remove image (optional)
# Or remove all unused Docker resources:
docker system prune -a
```

### Q: Does `docker-compose up -d` build automatically?
**A:** Yes! On first run, it will automatically build the image if it doesn't exist. You can also build explicitly with `docker-compose build` first.

### Q: How long does the first build take?
**A:** Typically 2-5 minutes, depending on your internet connection speed. Subsequent starts are instant.

---

## License

Same license as the main Stock RAVA project.

---

**Last Updated:** 2024  
**Docker Version:** Tested with Docker 20.10+  
**Python Version:** 3.12  
**Repository:** Clone from git or download as ZIP

