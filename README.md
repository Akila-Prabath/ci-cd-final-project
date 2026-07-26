# CI/CD Final Project

> Final Project for the **IBM Continuous Integration and Continuous Delivery (CI/CD)** course.

This project demonstrates the implementation of a complete **Continuous Integration and Continuous Delivery (CI/CD)** pipeline for a Node.js application using modern DevOps tools and practices.

## Repository

**Project Name:** `ci-cd-final-project`

---

# Project Overview

This project automates the software delivery lifecycle by integrating:

- Git & GitHub
- GitHub Actions
- ESLint
- Jest
- Docker
- Tekton Pipelines
- OpenShift Pipelines
- Kubernetes
- Infrastructure as Code (YAML)

The pipeline automatically performs code quality checks, unit testing, container image creation, and deployment to OpenShift.

---

# Technologies Used

| Category | Technology |
|-----------|------------|
| Language | JavaScript (Node.js) |
| Framework | Express.js |
| Version Control | Git & GitHub |
| Continuous Integration | GitHub Actions |
| Code Quality | ESLint |
| Testing | Jest |
| Containerization | Docker |
| CI/CD Pipeline | Tekton |
| Platform | OpenShift |
| Container Orchestration | Kubernetes |
| Infrastructure as Code | YAML |

---

# Features

- RESTful Counter API
- Health Check Endpoint
- Logging Middleware
- Helmet Security
- CORS Support
- Jest Unit Testing
- ESLint Code Linting
- Docker Containerization
- GitHub Actions CI Workflow
- Tekton Tasks
- OpenShift Pipeline
- Automated Deployment

---

# API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/` | Service Information |
| GET | `/health` | Health Check |
| GET | `/counters` | List Counters |
| POST | `/counters/:name` | Create Counter |
| GET | `/counters/:name` | Read Counter |
| PUT | `/counters/:name` | Increment Counter |
| DELETE | `/counters/:name` | Delete Counter |

---

# Project Structure

```
.
├── .github/
│   └── workflows/
│       └── ci.yml
├── .tekton/
│   └── tasks.yml
├── src/
├── tests/
├── Dockerfile
├── package.json
└── README.md
```

---

# CI/CD Pipeline

The implemented CI/CD pipeline performs the following stages:

1. Checkout Source Code
2. Install Dependencies
3. Run ESLint
4. Execute Jest Tests
5. Build Docker Image
6. Push Image to OpenShift Registry
7. Deploy Application to OpenShift

---

# GitHub Actions Workflow

The GitHub Actions workflow automatically runs whenever code is pushed to the repository.

It performs:

- Checkout
- Node.js Setup
- Dependency Installation
- ESLint
- Jest Tests

### Workflow Result

![GitHub Actions Validation](./assets/cicd-github-validate(.png).png)

---

# Tekton Pipeline

The OpenShift Pipeline executes the following tasks:

- Cleanup
- Git Clone
- ESLint
- Jest Test
- Buildah Image Build
- Deploy Application

### Successful Pipeline Run

![Pipeline Success](./assets/oc-pipelines-oc-green.png)

---

# Persistent Volume Claim (PVC)

The pipeline uses a Persistent Volume Claim (PVC) as shared workspace storage.

### PVC Configuration

- Name: **oc-lab-pvc**
- Storage Class: **skills-network-learner**
- Capacity: **1 GiB**

![PVC Details](./assets/oc-pipelines-console-pvc-details.png)

---

# Docker

Build locally:

```bash
docker build -t cicd-app .
```

Run:

```bash
docker run -p 8000:8000 cicd-app
```

---

# Local Development

Clone the repository

```bash
git clone https://github.com/Akila-Prabath/ci-cd-final-project.git
```

Install dependencies

```bash
npm install
```

Run the application

```bash
npm start
```

---

# Running Tests

Run Jest

```bash
npm test
```

Run ESLint

```bash
npm run lint
```

---

# Learning Outcomes

This project provided practical experience with:

- Continuous Integration (CI)
- Continuous Delivery (CD)
- GitHub Actions
- Tekton Tasks
- OpenShift Pipelines
- Kubernetes
- Docker
- Infrastructure as Code
- YAML-based Pipeline Automation
- Automated Testing
- Automated Deployment

---

# Course

**IBM Continuous Integration and Continuous Delivery (CI/CD)**

Final Project completed on Coursera.

---

# Author

**Akila Prabath**

- GitHub: https://github.com/Akila-Prabath
- LinkedIn: https://www.linkedin.com/in/akila-prabath

---

# License

This project was developed for educational purposes as part of the IBM Continuous Integration and Continuous Delivery (CI/CD) course.
