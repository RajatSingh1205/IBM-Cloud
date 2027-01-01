# Setting Up a Local Kubernetes Cluster with Minikube

This document covers starting a single-node Kubernetes cluster with Minikube, checking its status and verifying the `kubectl` installation.

## Environment

| Component | Version |
|---|---|
| OS | Windows 11 Home 26H2 |
| Minikube | v1.39.0 |
| Driver | Docker |
| Kubernetes | v1.37.0 |
| Container runtime | containerd 2.3.4 |
| kubectl (client) | v1.32.2 |
| Kustomize | v5.5.0 |

## Prerequisites

- Docker Desktop, installed and running
- Minikube
- kubectl

## 1. Start the cluster

```bash
minikube start
```

An existing `minikube` profile was present, so Minikube restarted its Docker container, verified the Kubernetes components and enabled the `storage-provisioner` and `default-storageclass` addons. It also set `kubectl` to use the `minikube` cluster.

## 2. Check the cluster status

```bash
minikube status
```

The host, kubelet and apiserver should show `Running`, and kubeconfig should show `Configured`.

![Starting Minikube and checking its status](Screenshot%202026-12-30%20211518.png)

## 3. Verify kubectl

```bash
kubectl version --client
```

This prints the client and Kustomize versions.

![kubectl client version](Screenshot%202026-12-30%20211609.png)

For more detail, such as the build date, Git commit and platform:

```bash
kubectl version --client --output=yaml
```

![kubectl client version in YAML format](Screenshot%202026-12-30%20211750.png)

## Issue noticed: kubectl version mismatch

`minikube start` warned that the installed `kubectl` (v1.32.2, from Docker Desktop) may be incompatible with Kubernetes v1.37.0. Kubernetes supports a `kubectl` that is within one minor version of the cluster.

To use a matching version, run `kubectl` through Minikube:

```bash
minikube kubectl -- get pods -A
```

## Stop the cluster

```bash
minikube stop
```
