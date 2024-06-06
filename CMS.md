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

