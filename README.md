# Running Kali Linux in Docker

A hands-on guide to pulling, running, and building a reproducible Kali Linux
environment using Docker — written while learning core Docker components in
practice.

## Table of Contents
- [Docker Component Overview](#docker-component-overview)
- [Step 1: Verify Docker Is Running](#step-1-verify-docker-is-running)
- [Step 2: Pull the Kali Image](#step-2-pull-the-kali-image)
- [Step 3: Run a Container](#step-3-run-a-container)
- [Step 4: Install Tools](#step-4-install-tools)
- [Step 5: Stopping / Restarting vs Recreating](#step-5-stopping--restarting-vs-recreating)
- [Step 6: Reproducible Builds with a Dockerfile](#step-6-reproducible-builds-with-a-dockerfile)
- [Running Docker Without Root/Admin](#running-docker-without-rootadmin)
- [Host vs Container: How to Tell Where You Are](#host-vs-container-how-to-tell-where-you-are)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)
- [References](#references)

## Docker Component Overview

| Component | Role |
|---|---|
| **Docker CLI** (`docker`) | The command-line tool you interact with. It sends instructions to the daemon; it doesn't do the work itself. |
| **Docker Daemon** (`dockerd`) | Background service that actually pulls images, creates/runs containers, and manages storage & networking. |
| **Docker Registry** (Docker Hub) | Remote storage for images — e.g. `kalilinux/kali-rolling`. |
| **Image** | Read-only template for a container (like a class in OOP). |
| **Container** | A running (or stopped) instance of an image (like an object). |

Every command below follows the same path: **CLI → Daemon → action performed.**

## Step 1: Verify Docker Is Running

```bash
docker --version
docker info
```

`docker info` confirms the **daemon** is actually alive, not just that Docker
is installed. If this hangs, the daemon isn't running — see
[Troubleshooting](#troubleshooting).

## Step 2: Pull the Kali Image

```bash
docker pull kalilinux/kali-rolling
```

The CLI asks the daemon to fetch this image from the **registry** (Docker
Hub). Layers are downloaded and cached locally. Nothing is running yet —
this only creates a template. Confirm with:

```bash
docker images
```

## Step 3: Run a Container

```bash
docker run -it --name kali-box kalilinux/kali-rolling /bin/bash
```

| Flag | Meaning |
|---|---|
| `run` | Create **and** start a new container from an image. |
| `-i` | Interactive — keep STDIN open. |
| `-t` | Allocate a pseudo-TTY — gives a real terminal (prompt, colors, history). |
| `--name kali-box` | Human-readable container name instead of a random one. |
| `kalilinux/kali-rolling` | Source image. |
| `/bin/bash` | The process to run as PID 1 inside the container. |

Since `/bin/bash` is PID 1, exiting the shell stops the container.

## Step 4: Install Tools

Inside the running container:

```bash
apt update && apt install -y kali-linux-headless
```

This installs Kali's toolset (nmap, metasploit, etc. — `headless` skips
desktop/GUI packages) **inside the container's isolated filesystem**, not
on the host.

## Step 5: Stopping / Restarting vs Recreating

```bash
exit                          # stops the container (PID 1 exited)
docker ps -a                  # list all containers, including stopped ones
docker start -ai kali-box     # restart the SAME container, reattached interactively
```

> **Common beginner trap:** `docker run` always creates a *new* container.
> If you want to keep the tools you installed, use `docker start`, not
> `docker run`, on subsequent sessions.

Useful day-to-day commands:

```bash
docker exec -it kali-box bash   # open an ADDITIONAL shell in a running container
docker logs kali-box            # see output/errors from the container's main process
docker stop kali-box            # gracefully stop a running container
docker rm kali-box               # delete a stopped container
```

## Step 6: Reproducible Builds with a Dockerfile

Manual installs don't scale or reproduce reliably. Define the environment
as code instead:

```dockerfile
# Dockerfile
FROM kalilinux/kali-rolling
RUN apt update && apt install -y kali-linux-headless nmap
CMD ["/bin/bash"]
```

Build and run:

```bash
docker build -t my-kali:v1 .
docker run -it my-kali:v1
```

`docker build` has the daemon execute each Dockerfile instruction in order
and bake the result into a new, shareable image. Anyone with this
repository can now reproduce the exact same environment.

## Running Docker Without Root/Admin

Running Docker as root/admin all the time is a habit worth breaking early —
it's one of the first things flagged in a real security review. The setup
differs by OS.

### Linux

```bash
sudo groupadd docker                      # only if the group doesn't already exist
sudo adduser dockeruser                   # create the new host user
sudo usermod -aG docker dockeruser        # grant Docker access via group membership
sudo systemctl restart docker             # re-apply socket permissions
```

Then start a fresh session as that user (group changes need a new login):

```bash
su - dockeruser
docker info                               # should work without sudo
```

**Important nuance:** the `docker` group is a *convenience* boundary, not a
strong *security* boundary. Any member of it can mount the host's entire
filesystem into a container and read/write it as root — so it's effectively
root-equivalent access, just without typing `sudo`. It's still standard
practice (cleaner workflow, no accidental host-root mistakes), but for a
genuine security boundary, look into **Docker rootless mode**, which runs
the daemon itself as a non-root user via Linux user namespaces.

### Windows (Docker Desktop)

Linux commands (`adduser`, `usermod`, `groupadd`) don't exist on Windows.
The equivalent is a local Windows group called `docker-users`, and setup
requires an **elevated (Administrator)** terminal:

```powershell
net user josephdocker P@ssword123! /add            # create local Windows user
net localgroup docker-users josephdocker /add      # grant Docker access
net localgroup docker-users                         # confirm membership
```

Then switch to that user for day-to-day work — never stay in the elevated
window longer than needed:

```powershell
runas /user:YOURPC\josephdocker cmd
docker --version
docker ps -a
```

**Caveat:** Docker Desktop on Windows runs containers inside a hidden WSL2
Linux VM under the hood. The Windows-user distinction controls *who on the
machine can issue Docker commands* — it isn't the same fine-grained
isolation you'd get from native Linux user separation, but it's still good
practice and worth documenting.

## Host vs Container: How to Tell Where You Are

This is one of the most common early mixups with Docker, and it's worth
learning to spot on sight: **your prompt tells you which layer you're on.**

| Prompt looks like... | You are... |
|---|---|
| `C:\Users\you>` or `PS C:\Users\you>` | On the Windows **host** |
| `you@hostname:~$` | On a Linux **host** |
| `┌──(root㉿6863fb34e852)-[/]` or `bash-5.2#` with a random hex/short hostname | **Inside a container** — that hex string is a Docker-generated container ID, never a real machine name |

**Why it matters:** commands like `docker run`, `docker ps`, `docker rm`,
`adduser`, `usermod`, and `groupadd` for *Docker's own user/group setup*
only make sense on the **host** — Docker manages containers from the
outside. A container has no idea it's inside Docker, and running
`docker ...` commands *inside* a container will always fail:

```
bash: docker: command not found
```

That single error is almost always the tell. A worked example from real
troubleshooting:

1. Ran `sudo adduser dockeruser` and `usermod -aG docker ...` — but the
   prompt was actually `┌──(root㉿6863fb34e852)-[/]`, i.e. **inside the
   Kali container**. Those users only ever existed inside that container's
   own filesystem and vanished with it — they never touched the host at all.
2. Ran `sudo find / -iname docker` from inside the same container — came
   back empty. Correct result: Docker itself doesn't exist inside a
   container it's running, by design.
3. `whoami` returned `root` with no login prompt — another giveaway, since
   Kali's Docker image drops you straight into root with no authentication
   step, unlike a real host login.
4. Typing `exit` returned to the actual host (Windows, in this case),
   confirmed by `docker --version` finally returning a real version number.

If you ever get `command not found` for a command that "was just working,"
check your prompt before anything else — it's very likely you're one `exit`
away from where you meant to be.

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| `permission denied` on any `docker` command | Your user isn't in the `docker` group | `sudo usermod -aG docker $USER`, then log out/in. *(Note: this grants root-equivalent access — a real security tradeoff.)* |
| Container exits immediately after `run` | Main process crashed or finished | `docker logs <container>` to see why; ensure `-it` is used for interactive shells. |
| `apt update` fails inside container | DNS resolution issue on Docker's bridge network | `docker run --dns 8.8.8.8 ...` or inspect with `docker network inspect bridge`. |
| Confusing container disappearance of installed tools | Used `docker run` again instead of `docker start` | Always `docker start -ai <name>` to resume existing work. |
| Disk filling up | Unused images/containers/build cache accumulating | `docker system df` to check, `docker system prune` to clean (review what it removes first). |
| Unexpected behavior on Apple Silicon | Image running under x86_64 emulation | `docker inspect --format '{{.Architecture}}' <image>` to confirm. |
| `docker: command not found` after everything "was working" | You're inside a container, not on the host | Check your prompt (see [Host vs Container](#host-vs-container-how-to-tell-where-you-are)); run `exit` to get back to the host. |
| `Error response from daemon: no such container: <name>` | Wrong exact name — container names are **case-sensitive** (`kali-box` ≠ `Kali-Box`) | Run `docker ps -a` and copy the exact string from the `NAMES` column rather than retyping from memory. |
| `net localgroup ... /add` returns Access Denied (Windows) | Terminal isn't elevated | Reopen PowerShell/CMD via "Run as administrator," then re-run; drop back to a normal terminal afterward for daily use. |
| `usermod: group 'docker' does not exist` (Linux) | Install method skipped creating the group | `sudo groupadd docker`, then retry `usermod`, then `sudo systemctl restart docker`. |

## Best Practices

- **Prefer Dockerfiles over `docker commit`** — commits produce untracked,
  unreproducible images; Dockerfiles are version-controlled and shareable.
- **Pin image versions** rather than relying on `latest`/`rolling` for
  anything beyond casual learning.
- **Avoid running as root** inside containers used for real work — add a
  `USER` directive in production Dockerfiles.
- **Use volumes for persistent data**:
  ```bash
  docker run -v ~/kali-data:/root/data -it my-kali:v1
  ```
  Containers are disposable; mounted data isn't.
- **Add a `.dockerignore`** once building from a project directory, to keep
  build context small and secrets out of images.
- **Use `docker-compose.yml`** once running multiple containers together
  (e.g. Kali + an isolated vulnerable target for practice).

## References

- [Kali Linux Docker Image (Docker Hub)](https://hub.docker.com/r/kalilinux/kali-rolling)
- [Docker Official Documentation](https://docs.docker.com/)
- [Kali Linux Documentation](https://www.kali.org/docs/)
