# Hello World - ITIncite

A simple Hello World web application designed to run in a Docker container behind an nginx proxy.

## Overview

This project serves a basic HTML page with a modern design at `https://hello.itincite.com`. It's built to integrate with an existing nginx proxy manager setup.

## Features

- Clean, responsive HTML page
- Modern CSS with gradient background and glassmorphism effects
- Real-time timestamp display
- Docker containerization using nginx:alpine
- Health checks for container monitoring
- Integration with existing nginx proxy network

## Quick Start

### Prerequisites

- Docker and Docker Compose installed
- Existing nginx proxy manager network (`web_proxy_network`)

### Deployment

1. Clone the repository
2. Build and run the container:
   ```bash
   docker-compose up -d
   ```

The application will be available on port 3000 and should be proxied through your nginx proxy manager to `https://hello.itincite.com`.

## Project Structure

```
.
├── index.html           # Main HTML page
├── Dockerfile          # Docker configuration
├── docker-compose.yml  # Docker Compose setup
└── README.md          # This file
```

## Configuration

The application runs on port 3000 internally (mapped from container port 80) and connects to the existing `web_proxy_network` for nginx proxy integration.

### Nginx Proxy Manager Setup

Configure your nginx proxy manager to:
- Point `hello.itincite.com` to `hello-world-app:80`
- Enable SSL/TLS certificates
- Set up appropriate caching headers if desired

## Health Monitoring

The container includes a health check that verifies the nginx server is responding on port 80 every 30 seconds.

## Development

To modify the application:
1. Edit `index.html` for content changes
2. Rebuild the Docker image: `docker-compose build`
3. Restart the container: `docker-compose up -d`

## Contributing

This is a learning project for getting familiar with VS Code and Claude Code integration with GitHub workflows.