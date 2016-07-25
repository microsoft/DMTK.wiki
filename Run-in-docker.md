We provide two dockerfile in [docker](https://github.com/Microsoft/multiverso) for docker users.
[LightLDADockerfile](https://github.com/Microsoft/multiverso) contains [lightlda](https://github.com/Microsoft/lightlda/tree/master) which is based 
[multiverso-v1](https://github.com/Microsoft/multiverso/tree/multiverso-initial).
[MultiversoV2Dockerfile](https://github.com/Microsoft/multiverso) contains [multiveros-v2](https://github.com/Microsoft/multiverso).
In this document, we use [MultiversoV2Dockerfile](https://github.com/Microsoft/multiverso) and 
the application [LogisticRegression](https://github.com/Microsoft/multiverso/tree/master/Applications/LogisticRegression)
as the example. You can find how to use [LogisticRegression](https://github.com/Microsoft/multiverso/tree/master/Applications/LogisticRegression) in [wiki](https://github.com/Microsoft/multiverso/wiki/Logistic-Regression).


# Install docker

install docker according to [docs of docker](https://docs.docker.com/).
After you install docker, you can use the command 'docker' or 'docker --help'
to look over the commands of docker.

# Get docker image

This document present two ways to get docker image. 

## Build docker image from Dockerfile

`docker build -t repo[:tag] - <dockerfile>`

repo is the name of docker image. You also can add tag name to it.
<dockerfile> is the path of Dockerfile which you want to build.
You can use this command to build docker image from local Dockerfile.

Example: `docker build -t dmtk:v2 - MultiversoV2Dockerfile`

## Get docker image from public [hub](https://hub.docker.com/)

We have built images in the public [repository](https://hub.docker.com/r/lyysdy/dmtk/).
So, you can pull the docker image by the below command.

`docker pull lyysdy/dmtk:multiverso-v2`

# Run in a single machine

`docker run -t -i repo[:tag] <program> <args>`

<program> is the path of program which we want to run. <args> is the arguments of <program>.
repo[:tag] is the name of docker image(dmtk:v2 or lyysdy/dmtk:multiverso-v2).

Example:

`docker run -t -i lyysdy/dmtk:multiverso-v2 /dmtk/build/applications/LogisticRegression config_file_path`

If we want to use files which are not in docker, we can use the option '-v' to map local path to the path inside docker.

`docker run -t -i -v /local/path:/path/inside/docker repo[:tag] <program> <args>`

# Run in multi-machine

Docker is ran as a process. So we can use [mpi](https://www.open-mpi.org/doc/v1.8/man1/mpirun.1.php) to run the docker process which runs [LogisticRegression](https://github.com/Microsoft/multiverso/tree/master/Applications/LogisticRegression).
We can use the option '-p' to map local port to port inside docker.

`mpirun -m $machine_file docker run -t -i -p /local/port:/port/inside/docker repo[:tag] <program> <args>`







