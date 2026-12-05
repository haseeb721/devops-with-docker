# Exercise 1.6: Hello Docker Hub

The image `devopsdockeruh/pull_exercise` asks for a password. Its Dockerfile
and README are inside the image and say the password is `basics`:

```console
$ docker run --rm --entrypoint sh devopsdockeruh/pull_exercise -c "cat README.md; cat Dockerfile"
This is the readme, use input "basics" to complete this exercise.
FROM node:alpine
WORKDIR /usr/app
COPY . .
CMD ["node", "index.js"]
```

Commands:
```console
docker pull devopsdockeruh/pull_exercise
echo "basics" | docker run -i --rm devopsdockeruh/pull_exercise
```

Output:
```console
Give me the password: You found the correct password. Secret message is:
"This is the secret message"
```

Full output in `run-output.txt`.
