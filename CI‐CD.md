Tijdens deze opdracht gaan jullie een CI/CD pipeline opzetten om automatisch een docker image in jullie Github Image Reprository.

[Volg eerst de stappen op deze documentatiepagina om een basis docker image te creëren.](https://docs.docker.com/get-started/02_our_app/) Je zorgt ervoor dat de code natuurlijk in jullie Github repository staat.

[Daarna volg je de stappen op deze documentatiepagina om jouw image automatisch te pushen naar de Package Registry op Github.](https://docs.github.com/en/actions/publishing-packages/publishing-docker-images#publishing-images-to-github-packages)

# CI/CD pipeline opzetten

## Voorbereiding - Maken van basis Docker image

Maak een kopie van de Docker getting-started-app repository:
```cmd
git clone https://github.com/docker/getting-started-app.git
```

Open de gekloonde map in een tekst editor naar keuze.
We zullen hier verder gaan met Visual Studio Code.

Maak een nieuw bestand aan genaamd `Dockerfile`.

![Nieuw bestand maken](https://github.com/Iemand005/IT-Landscape/assets/65569591/5643823f-0481-4db2-912b-a1e986d28faa)

![Nieuw bestand een naam geven](https://github.com/Iemand005/IT-Landscape/assets/65569591/6d0d46c5-8868-47d2-a695-ce036c3ab497)

In dit bestand mag je de volgende code plakken:

```Dockerfile
# syntax=docker/dockerfile:1

FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
```


