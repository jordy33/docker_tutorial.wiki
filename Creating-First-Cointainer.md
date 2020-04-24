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
This creates a Docker image that only contains the example.txt file. It's not very useful, but quite small—only 6 bytes. That's because it inherits from the empty container, scratch. It then copies the example.txt file inside the location in the
/example.txt container.

Let's take a look at the docker build command. The Dockerfile is defined with the -
f parameter, the tag of the resulting image is defined with --tag , and the
context parameter is defined as dot (.). The context parameter is the reference to where to look for the files defined in the steps in the Dockerfile.
The image also has the image ID 8676da200bb5, which is assigned automatically. This is a hash of the contents of the filesystem. 
