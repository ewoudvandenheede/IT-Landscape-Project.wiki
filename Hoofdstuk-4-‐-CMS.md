# Inleiding tot WordPress

Ik heb voor WordPress gekozen omdat het veruit het meest gebruikte CMS is. Als zoveel mensen het gebruiken, zal dat wel zijn omdat WordPress van goede kwaliteit is.

WordPress gebruikt de Gutenberg block-editor als standaardeditor. De achterliggende programmeertaal is PHP, in combinatie met MySQL als database.

Het wordt onder andere gebruikt door [Airstream](https://www.airstream.com/), [Sony Music](https://www.sonymusic.com/), [TeamViewer](https://www.teamviewer.com/nl/), ...

# Opstart-instructies

Stap 1: Maak een  map aan en ga in de map.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/5b853972-4ae3-40b4-b135-ad4847624c2c" />


Stap 2: kopieer en plak dit in je cmd en druk enter.

```bash
notepad compose.yml
```
Stap 3: kopieer en plak dit in het compose.yml bestand dat net is geopent

```bash
services:
  db:
    image: mysql
    environment:
      MYSQL_DATABASE: wordpress_db
      MYSQL_USER: db_user
      MYSQL_PASSWORD: db_user_pass
      MYSQL_ROOT_PASSWORD: securepassword
    volumes:
      - db:/var/lib/mysql

  wordpress:
    image: wordpress
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_NAME: wordpress_db
      WORDPRESS_DB_USER: db_user
      WORDPRESS_DB_PASSWORD: db_user_pass
    volumes:
      - wordpress:/var/www/html

volumes:
  wordpress:
  db:
```

Stap 4: sla dit bestand op en sluit het. Ga dan terug naar cmd. Kopieer en plak dan dit in je cmd.

```bash
docker compose up
```

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/5f5b8e2b-8bcb-4b10-9bd2-d9965aff1958" />


Stap 5: Nu moet je gewoon wachten totdat het geinstalleerd is. Als het klaar is kan je in je docker desktop de container en de image zien.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/d59f59b0-31a4-4276-966e-93a8fdb759c8" />



Als je vast zit kijk dan deze video: https://www.youtube.com/watch?v=ABYElu6ZDTM






# Jouw cv pagina

## Oude CV
Ik had al een cv, dus ik baseer mijn website hierop.
<img width="707" height="907" alt="image" src="https://github.com/user-attachments/assets/c19a3f8d-2335-4a3c-8c75-827404fcf408" />

## WordPress
Om naar je website te gaan, moet je ervoor zorgen dat de container aanstaat. Ga vervolgens naar onderstaand adres in je browser:
```bash
http://localhost:8080/wp-admin
```
Maak daarna je eigen account aan, waarna je uiteindelijk op de hoofdpagina terechtkomt.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2f216c59-add3-4f69-bf42-5683f98eecf7" />

Klik vervolgens op "My CV" en je komt op je pagina terecht. Veel plezier met het maken van je website!

## Nieuwe Cv


<img width="1000" alt="image" src="https://github.com/user-attachments/assets/47c8c965-f380-4224-947e-3d9b90df1b62" />

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/627e0275-94bb-4448-8730-cf2bd028d87a" />

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/e0be7ff3-b8c6-44ae-9fb3-935e8714f2e2" />

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0fa2fdb6-f3f1-4928-95dd-e10cd4261aba" />




