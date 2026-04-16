# Kubernetes Deployment Pipeline Project

## Overview

This project demonstrates deployment of a containerized Node.js application using Kubernetes and Helm.

## Features

* Dockerized Node.js app
* Kubernetes Deployment & Service
* Helm-based deployment
* Horizontal Pod Autoscaler (HPA)
* Rolling updates (v1 → v2)

## Tech Stack

* Docker
* Kubernetes (Minikube)
* Helm
* Node.js

## Setup Steps

### 1. Clone Repository
```
git clone <your-repo-link>
cd k8s-project
```
### 2. Build Docker Image
```
docker build -t k8s-app:v1 .
```
### 3. Load Image into Minikube
```
minikube image load k8s-app:v1
```
### 4. Deploy Using Helm
```
helm install my-app ./k8s-app-chart
```
### 5. Enable Autoscaling
```
kubectl get hpa
```
### 6. Access Application
```
minikube service my-app-k8s-app-chart
```
### 7. Rolling Update
```
docker build -t k8s-app:v2 .
minikube image load k8s-app:v2
helm upgrade my-app ./k8s-app-chart
```
## Learning Outcomes

* Kubernetes deployment lifecycle
* Helm templating basics
* Debugging real-world issues
* Service-to-pod networking
