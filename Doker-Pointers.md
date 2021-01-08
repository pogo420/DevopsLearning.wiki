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
