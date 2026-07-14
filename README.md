# 🎯 Kubernetes Deployment with Helm

[![GitHub repo size](https://img.shields.io/github/repo-size/atulupadhyay2004/Helm)](https://github.com/atulupadhyay2004/Helm)
[![GitHub stars](https://img.shields.io/github/stars/atulupadhyay2004/Helm?style=social)](https://github.com/atulupadhyay2004/Helm/stargazers)

> A Helm chart for deploying containerized applications on Kubernetes — package, install, and upgrade with ease.

---

## 📋 Quick Overview

- **What**: Helm chart for Kubernetes deployments[reference:0]
- **Chart Name**: `node-app`[reference:1]
- **Type**: Application chart[reference:2]
- **Default Image**: `nginx:1.26`[reference:3]
- **Service Type**: NodePort[reference:4]
┌─────────────────────────────────────────────────────────────┐
│ HELM CHART (node-app) │
│ │
│ ┌────────────────────────────────────────────────────┐ │
│ │ Chart.yaml │ │
│ │ - name: node-app │ │
│ │ - version: 0.1.0 │ │
│ │ - appVersion: 1.16.0 │ │
│ └────────────────────────────────────────────────────┘ │
│ │ │
│ ▼ │
│ ┌────────────────────────────────────────────────────┐ │
│ │ values.yaml │ │
│ │ - replicaCount: 2 │ │
│ │ - image: nginx:1.26 │ │
│ │ - service: NodePort │ │
│ │ - livenessProbe: / │ │
│ └────────────────────────────────────────────────────┘ │
│ │ │
│ ▼ │
│ ┌────────────────────────────────────────────────────┐ │
│ │ Templates │ │
│ │ ├── deployment.yaml → Kubernetes Deployment │ │
│ │ ├── _helpers.tpl → Helper functions │ │
│ │ └── NOTES.txt → Post-install notes │ │
│ └────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
---

---

## 🔄 Workflow

```mermaid
flowchart LR
    A[Write Helm Chart] --> B[helm install node-app ./]
    B --> C[Helm renders templates]
    C --> D[K8s creates resources]
    D --> E[App Deployed ✅]
    
    F[Update values.yaml] --> G[helm upgrade node-app ./]
    G --> C

