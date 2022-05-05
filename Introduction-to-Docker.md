## A brief introduction to Docker

![Docker Logo](https://upload.wikimedia.org/wikipedia/commons/thumb/4/4e/Docker_%28container_engine%29_logo.svg/610px-Docker_%28container_engine%29_logo.svg.png)

***

### What is Docker?

<p><a href="https://www.docker.com" target="_parent">Docker</a>, a 
<a href="https://en.wikipedia.org/wiki/Platform_as_a_service" target="_parent">platform based service (PaaS)</a>
 uses <a href="https://en.wikipedia.org/wiki/OS-level_virtualization" target="_parent">OS-level virtualization</a> to deliver software in packages called containers.

<p><img src="https://docs.docker.com/engine/images/architecture.svg" title="Docker Architecture" width=640></p>

[Representation of Docker Architecture](https://docs.docker.com/get-started/overview/)


The [Docker software as a service](https://hub.docker.com) consists of three components:

**Software**: The [Docker Engine](https://docs.docker.com/engine/) includes:
* The _Docker daemon_, called `dockerd`, which is a process that manages Docker containers and handles container objects. The daemon _listens for requests_ sent via the Docker Engine [API](https://en.wikipedia.org/wiki/API).
* The _Docker client program_, called `docker`, provides a [command-line interface (CLI)](https://en.wikipedia.org/wiki/Command-line_interface), that allows users to interact with _Docker daemons_.

> **Note**: There is a _Docker Engine_ called [_Docker Desktop_](https://docs.docker.com/desktop/), available for [MacOS/Windows/Linux](https://docs.docker.com/engine/install/) that includes a _Docker daemon_ and _Docker client (CLI)_ and other tools to run locally on your machine.

**Objects**: 

Docker objects are various entities used to assemble an application in Docker. Objects are of three classes:

* A _Docker container_ is a standardized, encapsulated environment that runs applications, and is managed using the Docker API or CLI.
* A _Docker image_ is a read-only template used to build containers used to store and ship applications.
* A _Docker service_ allows containers to be scaled across multiple Docker daemons, resulting in what is known as a [Docker swarm](https://docs.docker.com/engine/swarm/), a set of cooperating daemons that communicate through the Docker API.

**Registries**: A [Docker registry](https://docs.docker.com/registry/) is a repository for Docker images. 

* Docker clients connect to registries to download ("pull") images for use or upload ("push") images that they have built. 
* Container registries can be public or private. Two main public registries are [Docker Hub](https://hub.docker.com), and [Gitlab Registry](https://about.gitlab.com/blog/2016/05/23/gitlab-container-registry/). Docker Hub is the default registry where Docker looks for images.

***

### using the Docker CLI 


***

Created: 05/03/2022 (C. Lizarraga); 
Last update: 05/04/2022 (C. Lizarraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)


<img src="https://datascience.arizona.edu/sites/default/files/footer-logo.png" width="256">
