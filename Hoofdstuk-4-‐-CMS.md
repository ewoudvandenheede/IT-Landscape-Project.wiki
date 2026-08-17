# Inleiding tot WordPress

Ik heb voor WordPress gekozen omdat het veruit het meest gebruikte CMS is. Als zoveel mensen het gebruiken, zal dat wel zijn omdat WordPress van goede kwaliteit is.

WordPress gebruikt de Gutenberg block-editor als standaardeditor. De achterliggende programmeertaal is PHP, in combinatie met MySQL als database.

Het wordt onder andere gebruikt door [Airstream](https://www.airstream.com/), [Sony Music](https://www.sonymusic.com/), [TeamViewer](https://www.teamviewer.com/nl/), ...

# Opstart-instructies

Stap 1: Maak een  map aan.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/5b853972-4ae3-40b4-b135-ad4847624c2c" />

Stap 2: Ga in de map en voeg een notepad bestand doe en geef het deze naam.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/831119be-9d4f-43f2-8cf6-ea04c65910a4" />


Stap 3: Kopieer en plak deze tekst in je compose.yml bestand.

```bash
copy con compose.yml
```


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
db:/var/lib/mysql

  wordpress:
    image: wordpress
    ports:
8080:80
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_NAME: wordpress_db
      WORDPRESS_DB_USER: db_user
      WORDPRESS_DB_PASSWORD: db_user_pass
    volumes:
wordpress:/var/www/html

volumes:
  wordpress:
  db:
```



# Jouw cv pagina