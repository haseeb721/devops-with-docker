# Exercise 1.4: Missing dependencies

Ubuntu container running a loop that asks for a website and curls it.
curl was not installed in the image, so it was installed inside the
running container with apt-get, then `helsinki.fi` was entered.

Commands:
```console
docker run -i --rm --name ex14 ubuntu sh -c 'while true; do echo "Input website:"; read website; echo "Searching.."; sleep 1; curl http://$website; done'
docker exec ex14 apt-get update
docker exec ex14 apt-get install -y curl
# (then type: helsinki.fi)
```

Output (first request — `curl http://helsinki.fi` returns the 301 page):
```console
Input website:
Searching..
<html>
<head><title>301 Moved Permanently</title></head>
<body>
<center><h1>301 Moved Permanently</h1></center>
...
</html>
```

Note: after the input pipe closed, the `while true` loop kept printing
`Input website:` on EOF (see the tail of `run-output.txt`) — the container
was stopped with `docker stop ex14`. The 301 response above is the real
result of the exercise.
