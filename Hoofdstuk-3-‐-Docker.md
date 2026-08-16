# Inleiding tot Docker

Docker is een open-source platform dat is ontworpen om het bouwen, delen en uitvoeren van containers te vereenvoudigen. Het laat toe om applicaties en hun dependencies te isoleren in lichtgewicht, zelfstandige omgevingen, bekend als Docker-containers. Deze containers kunnen vervolgens worden uitgevoerd op vrijwel elk systeem met Docker geïnstalleerd, ongeacht de onderliggende infrastructuur.

Vandaag is Docker een standaardtool binnen softwareontwikkeling en DevOps. Het wordt gebruikt om applicaties consistent te laten draaien op elke omgeving, van laptop tot productieserver, en vormt de basis voor orchestratietools zoals Kubernetes.

Docker-containers worden gemaakt met behulp van een Dockerfile. Een Dockerfile bevat de informatie om een image te bouwen. Wanneer een image wordt opgestart, wordt dat een container genoemd.

# Installatie-instructies Docker

Stap 1: 
Installeer Docker Dekstop: https://www.docker.com/products/docker-desktop/
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/fbe7699f-9d30-44fd-9019-5d7df5d624f5" />


Stap 2:
Open de geinstalleerde Docker Desktop Installer
Klik dan op installeer voor current user.
Als alles correct is gegaan zieje dit.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/f48e6620-a089-4f5b-83cb-b413b1cf12bc" />



# Basiscommando’s

## General Commands

**Start the Docker daemon**
```bash
docker -d
```

**Get help with Docker** (can also use `--help` on all subcommands)**
​```bash
docker --help
​```

**Display system-wide information**
​```bash
docker info
​```

---

## Images

**Build an image from a Dockerfile**
​```bash
docker build -t <image_name> .
​```

**Build an image from a Dockerfile without cache**
​```bash
docker build -t <image_name> . --no-cache
​```

**List local images**
​```bash
docker images
​```

**Delete an image**
​```bash
docker rmi <image_name>
​```

**Remove all unused images**
​```bash
docker image prune
​```

---

## Containers

**Create and run a container from an image, with a custom name**
​```bash
docker run --name <container_name> <image_name>
​```

**Run a container and publish a container's port(s) to the host**
​```bash
docker run -p <host_port>:<container_port> <image_name>
​```

**Run a container in the background**
​```bash
docker run -d <image_name>
​```

**Start or stop an existing container**
​```bash
docker start|stop <container_name> (or <container_id>)
​```

**Remove a stopped container**
​```bash
docker rm <container_name>
​```

**Open a shell inside a running container**
​```bash
docker exec -it <container_name> sh
​```

**Fetch and follow the logs of a container**
​```bash
docker logs -f <container_name>
​```

**Inspect a running container**
​```bash
docker inspect <container_name> (or <container_id>)
​```

**List currently running containers**
​```bash
docker ps
​```

**List all containers (running and stopped)**
​```bash
docker ps --all
​```

**View resource usage stats**
​```bash
docker container stats
​```


bron: https://www.docker.com/resources/cli-cheat-sheet/

# Dockerfile

Een Dockerfile is een tekstbestand waarin de instructies staan voor het bouwen van een Docker-image. Het bevat alle stappen die nodig zijn om de omgeving te configureren, de applicatie te bouwen en de afbeelding te maken die nodig is om de applicatie uit te voeren in een container.

## Voorbeeld

```dockerfile
# Gebruik een officiële Node.js-runtime als base image
FROM node:22-alpine

# Configureer de werkmap binnen de container
WORKDIR /app

# Kopieer de bestanden van het project naar de werkmap
COPY . .

# Installeer Node.js dependencies
RUN yarn install --production

# Commando dat wordt uitgevoerd wanneer de container wordt gestart
CMD ["node", "./src/index.js"]
```

bron: https://docs.docker.com/reference/dockerfile/

# Docker Compose

Docker Compose is een tool waarmee je eenvoudig multi-container Docker-applicaties kunt definiëren en beheren met behulp van een YAML-configuratiebestand. Met Docker Compose kun je de verschillende services, netwerkinstellingen, volumes en andere configuratie-opties van je applicatie specificeren, waardoor het gemakkelijker wordt om complexe applicatiestacks te bouwen en te implementeren.

## Voorbeeld

```yaml

# Services communiceren met elkaar via networks
services:
  frontend:
    image: example/webapp
    ports:
      - "443:8043"
    networks:
      - front-tier
      - back-tier
    configs:
      - httpd-config
    secrets:
      - server-certificate
  backend:
    image: example/database
    volumes:
      - db-data:/etc/data
    networks:
      - back-tier

# Services slaan persistente data op in volumes
volumes:
  db-data:
    driver: flocker
    driver_opts:
      size: "10GiB"

# Configs bevatten runtime-/platformafhankelijke configuratiedata, gemount als bestand
configs:
  httpd-config:
    external: true

# Secrets zijn gevoelige configuratiedata, veilig gemount als bestand in de container
secrets:
  server-certificate:
    external: true

# Networks leggen een IP-route aan tussen containers binnen verbonden services
networks:
  front-tier: {}
  back-tier: {}
```

Bron: https://docs.docker.com/compose/intro/compose-application-model/

