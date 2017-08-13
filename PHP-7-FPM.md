**1. Introduction**

All files needed to build this image can be procured from:

[https://github.com/sgeorge/dockerfiles/tree/master/alpine/php7-fpm](https://github.com/sgeorge/dockerfiles/tree/master/alpine/php7-fpm)

**2. Directory Contents**

* **conf** directory - PHP 7 FPM configuration files reside here. You may customize these configuration files and add other configuration files too

* **docker-entrypoint.d** directory - Scripts that should run before starting the final service should reside here. They are run in order. The simplest way to ensure the order is to [start the script name with a number as shown](https://github.com/sgeorge/dockerfiles/tree/master/alpine/php7-fpm/docker-entrypoint.d). In this image, [this script](https://github.com/sgeorge/dockerfiles/blob/master/alpine/php7-fpm/docker-entrypoint.d/10_update_upgrade) runs first and ensures that the container is installed with the latest security updates and the most recent version of software before it runs.

* **scripts** directory - Contains the script that runs all entrypoint scripts in **docker-entrypoint.d**

* **www** directory - contains the temporary **index.php** file to display when php7-fpm starts

* **[Dockerfile](https://github.com/sgeorge/dockerfiles/blob/master/alpine/php7-fpm/Dockerfile)** - the file with instructions on building this Docker image. See if there are [ways to customize](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/) it for your own purpose :-)

* **README.md** - File with information on using the [Automated pre-built image](https://hub.docker.com/r/broadtech/alpine-php7-fpm/)

Once the container is up as [mentioned](https://github.com/sgeorge/dockerfiles/blob/master/alpine/php7-fpm/README.md), and you get the IP Address, you can check if php7-fpm is working from the commandline

    $ sudo docker ps                                                       
    CONTAINER ID        IMAGE                       COMMAND                  CREATED            STATUS              PORTS               NAMES
    caba5b8b4553        broadtech/alpine-php7-fpm   "/usr/sbin/run_par..."   48 seconds ago      Up 44 seconds       9000/tcp            objective_dijkstra
    $ sudo docker inspect caba5b8b4553 |grep IPAddress                    
                "SecondaryIPAddresses": null,               
                "IPAddress": "172.17.0.2",                  
                        "IPAddress": "172.17.0.2", 

    $ SCRIPT_NAME=/ping \
    > SCRIPT_FILENAME=/ping \
    > REQUEST_METHOD=GET \
    > cgi-fcgi -bind -connect 172.17.0.2:9000
    X-Powered-By: PHP/7.1.5
    Content-type: text/plain;charset=UTF-8
    Expires: Thu, 01 Jan 1970 00:00:00 GMT
    Cache-Control: no-cache, no-store, must-revalidate, max-age=0

You can see the status page using:

    SCRIPT_NAME=/status \
    SCRIPT_FILENAME=/status \
    QUERY_STRING=full \
    REQUEST_METHOD=GET \
    cgi-fcgi -bind -connect <ip-address>:9000

You can see the index.php file using:

    SCRIPT_NAME=/index.php \
    SCRIPT_FILENAME=/index.php \
    REQUEST_METHOD=GET \
    cgi-fcgi -bind -connect <ip-address>:9000

     



