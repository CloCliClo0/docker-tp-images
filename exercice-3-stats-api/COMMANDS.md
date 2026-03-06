# COMMANDS.md

!!ATTENTION!! j'ai modifier le PORT dans app.py : PORT : 4000

# Partie 1 - Version 1.0.0

## Dockerfile 

```Dockerfile
FROM python:3.9-slim

COPY requirements.txt ./

RUN pip install -r requirements.txt 

COPY . .

EXPOSE 4000

CMD ["python", "app.py"]
```

## Construire l'image

```bash
docker build -t clocliclo/stats-api:1.0.0 .
```

## Lancer le conteneur

```bash
docker run -d -p 4000:4000 --name stats-api-v1 clocliclo/stats-api:1.0.0
```

## Tester l'API

### Endpoint stats

```bash
POST http://localhost:4000/api/stats \
-H "Content-Type: application/json" \
-d '{"numbers":[1,2,3,4,5]}'
```

## Publier sur Docker Hub

```bash
docker login
docker push clocliclo/stats-api:1.0.0
```

# Partie 2 - Version 2.0.0 (multistage)

## Construire l'image 2.0.0

```bash
docker build -t clocliclo/stats-api:2.0.0 .
```

## Lancer le conteneur version 2.0.0

```bash
docker run -d -p 4000:4000 --name stats-api-v2 clocliclo/stats-api:2.0.0
```

## Tester l'API version 2.0.0

### Endpoint stats

```bash
curl -X POST http://localhost:4000/api/stats -H "Content-Type: application/json" -d "{\"numbers\":[1,2,3,4,5]}"
```

### Endpoint median (nouveau)

```bash
curl -X POST http://localhost:4000/api/stats/median -H "Content-Type: application/json" -d "{\"numbers\":[1,2,3,4,5]}"
```

## Comparer les tailles des images

```bash
docker images | findstr stats-api
```
## Publier les versions sur Docker Hub

### Publier version 1.0.0

```bash
docker push clocliclo/stats-api:1.0.0
```

### Publier version 2.0.0

```bash
docker push clocliclo/stats-api:2.0.0
```

### Taguer et publier latest (pointant vers 2.0.0)

```bash
docker tag clocliclo/stats-api:2.0.0 clocliclo/stats-api:latest
docker push clocliclo/stats-api:latest
```