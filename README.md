# Event Booking – Dockerized 3-tier app

How to run the App with Compose, Swarm and Kubernetes

The images are already in docker hub. Here are only the compose, swarm and kubernetes setup files

Accounts

ADMIN
Username: admin Password: adminpass

Demo User
Username: demo Password: demo


Database: User -> 'events' Password -> 'events' Database -> 'eventsdb'

# 1. Docker Compose

```bash
docker compose up -d
```

Open http://localhost:8080. First time takes a minute waiting,
for the backend to become healthy

```bash
docker compose down      # Stops the containers, persitent data
docker compose down -v   # deletes the database too
```

# 2. Docker Swarm

2 replicas frontend 
3 replicas backend 
1 database
Uses port 8080, so compose down before deploying swarm.

```bash
docker swarm init                          # Only the frist time
docker stack deploy -c stack.yml events
docker service ls                          # wait for 3/3, 2/2 and 1/1
```

Open http://localhost:8080.

```bash
docker service scale events_backend=5      # Change replicas
docker stack rm events                     # shutdown, persistent data
```

# 3. Kubernetes (minikube)

3 pods frontend
3 pods backend  
PostgreSQL with replication (1 primary, 2 standby).
Requires one time instalation of the operator CloudNativePG that manages the database


```bash
minikube start

#Only for thr first time (installs CloudNativePG)
kubectl apply --server-side -f https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/release-1.31/releases/cnpg-1.31.0.yaml
kubectl rollout status deployment/cnpg-controller-manager -n cnpg-system

kubectl apply -f k8s/
kubectl get pods                           # wait for 1/1 on everything
kubectl port-forward service/frontend 8081:8080
```

Open http://localhost:8081 while `port-forward` is running.

```bash
kubectl get cluster pg                     # Database state and which is primary
kubectl delete -f k8s/                     # Shutdown and remove the db
```

# Secrets

Passwords and JWT secret are demo values so the app runs instantly.
In a real system they wouldn't be on the repository
