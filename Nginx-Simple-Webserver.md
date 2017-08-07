**1. Introduction**

All files needed to build this image can be procured from: 

https://github.com/sgeorge/dockerfiles/tree/master/alpine/nginx

**2. Directory Contents**

* **conf** directory - Nginx configuration files reside here. You may customize these configuration files and add other configuration files too
* **docker-entrypoint.d** directory - Scripts that should run before starting the final service should reside here. They are run in order. The simplest way to ensure the order is to [start the script name with a number as shown](https://github.com/sgeorge/dockerfiles/blob/master/alpine/nginx/docker-entrypoint.d/). In this image [this script](https://github.com/sgeorge/dockerfiles/blob/master/alpine/nginx/docker-entrypoint.d/10_update_upgrade) runs first and ensures that the container is installed with the latest security updates and the most recent version of software before it runs.
* **scripts** directory - Contains the script that runs all entrypoint scripts in **docker-entrypoint.d**
* **www** directory - contains the temporary **index.html** file to display when **Nginx** starts
* **[Dockerfile](https://github.com/sgeorge/dockerfiles/blob/master/alpine/nginx/Dockerfile)** - the file with instructions on building this Docker image. See if there are [ways to customize](https://docs.docker.com/engine/reference/builder/) it for your own purpose :-)
* **README.md** - File with information on [using the Automated pre-built image](https://hub.docker.com/r/broadtech/alpine-nginx/)
