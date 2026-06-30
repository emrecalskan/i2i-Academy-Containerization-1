# i2i Academy - Containerization Project

# Description

This repository contains the practical implementation for the Containerization homework assignment.

The primary objective of this project is to understand the core fundaments of containerization by containerizing and deploying a static web application.
The assignment ensures that the application environment remains identical, seamless, and reproducible across both the local development environment and a Cloud Virtual Machine(VM),
effectively eliminating environment specific configuration discrepancies


 # Technologies Used

* **Docker:** Utilized for creating light-weight application isolation and packaging the environment.
* **Docker Compose:** Employed to manage, configure, and orchestrate the service lifecycle with a single configuration file.
* **Nginx (`nginx:latest`):** A high-performance, lightweight web server configuration used to serve the static content.
* **HTML5:** Used to build the custom static webpage displayed upon successful deployment.

# Project Structure

This repository exclusively contains the operational source code and configuration files.
The traning instruction documents are omitted to maintain a professional portfolia standard.

* `index.html`: Contains the custom static HTML webpage rendered by the container
* `docker-compose.yml`: The deployment manifest specifying image definitions, port mapping and volume mounts.

# Execution & Deployment Guide

Follow the instructions below to deploy and verify the application environment.

###  Local Environment Setup
To build, configure, and launch the Nginx web server service in detached (background) mode, execute the following command in your terminal:

- Bash
docker compose up -d

### Verification
To verify that the container is active, healthy, and properly binding the designated ports, list the running containers using:

- Bash
docker ps
Once verified, open your web browser and navigate to the application endpoint:

- Plaintext
http://localhost:8080
Note: If port 8080 conflicts with an existing service on your local system, you may modify the host port mapping within the docker-compose.yml file.

# Cloud Deployment
Following successful local verification, the identical configuration was replicated and deployed onto a Cloud Virtual Machine (VM). 
Due to Docker's environment parity advantages, the system maintains identical behavior on the cloud infrastructure as observed on localhost.

# Tearing Down the Application
To safely stop the active containers, release the allocated ports, and clean up the environment networks, execute:

- Bash
docker compose down

