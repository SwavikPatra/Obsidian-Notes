---
tags: [docker, interview, qna]
---
# Docker Q&A
Back to [[00 - Index]] | Previous: [[04 Docker Commands]] | Next part: [[02 - Kubernetes/01 Theory|Kubernetes Theory]]

Related: [[01 Theory]], [[02 Dockerfile Essentials]], [[03 Docker Compose]], [[04 Docker Commands]]

## Q1. What is Docker and why use it?
A containerization platform that packages an app with its dependencies so it runs consistently across dev, test, and prod. Benefits: consistency, isolation, lightweight, fast deployment, easy scaling.

## Q2. Container vs VM?
Containers share the host OS kernel and are lightweight, starting in seconds. VMs each run a full guest OS on a hypervisor, so they are heavier and slower but give stronger isolation.

## Q3. Image vs container?
An image is a read-only blueprint. A container is a running instance of that image. Many containers can run from one image.

## Q4. CMD vs ENTRYPOINT?
ENTRYPOINT defines the executable that always runs. CMD provides default arguments, and you can override it at `docker run`. Together: `ENTRYPOINT ["app"]` + `CMD ["--port=8080"]`.

## Q5. RUN vs CMD?
RUN executes during image build and creates a layer. CMD runs when the container starts.

## Q6. COPY vs ADD?
ADD can also extract archives and download URLs, but that behavior is implicit and surprising. Use COPY unless you need those.

## Q7. How does Docker layer caching work?
Each instruction is a layer. If an instruction and its inputs haven't changed, Docker reuses the cached layer. Once one layer changes, all later layers rebuild. Hence copy `go.mod` and install dependencies before copying source.

## Q8. What is a multi-stage build?
Using multiple FROM stages in one Dockerfile: build in a heavy image, then copy only the artifact into a small final image. Smaller, faster, more secure.

## Q9. How do you reduce image size?
Multi-stage builds, alpine/slim/distroless bases, `.dockerignore`, combine RUN steps, clean package caches in the same layer.

## Q10. What happens to data when a container is removed?
Data in the container's writable layer is lost. Use volumes or bind mounts to persist data.

## Q11. Volume vs bind mount?
A volume is managed by Docker (stored under Docker's area) and is best for persistent data like databases. A bind mount maps a specific host path into the container, handy for local development (live code reload) but tied to host filesystem layout.

## Q12. Docker network types?
- **bridge** (default, isolated network on the host)
- **host** (shares host network, no port mapping)
- **none** (no networking)

User-defined bridge networks give DNS-based name resolution between containers.

## Q13. How do containers communicate?
On the same user-defined network (Compose creates one automatically), using the service/container name as hostname. `localhost` inside a container refers to that container itself.

## Q14. What does `-p 8080:80` mean?
Maps host port 8080 to container port 80 (host:container).

## Q15. EXPOSE vs `-p`?
EXPOSE is documentation only. `-p` actually publishes the port to the host.

## Q16. `docker stop` vs `docker kill`?
`stop` sends SIGTERM for graceful shutdown, then SIGKILL after a timeout (default 10s). `kill` sends SIGKILL immediately. Your app should handle SIGTERM to shut down gracefully.

## Q17. Container exits immediately. How do you debug?
1. `docker ps -a` to see the exit code.
2. `docker logs <c>` for errors.
3. Check the main process: containers stop when PID 1 exits, so the app must run in the foreground.
4. Run with `docker run -it <image> sh` to explore.

Common exit codes: 0 = normal, 1 = app error, 137 = killed (often OOM), 139 = segfault.

## Q18. How do you handle secrets and config?
Environment variables, `--env-file`, Docker secrets, or an external secret manager. Never bake secrets into the image or commit `.env` files.

## Q19. Why not run as root in a container?
If the container is compromised, root inside can be more dangerous. Create a non-root user and use `USER`.

## Q20. What is `depends_on` in Compose? Does it wait for readiness?
It controls start order only, not readiness. Use a healthcheck with `condition: service_healthy`, or add retry logic in the app.

## Q21. What is a HEALTHCHECK?
A command Docker runs periodically to check if the app is working. Status becomes healthy or unhealthy. Restart policies (`always`, `unless-stopped`, `on-failure`) handle restarts.

## Q22. Why avoid the `latest` tag?
It is just a default tag, not guaranteed newest, and it changes over time, making builds non-reproducible. Pin specific versions.

## Q23. How do you share data between containers?
Mount the same named volume into both containers.

## Q24. How do you check why a container uses so much memory?
`docker stats` for live usage, `docker inspect` for limits, and set limits with `--memory` and `--cpus`.

## Q25. How would you containerize a Go app?
Multi-stage Dockerfile: build with the Go image (`CGO_ENABLED=0`), copy the binary into alpine/distroless/scratch, run as non-root, expose the port, add a healthcheck, and use Compose for dependencies like Postgres.
