
# 3) Redis when using Windows containers

This page is about **using Redis with apps running in Windows containers**.

It’s also where we call out a key “gotcha”:

> The **official** `redis` Docker image is **Linux-based**.
> If your host is running **Windows containers** (typical for Windows Server without Docker Desktop), `docker run redis` will usually fail with:
> **“image operating system mismatch”**.

So, the usual pattern on Windows Server is:

- Run your **app** in Windows containers
- Run **Redis somewhere else** (managed service or a Linux host)

## Recommended options (pick one)

### Option A (recommended for production): Managed Redis

Use a managed Redis service and point your containers at it (example: Azure Cache for Redis).

Pros:

- No “where do I run Redis?” problems
- Backups/patching/HA handled for you

### Option B (recommended for self-hosting): Redis on a Linux host

Run Redis on:

- A small Linux VM
- A separate Linux container host
- A Kubernetes cluster with Linux nodes

Your Windows containers can connect over TCP (6379 by default).

### Option C (last resort / lab only): Redis in a Windows container (community images)

There are community-maintained images that package Redis for **Windows containers**.

Tradeoffs:

- Not official
- Often unmaintained / lagging
- Test carefully before relying on them

If you use one, treat it as **dev/lab** unless you’ve validated security + maintenance.

## How your Windows containers should connect

No matter where Redis runs, your Windows container app typically only needs:

- Hostname/IP (e.g., `redis.mycorp.local`)
- Port (usually `6379`)
- Credentials/TLS settings (recommended for anything beyond local dev)

### Quick connectivity test from a Windows container

If you have a Windows container image with PowerShell available, you can test TCP reachability like this:

```powershell
Test-NetConnection -ComputerName redis.mycorp.local -Port 6379
```

If DNS is involved, also verify name resolution:

```powershell
Resolve-DnsName redis.mycorp.local
```

## Example: run Redis elsewhere, connect from a Windows container

1) Decide where Redis lives (managed service or Linux host).

2) Provide your app a connection string via env var.

Example using `REDIS_HOST`/`REDIS_PORT`:

```powershell
docker run --rm `
	-e REDIS_HOST=redis.mycorp.local `
	-e REDIS_PORT=6379 `
	your-windows-app-image:tag
```

Or a single URL-style setting (common in app frameworks):

```powershell
docker run --rm `
	-e REDIS_URL=redis://redis.mycorp.local:6379 `
	your-windows-app-image:tag
```

## Example (lab): run Redis in a Windows container (community)

One community project that builds a Redis image for Windows containers is:

- https://github.com/cmeeren/docker-redis-windows

If you choose to try it, here’s a minimal pattern.

### Run a container

```powershell
docker run -d --name redis `
	-p 6379:6379 `
	cmeeren/redis-windows --protected-mode no
```

### Add persistence (volume)

That image documents using `C:\data` for persistence. Example:

```powershell
docker volume create redis-data

docker run -d --name redis `
	-p 6379:6379 `
	-v redis-data:C:\data `
	cmeeren/redis-windows --protected-mode no --appendonly yes --dir C:/data
```

### Security note (important)

Do **not** expose Redis to untrusted networks without authentication/TLS and firewall controls.
For local lab use, keep it bound to internal networks only.

## Troubleshooting

### “image operating system mismatch” when running `redis`

Cause: you’re trying to run a **Linux** image (like the official `redis`) on a **Windows containers** host.

Fix: use Option A/B above, or a Windows-compatible image (Option C) and test thoroughly.

### Name resolves but connection fails

- Check firewall rules between container host and Redis
- Verify Redis is listening on the expected interface/port
- Confirm you didn’t accidentally publish Redis on a different port

## Sources

- Redis Docker Official Image (Linux variants): https://hub.docker.com/_/redis
- Community Windows container image example: https://github.com/cmeeren/docker-redis-windows

