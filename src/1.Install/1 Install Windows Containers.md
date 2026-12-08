# 1) Install Windows Containers on Windows Server (no Docker Desktop)

This is a practical cheat sheet for setting up a **Windows Server** host to run **Windows containers**, and adding **Docker CLI + Docker Engine support** **without** Docker Desktop.

> This guide targets Windows Server 2016/2019/2022/2025.

## 0) Pre-flight checks (recommended)

Run these in an elevated **PowerShell** session:

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
```

Keep the OS version handy because **Windows container base images must match (or be compatible with) the host**.

## 1) Enable Windows container features

### Install the Containers feature

```powershell
Install-WindowsFeature -Name Containers -Restart
```

### (Optional) Install Hyper-V

Hyper-V is needed if you plan to run **Hyper-V isolated containers** (or if your environment requires it).

```powershell
Install-WindowsFeature -Name Hyper-V -Restart
```

After reboot, confirm:

```powershell
Get-WindowsFeature Containers, Hyper-V | Format-Table -Auto
```

## Where to go next

- Install Docker Engine + CLI: [`2 Install docker support.md`](2%20Install%20docker%20support.md)
- Redis guidance for Windows container environments: [`3 Install redis.md`](3%20Install%20redis.md)
