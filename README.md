# 🤖 Jenkins with Docker Compose

Get a local Jenkins with Docker support running in a few commands. Not for production.

![Jenkins](https://img.shields.io/badge/Jenkins-LTS_JDK21-D24939) ![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)

## What's inside

- Custom Jenkins LTS (JDK 21) image with the Docker CLI
- Docker-in-Docker service, connected over TLS
- Named volumes so Jenkins data persists
- Web UI on port 8080, agent port 50000

## Run locally

Install Docker (for example Docker Desktop), then:

```bash
git clone https://github.com/s-kumar00/Jenkins.git
cd Jenkins
docker build -t my-jenkins .
docker compose up -d
```

Open http://localhost:8080 and finish the setup wizard. Get the unlock password with:

```bash
docker exec my-jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

![Jenkins welcome screen](jenkins.png)

Stop with `docker compose down`. To also delete all data and images:
`docker compose down --volumes --rmi all`

## Credits

Mostly based on the [official Jenkins Docker instructions](https://www.jenkins.io/doc/book/installing/docker/),
using Docker Compose to reduce the number of steps.

Set up by [Sikandar Kumar](https://github.com/s-kumar00).
