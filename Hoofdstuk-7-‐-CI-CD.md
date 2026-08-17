...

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
