...

Stap 1: ga naar je project waar package.json staat en voeg notepad file met naam notepad toe.
<img width="812" height="433" alt="image" src="https://github.com/user-attachments/assets/12802894-a05a-4fd2-8634-da595e3fc8ee" />

Stap 2: voeg dan deze tekst toe in de Dockerfile

```bash
FROM node:24-alpine
WORKDIR /app
COPY . .
RUN npm install --omit=dev
CMD ["node", "src/index.js"]
EXPOSE 3000
```
