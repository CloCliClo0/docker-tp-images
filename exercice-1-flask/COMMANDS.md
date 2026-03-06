# COMMANDS.md

## Q3 – Construire l'image Docker

```bash
docker build -t hello-flask:1.0.0 .
```

## Q4 – Lancer le conteneur et vérifier l'application

```bash
docker run -d -p 5000:5000 --name flask-test hello-flask:1.0.0
```

Vérifier que l'application répond dans le navigateur :

```
http://localhost:5000
```

## Q5 – Créer le tag latest et vérifier les images

```bash
docker tag hello-flask:1.0.0 hello-flask:latest
docker images
```
