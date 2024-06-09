# Docker Compose

## Wat is Docker Compose

Docker Compose kan met behulp van configuratie bestanden containers automatisch downloaden en uitvoeren met bepaalde configuraties. Het kan zelfs meerdere containers samen aanmaken en deze samen uitvoeren.

## Voorbeeld van `docker-compose.yaml`

```yaml
services:
  web:
    build: .
    ports:
      - "8000:5000"
  redis:
    image: "redis:alpine"
```

De officiele extensie is `yaml`, maar mensen gebruiken soms ook `yml` omdat Windows lang geleden niet meer dan 3 karakters als extensie kon hebben. het is een beetje gelijk `jpeg` en `jpg`. Beide werken, maar normaal gezien wordt nu de 4 letter variant gebruikt.

## Hoe voer je Docker Compose uit

1. Open de map waarin docker-compose.yaml zich bevindt in een terminal.
2. Voer het volgende commando uit:

```cmd
docker-compose up
```

3. Nu kun je kijken in Docker Desktop of met de basiscommando's om te zien of je containers aangemaakt zijn.

![Docker containers active bro](https://cdn.discordapp.com/attachments/1221401480226017342/1246015405474971690/image.png?ex=66676006&is=66660e86&hm=be2d85f719f428e8d2e7db86e5f5e09c88a91d20e8cd134d9a639e1e805fe467&)
