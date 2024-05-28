# Inleiding tot Docker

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

```sh
[FROM](https://docs.docker.com/reference/dockerfile/#from) node:18-alpine
[WORKDIR](https://docs.docker.com/reference/dockerfile/#workdir) /app
[COPY](https://docs.docker.com/reference/dockerfile/#copy) . .
[RUN](https://docs.docker.com/reference/dockerfile/#run) yarn install --production
[CMD](https://docs.docker.com/reference/dockerfile/#cmd) ["node", "src/index.js"]
[EXPOSE](https://docs.docker.com/reference/dockerfile/#expose) 3000
```

### Docker Hub

Docker Hub ja

