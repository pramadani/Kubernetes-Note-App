# Kubernetes Note App

A note app split into three services that run together with Docker Compose or on Kubernetes. Users sign up, log in, and keep their own notes, which save on their own two seconds after you stop typing.

Built with Flask, PostgreSQL, nginx, and plain JavaScript. I last worked on it in May 2024.

## Run it with Docker Compose

```sh
git clone https://github.com/pramadani/Kubernetes-Note-App.git
cd Kubernetes-Note-App
docker compose up --build
```

Open http://localhost. Compose also uses ports 5000 and 5432, so all three need to be free.

## Run it on Kubernetes

The files in `kube` use the published images `pramadani/note-front` and `pramadani/note-back`.

First, change `image: postgres` to `image: postgres:17` in `kube/db-deployment.yaml`. Newer versions keep their data in a different folder and won't start with this setup.

```sh
kubectl apply -f kube/
kubectl get service nginx
```

The nginx service is a `LoadBalancer` with an annotation for an AWS Network Load Balancer. On a local cluster, forward a port instead, then open http://localhost:8080:

```sh
kubectl port-forward service/nginx 8080:80
```

The database uses an `emptyDir` volume, so the notes are lost when its pod is removed.

## How it fits together

nginx serves the pages in `front` and passes `/api/` to Flask. Flask checks the login token and stores users and notes in PostgreSQL.

## Before you put it online

The database password and signing keys are defaults written in the repository, login tokens never expire, and Flask runs on its development server. Change all of these before you open it to the internet.
