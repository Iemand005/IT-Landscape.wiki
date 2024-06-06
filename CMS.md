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

4. Nu gaan we een container maken met deze configuratie. Open een terminal (`cmd`, `wt`, `powershell`, `bash`, ...) in de map aangemaakt in [stap 1](#installatie)

```cmd
docker compose up -d
```

5. Je mag eens kijken in Docker Desktop, daar zou nu een container moeten aangemaakt zijn voor Wordpress:

![De container is aangemaakt en zichtbaar in Docker Desktop](https://cdn.discordapp.com/attachments/1221401480226017342/1246015405474971690/image.png?ex=6662c2c6&is=66617146&hm=9a144b76a9bf4aa41e9aee11a64a066e2943624da86179260e38276e2a2ec72a&)

### Wordpress configuratie

1. Open de lokale Wordpress admin website in een browser door naar http://localhost:8000/wp-admin te gaan.

2. Dit opent een website waar je de Wordpress website kan initialiseren. Kies hier om te beginnen een taal:

![Kies een taal voor Wordpress](https://www.hostinger.com/tutorials/wp-content/uploads/sites/2/2019/11/WordPress-installation-window-asking-the-user-to-choose-the-default-language.webp)

3. Vervolgens maak je het administrator account aan waarmee jij de website zal beheren. Zorg zeker dat je het wachtwoord goed bewaard:

![Maak een account](https://www.hostinger.com/tutorials/wp-content/uploads/sites/2/2019/11/WordPress-installation-window-asking-user-to-enter-website-title-username-password-and-email-address.webp)

4. Tot slot krijg je nog een boodschap te zoen dat het gelukt is:

![Success!](https://www.hostinger.com/tutorials/wp-content/uploads/sites/2/2019/11/Last-step-of-WordPress-installation.-It-displays-the-newly-created-username.webp)

### Wordpress gebruiken

Nu gaan we kijken hoe Wordpress werkt.

Hier is een voorbeeld van onze start pagina op Wordpress:

![Welcome bij Wordpress!](https://cdn.discordapp.com/attachments/1221401480226017342/1246012270690177107/image.png?ex=6662bfdb&is=66616e5b&hm=3dafc941c7264833cd8fb90c9b6e6b9e5f00f5b4b5f620d6ad65dcfc6952ae95&)

#### Laten we een pagina aanmaken voor onze website.

1. Klik aan de linker kant op `Pages` en vervolgens op `All Pages`:

![Nieuwe pagina maken](https://cdn.discordapp.com/attachments/1221401480226017342/1246012364369956915/image.png?ex=6662bff1&is=66616e71&hm=ba05bb633b87dab00c3c85eef0a859f83b6fd3ca12e785799614fb14502d49c1&)

2. Hier zien we nu alle pagina's die op onze website staan. Vanboven links is een knop `Add New Page` die een nieuwe pagina toevoegt:

![Nieuwe pagina maken](https://cdn.discordapp.com/attachments/1221401480226017342/1246012466765500476/image.png?ex=6662c009&is=66616e89&hm=e5b9dc1c82335829fda946cb1f86d37f864572c5efe085feb9702f8476a2ad7a&)

#### Nu kunnen we direct beginnen met onze pagina aan te passen.

![Nieuwe pagina kan aangepast worden](https://cdn.discordapp.com/attachments/1221401480226017342/1246012798048403506/image.png?ex=6662c058&is=66616ed8&hm=e7be93a1eeb8254428f38fa135c7a575c0756dbf2b990ef6223d09ffcd4c3651&)

Je kunt op de tekst velden klikken en typen om hier text te plaatsen.

Er zijn ook knoppen om meer opmaak te kiezen voor je tekst:

![knoppen en zo](https://cdn.discordapp.com/attachments/1221401480226017342/1246012733686550538/image.png?ex=6662c049&is=66616ec9&hm=ed1c920ab0d2a1d9c997c45c569da40f7cc2c98b658047e3f9129a8c5720946f&)

Je ziet ook een zwart plus tekentje rechts onder het tekst blok.

Klik hierop om meer opties te krijgen voor nieuwe componenten:

![Blokken](https://cdn.discordapp.com/attachments/1221401480226017342/1246012872539242506/image.png?ex=6662c06a&is=66616eea&hm=2603dfb4f704ed2ab612fb2709057a8a842096be75a698452ae3dd8a59a75949&)


