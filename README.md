
# aws-cicd-infra-demo
This repository demonstrates a complete CI/CD pipeline deploying a microservice application on AWS EKS, with infrastructure provisioning using Terraform, security scanning using Checkov, and monitoring using Prometheus &amp; Grafana. The CI/CD is handled through Jenkins, and Docker images are stored in Docker Hub.
# 3-Tier DevSecOps Project

This repository contains a simple Node.js API and a React client used for a user management demo. Follow the steps below to get the project running locally.

## Setup

1. Install Node.js (version 18 or later is recommended).
2. Install dependencies for both the API and client:

   ```bash
   cd api && npm install
   cd ../client && npm install
   ```

3. Start the API server:

   ```bash
   cd api
   npm start
   ```

4. In a separate terminal, start the React client:

   ```bash
   cd client
   npm start
   ```

5. Open `http://localhost:3000` in your browser to use the application.

The client now displays an animated banner welcoming you to **DevOps Shack**.

