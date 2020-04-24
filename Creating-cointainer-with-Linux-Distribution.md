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

5. Run the container:
```
docker run container-run cat /opt/example.txt
```
Ouput: 
```
Hello
```
Note how the cat /opt/example.txt command line gets executed. This is actually happening inside the container. We print the result in stdout in our stdout console. However, if there's a file created, as the container stops, the file is not saved in our local filesystem, but only inside container:

6. Execute a command inside the conatiner:
```
docker run container-run /bin/sh -c 'cat /opt/example.txt > out.txt'
```

7. Check that the file is in the container:
```
ls
```
Ouput:
```
Dockerfile.run  Dockerfile.simple  example.txt
```
The file is actually saved in a stopped container. Once the container has finished its run, it remains stopped by Docker until removed. You can see the stopped container with the docker ps -a command. A stopped container is not very interesting, though its filesystem is saved on disk.

We can also execute a shell in the container and interact with it. Remember to add the - it flag to keep the connection properly open, -i to keep stdin open, and -t to create a pseudo Terminal, you can remember it as interactive Terminal:

```
docker run -it container-run /bin/sh
```

Output:
```
/ # cd opt/
/opt # ls
example.txt
/opt # cat example.txt 
Hello
/opt # exit
```