### Steps:

1. Create file a file called example.txt
```
touch example.txt
```
2. Create a docker file: Dockerfile.simple and add the following:
```
# scratch is a special container that is totally empty FROM scratch
COPY example.txt /example.txt
```
3. Build the container
```
docker build -f Dockerfile.simple --tag simple .
```
The output must be :
```
Sending build context to Docker daemon  3.072kB
Step 1/2 : FROM scratch
 ---> 
Step 2/2 : COPY example.txt /example.txt
 ---> 8676da200bb5
Successfully built 8676da200bb5
Successfully tagged simple:latest
```
4. Listing the container:
```
docker image ls
```
output:
```
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
simple              latest              8676da200bb5        40 minutes ago      6B
```