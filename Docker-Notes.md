Verifying You Have Docker Installed
Commands Ran

docker info
docker-compose --version


docker --help

docker image --help

docker image build -t web1 .

docker image inspect web1

docker image build -t web1:1.0 .

docker image ls

docker image rm web1:1.0

docker image ls

docker login

docker image tag web1 nickjj/web1:latest

docker image ls

docker image push nickjj/web1

docker image rm -f [image id]

docker image ls

docker pull nickjj/web1

docker image ls


=================
Docker Compose
=================
docker-compose --help

docker-compose build

docker image ls

docker-compose pull

docker-compose up

docker-compose stop

docker-compose up --build -d

docker-compose ps

docker container ls

docker-compse logs -f

docker-compose restart

docker-compose restart redis

docker-compose exec web ls -la

docker-compose exec web sh

exit

docker-compose run redis redis-server --version

docker-compose stop

docker-compose up redis

docker-compose stop

docker-compose up web

docker-compose stop

docker container ls -a

docker-compose rm

docker-compose build

docker image ls


================
Managing Microservices with Docker Compose
================
docker-compose up --build

CTRL + C

docker-compose up --build




