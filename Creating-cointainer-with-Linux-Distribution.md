### Steps:

1. Create a file: Dockerfile.run with the following:
```
FROM alpine
RUN mkdir -p /opt/
COPY example.txt /opt/example.txt
```
2. Create the container:
```
docker build -f Dockerfile.run --tag container-run .
```

Output:

```
Sending build context to Docker daemon  4.096kB
Step 1/3 : FROM alpine
latest: Pulling from library/alpine
cbdbe7a5bc2a: Pull complete 
Digest: sha256:9a839e63dad54c3a6d1834e29692c8492d93f90c59c978c1ed79109ea4fb9a54
Status: Downloaded newer image for alpine:latest
 ---> f70734b6a266
Step 2/3 : RUN mkdir -p /opt/
 ---> Running in 106e95e28e5a
Removing intermediate container 106e95e28e5a
 ---> 7a8abdd252bf
Step 3/3 : COPY example.txt /opt/example.txt
 ---> 8a583eeff18e
Successfully built 8a583eeff18e
Successfully tagged container-run:latest
```

4. List container:
```
docker image ls
```
output
```
REPOSITORY          TAG                 IMAGE ID            CREATED              SIZE
container-run       latest              8a583eeff18e        About a minute ago   5.61MB
simple              latest              8676da200bb5        About an hour ago    6B
alpine              latest              f70734b6a266        18 hours ago         5.61MB
```