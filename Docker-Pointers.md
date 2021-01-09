**Docker Volumes:**
* Its used for mounting host to container.
* Basically to persist data after images is stopped.
* Command `docker run -v host_volume:container_volume`
* There are three kind of volumes:

|Volume Type|Comments|
|---|---|
|Host volume|We define where in host the reference will be created|
|Anonymous Volume| Its created by docker itself in `/var/lib/docker/volumes/`|
|Named Volume(Used in production)|Its created by docker itself in `/var/lib/docker/volumes/` using the name given|


**Docker Best Practices**
* `apt-get update && apt-get install -y software`, they must be in same line. 
if update is in separate line it might be cached.
* ***Use COPY over ADD***, using ADD increases complexity in docker file. ADD does extract as well, applies more checks can be slow.
* Use docker cache smartly, ***Copy and and install dependency first***
   * copy files to install.
   * install those files.
   * copy source code.
   * ***Reason: Change in source code will not rebuilt everything but use cache.***
* ***Use tag name over latest***
* ***Docker build process should be completely independent of any other container.***
* ENV and EXPOSE should be declared before we use it or end of docker file.
* ***Volumes during run not during build.***

