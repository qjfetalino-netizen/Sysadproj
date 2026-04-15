# CPE212 Final Project — Deployment Guide

## Project Structure

```
project/
├── Dockerfile              # Multi-stage build: Node (build) → Nginx (serve)
├── nginx.conf              # Nginx config with React Router support
├── frontend/               # Your React web app source code
└── ansible/
    ├── ansible.cfg         # Ansible configuration
    ├── inventory.ini       # VM hosts (1 CentOS + 2 Ubuntu)
    ├── build_image.yml     # Playbook 1: Install Docker & build image
    └── run_containers.yml  # Playbook 2: Run containers on all VMs
```

---

## Step 1 — Update your VM IPs in inventory.ini

Edit `ansible/inventory.ini` and replace the placeholder IPs with your actual VM IPs:

```ini
[centos_vms]
centos1 ansible_host=YOUR_CENTOS_IP ...

[ubuntu_vms]
ubuntu1 ansible_host=YOUR_UBUNTU1_IP ...
ubuntu2 ansible_host=YOUR_UBUNTU2_IP ...
```

---

## Step 2 — Install the Docker Ansible collection (on your control machine)

```bash
ansible-galaxy collection install community.docker
```

---

## Step 3 — Run Playbook 1: Build the Docker image on all VMs

```bash
cd ansible/
ansible-playbook build_image.yml
```

This will:
- Install Docker CE (correctly, using the official Docker repo — NOT the distro package)
- Install the Python Docker SDK:
  - Ubuntu: `pip3 install docker --break-system-packages` ✅ (fixes the pip error you had)
  - CentOS: `pip3 install docker` (no flag needed)
- Copy all project files to `/opt/sysad-portfolio` on each VM
- Build the `sysad-portfolio:latest` Docker image

---

## Step 4 — Run Playbook 2: Start containers on all VMs

```bash
ansible-playbook run_containers.yml
```

This will:
- Stop and remove any old container with the same name
- Start a new container named `sysad-portfolio-app`
- Expose the app on port **8080** of each VM
- Set `restart_policy: always` so it survives reboots

---

## Step 5 — Access the web app

Once both playbooks complete, visit:

- `http://YOUR_CENTOS_IP:8080`
- `http://YOUR_UBUNTU1_IP:8080`
- `http://YOUR_UBUNTU2_IP:8080`

---

## What fixed the pip error?

**Error:** `error: externally-managed-environment`

**Cause:** Ubuntu 22.04+ and Debian 12+ mark their system Python as externally managed (PEP 668). Running `pip install` system-wide is blocked by default.

**Fix:** In `build_image.yml`, we detect the OS family and add `--break-system-packages` only for Debian/Ubuntu:

```yaml
- name: Install Python Docker SDK (Ubuntu / Debian)
  ansible.builtin.pip:
    name: docker
    executable: pip3
    extra_args: "--break-system-packages"
  when: ansible_os_family == "Debian"
```

CentOS/RHEL does not have this restriction, so it uses pip3 normally.
