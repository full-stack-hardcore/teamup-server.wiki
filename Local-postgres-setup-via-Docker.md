Create a Docker network, if this doesn't exist. This allows for access to different Docker containers without exposing ports. However, we will expose the port for local access on your machine for clients like SQLPro.

`` docker network create --driver bridge team-up  

Start the Docker container (with Postgres 10.2):

`` docker run --net=team-up -p5432:5432 --name pg-team-up -e POSTGRES_PASSWORD=password -e POSTGRES_USER=postgres -e POSTGRES_DB=team-up -d postgres:10.2-alpine

To start a different docker container with a different database (if you want a clean database to do some experimenting), you would need to change the name of the Docker container and its port mapping (goes from outside[host] to inside[container]):

`` docker run --net=team-up -p35432:5432 --name pg-team-up2 -e POSTGRES_PASSWORD=password -e POSTGRES_USER=postgres -e POSTGRES_DB=team-up -d postgres:10.2-alpine

Access the Docker container via psql command-line client:

`` docker run -it --rm --net=team-up postgres:10.2-alpine psql -h pg-team-up -U postgres -d team-up

Stop the Docker container:

`` docker stop pg-team-up

Remove the Docker container (the -v flag will clean up the volume, otherwise these will take up disk space over time):

`` docker rm -v pg-team-up

Show existing Docker containers (remove -a flag to show only running containers):

``docker ps -a

On your host machine, if you are running something like SQLPro for Postgres, the connection settings would be:

* Server host: localhost
* Login: postgres
* password: password
* Server port: 5432 (or 35432, depending on host port mapping for your container)
* Database: team-up