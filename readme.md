<h1 align="center">Proxmox Datacenter Manager<br />
<div align="center">
<a href="https://github.com/dockur/proxmox-dm/"><img src="https://github.com/dockur/proxmox/raw/master/.github/logo.png" title="Logo" style="max-width:100%;" width="128" /></a>
</div>
<div align="center">

[![Build]][build_url]
[![Version]][tag_url]
[![Size]][tag_url]
[![Package]][pkg_url]
[![Pulls]][hub_url]

</div></h1>

Proxmox Datacenter Manager inside a Docker container.

## Features ✨

- Runs Proxmox Datacenter Manager inside Docker
- Provides a modern web interface for managing Proxmox VE nodes
- Shows a global dashboard for node status and resource monitoring
- Aggregates task logs across your infrastructure
- Supports cross-cluster migration of virtual guests
- Monitors available updates and security patches

## Usage  🐳

##### Docker Compose:

```yaml
services:
  pdm:
    hostname: pdm
    container_name: pdm
    image: dockurr/proxmox-dm
    environment:
      TZ: "UTC"
      PASSWORD: "root"
      SSH_ENABLE: "${SSH_ENABLE:-N}"
    ports:
      - 8443:8443
      - "${PDM_SSH_PORT:-2224}:22"
    volumes:
      - ./config:/etc/proxmox-datacenter-manager
      - ./data:/var/lib/proxmox-datacenter-manager
      - type: bind
        source: "${SSH_AUTHORIZED_KEY:-/dev/null}"
        target: /run/ssh-imports/authorized_keys.in
        read_only: true
        bind:
          create_host_path: false
    restart: always
    privileged: true
    stop_grace_period: 2m
```

##### Docker CLI:

```bash
docker run -it --rm --name pdm --hostname pdm --privileged -e "PASSWORD=root" -p 8443:8443 -v "${PWD:-.}/config:/etc/proxmox-datacenter-manager" -v "${PWD:-.}/data:/var/lib/proxmox-datacenter-manager" --stop-timeout 120 docker.io/dockurr/proxmox-dm
```

> [!TIP]
> To enable SSH with the CLI, add `-e SSH_ENABLE=Y -p 2224:22` and mount your public key, for example:
> `-v "$HOME/.ssh/id_ed25519.pub:/run/ssh-imports/authorized_keys.in:ro"`.

##### GitHub Codespaces:

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/dockur/proxmox-dm)

## Screenshot 📸

<div align="center">
<a href="https://github.com/dockur/proxmox-dm"><img src="https://raw.githubusercontent.com/dockur/proxmox-dm/master/.github/screenshot.png" title="Screenshot" style="max-width:100%;" width="256" /></a>
</div>

## FAQ 💬

### How do I use it?

  Very simple! These are the steps:
  
  - Start the container and connect to [port 8443](http://127.0.0.1:8443/) using your web browser.

  - Login using the username `root` and the password you specified in the `PASSWORD` environment variable.
  
  Enjoy your time with your brand new Proxmox Datacenter Manager, and don't forget to star this repo!

### How do I enable SSH access?

  Add these to `.env`:

  ```ini
  SSH_ENABLE=Y
  SSH_AUTHORIZED_KEY=$HOME/.ssh/id_ed25519.pub
  ```

  Then start:

  ```bash
  docker compose up -d
  ```

  Compose reads `.env` automatically. The compose snippet above already includes the SSH mount; if you copied an older snippet, add it from `compose.yml`.

  - `PDM_SSH_PORT` changes only the published host port (default `2224`); `sshd` listens on `22` inside the container.
  - `SSH_AUTHORIZED_KEY` is the host path to the public key or `authorized_keys` file `sshd` trusts.
  - The key is mounted read-only under `/run/ssh-imports` (`0700 root:root`) and merged into `/root/.ssh/authorized_keys`; existing keys are preserved and the mounted source is never modified.
  - SSH is key-only; password authentication is disabled.
  - `SSH_ENABLE=N` (default) keeps `sshd` disabled.
  - SSH host keys are generated on first start. Recreating the container changes them, so update `known_hosts` or persist `/etc/ssh` if you need stable keys.

  Ansible:

  ```ini
  pdm ansible_host=127.0.0.1 ansible_port=2224 ansible_user=root ansible_ssh_private_key_file=~/.ssh/id_ed25519
  ```

### How do I change the location of the configuration data?

  To change the location of the configuration data, include the following two bind mounts in your compose file:

  ```yaml
volumes:
  - ./config:/etc/proxmox-datacenter-manager
  - ./data:/var/lib/proxmox-datacenter-manager
  ```

  Replace the example paths `./config` and `./data` with the desired folders or named volumes.

### Are there containers available for other Proxmox products?

  Yes, see our [Proxmox VE](https://github.com/dockur/proxmox), [Proxmox Backup Server](https://github.com/dockur/proxmox-backup) and [Proxmox Mail Gateway](https://github.com/dockur/proxmox-mail) containers.

## Acknowledgements 🙏

Special thanks to [willmortimer](https://github.com/willmortimer), [wofferl](https://github.com/wofferl) and [LongQT-sea](https://github.com/LongQT-sea), this project would not exist without their invaluable work.

## Stars 🌟
[![Stargazers](https://raw.githubusercontent.com/star-stats/stars/refs/heads/data/charts/dockur-proxmox-dm.svg)](https://github.com/dockur/proxmox-dm/stargazers)

## Disclaimer ⚖️

*The product names, logos, brands, and other trademarks referred to within this project are the property of their respective trademark holders. This project is not affiliated, sponsored, or endorsed by Proxmox Server Solutions GmbH.*

[build_url]: https://github.com/dockur/proxmox-dm/
[hub_url]: https://hub.docker.com/r/dockurr/proxmox-dm/
[tag_url]: https://hub.docker.com/r/dockurr/proxmox-dm/tags
[pkg_url]: https://github.com/dockur/proxmox-dm/pkgs/container/proxmox-dm

[Build]: https://github.com/dockur/proxmox-dm/actions/workflows/build.yml/badge.svg
[Size]: https://img.shields.io/docker/image-size/dockurr/proxmox-dm/latest?color=066da5&label=size
[Pulls]: https://img.shields.io/docker/pulls/dockurr/proxmox-dm.svg?style=flat&label=pulls&logo=docker
[Version]: https://img.shields.io/docker/v/dockurr/proxmox-dm/latest?arch=amd64&sort=semver&color=066da5
[Package]: https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fipitio.github.io%2Fbackage%2Fdockur%2Fproxmox-dm%2Fproxmox-dm.json&query=%24.downloads&logo=github&style=flat&color=066da5&label=pulls
