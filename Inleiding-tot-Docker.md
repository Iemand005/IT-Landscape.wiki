# Inleiding tot Docker

> Korte uitleg over wat Docker is en waarom het wordt gebruikt.
> Belangrijkste concepten van Docker, zoals containers, images, Dockerfile en Docker Hub.

## Wat is Docker

Docker is een container systeem dat draait op de Hypervisor.

### Containers

Containers zijn afgezonderde delen op het besturingssysteem. Zo kunnen meerdere programma's naast elkaar draaien op hetzelfde onderliggend besturingssysteem maar ze kunnen elkaar niet zien. Voorbeelden hoervan zijn:

- UWP
- Android apps
- iOS apps
- Docker containers

### Images

Docker images zijn kopïeen van Docker containers. Deze images zijn rauwe kopieen en kunne gebruikt worden om de hele container op een andere computer the zetten.

### Dockerfile

Dockerfile is the configuartie bestand voor docker.

Uitleg over wat een Dockerfile is en hoe het wordt gebruikt om Docker-images aan te maken.
Voorbeeld Dockerfile met eenvoudige instructies, zoals het bouwen van een image met een eenvoudige webserver. Je mag hiervoor de Dockerfile van het voorbeeldproject gebruiken.

```dockerfile
RUN yarn install --production
```

### Docker Hub

Docker Hub ja

