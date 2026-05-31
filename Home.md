Ewoud Van den Heede | 2025-2026

ezaezaeazeaz

# Docker Wiki
 
## Inhoudsopgave
 
1. [Inleiding tot Docker](#1-inleiding-tot-docker)
2. [Installatie van Docker Desktop (Windows)](#2-installatie-van-docker-desktop-windows)
3. [Basiscommando's](#3-basiscommandos)
4. [Dockerfile](#4-dockerfile)
5. [Docker Compose](#5-docker-compose)
---
 
## 1. Inleiding tot Docker
 
### Wat is Docker?
 
Stel je voor: je bouwt een applicatie op je eigen laptop, alles werkt perfect, en dan zet je hem op de server van school — en plots werkt niets meer. Verkeerde versie van Node, andere configuratie, een ontbrekende library... Herkenbaar?
 
Docker lost precies dit probleem op. Met Docker verpak je je applicatie samen met alles wat ze nodig heeft in één **container**: de code, de runtime, de bibliotheken, de configuratie. Die container draait dan overal hetzelfde, of het nu op jouw laptop is, de laptop van een klasgenoot, of een server in de cloud.
 
Kort samengevat: Docker is een platform dat je toelaat om applicaties te draaien in geïsoleerde omgevingen, die we containers noemen.
 
### Waarom zou je Docker gebruiken?
 
Naast het "werkt-op-mijn-computer" probleem zijn er nog een hoop redenen waarom Docker zo populair geworden is:
 
| Voordeel | Uitleg |
|---|---|
| **Portabiliteit** | Een container draait overal: op je laptop, op school, in de cloud |
| **Isolatie** | Elke container heeft zijn eigen omgeving en stoort andere containers niet |
| **Snelheid** | Containers starten in seconden, veel sneller dan een volledige virtuele machine |
| **Reproduceerbaarheid** | Iedereen in het team werkt met exact dezelfde omgeving |
| **Schaalbaarheid** | Meerdere instanties opstarten gaat met één commando |
 
### Een beetje geschiedenis
 
Docker is niet zomaar uit het niets verschenen. Hier is hoe het allemaal begon:
 
- **2013** – Solomon Hykes stelt Docker voor op PyCon als intern project van dotCloud
- **2014** – Docker 1.0 wordt uitgebracht; bedrijven wereldwijd beginnen het massaal te adopteren
- **2017** – Docker Compose en Docker Swarm worden standaard meegeleverd
- **Vandaag** – Docker is dé standaard voor containerisatie. Bedrijven zoals Netflix, Spotify, Uber en Google draaien hun volledige infrastructuur op containers
### De belangrijkste begrippen
 
Voordat we verder gaan, is het handig om een paar termen te kennen die je voortdurend tegenkomt:
 
- **Image** – Een soort sjabloon of "snapshot" van een omgeving. Read-only, vergelijkbaar met een ISO-bestand
- **Container** – Een draaiende instantie van een image. Dit is wat er effectief op je systeem loopt
- **Dockerfile** – Een tekstbestand met instructies om een image te bouwen, stap voor stap
- **Docker Hub** – Een online bibliotheek met duizenden kant-en-klare images (denk: de App Store van Docker)
- **Volume** – Persistente opslag die buiten de container leeft, zodat data niet verloren gaat als een container stopt
- **Netwerk** – De manier waarop containers met elkaar kunnen communiceren
---
 
## 2. Installatie van Docker Desktop (Windows)
 
### Wat heb je nodig?
 
- Windows 10 of 11 (64-bit)
- WSL 2 (Windows Subsystem for Linux) — hierover zo meer
- Virtualisatie ingeschakeld in je BIOS (bij de meeste moderne laptops is dit standaard aan)
### Stap 1 – WSL 2 inschakelen
 
WSL 2 laat Docker toe om efficiënt te draaien op Windows. Open PowerShell als administrator (rechtermuisknop → "Als administrator uitvoeren") en voer dit commando uit:
 
```powershell
wsl --install
```
 
Herstart je computer daarna.
 
### Stap 2 – Docker Desktop downloaden
 
Ga naar [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop) en klik op **"Download for Windows"**.
 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f1c2bada-46be-4a20-8a71-ba55ae5f722f" />
### Stap 3 – Installatie uitvoeren
 
1. Dubbelklik op het gedownloade bestand `Docker Desktop Installer.exe`
2. Zorg dat de optie **"Use WSL 2 instead of Hyper-V"** aangevinkt is — dit is de aanbevolen instelling
3. Klik op **Install** en wacht tot de installatie klaar is
4. Herstart je computer
### Stap 4 – Docker Desktop opstarten
 
Open Docker Desktop via het Startmenu. Je ziet een dashboard verschijnen. Wacht even tot het icoontje in je taakbalk groen wordt — dat betekent dat de Docker engine actief is en klaar voor gebruik.
 
### Stap 5 – Controleren of alles werkt
 
Open een terminal (CMD of PowerShell) en typ:
 
```bash
docker --version
docker run hello-world
```
 
Als je een welkomstbericht van Docker ziet, is alles correct geïnstalleerd. 🎉
 
<img width="1482" height="762" alt="image" src="https://github.com/user-attachments/assets/06809043-fd36-45dc-8781-0403c23d7260" />
---
 
## 3. Basiscommando's
 
Nu Docker geïnstalleerd is, wordt het tijd om de handen vuil te maken. Hieronder vind je de commando's die je het vaakst zal gebruiken, opgesplitst per categorie.
 
### Werken met images
 
Een image is het vertrekpunt van alles. Je downloadt ze van Docker Hub of bouwt ze zelf.
 
| Commando | Uitleg |
|---|---|
| `docker pull <image>` | Download een image van Docker Hub |
| `docker images` | Toon alle images die lokaal beschikbaar zijn |
| `docker rmi <image>` | Verwijder een image |
| `docker build -t <naam> .` | Bouw een image op basis van een Dockerfile in de huidige map |
 
**Voorbeeld — nginx downloaden en images bekijken:**
 
```bash
# Download de officiële nginx image
docker pull nginx
 
# Bekijk welke images je hebt
docker images
```
 
<img width="1482" height="762" alt="image" src="https://github.com/user-attachments/assets/973c687f-1219-4ca4-86cd-4c25f666217b" />
### Werken met containers
 
Containers zijn de draaiende instanties van je images. Dit zijn de commando's die je dagelijks zal gebruiken:
 
| Commando | Uitleg |
|---|---|
| `docker run <image>` | Maak een container aan en start deze |
| `docker run -d <image>` | Start in de achtergrond (detached mode) |
| `docker run -p 8080:80 <image>` | Koppel poort 8080 op je computer aan poort 80 in de container |
| `docker run --name <naam> <image>` | Geef de container een herkenbare naam |
| `docker ps` | Toon alle containers die momenteel draaien |
| `docker ps -a` | Toon alle containers, ook de gestopte |
| `docker stop <container>` | Stop een draaiende container netjes |
| `docker start <container>` | Start een gestopte container opnieuw |
| `docker rm <container>` | Verwijder een gestopte container definitief |
| `docker logs <container>` | Bekijk de logberichten van een container |
| `docker exec -it <container> bash` | Open een interactieve terminal binnenin een draaiende container |
 
**Voorbeeld — een nginx webserver opstarten en beheren:**
 
```bash
# Start nginx op poort 8080
docker run -d -p 8080:80 --name mijn-nginx nginx
 
# Controleer of de container draait
docker ps
 
# Bekijk de logs
docker logs mijn-nginx
 
# Stop de container
docker stop mijn-nginx
 
# Verwijder de container
docker rm mijn-nginx
```
 
<img width="1697" height="1140" alt="image" src="https://github.com/user-attachments/assets/a6eb2148-23b3-4928-b90a-e952289dafee" />
### Werken met volumes
 
Standaard verdwijnt alle data in een container wanneer die verwijderd wordt. Volumes lossen dat op door data buiten de container op te slaan.
 
| Commando | Uitleg |
|---|---|
| `docker volume create <naam>` | Maak een nieuw volume aan |
| `docker volume ls` | Toon alle bestaande volumes |
| `docker volume rm <naam>` | Verwijder een volume |
| `docker run -v <volume>:/pad <image>` | Koppel een volume aan een specifieke map in de container |
 
### Werken met netwerken
 
Containers op hetzelfde netwerk kunnen met elkaar praten via hun naam — handig als je bv. een webserver en een databank samen wil laten werken.
 
| Commando | Uitleg |
|---|---|
| `docker network ls` | Toon alle beschikbare netwerken |
| `docker network create <naam>` | Maak een nieuw netwerk aan |
| `docker network connect <netwerk> <container>` | Verbind een container met een netwerk |
 
---
 
## 4. Dockerfile
 
### Wat is een Dockerfile?
 
Tot nu toe gebruikten we images die al bestaan op Docker Hub. Maar wat als je een eigen applicatie wil containeriseren? Dan maak je zelf een image, en daarvoor gebruik je een **Dockerfile**.
 
Een Dockerfile is een gewoon tekstbestand zonder extensie, met de naam `Dockerfile`. Daarin beschrijf je stap voor stap hoe Docker jouw image moet bouwen: welk basisimage je gebruikt, welke bestanden gekopieerd moeten worden, welke commando's uitgevoerd worden, en hoe de applicatie opstart.
 
### Voorbeeld — Node.js applicatie
 
```dockerfile
# Stap 1: Vertrek vanuit een bestaand basisimage (Node.js versie 18 op Alpine Linux)
FROM node:18-alpine
 
# Stap 2: Stel de werkdirectory in binnen de container
# Alle volgende commando's worden uitgevoerd vanuit deze map
WORKDIR /app
 
# Stap 3: Kopieer eerst alleen de package bestanden
# Dit doen we apart zodat Docker de npm install kan cachen
COPY package*.json ./
 
# Stap 4: Installeer de Node.js dependencies
RUN npm install
 
# Stap 5: Kopieer de rest van de broncode naar de container
COPY . .
 
# Stap 6: Vertel Docker dat de applicatie op poort 3000 luistert
EXPOSE 3000
 
# Stap 7: Het commando dat uitgevoerd wordt wanneer de container start
CMD ["node", "app.js"]
```
 
### Overzicht van alle instructies
 
| Instructie | Uitleg |
|---|---|
| `FROM` | Het basisimage waarop verder gebouwd wordt — altijd de eerste instructie |
| `WORKDIR` | Stel de werkdirectory in; wordt aangemaakt als ze nog niet bestaat |
| `COPY` | Kopieer bestanden van je computer naar de container |
| `RUN` | Voer een commando uit tijdens het bouwen van de image |
| `EXPOSE` | Documenteer welke poort de applicatie gebruikt (informatief) |
| `CMD` | Het commando dat uitgevoerd wordt bij het starten van de container |
| `ENV` | Stel een omgevingsvariabele in |
| `ARG` | Definieer een bouw-argument dat via `--build-arg` meegegeven kan worden |
 
### Image bouwen en uitvoeren
 
```bash
# Bouw de image (de punt verwijst naar de huidige map waar de Dockerfile staat)
docker build -t mijn-app .
 
# Start een container op basis van je nieuwe image
docker run -p 3000:3000 mijn-app
```
 
Open daarna `http://localhost:3000` in je browser en je zou je applicatie moeten zien.
 
---
 
## 5. Docker Compose
 
### Wat is Docker Compose?
 
Tot nu toe startten we containers één voor één op met `docker run`. Dat werkt prima voor één container, maar de meeste applicaties bestaan uit meerdere delen: een webserver, een databank, misschien een cache-service...
 
Elke keer al die containers handmatig opstarten met lange commando's is niet handig. **Docker Compose** lost dit op. Je beschrijft alle services in één YAML-bestand (`docker-compose.yml`) en start alles op met één commando.
 
Het grote voordeel: je configuratie staat in een bestand dat je in Git kan bewaren, delen met teamleden, en overal opnieuw gebruiken.
 
### Wanneer gebruik je Docker Compose?
 
- Je applicatie heeft meerdere containers nodig (bv. app + databank)
- Je wil je omgeving snel kunnen op- en afbouwen
- Je wil de configuratie bijhouden in versiebeheer
### De belangrijkste commando's
 
| Commando | Uitleg |
|---|---|
| `docker compose up` | Start alle services die gedefinieerd zijn in de Compose-file |
| `docker compose up -d` | Start alles in de achtergrond |
| `docker compose down` | Stop alle containers en verwijder ze |
| `docker compose down -v` | Zelfde als hierboven, maar verwijdert ook de volumes |
| `docker compose ps` | Toon de status van alle services |
| `docker compose logs` | Bekijk de logs van alle services samen |
| `docker compose build` | Herbouw de images (handig na codewijzigingen) |
 
### Voorbeeld — Webapplicatie met databank
 
```yaml
version: "3.9"
 
services:
  # De webserver
  web:
    image: nginx:alpine
    ports:
      - "8080:80"                          # Poort 8080 op je pc → poort 80 in de container
    volumes:
      - ./html:/usr/share/nginx/html       # Lokale map koppelen aan de container
    depends_on:
      - db                                 # Wacht tot de databank gestart is
 
  # De databank
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: geheimwachtwoord
      MYSQL_DATABASE: mijndb
      MYSQL_USER: gebruiker
      MYSQL_PASSWORD: wachtwoord
    volumes:
      - db_data:/var/lib/mysql             # Sla de data op in een persistent volume
 
# Declareer het volume zodat Docker het beheert
volumes:
  db_data:
```
 
**Wat wordt er aangemaakt als je dit opstart?**
 
- Een `web` container met nginx, bereikbaar op `http://localhost:8080`
- Een `db` container met MySQL, waarbij de data bewaard blijft dankzij het volume
- Beide containers zitten automatisch op hetzelfde netwerk. Ze kunnen elkaar bereiken via hun servicenaam — de webserver kan dus verbinding maken met de databank via de hostnaam `db`
```bash
# Alles opstarten
docker compose up -d
 
# Controleren of alles draait
docker compose ps
 
# Alles stoppen en opruimen
docker compose down
```
 