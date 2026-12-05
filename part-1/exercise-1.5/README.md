# Exercise 1.5: Sizes of images

Compared the ubuntu and alpine versions of `devopsdockeruh/simple-web-service`.
The alpine image is much smaller, and the secret message works on both.

Commands:
```console
docker pull devopsdockeruh/simple-web-service:ubuntu
docker pull devopsdockeruh/simple-web-service:alpine
docker images devopsdockeruh/simple-web-service
```

Output (`docker images`):
```console
IMAGE                                      ID             DISK USAGE   CONTENT SIZE   EXTRA
devopsdockeruh/simple-web-service:alpine   dd4d367476f8       24.3MB         7.93MB        
devopsdockeruh/simple-web-service:ubuntu   d44e1dce3987        126MB         33.7MB        
```

Secret message (alpine, from `docker exec <container> tail -f ./text.log`):
```console
Secret message is: 'You can find the source code here: https://github.com/docker-hy'
```
