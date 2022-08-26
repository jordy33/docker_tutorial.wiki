# List images
docker image ls -a
# Pull image
docker pull ubuntu:20.04
# List images
docker image ls -a
# Create container from image
docker run -it -p 8086:8086 <image ID>
# List running containers
docker ps -a or docker container ls
# commit an image new with a label
docker commit 8c573f9778a0 python39
# start container
docker start <container id>
# list images
docker images
# join a running container
docker exec -it 626c005369d0 /bin/bash
# list containers
docker ps -a or docker container ls
# stop containers
docker stop <container id>

Docker File<
```
FROM ubuntu:20.04
MAINTAINER JorgeMacias
ENV DEBIAN_FRONTEND noninteractive
ENV TZ="America/Mexico_City"
RUN apt-get update
RUN apt-get install -y apt-utils
RUN apt-get -y install tzdata
RUN apt-get --no-install-recommends -y install python3.9
RUN apt-get -y install python3.9-venv
RUN apt-get -y install python3.9-dev
RUN apt-get -y install libmysqlclient-dev
RUN apt-get -y install build-essential
RUN apt-get -y install python3-wheel
RUN apt-get -y install libssl-dev
RUN apt-get -y install libmysqlclient-dev
RUN apt-get -y install default-libmysqlclient-dev
RUN apt-get -y install git
RUN ln -fs /usr/share/zoneinfo/America/Mexico_City /etc/localtime && \
    dpkg-reconfigure -f noninteractive tzdata
RUN cd /home
RUN git clone https://github.com/jordy33/sun2 /home/sun
RUN python3.9 -m venv /home/sun/venv
RUN /home/sun/venv/bin/pip3 install wheel
RUN /home/sun/venv/bin/pip3 install -r /home/sun/requirements.txt
EXPOSE 80
CMD /home/sun/venv/bin/python3.9 /home/sun/manage.py  runserver 0.0.0.0:80
```