---
tags: [docker, commands]
---
# Docker Commands
Back to [[00 - Index]] | Previous: [[03 Docker Compose]] | Next: [[05 Docker QnA]]

## Images
```bash
docker build -t myapp:1.0 .          # build image
docker images                        # list images
docker pull nginx:latest             # pull from registry
docker tag myapp:1.0 user/myapp:1.0  # tag
docker push user/myapp:1.0           # push
docker rmi <image>                   # remove image
docker history <image>               # view layers
```

## Containers
```bash
docker run -d -p 8080:80 --name web nginx   # run detached, map port
docker run -it ubuntu bash                  # interactive shell
docker run --rm myapp                       # auto-remove on exit
docker run -e KEY=value -v mydata:/data img # env var + volume
docker ps                                   # running containers
docker ps -a                                # all containers
docker stop <c>                             # SIGTERM, then SIGKILL
docker kill <c>                             # SIGKILL immediately
docker start / restart <c>
docker rm <c>                               # remove container
docker rm -f <c>                            # force remove
```

## Debugging
```bash
docker logs -f <c>                  # follow logs
docker logs --tail 100 <c>
docker exec -it <c> sh              # shell into running container
docker inspect <c>                  # full JSON details (IP, mounts, env)
docker stats                        # live CPU/memory usage
docker top <c>                      # processes in container
docker cp <c>:/path ./local         # copy files out
```

## Volumes and networks
```bash
docker volume create mydata
docker volume ls
docker volume rm mydata
docker network create mynet
docker network ls
docker network inspect mynet
```

## Compose
```bash
docker compose up -d                # start all services
docker compose up -d --build        # rebuild images first
docker compose down                 # stop and remove containers/network
docker compose down -v              # also remove volumes
docker compose ps
docker compose logs -f app
docker compose exec app sh
```

## Cleanup
```bash
docker system prune                 # remove unused data
docker system prune -a --volumes    # aggressive cleanup
docker image prune
docker container prune
docker volume prune
docker system df                    # disk usage
```
