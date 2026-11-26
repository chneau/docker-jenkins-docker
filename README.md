# docker-jenkins-docker

Docker image for Jenkins with Docker available inside the container.

## Usage

```bash
docker build -t jenkins-docker .
docker run --rm -p 8080:8080 -p 50000:50000 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins-docker
```

Mounting the Docker socket lets Jenkins run Docker commands; use a privileged container instead if the socket is not an option.

## License

MIT
