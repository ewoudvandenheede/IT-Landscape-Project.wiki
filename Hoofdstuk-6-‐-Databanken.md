# Inleiding tot MongoDB

MongoDB is een NoSQL-database die data opslaat als json documenten.

## Voordelen van een NoSQL-database

- Hebben geen vaste schema's
- Zijn gemakkelijk schaalbaar
- Werken gedistributeerd
- Focussen op specifieke use cases

# MongoDB installeren

Bron: [YouTube tutorial](https://www.youtube.com/watch?v=7PF-GtZ4C94)

**Stap 1:** Open Docker, zoek op "mongo" en klik op **Pull**.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/ecc9de84-0135-4f94-8265-2c5786e34ea4" />



**Stap 2:** Ga naar **Images** en klik op **Run**, en daarna op **Optional settings**. Vul bij *Ports* bijvoorbeeld `27017` in. Klik dan op **Run**.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2bc77633-786e-4c16-b41f-d733c19e3c29" />



**Stap 3:** Open Visual Studio Code en installeer de extensie **"MongoDB for VS Code"**.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/3e0ce445-28c9-4f21-9d86-249fced0eb18" />



**Stap 4:** Klik op de extensie en klik op **Add Connection**. Vul bovenaan in:

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/846acbc6-6281-4dde-8e69-fd8baef71d1d" />



**Stap 5:** Klik op de **+** naast `localhost:27017`. Je kan dan de database- en/of collectienaam aanpassen. Klik daarna op **Play** om ze toe te voegen.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/4f17f591-b735-4654-9d16-cb07c4641fd6" />



**Stap 6:** Klik op **Documents** → **Insert Document**, vul in wat je wilt toevoegen en klik op **Play**.

Bijvoorbeeld:

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/086c2ddc-b6aa-4fe6-adeb-3f0ef97303df" />



**Je hebt MongoDB geïnstalleerd en kan documenten toevoegen!**


# Volume aanmaken voor persistente data

Ga naar Docker Desktop en klik terug op run bij image mongo en dan op optionele settings.
Zoek dan een folder waarin je je data wilt opslaan. En doe /data/db klik dan op run. Nu wordt je data permanent opgeslaan locaal in deze map.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/ffc37a85-ec07-4e47-8163-1c3758e30d2c" />


Nu als je een nieuwe container aanmaakt moet je gewoon dezelfde map aanduiden als volume en /data/db doen en je hebt dezelfde data.