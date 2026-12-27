# Prebuilt Docker images

This repository builds and publishes the Dockerfiles under `images/` to GitHub
Container Registry (GHCR). Pull the agent-browser image with:

```sh
docker pull ghcr.io/<owner>/agent-browser:latest
```

Run it with Docker Compose:

```yaml
services:
  agent-browser:
    image: ghcr.io/<owner>/agent-browser:latest
    shm_size: "256mb"
    cpus: "1.0"
    mem_limit: "1g"
```

Start the container with `docker compose up -d`.

## How to add a new image

1. Create `images/<new-name>/Dockerfile`.
2. Push the change to `main`; GitHub Actions discovers the Dockerfile and builds
   and publishes the image as `ghcr.io/<owner>/<new-name>:latest`.

You can also manually run the **Build and push images** workflow to rebuild all
images, or specify an image name to rebuild only that image. Images are also
rebuilt weekly.

> On the first push, set the package visibility to **Public** in GitHub Package
> Settings if you want others to pull it without authentication.
