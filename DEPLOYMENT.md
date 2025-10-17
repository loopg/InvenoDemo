# Docker Deployment Guide

This guide explains how to deploy the AI Dashboard application using Docker.

## Prerequisites

- Docker installed on your system ([Get Docker](https://docs.docker.com/get-docker/))

## Quick Start - Local Testing

1. **Build the Docker image:**
   ```bash
   docker build -t ai-dashboard .
   ```

2. **Run the container:**
   ```bash
   docker run -d \
     --name ai-dashboard \
     -p 5000:5000 \
     -e NODE_ENV=production \
     -e PORT=5000 \
     ai-dashboard
   ```

3. **View logs:**
   ```bash
   docker logs -f ai-dashboard
   ```

4. **Stop the container:**
   ```bash
   docker stop ai-dashboard
   docker rm ai-dashboard
   ```

## Environment Variables

The application uses these environment variables:

- `PORT` - Port the application runs on (default: 5000)
- `NODE_ENV` - Environment mode (automatically set to `production` in Dockerfile)
- `DATABASE_URL` - Database connection string (if using external database)

**Note:** Most platforms will automatically set PORT for you. You typically only need to configure DATABASE_URL if using an external database.

## Deployment to Cloud Platforms (Docker-Only)

All major platforms support Docker deployments. Just push your code and they'll automatically detect and use the Dockerfile.

### Deploying to Railway (Recommended)

**Method 1: Web Dashboard (Easiest)**
1. Go to [Railway](https://railway.app)
2. Click "New Project" → "Deploy from GitHub repo"
3. Select your repository
4. Railway will automatically detect the Dockerfile and deploy
5. Your app will be live at a Railway URL

**Method 2: CLI**
1. Install Railway CLI:
   ```bash
   npm i -g @railway/cli
   ```

2. Login and deploy:
   ```bash
   railway login
   railway link
   railway up
   ```

### Deploying to Render

1. Go to [Render](https://render.com) and create a new Web Service
2. Connect your GitHub repository
3. Render auto-detects the Dockerfile
4. Configuration:
   - **Environment**: Docker
   - **Dockerfile Path**: `./Dockerfile` (should be auto-detected)
   - **Port**: 5000 (should be auto-detected from EXPOSE)
5. Click "Create Web Service"

### Deploying to Fly.io

1. Install Fly CLI:
   ```bash
   curl -L https://fly.io/install.sh | sh
   ```

2. Login and launch:
   ```bash
   fly auth login
   fly launch
   ```

3. Deploy:
   ```bash
   fly deploy
   ```

### Deploying to DigitalOcean App Platform

1. Go to [DigitalOcean App Platform](https://cloud.digitalocean.com/apps)
2. Click "Create App" and connect your repository
3. DigitalOcean will automatically detect the Dockerfile
4. Configure environment variables in the settings
5. Deploy

### Deploying to AWS ECS/Fargate

1. Build and tag the image:
   ```bash
   docker build -t ai-dashboard .
   docker tag ai-dashboard:latest <your-ecr-repo>:latest
   ```

2. Push to Amazon ECR:
   ```bash
   aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <your-ecr-repo>
   docker push <your-ecr-repo>:latest
   ```

3. Create an ECS task definition and service using the pushed image

## Health Check

The application includes a health check endpoint that runs every 30 seconds:
- **Endpoint**: `/api/workers`
- **Expected Status**: 200 OK

## Troubleshooting

### Container won't start
```bash
# Check logs
docker logs ai-dashboard

# Check if port is already in use
lsof -i :5000  # On Mac/Linux
netstat -ano | findstr :5000  # On Windows
```

### Build fails
```bash
# Clear Docker cache and rebuild
docker build --no-cache -t ai-dashboard .
```

### Application can't connect to database
- Ensure DATABASE_URL environment variable is set correctly
- Check if database is accessible from the container network
- For local development, use host.docker.internal instead of localhost

## Production Considerations

1. **Use Environment Variables**: Never hardcode sensitive data
2. **Set Up Monitoring**: Use tools like Datadog, New Relic, or CloudWatch
3. **Configure Logging**: Set up centralized logging (e.g., ELK stack)
4. **Enable HTTPS**: Use a reverse proxy like Nginx or Traefik
5. **Database**: Use a managed database service for production
6. **Scaling**: Configure container orchestration (Kubernetes, ECS, etc.)

## Multi-Stage Build

The Dockerfile uses a multi-stage build:
- **Builder stage**: Installs all dependencies and builds the application
- **Runner stage**: Only includes production dependencies and built artifacts

This results in a smaller final image (~150-200MB vs ~500MB+).

## Support

For issues or questions, please open an issue on the GitHub repository.

