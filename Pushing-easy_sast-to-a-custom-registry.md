You may want to push your `easy_sast` docker image into a tool such as a [Private Docker Hub Repository](https://docs.docker.com/docker-hub/repos/#private-repositories) or sonatype's [Nexus product](https://www.sonatype.com/product-nexus-repository). In order to do that, follow these steps:
```bash
URL=https://example.com
TAG=0.1.0
COMMIT=$(git rev-parse HEAD)

docker login "${URL}"
docker push "${URL}/easy_sast:${TAG}"
docker push "${URL}/easy_sast:${COMMIT}"
docker push "${URL}/easy_sast:latest"
```