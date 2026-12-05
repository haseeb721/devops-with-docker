# Exercise 1.3: Secret message

Ran the `devopsdockeruh/simple-web-service:ubuntu` container and followed
its log file. Every ~10 seconds it prints a secret message.

Commands:
```console
docker run -d --name ex13 devopsdockeruh/simple-web-service:ubuntu
docker exec ex13 tail -f ./text.log
```

Secret message (from `text.log`):
```console
Secret message is: 'You can find the source code here: https://github.com/docker-hy'
```

Full log in `text-log.txt`.
