Ewoud Van den Heede | 2025-2026



# Hoofdstuk 2 - Collaboratie Tools


Maak een GitHub Repository aan

Maak deze repository aan op jouw eigen GitHub Account
Zorg zeker dat je een publieke repository aanmaakt
Laad de link naar jouw repository op via Toledo!
Projects

Maak voor elke taak (ook de taken die nog komen) een story op het board
Update regelmatig jouw project zodat het kanban board up to date blijft
Wiki

Gebuik de Wiki om alle opdrachten (ook de taken die nog moeten komen) te documenteren
Zoek een goede structuur en layout zodat alles mooi en overzichtelijk gedocumenteerd staat


# Hoofdstuk 3 - Docker


## Inleiding tot Docker

Docker is een open-source platform dat is ontworpen om het bouwen, delen en uitvoeren van containers te vereenvoudigen. Het laat toe om applicaties en hun dependencies te isoleren in lichtgewicht, zelfstandige omgevingen, bekend als Docker-containers. Deze containers kunnen vervolgens worden uitgevoerd op vrijwel elk systeem met Docker geïnstalleerd, ongeacht de onderliggende infrastructuur.
 -geciteerd vanuit tekst van toledo




## Installatie-instructies:

Stap 1: 
Installeer Docker Dekstop: https://www.docker.com/products/docker-desktop/
<img width="1920" height="1089" alt="image" src="https://github.com/user-attachments/assets/fbe7699f-9d30-44fd-9019-5d7df5d624f5" />


Stap 2:
Open de geinstalleerde Docker Desktop Installer
Klik dan op installeer voor current user.
Als alles correct is gegaan zieje dit.
<img width="883" height="612" alt="image" src="https://github.com/user-attachments/assets/f48e6620-a089-4f5b-83cb-b413b1cf12bc" />



## Basiscommando’s 

Open command prompt op je computer. Hierin zullen we je wat basiscommando's aanleren.


CONTAINERS

docker ps: toont alle containers die aan het runnen zijn.

docker ps -a: toont alle containers ookal runnen ze niet.

...

docker --help

docker info





## Docker Compose

Wat is Docker Compose?
Docker Compose is een tool waarmee je eenvoudig multi-container Docker-applicaties kunt definiëren en beheren met behulp van een YAML-configuratiebestand. Met Docker Compose kun je de verschillende services, netwerkinstellingen, volumes en andere configuratie-opties van je applicatie specificeren, waardoor het gemakkelijker wordt om complexe applicatiestacks te bouwen en te implementeren.
 - geciteerd van toledo


Voorbeeld van een docker compose bestand


<img width="791" height="291" alt="image" src="https://github.com/user-attachments/assets/59d1a289-e3a9-4a2e-9038-2def5e62f713" />


# Hoofdstuk 4 - CMS


()
Inleiding tot jouw gekozen CMS:
Korte uitleg over welk CMS je gekozen hebt, en waarom.
Belangrijkste concepten van jouw CMS, zoals editors, achterliggende programmeertaal, populaire websites die het CMS gebruiken.

Opstart-instructies (met eigen screenshots):
Stapsgewijze instructies voor het opstarten van jouw gekozen CMS via Docker.
Verwijzing naar bronnen waar je hulp kan vinden als ze problemen ondervinden bij het opstartproces.
 Jouw cv pagina:
Beschrijf welke stappen je ondernomen hebt om jouw cv pagina te maken.
Voeg screenshots toe waarbij je de stappen aantoont.


## Inleiding tot jouw gekozen CMS:
Ik heb wordpress gekozen omdat het de meeste downloads had.



Stap 1: Maak een  map aan en ga in de map.
<img width="609" height="278" alt="image" src="https://github.com/user-attachments/assets/5b853972-4ae3-40b4-b135-ad4847624c2c" />

Stap 2: Docker Compose bestand aanmaken in de net aangemaakt map.
de tekst dat erin moet: services:

  wordpress:
    image: wordpress
    restart: always
    ports:
      - 8080:80
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: exampleuser
      WORDPRESS_DB_PASSWORD: examplepass
      WORDPRESS_DB_NAME: exampledb
    volumes:
      - wordpress:/var/www/html

  db:
    image: mysql:8.0
    restart: always
    environment:
      MYSQL_DATABASE: exampledb
      MYSQL_USER: exampleuser
      MYSQL_PASSWORD: examplepass
      MYSQL_RANDOM_ROOT_PASSWORD: '1'
    volumes:
      - db:/var/lib/mysql

volumes:
  wordpress:
  db:


Je kan deze vinden op de wordpress pagina: https://hub.docker.com/_/wordpress


<img width="1920" height="1140" alt="image" src="https://github.com/user-attachments/assets/334d78b8-4055-4559-94e7-c556818f20d5" />



Stap 3: Wordpress opstarten 

<img width="1482" height="762" alt="image" src="https://github.com/user-attachments/assets/d35cef72-f86a-4d60-82dd-78d28db96c0f" />


Stap 4: Wordpress openen









 