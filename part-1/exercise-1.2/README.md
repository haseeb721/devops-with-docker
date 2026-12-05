# Exercise 1.2: Cleanup

Removed all containers and images to clean the Docker daemon.

Commands:
```console
docker rm -f $(docker ps -aq)
docker rmi -f $(docker images -q)
docker ps -a
docker images
```

Output (`docker ps -a`):
```console
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

Output (`docker images`):
```console
IMAGE   ID             DISK USAGE   CONTENT SIZE   EXTRA
```
