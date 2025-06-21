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

**Docker CMD vs Entrypoint:**
* Following table will summarize:

| CMD | Entrypoint |
|-|-|
| Can be overridden | Can NOT be overridden completely |
| Arguments of docker run replaces this | Arguments of docker run appends to  this|

* Combining both is good. Primary command can be in ENTRYPOINT while optional flags can be in CMD.
* Example:

```
ENTRYPOINT ["/usr/bin/my-app"]
CMD ["--config", "/etc/my-app/default.conf"]
```
* We can change the optional flags in docker run: `docker run my-image --config /etc/my-app/custom.conf` 


**Docker Scratch:**
* Reserver keyword in docker.
* It's container from scratch. Gives full control.
* Pros: Less noise Cons: Binary has to complete.
* Example(Assuming binary is complete, no dependencies):

```
FROM scratch
ADD hello /
CMD ["/hello"]
```
* Usually computer programs have following dependencies:
   * Programming language runtime
   * Dynamically linked C libraries
   * CA certificates

**Docker Multi stage pipelines:**
* Docker files with multiple FROM statement.
* Each FROM instruction can use a different base, and each of them begins a new stage of the build. 
* We can selectively copy artifacts from one stage to another, leaving behind everything we don't want in the final image.
* Example:

```
# syntax=docker/dockerfile:1
FROM golang:1.24
WORKDIR /src
COPY <<EOF ./main.go
package main

import "fmt"

func main() {
  fmt.Println("hello, world")
}
EOF
RUN go build -o /bin/hello ./main.go

FROM scratch
COPY --from=0 /bin/hello /bin/hello
CMD ["/bin/hello"]
```
* [Reference](https://docs.docker.com/build/building/multi-stage/)

**Docker Best Practices:**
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

**Docker security:**
* Docker host and container share same kernel.
* Processes running in container can be seen in host with different user and process id.
* We can mention USER <username> in docker file to make the user predictable.
* Docker provides limited capabilities for the container users(capability.h).
* If a docker container runs all process as root(by default), In host it will be root as well but with limited capabilities.
* We have ability to provide more capabilities during docker run. 
* container with root access can be vulnerable for host.
* Best practice: 
    * create a user in docker file.
         * `RUN useradd -ms /bin/bash newuser`
    * `user user_name`, after that all commands will run in non root mode.
         * `USER newuser`
`           WORKDIR /home/newuser`
