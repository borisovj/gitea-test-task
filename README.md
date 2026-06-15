# Gitea deployment using Ansible in Docker

Test task implementation.

## Description

The project prepares an Ansible execution environment inside Docker and deploys Gitea in Docker on a target Debian 13 host.

Architecture:

```
Host workstation
↓
Docker container (Ansible runtime)
↓
SSH
↓
Target Debian 13 server
↓
Docker Engine
↓
Gitea container
```

## Requirements

### Local machine

Required software:

- Docker
- Git

### Target server

Requirements:

- Debian 13
- SSH access
- Python 3 installed

Ports:

- 80/tcp - Gitea Web UI
- 22/tcp - Gitea SSH

> Port 22 must be available for Gitea.
>
> If the host SSH daemon already uses port 22, move SSH to another port (for example 2222) before deployment.

---

## Project structure

```text
.
├── README.md
├── ansible
│   ├── ansible.cfg
│   ├── inventories
│   │   └── production
│   ├── playbooks
│   │   └── gitea.yml
│   ├── requirements.yml
│   └── roles
│       └── gitea
│           ├── defaults
│           │   └── main.yml
│           ├── tasks
│           │   ├── docker.yml
│           │   ├── gitea.yml
│           │   └── main.yml
│           └── templates
│               └── docker-compose.yml.j2
└── ansible-runtime
    ├── Dockerfile
    └── requirements.yml
```

---

## Build Ansible Docker image

```bash
docker build \
  -t ansible-runtime \
  ./ansible-runtime
```

Verify:

```bash
docker images
```

---

## Configure inventory

Edit:

```text
ansible/inventories/production
```

Example:

```ini
[gitea]
server1 \
ansible_host=YOUR_SERVER_IP \
ansible_port=2222 \
ansible_user=root \
ansible_python_interpreter=/usr/bin/python3
```

Authentication can be configured with:

- ansible_password
- ansible_ssh_private_key_file

SSH keys are recommended for production environments.

---

## Start Ansible container

```bash
docker run -it --rm \
  -u root \
  -v $(pwd)/ansible:/ansible \
  ansible-runtime
```

---

## Verify connectivity

```bash
ansible all -m ping
```

---

## Verify playbook syntax

```bash
ansible-playbook playbooks/gitea.yml --syntax-check
```

---

## Deploy Gitea

```bash
ansible-playbook playbooks/gitea.yml
```

Expected:

```text
PLAY RECAP

server1 : ok=xx changed=xx failed=0
```

---

## Verify deployment

On target server:

```bash
docker ps
```

Expected:

```text
CONTAINER ID IMAGE STATUS
xxxxxxxxxxxx gitea/gitea:1.24.6 Up
```

---

## Access Gitea

Open:

```text
http://<TARGET_SERVER_IP>
```

Example:

```text
http://192.168.1.11
```

---

## Re-run deployment

The playbook is idempotent.

```bash
ansible-playbook playbooks/gitea.yml
```

---

## Full test cycle

### 1. Build image

```bash
docker build \
  -t ansible-runtime \
  ./ansible-runtime
```

### 2. Start container

```bash
docker run -it --rm \
  -u root \
  -v $(pwd)/ansible:/ansible \
  ansible-runtime
```

### 3. Verify connectivity

```bash
ansible all -m ping
```

### 4. Verify syntax

```bash
ansible-playbook playbooks/gitea.yml --syntax-check
```

### 5. Deploy Gitea

```bash
ansible-playbook playbooks/gitea.yml
```

### 6. Open Gitea

```text
http://<TARGET_SERVER_IP>
```

---

## Notes

- Debian 13 is used both for the Ansible runtime image and the target host.
- Docker packages are installed from the official Docker repository.
- Gitea version is pinned to 1.24.6.
- Deployment is fully automated via Ansible.
- The Ansible execution environment is isolated inside Docker.