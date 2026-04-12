# 🚀 Kubernetes Deployment — MongoDB & Mongo-Express

> A lightweight Kubernetes setup demonstrating persistent storage for a MongoDB database and a Mongo-Express UI.

## 🏗️ Architecture Flow

<p align="center">
  <img src="./images/MongoDB_Arch_Flow.png" width="850">
</p>

## ⚙️ Deployment Flow

<p align="center">
  <img src="./images/MongoDB_Deployment_Flow.png" width="850">
</p>

## 📌 Project Overview
- This project deploys **MongoDB** and **Mongo-Express** on Kubernetes using a clean and modular structure.  
- MongoDB uses **PersistentVolume + PersistentVolumeClaim** to ensure data remains intact even during pod restarts.  
- Configuration is managed through a **ConfigMap**, while credentials are securely stored using **Secrets**.  
- Mongo-Express connects internally to MongoDB via a ClusterIP Service, ensuring secure backend communication.

## 🎯 What This Project Demonstrates
- Managing persistent storage for databases on Kubernetes.  
- Clean separation of configuration and sensitive data
- Internal service-to-service communication
- Utilizing a Deployment with single-replica persistence (Ideal for Minikube/Dev environments).

> **Note:** This project uses `kind: Deployment` to manage the MongoDB pod, which is suitable for standalone instances in development/Minikube environments. For production clusters requiring high availability and replication, a `StatefulSet` would be the recommended approach. 
