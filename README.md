
# AWS EKS NGINX Deployment Project

## Project Overview

This project demonstrates deploying an NGINX web application
on Amazon Elastic Kubernetes Service (EKS).

The application runs inside Kubernetes Pods and uses an AWS
Elastic Load Balancer to provide external access.

## Technologies Used

- AWS EC2
- Amazon EKS
- Amazon Linux 2023
- Kubernetes
- Docker / NGINX Container Image
- eksctl
- kubectl
- AWS Elastic Load Balancer
- Git and GitHub

## Architecture

User / Browser
      |
AWS Elastic Load Balancer
      |
Amazon EKS Cluster
      |
Kubernetes Service
      |
NGINX Deployment
      |
Three NGINX Pods

## Implementation Steps

1. Created an Amazon Linux EC2 management instance.
2. Installed AWS CLI, kubectl and eksctl.
3. Created an Amazon EKS cluster.
4. Created a managed EC2 worker node group.
5. Configured kubectl to connect to EKS.
6. Created a Kubernetes Deployment.
7. Deployed three NGINX replicas.
8. Exposed the application using a LoadBalancer service.
9. Verified the application using the external load balancer DNS.

## Deployment Commands

Create EKS cluster:
eksctl create cluster

Check nodes:
kubectl get nodes

Deploy NGINX:
kubectl apply -f k8s/nginx-deployment.yaml

Create LoadBalancer:
kubectl apply -f k8s/nginx-service.yaml

Check Pods:
kubectl get pods

Check Services:
kubectl get svc

## Expected Result

The NGINX application becomes accessible through
the AWS Load Balancer DNS endpoint.

## Author

DevOps Project Portfolio
