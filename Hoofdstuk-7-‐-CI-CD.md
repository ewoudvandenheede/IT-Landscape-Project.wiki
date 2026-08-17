# Dockerfile en image aanmaken

Stap 1: ga naar de locatie van je app in cmd. Plaats dit en je cmd en open de file.

```bash
notepad Dockerfile
```

Stap 2: voeg dan deze tekst toe in de Dockerfile

```bash
FROM node:24-alpine
WORKDIR /app
COPY . .
RUN npm install --omit=dev
CMD ["node", "src/index.js"]
EXPOSE 3000
```

Stap 3: Sla dit bestand op en ga terug naar cmd en plaats dit erin.
```bash
ren Dockerfile.txt Dockerfile
```
Stap 4: Doe dan dit.

```bash
docker build -t getting-started .
```

# Verbinden met github

Stap 1: Open je github repository in visual studio code ">git: clone"
<img width="1512" height="1012" alt="image" src="https://github.com/user-attachments/assets/86999b4a-027d-4cbc-86cd-e8019326daa2" />

Stap 2: Verplaats je files hierin

<img width="445" height="531" alt="image" src="https://github.com/user-attachments/assets/8f458bab-11e0-450a-9fb9-0caf14137578" />

Stap 3: commit to github.



