Inleiding tot jouw gekozen CMS:
Korte uitleg over welk CMS je gekozen hebt, en waarom.
Belangrijkste concepten van jouw CMS, zoals editors, achterliggende programmeertaal, populaire websites die het CMS gebruiken.
Opstart-instructies:
Stapsgewijze instructies voor het opstarten van jouw gekozen CMS via Docker.
Verwijzing naar bronnen waar je hulp kan vinden als ze problemen ondervinden bij het opstartproces.
 Jouw cv pagina:
Beschrijf welke stappen je ondernomen hebt om jouw cv pagina te maken.
Voeg screenshots toe waarbij je de stappen aantoont.
Voeg ook een screenshot toe met het eindresultaat.

screenchots proces en eindresultaat

mongodb stappen en een beheerderstaak zoals het nemen van ee backup.

## Wordpress

### Installatie

1. Maak een nieuwe map aan voor de configuratie van Wordpress. Je mag zelf de naam en locatie kiezen.

2. Maak in deze nieuwe map een nieuw bestand aan genaamd `dockercompose.yaml` en plaats hierin de volgende configuratie:

```yaml
services:
  # Database
  db:
    image: mysql:5.7
    volumes:
      - db_data:/var/lib/mysql
      - ./db-folder-data:/var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
    networks:
      - wpsite
  # PHPMyAdmin
  phpmyadmin:
    depends_on:
      - db
    image: phpmyadmin
    restart: always
    ports:
      - '8080:80'
    environment:
      PMA_HOST: db
      MYSQL_ROOT_PASSWORD: password 
    networks:
      - wpsite
  # Wordpress
  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    ports:
      - '8000:80'
    restart: always
    volumes: ['./:/var/www/html']
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
    networks:
      - wpsite
networks:
  wpsite:
volumes:
  db_data:
```

4. Nu gaan we een container maken met deze configuratie. Open een terminal (`cmd`, `wt`, `powershell`, `bash`, ...) in de map aangemaakt in [stap 1](#Installatie)

```cmd
docker compose up -d

![Welcome to Wordpress!](https://cdn.discordapp.com/attachments/1221401480226017342/1246012270690177107/image.png?ex=6662bfdb&is=66616e5b&hm=3dafc941c7264833cd8fb90c9b6e6b9e5f00f5b4b5f620d6ad65dcfc6952ae95&)
