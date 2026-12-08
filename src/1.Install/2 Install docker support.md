# 2) Install Docker Engine (dockerd) on Windows Server (no Docker Desktop)

On Windows Server, the most common “no Desktop” approach that still gives you the **Docker CLI** (`docker.exe`) and **Docker Engine** (`dockerd.exe`) is to install the **Docker CE / Moby** engine components.

Prerequisite: enable the Windows containers feature first: [`1 Install Windows Containers.md`](1%20Install%20Windows%20Containers.md)

> This is still “Docker” in the sense that you get the `docker` CLI and a Docker Engine API endpoint. We are **not** installing Docker Desktop.

### Install using Microsoft’s Docker CE / Moby script

Microsoft’s Windows Containers repo provides an install script that enables required Windows features and installs Docker Engine components.

```powershell
Invoke-WebRequest -UseBasicParsing "https://raw.githubusercontent.com/microsoft/Windows-Containers/Main/helpful_tools/Install-DockerCE/install-docker-ce.ps1" -OutFile install-docker-ce.ps1
.\install-docker-ce.ps1
```

If the script requests a reboot, reboot and re-run if needed.

Verify:

```powershell
docker version
docker info
```

## 3) Use Microsoft’s official Windows container base images (MCR)

Microsoft publishes the official Windows container base images to **Microsoft Container Registry (MCR)** (`mcr.microsoft.com`). The most common base images are:

- `mcr.microsoft.com/windows/servercore`
- `mcr.microsoft.com/windows/nanoserver`

### Pick a tag that matches your host

- Windows Server 2025: `ltsc2025` (where available)
- Windows Server 2022: `ltsc2022`
- Windows Server 2019: `ltsc2019`
- Windows Server 2016: `ltsc2016`

### Example (Server Core)

```powershell
docker pull mcr.microsoft.com/windows/servercore:ltsc2022
docker run --rm mcr.microsoft.com/windows/servercore:ltsc2022 cmd /c ver
```

### Example (Nano Server)

```powershell
docker pull mcr.microsoft.com/windows/nanoserver:ltsc2022
docker run --rm mcr.microsoft.com/windows/nanoserver:ltsc2022 cmd /c ver
```

### If you hit version mismatch: try Hyper-V isolation

```powershell
docker run --rm --isolation=hyperv mcr.microsoft.com/windows/servercore:ltsc2022 cmd /c ver
```

## 4) Basic Docker Engine configuration (optional)

On Windows Server, the preferred way to configure Docker Engine is via:

`C:\ProgramData\Docker\config\daemon.json`

Example: move Docker’s data root to `D:\docker`:

```json
{
    "data-root": "d:\\docker"
}
```

Then restart Docker:

```powershell
Restart-Service docker
```

## 5) Quick troubleshooting

### Docker service won’t start

```powershell
Get-Service docker
Get-EventLog -LogName Application -Newest 80 | Select-Object TimeGenerated, EntryType, Source, Message
```

### Networking looks broken (HNS)

If you’re resetting a host, clearing HNS networks is a common cleanup step:

```powershell
Get-HNSNetwork | Remove-HNSNetwork
```

### “image operating system mismatch”

You’re trying to run a Linux image, or a Windows base image tag that doesn’t match the host closely enough (especially with process isolation).

Fixes:

- Use the correct `ltsc20xx` tag
- Try `--isolation=hyperv`
- Confirm host build:

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
```

## Notes on current guidance

- Microsoft’s quickstart notes that **Windows Server supports multiple runtimes**, and provides scripts for installing **Moby/DockerCE** on Windows Server hosts.
- Microsoft also documented that **DockerMsftProvider is no longer maintained** and that runtime support transitioned away from that provider. This cheat sheet therefore uses the **Windows-Containers** script approach for a “Docker Engine + Docker CLI” install without Docker Desktop.

## Where to go next

- Common Docker commands: [`docs/Core Docker Commands.md`](../../docs/Core%20Docker%20Commands.md)
- Run your first container (Microsoft Learn): https://learn.microsoft.com/en-us/virtualization/windowscontainers/quick-start/run-your-first-container
- Redis guidance for Windows container environments: [`3 Install redis.md`](3%20Install%20redis.md)

## Sources (official / primary)

- Microsoft Learn — “Get started: Prep Windows for containers”:
    https://learn.microsoft.com/en-us/virtualization/windowscontainers/quick-start/set-up-environment
- Microsoft Learn — “Container base images” (Microsoft’s official Windows base images on MCR):
    https://learn.microsoft.com/en-us/virtualization/windowscontainers/manage-containers/container-base-images
- Microsoft Learn — “Docker Engine on Windows” (daemon.json location, common config):
    https://learn.microsoft.com/en-us/virtualization/windowscontainers/manage-docker/configure-docker-daemon
- Microsoft Tech Community — “Updates to the Windows Container Runtime support”:
    https://techcommunity.microsoft.com/blog/containers/updates-to-the-windows-container-runtime-support/2788799
- Microsoft GitHub — Windows Containers repo (Install-DockerCE / Moby script):
    https://github.com/microsoft/Windows-Containers/tree/Main/helpful_tools/Install-DockerCE

