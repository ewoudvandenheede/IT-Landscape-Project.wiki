# Continuous Integration en Continuous Delivery
## Continuous Integration

CI is wanneer verschillende ontwikkelaars hun code regelmatig synchroniseren in een gedeelde repository. Elke wijziging wordt automatisch getest en gebouwd, zodat mogelijke fouten sneller gevonden kunnen worden.

**Voordelen:**

* Vroege detectie van bugs en integratieproblemen
* Minder "merge conflicts" doordat code vaak wordt samengevoegd
* Consistente, geautomatiseerde tests bij elke wijziging
* Kortere feedbackloop voor ontwikkelaars

## Continuous Delivery

CD is wanneer de code, na CI, automatisch wordt klaargezet naar een testomgeving. Het bouwt verder op CI, want niet alleen wordt de code getest, maar deze wordt ook direct inzetbaar gemaakt.

**Voordelen:**

* Hoge betrouwbaarheid
* Volledige automatisering
* Snellere releases



# Dockerfile en image aanmaken

**Stap 1:** Ga naar de locatie van je app in cmd en open het Dockerfile aan:
```bash
notepad Dockerfile
```

**Stap 2:** Voeg deze tekst toe aan de Dockerfile:
```dockerfile
FROM node:24-alpine
WORKDIR /app
COPY . .
RUN npm install --omit=dev
CMD ["node", "src/index.js"]
EXPOSE 3000
```

**Stap 3:** Sla het bestand op, ga terug naar cmd en hernoem het (voor het geval het als `.txt` werd opgeslagen):
```bash
ren Dockerfile.txt Dockerfile
```

**Stap 4:** Bouw de image:
```bash
docker build -t getting-started .
```

---

# Verbinden met GitHub

**Stap 1:** Open je GitHub repository in Visual Studio Code via `> Git: Clone`.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/86999b4a-027d-4cbc-86cd-e8019326daa2" />

**Stap 2:** Verplaats je bestanden naar deze map.
<img width="500" alt="image" src="https://github.com/user-attachments/assets/8f458bab-11e0-450a-9fb9-0caf14137578" />

**Stap 3:** Commit en push naar GitHub.

Je code is nu verbonden met GitHub!

---

# GitHub Actions: automatische CI/CD pipeline

Doel: bij elke wijziging in de repository automatisch een Docker image bouwen en publiceren naar GitHub Packages.

**Stap 1:** Maak de map `.github` aan naast `package.json`. Maak daarin de map `workflows` aan, en voeg daarin een bestand toe met de naam `docker-publish.yml`.
<img width="400" alt="image" src="https://github.com/user-attachments/assets/f7b73724-84a1-4e5e-9a6d-142f4ab16d40" />

**Stap 2:** Plaats deze inhoud in het bestand:
```yaml
name: Create and publish a Docker image

# Configures this workflow to run every time a change is pushed to the branch called `main`.
on:
  push:
    branches: ['main']

# Defines two custom environment variables for the workflow. These are used for the Container registry domain, and a name for the Docker image that this workflow builds.
env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

# There is a single job in this workflow. It's configured to run on the latest available version of Ubuntu.
jobs:
  build-and-push-image:
    runs-on: ubuntu-latest
    # Sets the permissions granted to the `GITHUB_TOKEN` for the actions in this job.
    permissions:
      contents: read
      packages: write
      attestations: write
      id-token: write

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      # Uses the `docker/login-action` action to log in to the Container registry using the account and password that will publish the packages. Once published, the packages are scoped to the account defined here.
      - name: Log in to the Container registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      # This step uses docker/metadata-action to extract tags and labels that will be applied to the specified image. The id "meta" allows the output of this step to be referenced in a subsequent step. The `images` value provides the base name for the tags and labels.
      - name: Extract metadata (tags, labels) for Docker
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}

      # This step uses the docker/build-push-action action to build the image, based on your repository's Dockerfile. If the build succeeds, it pushes the image to GitHub Packages.
      - name: Build and push Docker image
        id: push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}

      # This step generates an artifact attestation for the image, an unforgeable statement about where and how it was built, increasing supply chain security.
      - name: Generate artifact attestation
        uses: actions/attest@v4
        with:
          subject-name: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          subject-digest: ${{ steps.push.outputs.digest }}
          push-to-registry: true
```

**Stap 3:** Commit en sync de nieuwe wijzigingen.
<img width="400" alt="image" src="https://github.com/user-attachments/assets/4fe91376-c758-4a00-8f1f-9c3b6ad62d33" />

**Stap 4:** Ga naar je project op github.com en klik op **Actions**. Normaal zie je hier meteen een nieuwe run verschijnen. Wacht tot het groene vinkje verschijnt.
<img width="900" alt="image" src="https://github.com/user-attachments/assets/075b0f31-2a62-45c4-a498-ce9b87e76429" />

**Stap 5:** Ga terug naar het scherm **Code**. Normaal zie je nu dat er een package gepubliceerd staat.
<img width="900" alt="image" src="https://github.com/user-attachments/assets/9e4d6c2f-c3ae-4798-a242-b0d3bf4fcc2b" />