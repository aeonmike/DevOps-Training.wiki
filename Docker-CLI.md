## Run exited docker container

docker start $(docker ps -a -q --filter "status=exited")