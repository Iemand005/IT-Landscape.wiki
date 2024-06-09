# Basiscommando's

Hier zijn enkele commando's die je nodig hebt om met Docker te werken:

## Images ophalen of maken en verwijderen

### Haal een image op uit een repository als [Docker Hub](Inleiding-tot-Docker#Docker-Hub)

```cmd
docker pull <image_naam>
```

### Maak een Docker Image op basis van een Dockerfile

```cmd
syntax: docker build -t <image_naam> <dockerfile_naam>
```

### Verwijder een image

```cmd
docker rmi <container_id_of_naam>
```

## Containers beheren

### Een container aanmaken en uitvoeren op basis van een Docker image

```cmd
docker run <naam_van_mijn_image>
```

### Haal een lijst op van alle actieve containers

```cmd
docker ps
```

### Haal een lijst op van alle containers (ook inactieve)

```cmd
docker ps -a
```

Na het ophalen van containers kunnen we de IDs of namen gebruiken om dingen met de containers te doen.

### Stop het uitvoeren van een container

```cmd
docker stop <container_id_of_naam>
```

### Start een container

```cmd
docker start <container_id_of_naam>
```

### Herstart een container

```cmd
docker restart <container_id_of_naam>
```

### Verwijder een container die niet uitgevoerd wordt

```cmd
docker rm <container_id_of_naam>
```