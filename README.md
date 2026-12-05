# Home Lab Docker Compose

A collection of Docker Compose configurations for running and managing services in a home lab environment.

## Overview

This repository contains Docker Compose files to deploy, manage, and maintain various self-hosted services commonly used in a home lab setup. Each service or stack is organized in its own directory with a dedicated `docker-compose.yml` file.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/) (v2 or later recommended)
- A Linux-based host (or compatible environment) with sufficient resources

## Directory Structure

```
.
├── README.md
├── service-name/
│   ├── docker-compose.yml
│   ├── .env.example
│   └── README.md          # Optional service-specific notes
├── another-service/
│   └── docker-compose.yml
└── ...
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd <repo-name>
   ```

2. Navigate to a service directory:
   ```bash
   cd service-name
   ```

3. (Optional) Copy and customize environment variables:
   ```bash
   cp .env.example .env
   # Edit .env with your preferred settings
   ```

4. Start the stack:
   ```bash
   docker compose up -d
   ```

5. Check logs or status:
   ```bash
   docker compose logs -f
   docker compose ps
   ```

## Managing Services

- **Start**: `docker compose up -d`
- **Stop**: `docker compose down`
- **Restart**: `docker compose restart`
- **Update images**: `docker compose pull && docker compose up -d`
- **View logs**: `docker compose logs -f`

## Notes

- Review each `docker-compose.yml` and any accompanying `.env` files before deploying.
- Volumes and networks are typically defined per stack; adjust as needed for your environment.
- Consider using a reverse proxy (e.g., Traefik, Nginx Proxy Manager, or Caddy) for external access.
- Keep Docker and images updated for security.

## Contributing

Feel free to open issues or pull requests for improvements, new service configurations, or documentation updates.

## License

This project is licensed under the MIT License — see the LICENSE file for details (add one if needed).
