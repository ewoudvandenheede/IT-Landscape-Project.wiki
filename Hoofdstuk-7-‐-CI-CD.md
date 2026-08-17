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

Nu zit je code verbonden met github!



# Gebruik GitHub actions om een CI/CD pipeline te maken die automatisch een docker image op jouw Github Repo zet wanneer een file aangepast wordt

Stap 1: Maak de map .github aan naast package.json. Maak in de .github map de workflow map aan. En voeg dan uiteindelijk daarin een file met de naam "docker-publish.yml"


<img width="426" height="595" alt="image" src="https://github.com/user-attachments/assets/f7b73724-84a1-4e5e-9a6d-142f4ab16d40" />


Stap 2: Plaats deze text in de file.

```bash
#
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
      #
    steps:
      - name: Checkout repository
        uses: actions/checkout@v6
      # Uses the `docker/login-action` action to log in to the Container registry registry using the account and password that will publish the packages. Once published, the packages are scoped to the account defined here.
      - name: Log in to the Container registry
        uses: docker/login-action@65b78e6e13532edd9afa3aa52ac7964289d1a9c1
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      # This step uses [docker/metadata-action](https://github.com/docker/metadata-action#about) to extract tags and labels that will be applied to the specified image. The `id` "meta" allows the output of this step to be referenced in a subsequent step. The `images` value provides the base name for the tags and labels.
      - name: Extract metadata (tags, labels) for Docker
        id: meta
        uses: docker/metadata-action@9ec57ed1fcdbf14dcef7dfbe97b2010124a938b7
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
      # This step uses the `docker/build-push-action` action to build the image, based on your repository's `Dockerfile`. If the build succeeds, it pushes the image to GitHub Packages.
      # It uses the `context` parameter to define the build's context as the set of files located in the specified path. For more information, see [Usage](https://github.com/docker/build-push-action#usage) in the README of the `docker/build-push-action` repository.
      # It uses the `tags` and `labels` parameters to tag and label the image with the output from the "meta" step.
      - name: Build and push Docker image
        id: push
        uses: docker/build-push-action@f2a1d5e99d037542a71f64918e516c093c6f3fc4
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
      
      # This step generates an artifact attestation for the image, which is an unforgeable statement about where and how it was built. It increases supply chain security for people who consume the image. For more information, see [Using artifact attestations to establish provenance for builds](/actions/security-guides/using-artifact-attestations-to-establish-provenance-for-builds).
      - name: Generate artifact attestation
        uses: actions/attest@v4
        with:
          subject-name: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME}}
          subject-digest: ${{ steps.push.outputs.digest }}
          push-to-registry: true
      

```


Stap 3: Commit en synch de nieuwe changes

<img width="425" height="607" alt="image" src="https://github.com/user-attachments/assets/4fe91376-c758-4a00-8f1f-9c3b6ad62d33" />


Stap 4: Ga naar je github.com project en klik op actions. Normaal zieje nu daar iets. Wacht tot er een groen vinkje verschijnt.
<img width="1920" height="1030" alt="image" src="https://github.com/user-attachments/assets/075b0f31-2a62-45c4-a498-ce9b87e76429" />


Stap 5: Ga terug naar 'Code' screen en normaal zouje nu dat er een package staat.

<img width="1920" height="1033" alt="image" src="https://github.com/user-attachments/assets/9e4d6c2f-c3ae-4798-a242-b0d3bf4fcc2b" />








