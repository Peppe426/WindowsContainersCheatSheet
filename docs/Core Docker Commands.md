## Common Docker Commands

| Command | Description | Example |
|---------|-------------|---------|
| `docker version` | Show Docker version | `docker version` |
| `docker info` | System info | `docker info` |
| `docker pull <image>` | Download image | `docker pull mcr.microsoft.com/windows/servercore:ltsc2016` |
| `docker images` | List images | `docker images` |
| `docker ps` | List running containers | `docker ps` |
| `docker ps -a` | List all containers | `docker ps -a` |
| `docker run -it <image> powershell` | Run interactive PowerShell | `docker run -it mcr.microsoft.com/windows/servercore:ltsc2016 powershell` |
| `docker run -d <image>` | Run detached | `docker run -d --name mysvc mcr.microsoft.com/windows/servercore:ltsc2022 ping -t 127.0.0.1` |
| `docker exec -it <container> powershell` | Enter running container | `docker exec -it mycontainer powershell` |
| `docker stop <container>` | Stop container | `docker stop mycontainer` |
| `docker start <container>` | Start stopped container | `docker start mycontainer` |
| `docker rm <container>` | Remove container | `docker rm mycontainer` |
| `docker rmi <image>` | Remove image | `docker rmi myimage` |
| `docker logs <container>` | View logs | `docker logs mycontainer` |
| `docker inspect <container>` | Detailed info | `docker inspect mycontainer` |

> Note: many popular images on Docker Hub (for example the **official** `redis` image) are **Linux-only**. If your host is configured for **Windows containers**, attempting to run a Linux image will typically fail with “image operating system mismatch”.
