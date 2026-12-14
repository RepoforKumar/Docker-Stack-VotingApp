# Containerized Voting Application

A hands-on DevOps project demonstrating how a distributed application can be built and operated with Docker Compose, Docker Swarm, and Kubernetes.

> **Project origin:** This repository is based on the [Docker Samples Example Voting App](https://github.com/dockersamples/example-voting-app). The application components and their original implementation belong to the upstream project and its contributors. This repository is maintained as a learning and portfolio project, with deployment configuration and operational concepts documented here.

## Project overview

The application lets users vote between two options and displays live results. It uses separate services for the voting interface, message queue, background processing, database, and results interface.

## Architecture

| Component | Technology | Responsibility |
|---|---|---|
| Vote | Python / Flask | Accepts votes from users |
| Queue | Redis | Temporarily holds incoming votes |
| Worker | .NET | Reads votes and writes them to the database |
| Database | PostgreSQL | Persists vote data |
| Results | Node.js | Displays voting results |

The Compose configuration separates public-facing services from backend services using front-tier and back-tier networks. PostgreSQL data is stored in a named volume.

## Repository structure

    .
    ├── README.md
    └── example-voting-app/
        ├── docker-compose.yml
        ├── docker-compose.images.yml
        ├── docker-stack.yml
        ├── healthchecks/
        ├── k8s-specifications/
        ├── vote/
        ├── worker/
        ├── result/
        └── seed-data/

## Run locally with Docker Compose

Prerequisites: Docker Engine or Docker Desktop with the Docker Compose plugin.

From the application directory:

    cd example-voting-app
    docker compose up --build

Open the application:
- Voting interface: http://localhost:5000
- Results interface: http://localhost:5001

To stop the services:

    docker compose down

To stop the services and remove the PostgreSQL named volume (this deletes the stored voting data):

    docker compose down --volumes

Optional: run the seed service using its Compose profile:

    docker compose --profile seed up --build

## Docker Swarm deployment

Initialize a Swarm on a suitable Docker host if one is not already active:

    docker swarm init

Deploy the stack from the application directory:

    docker stack deploy --compose-file docker-stack.yml voting
    docker stack services voting

Remove the stack:

    docker stack rm voting

The Swarm file defines replicated vote and worker services and separates frontend and backend networks.

## Kubernetes manifests

The k8s-specifications/ directory contains Deployment and Service manifests for the application components.

Apply the manifests:

    kubectl apply -f k8s-specifications/
    kubectl get deployments,services,pods

Remove the resources:

    kubectl delete -f k8s-specifications/

Review the manifests before deploying to a shared or production cluster. In particular, the sample database manifest uses a demo password and an ephemeral emptyDir volume; it is not a production persistence or secrets-management configuration.

## DevOps concepts demonstrated

- Multi-container application orchestration with Docker Compose
- Container image builds using service-specific Dockerfiles
- Service discovery and communication over Docker networks
- Health checks and dependency readiness conditions
- Persistent storage using Docker volumes
- Docker Swarm stack deployment and replica configuration
- Kubernetes Deployments and Services
- Basic operational inspection and teardown commands

## Important security and production notes

This is a learning/demo application, not a production-ready reference architecture.

- Replace sample credentials and move secrets out of manifests and Compose files before any shared deployment.
- Use persistent storage appropriate to the target environment for PostgreSQL.
- Pin and regularly update container image versions; review base-image and runtime support.
- Add resource requests/limits, access controls, ingress/TLS, monitoring, backups, and recovery procedures before production use.
- Do not expose database or internal service ports publicly.

## Attribution

Application source: [Docker Samples – Example Voting App](https://github.com/dockersamples/example-voting-app).

This portfolio repository retains upstream licensing and attribution. Refer to example-voting-app/LICENSE for the applicable license terms.
