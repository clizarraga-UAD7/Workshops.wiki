
# An Introduction to building Docker images

:construction:

<p><img src="https://miro.medium.com/v2/resize:fit:720/format:webp/1*p8k1b2DZTQEW_yf0hYniXw.png" width=480>

(Image credit: [Nilesh Jayanandana](https://medium.com/platformer-blog/practical-guide-on-writing-a-dockerfile-for-your-application-89376f88b3b5). Medium.)

***

[Docker Build](https://docs.docker.com/build/) is one of the most used features of [Docker Engine]( https://docs.docker.com/engine/). Whenever you want to create a new Docker image, Docker Build is involved. 

The most common method of creating a new Docker image is executing the command
```
docker build
```
This will send a build request to the Docker Engine.

There is a new client `docker buildx` build command, which is part of [Docker Buildx](https://github.com/docker/buildx), supporting new set of [builder instances](https://docs.docker.com/build/drivers/). 
 
[Docker Build](https://docs.docker.com/build/) is an ecosystem of tools:
* [Build and package an application](https://docs.docker.com/build/building/packaging/), reading the instructions from a [Dockerfile](https://docs.docker.com/engine/reference/builder/).
* [Allow multi-stage builds](https://docs.docker.com/build/building/multi-stage/), to keep images small with minimal dependencies. 
* [Build multi-platform images](https://docs.docker.com/build/building/multi-platform/) to run in different computer architectures.
* [Build drivers](https://docs.docker.com/build/drivers/) for different hardware configurations.
* [Optimize builds with cache management](https://docs.docker.com/build/cache/).
* [Continuous integrations](https://docs.docker.com/build/ci/) in software development processes.
* [Export](https://docs.docker.com/build/exporters/) to any desired artifact, not only Docker images. 
* [Load Dockerfile frontend dynamically](https://docs.docker.com/build/buildkit/dockerfile-frontend/) from container images.
* [Configure BuildKit](https://docs.docker.com/build/buildkit/configure/)




***

## References


* [Docker Build](https://docs.docker.com/build/). docker docs.
* [Docker Compose](https://docs.docker.com/compose/). docker docs.
* [Build a Docker Image just like how you would configure a VM](https://medium.com/platformer-blog/practical-guide-on-writing-a-dockerfile-for-your-application-89376f88b3b5). Nilesh Jayanandana. Medium.
* [Let’s publish a docker image to Docker Hub using a GitHub Action](https://medium.com/platformer-blog/lets-publish-a-docker-image-to-docker-hub-using-a-github-action-f0b17e5cceb3). Chamod Shehanka Perera. Medium.



***

Created: 03/03/2023 (C. Lizárraga); 
Last update: 03/06/2023 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)


[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)