# Windows Containers Cheat Sheet (Windows Server)

Practical, step-by-step notes for running **Windows containers** on **Windows Server** without Docker Desktop.

This repo focuses on:

- Preparing a Windows Server host for containers
- Installing **Docker CLI + Docker Engine** (`dockerd`) using Microsoft’s current guidance
- Running common container workloads on **Windows container images** (and calling out where Linux-only images won’t work)

## Docs

### Install

1. [`src/1.Install/1 Install Windows Containers.md`](src/1.Install/1%20Install%20Windows%20Containers.md) — enable required Windows features
2. [`src/1.Install/2 Install docker support.md`](src/1.Install/2%20Install%20docker%20support.md) — install Docker Engine (`dockerd`) + CLI (`docker`)
3. [`src/1.Install/3 Install redis.md`](src/1.Install/3%20Install%20redis.md) — Redis guidance when using Windows containers

### Reference

- [`docs/Core Docker Commands.md`](docs/Core%20Docker%20Commands.md) — everyday Docker commands

## Scope / assumptions

- Target OS: Windows Server 2016/2019/2022/2025
- Runtime: Windows containers (process isolation by default; Hyper-V isolation when needed)
- No Docker Desktop
