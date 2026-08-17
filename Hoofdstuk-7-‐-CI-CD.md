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

