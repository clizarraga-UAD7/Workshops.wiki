## A brief introduction to Docker Containers

:construction:

![Docker Logo](https://upload.wikimedia.org/wikipedia/commons/thumb/4/4e/Docker_%28container_engine%29_logo.svg/610px-Docker_%28container_engine%29_logo.svg.png)

***

### What is Docker? :whale:

<p><a href="https://www.docker.com" target="_parent">Docker</a>, a 
<a href="https://en.wikipedia.org/wiki/Platform_as_a_service" target="_parent">platform based service (PaaS)</a>
 uses <a href="https://en.wikipedia.org/wiki/OS-level_virtualization" target="_parent">OS-level virtualization</a> to deliver software in packages called containers.

In other words, Docker is a platform used to containerize your software. With it, you can build your application,  packaging it with all dependencies required for your application into a container. These containers can then be easily shipped to run on other machines

<p><img src="https://docs.docker.com/engine/images/architecture.svg" title="Docker Architecture" width=640></p>

[Representation of Docker Architecture](https://docs.docker.com/get-started/overview/)

<p><img src="https://github.com/clizarraga-UAD7/Workshops/blob/main/DockerContainerizedApplications.png" title="Docker Containerized Apps" width=480></p>

The [Docker software as a service](https://hub.docker.com) consists of three components:

**Software**: The [Docker Engine](https://docs.docker.com/engine/) includes:
* The _Docker daemon_, called `dockerd`, which is a process that manages Docker containers and handles container objects. The daemon _listens for requests_ sent via the Docker Engine [API](https://en.wikipedia.org/wiki/API).
* The _Docker client program_, called `docker`, provides a [command-line interface (CLI)](https://en.wikipedia.org/wiki/Command-line_interface), that allows users to interact with _Docker daemons_.

<details><summary> :memo: Note: (click to open)</summary>

>  There is a _Docker Engine_ called [_Docker Desktop_](https://docs.docker.com/desktop/), available for [MacOS/Windows/Linux](https://docs.docker.com/engine/install/) that includes a _Docker daemon_ and _Docker client (CLI)_ and other tools to run locally on your machine.

</details>

**Objects**: 

Docker objects are various entities used to assemble an application in Docker. Objects are of three classes:

* A _Docker container_ is a standardized, encapsulated environment that runs applications, and is managed using the Docker API or CLI.
* A _Docker image_ is a read-only template used to build containers used to store and ship applications.
* A _Docker service_ allows containers to be scaled across multiple Docker daemons, resulting in what is known as a [Docker swarm](https://docs.docker.com/engine/swarm/), a set of cooperating daemons that communicate through the Docker API.

An important distinction is between _base_ and _child_ images. 
* A _base image_ is an images that has no parent image, usually are images with some OS version installed (`busybox`, `alpine`, `ubuntu`, `centos`, `amazonlinux`, `debian`, etc.)
* A _child image_ is build on a base image with some extra functionality integrated.

Then we can find _official_ and _user_ images. 
* [_Official images_](https://hub.docker.com/search?q=&image_filter=official&page=1) are maintained and supported by the staff at Docker. 
* _User images_ are images build on _base images_ with extra functionalities, created and shared by general users. These images can be identified as `user/image-name`. You can find [_certified users_](https://hub.docker.com/search?q=&image_filter=store) and general users.  

**Registries**: A [Docker registry](https://docs.docker.com/registry/) is a repository for Docker images. 

* Docker clients connect to registries to download ("pull") images for use or upload ("push") images that they have built. 
* Container registries can be public or private. Two main public registries are [Docker Hub](https://hub.docker.com), and [Gitlab Registry](https://about.gitlab.com/blog/2016/05/23/gitlab-container-registry/). Docker Hub is the default registry where Docker looks for images.

***

### Docker images at Docker Hub :whale:

Docker Hub ([https://hub.docker.com](https://hub.docker.com)), is the official repository for images. 

Some popular images are: 
* [Hello World](https://hub.docker.com/_/hello-world). Used for testing your Docker Engine installation. (To download it type: `docker pull hello-world`). 
* [Alpine](https://hub.docker.com/_/alpine). It is a minimal Linux image less than 5MB in size. (To download it type: `docker pull alpine`).
* [Ubuntu](https://hub.docker.com/_/ubuntu). Is an Ubuntu Linux distribution. (To download: `docker pull ubuntu`) 
* [rocker/rstudio](https://hub.docker.com/r/rocker/rstudio). RStudio image. (To download: `docker pull rocker/rstudio`)  
* [jupyter/datascience-notebook](https://hub.docker.com/r/jupyter/datascience-notebook/). Jupyter Notebook Data Science Stack. (To download: `docker pull jupyter/datascience-notebook`)
* [pangeo/pangeo-notebook](https://hub.docker.com/r/pangeo/pangeo-notebook). Pangeo big data geosciences. (To download: `docker pull pangeo/pangeo-notebook`).

***

### Getting Started with Docker :whale:

:information_source: First, you need to open a user account on [Docker.com](https://www.docker.com).

Next, to use Docker, you need to have either installed [**Docker Desktop**](https://docs.docker.com/get-docker/) on your machine or have access to a [**Github Codespaces**](https://github.com/features/codespaces) developing environment in an Organization Github.

Docker Desktop will install all docker tools for container development and deployment. It provides with all needed software for running containers in our local machine.  

<p><img src="https://github.com/clizarraga-UAD7/Workshops/blob/main/DockerDesktop1.png" width=640 title="Docker Desktop">

It is a good practice, to also have an integrated code development environment [**VS Code Editor**](https://code.visualstudio.com) installed in your computer, that allows you to easily synchronize files with Github repositories. Please install it on your machine. 

Aside that you can develop code using VS Code, you can also add a collection of extensions to integrate Container development and deployment (Docker, Kubernetes, Google Cloud, Azure and others), work in Data Science (Python, Jupyter Notebooks, PyTorch, Azure ML and more). 

<p><img src="https://github.com/clizarraga-UAD7/Workshops/blob/main/VSCode1.png?raw=true" width=640 title="VS Code IDE">

We will assume that you have your environment ready to start working with Docker. 

#### Exercise 1. Testing your Docker environment with the hello-world docker image.

Open VSCode, and start a Terminal.

You can do a simple test, running the hello-world docker application. 

`docker run hello-world`

The docker API will download the `hello-world` latest image and run it as a container and you should be getting back a message as a result of the action

```
Hello from Docker!
This message shows that your installation appears to be working correctly. ...
```
And it explains all the processes that were involved in printing the Hello World message to your Terminal.

Next, we can enter the command: `docker ps -a` and the docker system will show a log history of containers that have been executed. Of the returned information, we need to note the `CONTAINER_ID`. We can clean these cache memory by executing the command `docker rm CONTAINER_ID`, it is sufficient to enter the first 3 unique characters of the `CONTAINER_ID`, we do not need to enter the full ID.   

  
### Basic Docker commands :computer:

The main docker command option is `--help`: [`docker --help`](https://docs.docker.com/engine/reference/commandline/cli/)

**Initial commands:**
| Command | Description |
| :--      | :--        |
| [`docker --help`](https://docs.docker.com/engine/reference/commandline/cli/) | List all Docker command options |
| [`docker create IMAGE_NAME`](https://docs.docker.com/engine/reference/commandline/create/) | Searches [Docker Hub](https://hub.docker.com) for that image, downloads it to your system and creates a stopped container. |
| [`docker run [Options] IMAGE_NAME`](https://docs.docker.com/engine/reference/commandline/run/) |  If image is not found, will search Docker Hub, download it and run it. |
| [`docker rename CONTAINER NEW_NAME`](https://docs.docker.com/engine/reference/commandline/rename/) | Rename a container. |
| [`docker search TERM`](https://docs.docker.com/engine/reference/commandline/search/) | Searches [Docker Hub](https://hub.docker.com) for images. |

 
**Container and Image manipulation**:
| Command | Description |
| :--  | :--  |
| [`docker container --help`](https://docs.docker.com/engine/reference/commandline/container/) | List Docker container options |
| [`docker container ls`](https://docs.docker.com/engine/reference/commandline/container_ls/)  | List containers |
|  [`docker ps`](https://docs.docker.com/engine/reference/commandline/ps/)  | List the running containers | 
|  `docker ps -a` | Lists all active containers status |
| [`docker container rm CONTAINER_ID`](https://docs.docker.com/engine/reference/commandline/container_rm/)  or [`docker rm CONTAINER_ID`](https://docs.docker.com/engine/reference/commandline/rm/)  | Removes a container by ID |
| [`docker image --help`](https://docs.docker.com/engine/reference/commandline/image/) | List Docker image options | 
| [`docker image ls`](https://docs.docker.com/engine/reference/commandline/image_ls/) | Lists available local static docker images |
| [`docker image rm IMAGE_ID`](https://docs.docker.com/engine/reference/commandline/image_rm/) or [`docker rmi IMAGE_ID`](https://docs.docker.com/engine/reference/commandline/rmi/) | Removes a specific static docker image | 

From the terminal you can list the running containers by typing: `docker ps -a` or `docker container ls`. These commands will return information of the running containers (`CONTAINER ID`, `IMAGE`, `COMMAND`, `CREATED`, `STATUS`, `PORT`, `NAME`). The `CONTAINER ID` and `IMAGE` will be used as an argument for other docker commands. The `CONTAINER_ID` and `NAME` tags, change every run. 

<details close>

  <summary> :memo: Note: (click to open)</summary>
(We can substitute the full `CONTAINER_ID` or `IMAGE_ID` string, with the first 3 or 4 unique characters of the ID)

</details>

**Docker Start/Stop/Restart/Pause/Unpause `CONTAINER_ID`:**.

| Command | Description |
| :--     | :--         |
| [`docker start CONTAINER_ID`](https://docs.docker.com/engine/reference/commandline/start/) |  Starts a stopped container | 
| [`docker stop CONTAINER_ID`](https://docs.docker.com/engine/reference/commandline/stop/) |  Stops a running container |
| [`docker restart CONTAINER_ID`](https://docs.docker.com/engine/reference/commandline/restart/) |  Restarts a stopped container |
| [`docker pause CONTAINER_ID`](https://docs.docker.com/engine/reference/commandline/pause/) |  Pauses a running container |
| [`docker unpause CONTAINER_ID`](https://docs.docker.com/engine/reference/commandline/unpause/) | Resumes a paused container |

**Docker Volumes**:
| Command | Description |
| :--     | :--         |
| `docker volume --help`| List Docker volume options |
| [`docker volume ls`](https://docs.docker.com/engine/reference/commandline/volume_ls/) | List available volumes |
| [`docker volume create _myvol_`](https://docs.docker.com/engine/reference/commandline/volume_create/) |  Create a local volume named `_myvol_` |
| [`docker volume inspect _myvol_`](https://docs.docker.com/engine/reference/commandline/volume_inspect/) | Returns volume general description | 
| [`docker volume rm _myvol_`](https://docs.docker.com/engine/reference/commandline/volume_rm/)|  Removes the specific volume |


### List of instructions of Dockerfile

If we start with a Docker image base, and we would like to customize it by adding some additional packages to fit our needs, the we need to configure a `Dockerfile` to build a new Docker image. The `Dockerfile` is a set of line instructions and does not have any file extension. 

| Instruction | Description |
| :-- | :--  |
| [`FROM`](https://docs.docker.com/engine/reference/builder/#from)   |  Initializes a new build stage and sets the base image. |
| [`ARG`](https://docs.docker.com/engine/reference/builder/#arg)     | Defines a variable that users can pass at build-time to the builder with the `docker build` command.  The `ARG` variable can be used before `RUN` to pass a default value. |
|           | `ARG VERSION=latest` |     
|           | `FROM base:${VERSION}` | |      |
| [`RUN`](https://docs.docker.com/engine/reference/builder/#run) | Executes any command in a new layer on top of the current image and commits the results. |
|        | `RUN <command>`. The command runs in a _shell_. |
|        | `RUN ["executable", "param1", "param2"]`. The _exec_ form. |
| [`CMD`](https://docs.docker.com/engine/reference/builder/#cmd) |  Also has 3 forms:  |
|       | `CMD ["executable", "param1", "param2"]`. The _exec_ form (preferable). |
|       | `CMD ["param1", "param2"]`. As _default parameters_ to _ENTRYPOINT_. |  
|       | `CMD command param1 param2`. The _shell_ form.  |
| [`LABEL`](https://docs.docker.com/engine/reference/builder/#label)  | Adds metadata to an image.   | 
| [`EXPOSE`](https://docs.docker.com/engine/reference/builder/#expose)  | Informs Docker that the container listens on the specified network ports at runtime.  The port number must be included in the `docker run -p 80:80 `  |
| [`ENV`](https://docs.docker.com/engine/reference/builder/#env)  | Sets an environment variable value.   |
| [`ADD`](https://docs.docker.com/engine/reference/builder/#add) | Copies new files, directories or remote file and adds them to the filesystem of the image at the path.  |
| [`COPY`](https://docs.docker.com/engine/reference/builder/#copy) | Copies new files or directories from `<src>` and adds them to the filesystem of the image at the path `<dest>`.
|         | Has 2 forms: |
|         | `COPY <src> ... <dest>`      |
|         | `COPY ["<src>",...,"<dest>"]`  |
| [`ENTRYPOINT`](https://docs.docker.com/engine/reference/builder/#entrypoint)| has 2 forms: |
|         |  `ENTRYPOINT ["executable", "param1", "param2"]`. The _exec_ form (preferable) | 
|         |  `ENTRYPOINT command param1 param2`. The _shell_ form.     |  
|         | You can override the default value with `--entrypoint` and an executable command. |      
| [`VOLUME`](https://docs.docker.com/engine/reference/builder/#volume) | Creates a mount point for exterior mounts.  |
|         | Format can be `VOLUME ["/home/user"]` or `VOLUME /home/user`.       | 
| [`USER`](https://docs.docker.com/engine/reference/builder/#user) | Sets the user name (or UID) to use when running the image and for any `RUN`, `CMD`, and `ENTRYPOINT` instructions that follows in the `Dockerfile`.    | 
| [`WORKDIR`](https://docs.docker.com/engine/reference/builder/#workdir) | Sets the working directory path for any `RUN`, `CMD`, `ENTRYPOINT`, `COPY`, and `ADD` instructions followed in the `Dockerfile`.   |
 



#### Exercise 2. Running an Alpine Linux docker image. 

Next we will run a minimal Docker image based on [Alpine Linux](https://hub.docker.com/_/alpine) named `alpine`,  which is only 5 MB in size. :penguin:

Let's create a local volume called `myvol`.
```
docker volume create myvol
```
And type `docker volume ls` and find out what `docker volume inspect myvol`.

The local volumes can be assigned to a docker container using the `-v myvol:/tmp` option, where `myvol` will track changes in docker container `/tmp` directory. 

Run
```
docker run -it --rm -v myvol:/tmp --name AlpineLinux alpine
```
This command will download the latest docker image of Alpine Linux, and run a docker container, where we have introduced the docker options:
* `-it`, which runs ion interactive mode inside the terminal.
* The `--rm` option tells the docker CLI to remove the cached image from memory when we finish.
* The `-v myvol:/tmp` assigns equivalency between my volume `myvol` and the `/tmp` directory in the docker container.
* The `-name` option assigns a specific static name `AlpineLinux` to our running docker container. If we don't specify a name, the docker system will assign one in a random fashion every run.
   

Next, explore the Alpine container doing the following:
* Use the `apk update` command, to update the available packages list.
* If you want to use the `nano` editor, you will find that it is not installed. Use `apk add nano` to install it.
* Change directory to `/tmp` and edit a `sample.txt` text file and save it.

Unfortunately when the Alpine docker container stops, we will loose all of our work. We need to find the way of importing and saving our work in an external work directory, available from the docker container. 

To save a copy of the file we created inside the Alpine docker container, we can use the `docker container cp` command to copy files/folders between a container and the local filesystem.
```
docker container cp AlpineLinux:/tmp/sample.txt .
```
Will copy the file `sample.txt` from the `/tmp` directory of docker running container into the present working directory `.` in the terminal you are working. The copy command works in both directions to get information into the docker container or out of it.

Once you finish using this container, from a terminal enter `docker ps -a` to find the CONTAINER_ID, then enter `docker stop CONTAINER_ID`. Remember you can stop it, pause/unpause or restart later. 

### Customizing a Docker image :whale:

Say, we want to enhance out Alpine Linux base image and add an editor and also being able to compile code in C. So, we proceed to add a `nano` editor and an essential C developer kit.    

Create/Edit a file named `Dockerfile` in one of your directories.
```
# The base image
FROM alpine:latest

LABEL author="your-name" 
LABEL email="your@email-address"
LABEL version="v1.0"
LABEL description="This is your first Dockerfile"
LABEL date_created="2022-05-10"

# Install dev environment (editors & gcc compilers)
RUN apk update && \
    apk add nano && \
    apk add alpine-sdk

```




Then we can build a new customized Alpine Linux for software development, using the following command
```
docker build -t linux/alpine-sdk:latest .
```
The `-t` flag option is the tag name `linux/alpine-sdk:latest` for the customized docker image. The last `.` in the above command tells it the location of the `Dockerfile`, in this case is the present working directory. 

After running the above command, we can see that now we have a new docker image in our list.
```
docker image list
```

Now we can run the new docker image and test it.
```
docker run -it --rm \
  --name alpine-sdk -v myvol:/home/src \
  linux/alpine-sdk:latest
```

In your Docker container change directory to `/home/src`.
Edit/copy the usual Hello World! in C (`hello.c`), using the `nano` editor:

```
// Simple C program to display "Hello World"
  
// Header file for input output functions
#include <stdio.h>
  
// main function -
// where the execution of program begins
int main()
{
  
    // prints hello world
    printf("Hello World! \n");
  
    return 0;
}
```

Then compile and run it.
```
gcc -o hello hello.c
./hello
```
and see if your program worked. 

#### Exercise 3. Running a RStudio Server.

If we use RStudio for data analysis, then the Docker image `rocker/rstudio` can be used.

To run it, from a terminal we enter the following command: 
```
docker run -it --rm \ 
   -v $(pwd):/home/rstudio -e PASSWORD=rs_rocks \ 
   -p 8787:8787 rocker/rstudio:latest
```
Where the options we have used are:

- `-it`, it keeps the process running on the used terminal, where all the process log is being received.
- `--rm`, will delete the container image after it stops.
- `-v "$(pwd)":/home/rstudio`, will link the present working directory of the terminal running the process and the rstudio container directory `/home/rstudio`.
- `-e PASSWORD=rs_rocks`, we are setting a login password for the default user `rstudio`.
- `-p 8787:8787` are the internal and external ports to connect via the browser.

We then connect via browser to the RStudio Docker container landing page: `http://localhost:8787`

To login use username `rstudio` and the set password `rs_rocks`.  

Since we mapped our local present working directory to the `/home/rstudio` directory, all our R scripts can be accessed from there. Any saved edit will be saved in our local directory.

We are all set.

To stop the RStudio session, we need to save all our work from inside the RStudio container and then quit our session. Then use the command `docker stop CONTAINER_ID` to stop it.  

See more information and R Docker Images options in [The Rocker Project](https://www.rocker-project.org). :rocket:   

#### Exercise 4. Running a Jupyter Notebook.

Next, we show how to start a personal Jupyter Lab Notebook server in a local Docker container running the `jupyter/datascience-notebook` Docker image. 

```
 docker run -it --rm \
   -v "${PWD}":/home/jovyan/work \
   -p 8888:8888 jupyter/datascience-notebook 
```
Where the following options are used:

- `-it`, it keeps the process running on the used terminal, where all the process log is being received.
- `--rm`, will delete the container image after it stops.
- `-v "${PWD}":/home/jovyan/work`, will link the present working directory of the terminal running the process and the container directory `/home/jovyan/work`, which will appear on the Files section of the Jupyter Notebook.
- `-p 8888:8888` refers to the numeric port mapping, `-p External:Internal`. The external port number will be used to connect to the local machine running the container via `http://127.0.0.1:8888/lab?token=TOKEN_ID`.
  
By running the above command, the terminal will receive all messages off the running container. Look for lines similar to the following, that returns the instructions how to access your container. 

```
To access the server, open this file in a browser:
        file:///home/jovyan/.local/share/jupyter/runtime/jpserver-7-open.html
    Or copy and paste one of these URLs:
        http://43ec85338263:8888/lab?token=e53fd4dfeaca90cc78df58d1bde9bfb941f94041052eb5f6
     or http://127.0.0.1:8888/lab?token=e53fd4dfeaca90cc78df58d1bde9bfb941f94041052eb5f6
```

Copy the last line and copy it into a Web Browser Tab, and you are ready to start working. 

You can copy a Jupyter Notebook into the working directory where your terminal is running, and it will show inside the Jupyter container, since the local directory is mapped to the working directory in the Jupyter Notebook. All changes made will be saved to the local machine.

To stop the Jupyter Notebook container, you can use the usual way of exiting by doing twice `Ctrl-C` to shut down the kernel, or you can use the standard `docker stop CONTAINER_ID`. 

You can read more information about how to use this Docker image at [Jupyter Docker Stacks](https://jupyter-docker-stacks.readthedocs.io/en/latest/index.html)


<!-- a normal html comment 
##### Exercise 3. Run a web application based on NGINX.

To start practicing running a docker image, input the following command on the terminal:
```
docker run -d --rm -p 80:80 docker/getting-started
``` 
where the options:
- `-d` will make the program run _dettached_ from the terminal (background mode).
- `--rm` eliminates the docker image from the cache memory after the image stops running.
- `-p 80:80`, specifies that the Docker container can be accessed via a browser thru the standard HTML port `80`.

If there was no previous docker image, the program will download from the [Docker Hub Registry](https://hub.docker.com) and install it before running.

Once your Docker container starts running,  you can access the application via a browser by going to the URL address:
```
https://localhost:80
```
-->


***

### Basic References :whale:

**Official Docs**
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)
* [Docker Hub - Container Images Library](https://hub.docker.com)
* [Docker overview](https://docs.docker.com/get-started/overview/)
* [Docker Educational Resources](https://docs.docker.com/get-started/resources/)
* [Docker Documentation](https://docs.docker.com)
* [Docker command line reference](https://docs.docker.com/engine/reference/commandline/cli/)
* [Docker Community](https://www.docker.com/community/)

**Supplementary**

* [CyVerse: Container Camp 2021](https://cyverse-container-camp.readthedocs-hosted.com/en/latest/index.html).  
* [CyVerse: Container Camp Spring 2022](https://cyverse-learning-materials.github.io/container-camp/).
* [Docker for beginners](https://docker-curriculum.com/#introduction). [Prakhar Srivastav](https://prakhar.me/).
* [Docker Cheat Sheet](https://github.com/wsargent/docker-cheat-sheet)
* [Awesome Docker](https://awesome-docker.netlify.app)
* [Why use Docker Containers for Machine Learning Development](https://aws.amazon.com/blogs/opensource/why-use-docker-containers-for-machine-learning-development/). Shashank Prasanna, AWS.



***

Created: 05/03/2022 (C. Lizárraga); 
Last update: 05/10/2022 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)


[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)