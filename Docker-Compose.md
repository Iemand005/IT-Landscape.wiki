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

Om Dcoker Compose uit te voeren gebruik je het volgende commando:

```cmd
docker-compose up
```

