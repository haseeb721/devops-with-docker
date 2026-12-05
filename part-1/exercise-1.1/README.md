# Exercise 1.1: Getting started

Started 3 nginx containers in detached mode, stopped two, left one running.

Commands:
```console
docker run -d --name ex11-a nginx
docker run -d --name ex11-b nginx
docker run -d --name ex11-c nginx
docker stop ex11-a ex11-b
docker ps -a --filter "name=ex11"
```

Output (`docker ps -a`):
```console
CONTAINER ID   IMAGE     COMMAND                  CREATED                  STATUS                              PORTS     NAMES
5f100c871adb   nginx     "/docker-entrypoint.…"   Less than a second ago   Up Less than a second               80/tcp    ex11-c
c897ddec6f12   nginx     "/docker-entrypoint.…"   1 second ago             Exited (0) Less than a second ago             ex11-b
39ec67b0f8e0   nginx     "/docker-entrypoint.…"   1 second ago             Exited (0) Less than a second ago             ex11-a
```
