# COMMANDS.md

## 1. Construire l'image Docker

```bash
docker build -t clocliclo/weather-api:1.0.0 .
```

## 2. Lancer le conteneur localement

```bash
docker run -d -p 3000:3000 --name weather-api-test clocliclo/weather-api:1.0.0
```

## 3. Tester l'application localement

### Endpoint météo

```bash
http://localhost:3000/api/weather/paris
```

### Endpoint santé

```bash
http://localhost:3000/health
```

## 4. Se connecter à Docker Hub

```bash
docker login
```

## 5. Publier l'image sur Docker Hub

```bash
docker push clocliclo/weather-api:1.0.0
```

## 6. Créer le tag latest

```bash
docker tag clocliclo/weather-api:1.0.0 clocliclo/weather-api:latest
```

## 7. Publier le tag latest

```bash
docker push clocliclo/weather-api:latest
```


