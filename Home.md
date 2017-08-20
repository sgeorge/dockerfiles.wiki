# Welcome to [dockerfiles](https://github.com/sgeorge/dockerfiles) Wiki

### [[Images and customization information]]

### [[Need for Copyright and Licence]]

This Wiki will guide you through the things you can do with the contents in [dockerfiles](https://github.com/sgeorge/dockerfiles) repository. The [Dockerfiles](https://docs.docker.com/engine/reference/builder/) and other configuration files in each directory allow you to build and customize Docker images for you. If you are not interested in building Docker images yourself then you can directly use the docker images pre-built for you from these Dockerfiles at [Docker Hub](https://hub.docker.com/u/broadtech/) and run services and applications with a single command.

**To search for images pre-built using the Dockerfiles in this repository**

    $ sudo docker search broadtech 
    NAME                               DESCRIPTION                                         AUTOMATED
 
    broadtech/alpine-apache2           Apache 2 Webserver Deployment on Alpine Linux          [OK]
    broadtech/debian-stretch-mongodb   Deploy MongoDB on Debian Stretch                       [OK]
    broadtech/alpine-nginx             Deploy Nginx on Alpine Linux                           [OK]
    broadtech/debian-stretch-nginx     Deploy Nginx on Debian Stretch                         [OK]
    broadtech/alpine-mariadb           MariaDB deployed on Alpine Linux                       [OK]
    broadtech/alpine-php7-fpm          PHP 7 FPM deployed on Alpine Linux                     [OK]

**To deploy services and applications using the pre-built image** ( in this case alpine-nginx )

    $ sudo docker run broadtech/alpine-nginx

**To get a shell prompt for customizing the container first**

    $ sudo docker run -it --entrypoint="/bin/sh" broadtech/alpine-nginx

**To run the container in background**

    $ sudo docker run -d broadtech/alpine-nginx

For a Debian Image it will be --entrypoint="/bin/bash"

The content in the [dockerfiles](https://github.com/sgeorge/dockerfiles) repository is free for everyone to modify and customize and use. In order to give people legal permission to use these contents in the freest way they are released in the [ISC Licence](https://en.m.wikipedia.org/wiki/ISC_license) terms



