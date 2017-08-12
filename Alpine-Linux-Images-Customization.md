### Alpine Linux Container Security
In order to incorporate the latest software with security fixes a script named [10_update_upgrade](https://github.com/sgeorge/dockerfiles/blob/master/alpine/nginx/docker-entrypoint.d/10_update_upgrade) will run before the container starts. This can slow down the container start up time. You can disable this script in the **Dockerfile** and rebuild the image to avoid this feature and the delay caused there by.

1. **[[Nginx Simple Webserver]]**