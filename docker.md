# Docker CLI Commands

A complete reference for Docker CLI commands, what they do, and when to use them.

---

## Table of Contents

- [Container Commands](#container-commands)
- [Image Commands](#image-commands)
- [Volume Commands](#volume-commands)
- [Network Commands](#network-commands)
- [Docker Compose Commands](#docker-compose-commands)
- [System Commands](#system-commands)
- [Docker Swarm Commands](#docker-swarm-commands)
- [Logs and Monitoring](#logs-and-monitoring)

---

## Container Commands

### docker run
```bash
docker run [OPTIONS] IMAGE [COMMAND]
```
**Why:** Creates and starts a brand new container from an image. Most used command in Docker.

```bash
docker run nginx                          # basic run
docker run -d nginx                       # run in background (detached)
docker run -it ubuntu bash                # interactive terminal
docker run --name myapp -p 3000:3000 \
  -e NODE_ENV=production \
  -v mydata:/app/data \
  --memory=512m \
  --restart unless-stopped \
  myapp:latest                            # full production-style run
```

| Flag | Purpose |
|------|---------|
| `-d` | Run in background |
| `-it` | Interactive terminal |
| `--name` | Give container a name |
| `-p host:container` | Map ports |
| `-e KEY=VAL` | Set environment variable |
| `-v vol:/path` | Mount volume |
| `--rm` | Auto-remove when stopped |
| `--memory` | Limit RAM usage |
| `--cpus` | Limit CPU usage |
| `--restart` | Restart policy |
| `--network` | Attach to a network |

---

### docker ps
```bash
docker ps [OPTIONS]
```
**Why:** Lists running containers. Add `-a` to see stopped ones too. Essential for checking what is running and what ports are mapped.

```bash
docker ps                                 # running containers only
docker ps -a                              # all containers including stopped
docker ps -q                              # only container IDs (useful in scripts)
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

---

### docker stop
```bash
docker stop CONTAINER
```
**Why:** Gracefully stops a running container. Sends SIGTERM first, waits 10 seconds, then SIGKILL. Use this over `kill` so your app can clean up properly.

```bash
docker stop myapp
docker stop myapp mydb mynginx            # stop multiple at once
docker stop $(docker ps -q)              # stop ALL running containers
```

---

### docker start
```bash
docker start CONTAINER
```
**Why:** Resumes a stopped container with all its previous state intact — files, data, config. Different from `docker run` which always creates a fresh container.

```bash
docker start myapp
docker start -i myapp                     # start and attach interactively
```

---

### docker restart
```bash
docker restart CONTAINER
```
**Why:** Stops and starts a container. Useful when a container is misbehaving or you need to apply a config change without recreating.

```bash
docker restart myapp
docker restart --time 5 myapp            # wait only 5s before SIGKILL
```

---

### docker rm
```bash
docker rm CONTAINER
```
**Why:** Permanently deletes a stopped container and its writable layer. Must remove container before removing its image.

```bash
docker rm myapp
docker rm -f myapp                        # force remove even if running
docker rm $(docker ps -aq)               # remove all stopped containers
docker container prune                    # same — remove all stopped
```

---

### docker exec
```bash
docker exec [OPTIONS] CONTAINER COMMAND
```
**Why:** Runs a command inside an already running container. Used for debugging, inspecting state, or running one-off tasks without restarting.

```bash
docker exec -it myapp bash               # open shell (bash)
docker exec -it myapp sh                 # open shell (alpine)
docker exec myapp env                    # print environment variables
docker exec myapp ls /app                # list files
docker exec myapp cat /etc/nginx/nginx.conf
docker exec -it --user root myapp bash   # enter as root
docker exec -w /app/logs myapp tail -f app.log
```

---

### docker inspect
```bash
docker inspect CONTAINER_OR_IMAGE
```
**Why:** Returns full JSON details about a container or image — IP address, mounts, environment variables, restart count, health status. Essential for debugging.

```bash
docker inspect myapp
docker inspect myapp | grep IPAddress    # get container IP
docker inspect --format '{{.State.Pid}}' myapp    # get process ID
docker inspect --format '{{.State.Status}}' myapp # get status
```

---

### docker logs
```bash
docker logs [OPTIONS] CONTAINER
```
**Why:** View output printed by the container — stdout and stderr. First place to look when something is broken.

```bash
docker logs myapp
docker logs -f myapp                     # follow in real time (like tail -f)
docker logs --tail 50 myapp              # last 50 lines only
docker logs --since 10m myapp            # logs from last 10 minutes
docker logs --timestamps myapp           # include timestamps
```

---

### docker stats
```bash
docker stats [CONTAINER]
```
**Why:** Live CPU, memory, network, and disk usage per container. Use this to spot memory leaks, CPU spikes, or runaway containers.

```bash
docker stats                             # all running containers
docker stats myapp                       # one container only
docker stats --no-stream                 # snapshot, no live update
docker stats --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```

---

### docker top
```bash
docker top CONTAINER
```
**Why:** Shows processes running inside a container from the host's perspective, like `ps aux` but scoped to the container.

```bash
docker top myapp
```

---

### docker cp
```bash
docker cp SRC DEST
```
**Why:** Copies files between your host machine and a container. Useful for extracting logs, config files, or injecting files without rebuilding.

```bash
docker cp myapp:/app/logs ./logs         # container → host
docker cp ./config.json myapp:/app/      # host → container
docker cp myapp:/etc/nginx/nginx.conf .  # copy nginx config out
```

---

### docker kill
```bash
docker kill CONTAINER
```
**Why:** Sends SIGKILL immediately — no graceful shutdown. Use only when `docker stop` is not working.

```bash
docker kill myapp
docker kill --signal SIGHUP myapp       # send custom signal
```

---

### docker pause / unpause
```bash
docker pause CONTAINER
docker unpause CONTAINER
```
**Why:** Freezes a container in memory without stopping it. Useful for taking consistent snapshots or temporarily freeing CPU without losing state.

```bash
docker pause myapp
docker unpause myapp
```

---

### docker rename
```bash
docker rename OLD_NAME NEW_NAME
```
**Why:** Renames a container without recreating it.

```bash
docker rename myapp myapp-v2
```

---

### docker port
```bash
docker port CONTAINER
```
**Why:** Shows port mappings for a container — what host port maps to what container port.

```bash
docker port myapp
docker port myapp 3000                   # check specific container port
```

---

### docker diff
```bash
docker diff CONTAINER
```
**Why:** Shows what files were added, changed, or deleted in a container's writable layer compared to its image. Great for debugging what a container has changed.

```bash
docker diff myapp
# A = added, C = changed, D = deleted
```

---

### docker commit
```bash
docker commit CONTAINER IMAGE:TAG
```
**Why:** Creates an image from a running container's current state. Useful for capturing manual changes, but always prefer Dockerfiles for reproducibility.

```bash
docker commit myapp myapp-snapshot:v1
```

---

## Image Commands

### docker build
```bash
docker build [OPTIONS] PATH
```
**Why:** Builds a Docker image from a Dockerfile. Every code or Dockerfile change requires a rebuild to take effect.

```bash
docker build -t myapp:1.0 .
docker build -t myapp:1.0 -t myapp:latest .   # multiple tags
docker build --no-cache -t myapp .             # ignore cache, full rebuild
docker build -f Dockerfile.prod -t myapp:prod .
docker build --build-arg NODE_ENV=production -t myapp .
docker build --target builder -t myapp:debug . # multi-stage stop
docker build --platform linux/amd64 -t myapp . # cross-platform
docker build --progress=plain -t myapp .       # verbose output
```

---

### docker pull
```bash
docker pull IMAGE[:TAG]
```
**Why:** Downloads an image from a registry (Docker Hub by default) to your local machine. Happens automatically on `docker run` but pulling explicitly lets you control when the download happens.

```bash
docker pull nginx
docker pull nginx:1.25                   # specific version
docker pull node:18-alpine
docker pull myregistry.com/myapp:latest  # private registry
```

---

### docker push
```bash
docker push IMAGE[:TAG]
```
**Why:** Uploads your local image to a registry so others (or your servers) can pull it.

```bash
docker push username/myapp:latest
docker push myregistry.com/myapp:1.0
```

---

### docker images
```bash
docker images [OPTIONS]
```
**Why:** Lists all images stored locally — name, tag, ID, size, and age.

```bash
docker images
docker images node                       # filter by name
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}"
docker images -q                         # IDs only
docker images --filter "dangling=true"   # untagged images only
```

---

### docker rmi
```bash
docker rmi IMAGE
```
**Why:** Removes a local image. All containers using it must be removed first.

```bash
docker rmi myapp:1.0
docker rmi abc123def456                  # by image ID
docker rmi $(docker images -q)           # remove all images
```

---

### docker tag
```bash
docker tag SOURCE_IMAGE TARGET_IMAGE
```
**Why:** Creates an alias for an image — used to add registry URLs, version tags, or rename before pushing.

```bash
docker tag myapp:latest username/myapp:latest
docker tag myapp:latest myapp:1.0.0
docker tag myapp:latest myregistry.com/myapp:prod
```

---

### docker history
```bash
docker history IMAGE
```
**Why:** Shows every layer in an image, how it was created, and its size. Essential for understanding why an image is large or why caching behaves a certain way.

```bash
docker history myapp:1.0
docker history --no-trunc myapp:1.0      # full commands, not truncated
```

---

### docker save / load
```bash
docker save IMAGE > file.tar
docker load < file.tar
```
**Why:** Export an image to a `.tar` file and import it on another machine — without a registry. Useful for air-gapped environments.

```bash
docker save myapp:1.0 > myapp.tar
docker save myapp:1.0 | gzip > myapp.tar.gz
docker load < myapp.tar
```

---

### docker image prune
```bash
docker image prune
```
**Why:** Removes dangling images — untagged layers left behind after rebuilds. Frees up disk space.

```bash
docker image prune                       # dangling only
docker image prune -a                    # all unused images
docker image prune -a --filter "until=24h"  # unused for more than 24h
```

---

## Volume Commands

### docker volume create
```bash
docker volume create NAME
```
**Why:** Creates a named volume managed by Docker. Data persists even after the container is deleted.

```bash
docker volume create mydata
docker volume create --driver local mydata
```

---

### docker volume ls
```bash
docker volume ls
```
**Why:** Lists all volumes — named and anonymous.

```bash
docker volume ls
docker volume ls --filter "dangling=true"  # unused volumes
```

---

### docker volume inspect
```bash
docker volume inspect VOLUME
```
**Why:** Shows where Docker stores the volume on disk and other metadata.

```bash
docker volume inspect mydata
```

---

### docker volume rm
```bash
docker volume rm VOLUME
```
**Why:** Permanently deletes a volume and all its data. Cannot be undone.

```bash
docker volume rm mydata
docker volume rm vol1 vol2               # multiple at once
```

---

### docker volume prune
```bash
docker volume prune
```
**Why:** Removes all volumes not currently used by any container. Frees up disk space.

```bash
docker volume prune
```

---

## Network Commands

### docker network create
```bash
docker network create NAME
```
**Why:** Creates a custom bridge network so containers can communicate by name instead of IP.

```bash
docker network create mynet
docker network create --driver bridge mynet
docker network create --driver overlay swarmnet   # for swarm
docker network create --subnet 172.20.0.0/16 mynet
```

---

### docker network ls
```bash
docker network ls
```
**Why:** Lists all networks — built-in (bridge, host, none) and custom ones.

```bash
docker network ls
```

---

### docker network inspect
```bash
docker network inspect NETWORK
```
**Why:** Shows which containers are connected to a network and their IP addresses.

```bash
docker network inspect mynet
docker network inspect bridge
```

---

### docker network connect / disconnect
```bash
docker network connect NETWORK CONTAINER
docker network disconnect NETWORK CONTAINER
```
**Why:** Attach or detach a running container from a network without restarting it.

```bash
docker network connect mynet myapp
docker network disconnect mynet myapp
```

---

### docker network rm
```bash
docker network rm NETWORK
```
**Why:** Removes a custom network. All containers must be disconnected first.

```bash
docker network rm mynet
```

---

### docker network prune
```bash
docker network prune
```
**Why:** Removes all networks not used by any container.

```bash
docker network prune
```

---

## Docker Compose Commands

### docker compose up
```bash
docker compose up [OPTIONS] [SERVICE]
```
**Why:** Builds images (if needed), creates, and starts all services defined in `docker-compose.yml`. The main command for starting your entire application stack.

```bash
docker compose up                        # start in foreground
docker compose up -d                     # start in background
docker compose up --build                # rebuild images before starting
docker compose up --build --force-recreate  # rebuild + replace containers
docker compose up api                    # start one service only
docker compose -f docker-compose.dev.yml up  # use specific file
```

---

### docker compose down
```bash
docker compose down [OPTIONS]
```
**Why:** Stops and removes all containers, networks created by `up`. Add `-v` to also remove volumes (wipes data).

```bash
docker compose down
docker compose down -v                   # also remove volumes (wipes DB data)
docker compose down --rmi all            # also remove images
```

---

### docker compose build
```bash
docker compose build [SERVICE]
```
**Why:** Builds or rebuilds images defined in compose file without starting containers.

```bash
docker compose build
docker compose build api                 # rebuild one service
docker compose build --no-cache          # force full rebuild
```

---

### docker compose logs
```bash
docker compose logs [OPTIONS] [SERVICE]
```
**Why:** View logs from all or specific services in your compose stack.

```bash
docker compose logs
docker compose logs -f                   # follow all services
docker compose logs -f api               # follow one service
docker compose logs --tail 100           # last 100 lines
```

---

### docker compose ps
```bash
docker compose ps
```
**Why:** Lists containers in the current compose stack and their status.

```bash
docker compose ps
docker compose ps api
```

---

### docker compose exec
```bash
docker compose exec SERVICE COMMAND
```
**Why:** Run a command inside a running compose service — like `docker exec` but using service names.

```bash
docker compose exec api bash
docker compose exec db mysql -u root -p
docker compose exec api env
```

---

### docker compose restart
```bash
docker compose restart [SERVICE]
```
**Why:** Restarts one or all services without rebuilding.

```bash
docker compose restart
docker compose restart api
```

---

### docker compose stop / start
```bash
docker compose stop
docker compose start
```
**Why:** Stop containers without removing them. Start resumes them. Faster than `down` + `up` when you just want to pause.

```bash
docker compose stop
docker compose start
```

---

### docker compose run
```bash
docker compose run SERVICE COMMAND
```
**Why:** Run a one-off command in a new container for a service — great for running migrations, seeds, or tests.

```bash
docker compose run api node migrate.js
docker compose run --rm api npm test     # run tests then remove container
```

---

### docker compose watch
```bash
docker compose watch
```
**Why:** Watches for file changes and automatically syncs or rebuilds — the modern dev workflow.

```bash
docker compose watch
docker compose -f docker-compose.dev.yml watch
```

---

### docker compose scale
```bash
docker compose up --scale SERVICE=N
```
**Why:** Run multiple replicas of a service for load testing or simple scaling.

```bash
docker compose up --scale api=3 -d
```

---

## System Commands

### docker system df
```bash
docker system df
```
**Why:** Shows how much disk space Docker is using — images, containers, volumes, and build cache broken down separately.

```bash
docker system df
docker system df -v                      # verbose, per-item breakdown
```

---

### docker system prune
```bash
docker system prune
```
**Why:** Removes all unused Docker objects at once — stopped containers, dangling images, unused networks. The nuclear cleanup option.

```bash
docker system prune
docker system prune -a                   # also remove unused images
docker system prune -a --volumes         # also remove unused volumes
docker system prune --filter "until=24h" # only objects older than 24h
```

---

### docker info
```bash
docker info
```
**Why:** Shows your Docker installation details — daemon version, storage driver, memory, CPUs, running containers count.

```bash
docker info
```

---

### docker version
```bash
docker version
```
**Why:** Shows client and server (daemon) versions. First thing to check when troubleshooting compatibility issues.

```bash
docker version
```

---

### docker events
```bash
docker events
```
**Why:** Real-time stream of Docker daemon events — container starts, stops, kills, image pulls. Useful for monitoring and debugging.

```bash
docker events
docker events --filter type=container
docker events --since 10m
```

---

## Docker Swarm Commands

### docker swarm init
```bash
docker swarm init
```
**Why:** Turns your Docker host into a Swarm manager — enables multi-container orchestration across multiple machines.

```bash
docker swarm init
docker swarm init --advertise-addr 192.168.1.10
```

---

### docker swarm join
```bash
docker swarm join --token TOKEN MANAGER_IP:PORT
```
**Why:** Joins a machine to an existing swarm as a worker node.

```bash
docker swarm join --token SWMTKN-xxx 192.168.1.10:2377
```

---

### docker service create
```bash
docker service create [OPTIONS] IMAGE
```
**Why:** Creates a replicated service across the swarm — like `docker run` but distributed.

```bash
docker service create --name api --replicas 3 -p 3000:3000 myapp:latest
```

---

### docker service ls / ps
```bash
docker service ls
docker service ps SERVICE
```
**Why:** Lists all services and shows which nodes each replica is running on.

```bash
docker service ls
docker service ps api
```

---

### docker service scale
```bash
docker service scale SERVICE=N
```
**Why:** Scale a service up or down across the swarm.

```bash
docker service scale api=5
docker service scale api=2              # scale down
```

---

### docker service update
```bash
docker service update [OPTIONS] SERVICE
```
**Why:** Rolling update a service — deploy a new image version with zero downtime.

```bash
docker service update --image myapp:2.0 api
docker service update --replicas 5 api
docker service update --rollback api    # revert to previous version
```

---

### docker stack deploy
```bash
docker stack deploy -c docker-compose.yml STACK_NAME
```
**Why:** Deploy an entire compose file as a stack across the swarm.

```bash
docker stack deploy -c docker-compose.yml myapp
docker stack ls
docker stack rm myapp
```

---

## Logs and Monitoring

### Quick monitoring workflow

```bash
# see what is running
docker ps

# live resource usage
docker stats

# follow logs of a specific container
docker logs -f myapp

# get inside and debug
docker exec -it myapp sh

# see what changed inside container filesystem
docker diff myapp

# inspect full container details
docker inspect myapp
```

---

## Quick Reference Cheatsheet

```bash
# ── containers ──────────────────────────────────────────
docker run -d -p 8080:80 --name app nginx   # run
docker ps / docker ps -a                     # list
docker stop app / docker start app           # stop / start
docker rm -f app                             # force remove
docker exec -it app bash                     # enter shell
docker logs -f app                           # follow logs
docker stats                                 # live usage
docker cp app:/file .                        # copy file out

# ── images ──────────────────────────────────────────────
docker build -t myapp:1.0 .                  # build
docker pull nginx:latest                     # download
docker push user/myapp:1.0                   # upload
docker images                                # list
docker rmi myapp:1.0                         # remove
docker history myapp:1.0                     # see layers

# ── volumes ─────────────────────────────────────────────
docker volume create mydata                  # create
docker volume ls / inspect mydata            # list / inspect
docker volume rm mydata                      # remove
docker volume prune                          # cleanup

# ── networks ────────────────────────────────────────────
docker network create mynet                  # create
docker network ls / inspect mynet            # list / inspect
docker network connect mynet app             # attach
docker network prune                         # cleanup

# ── compose ─────────────────────────────────────────────
docker compose up -d --build                 # start + rebuild
docker compose down -v                       # stop + wipe
docker compose logs -f                       # follow logs
docker compose exec api bash                 # enter service

# ── cleanup ─────────────────────────────────────────────
docker container prune                       # stopped containers
docker image prune -a                        # unused images
docker volume prune                          # unused volumes
docker system prune -a --volumes             # everything
```

---

*Generated as part of the 15-Day Docker Mastery Roadmap*
