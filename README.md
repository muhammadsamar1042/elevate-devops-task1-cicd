# elevate-devops-task1-cicd
Automate Code Deployment Using CI/CD Pipeline (GitHub Actions & Docker Hub)

This repository contains the complete implementation of Task 1 for the Elevate Labs DevOps Internship. The objective of this project is to build an automated CI/CD pipeline using GitHub Actions that tests a sample Node.js web application, builds a Docker container image, and automatically pushes it to Docker Hub whenever code is pushed to the `main` branch.

## Step-by-Step Implementation Workflow

### 1. Docker Hub Account & Personal Access Token Setup
- Created and logged into my Docker Hub account (`muhammadsamar`).
- Generated a Personal Access Token with Read, Write, Delete repository permissions so that GitHub Actions can authenticate securely without exposing my account password.

### 2. GitHub Repository Creation
- Created a new public GitHub repository named `elevate-devops-task1-cicd`.

### 3. Securing Credentials with GitHub Repository Secrets
- Navigated to **Settings > Secrets and variables > Actions** inside the GitHub repository.
- Added two encrypted secrets:
  - `DOCKERHUB_USERNAME`: My Docker Hub username (`muhammadsamar`).
  - `DOCKERHUB_TOKEN`: My Docker Hub Personal Access Token.
- **Why this was done:** Storing credentials as encrypted GitHub Secrets ensures that my Docker Hub account cannot be accessed or misused by anyone viewing the public repository, while still allowing the automated pipeline to push images safely.

### 4. Creating the Sample Node.js Application & Dockerfile
- Created the core application and containerization files in the repository:
  - `package.json`: Configured the `nodejs-demo-app` metadata along with `start` and `test` scripts.
  - `index.js`: Built a lightweight Node.js HTTP server listening on port `3000` that responds with `"Hello from Node.js CI/CD Pipeline!"`.
  - `Dockerfile`: Defined the container build instructions using the `node:20-alpine` base image, installing dependencies, exposing port `3000`, and running `npm start`.

### 5. Configuring the GitHub Actions CI/CD Workflow (`.github/workflows/main.yml`)
- Created `.github/workflows/main.yml` triggered on every push to the `main` branch.
- Configured the `test-build-push` job on `ubuntu-latest` to perform:
  1. Checkout Code (`actions/checkout@v4`)
  2. Setup Node.js v20 (`actions/setup-node@v4`)
  3. Run Tests (`npm test`)
  4. Docker Hub Login (`docker/login-action@v3`)
  5. Build & Push Docker Image (`docker/build-push-action@v6`) tagged as `muhammadsamar/nodejs-demo-app:latest`

## Troubleshooting & Bug Fix Log

- **Issue Encountered:** During the initial workflow run, the pipeline failed at the job setup stage with the following error:
  `Error: Unable to resolve action docker/setup-buildx, repository not found`
- **Root Cause:** The workflow referenced `docker/setup-buildx@v3` instead of the valid action repository (`docker/setup-buildx-action`), and since GitHub's `ubuntu-latest` runner already comes pre-configured with Docker Buildx support, that extra step was unnecessary.
- **Resolution:** Removed the invalid `docker/setup-buildx@v3` step from `.github/workflows/main.yml` and updated the build-and-push step to `docker/build-push-action@v6`. After committing the fix, the workflow executed cleanly and completed with a green checkmark (✓).

## Verification & Proof of Deployment
Verified on Docker Hub (`hub.docker.com/u/muhammadsamar`) that the image `muhammadsamar/nodejs-demo-app:latest` was successfully built and pushed by the GitHub Actions pipeline.

Uploaded the verification screenshot directly into this GitHub repository as `demo_app_image.png` alongside the source code and workflow files.

![Docker Hub Deployment Proof](demo_app_image.png)
