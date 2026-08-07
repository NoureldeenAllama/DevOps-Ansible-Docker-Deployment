# Automated Remote Docker Deployment using Ansible

**A Master/Worker configuration-management pipeline: an Ubuntu control node uses Ansible to remotely provision Docker on a RHEL/Rocky Linux worker and deploy a containerized Nginx instance — zero manual SSH into the worker required after the initial handshake.**

![Ansible](https://img.shields.io/badge/Ansible-Playbooks-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-container%20runtime-2496ED?style=flat-square&logo=docker&logoColor=white)
![RHEL](https://img.shields.io/badge/RHEL%20%2F%20Rocky-9-EE0000?style=flat-square&logo=redhat&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Control%20Node-Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)

---

## Project Architecture & Objectives

This project demonstrates the core philosophy of **configuration management**: the Ubuntu master never runs application workloads itself — it holds the playbooks, credentials, and orchestration logic, and pushes execution out to worker nodes over SSH.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/421de8b6-dfd2-451a-a964-f10a203cfb25" />



**Why the Master never runs the workload itself:** if the Master were also serving traffic, it wouldn't have spare capacity to coordinate, monitor, or push updates to the rest of the fleet. Scaling this design to 100 Nginx instances tomorrow means adding 100 IPs to `inventory/hosts` and running the same playbook once — not touching the Master's own workload at all.

**Objectives satisfied:**
- Passwordless, key-based SSH handshake from Master to Worker.
- A YAML inventory (`inventory/hosts`) defining the managed fleet.
- A single idempotent playbook (`playbooks/deploy_docker.yml`) that installs Docker, opens the required firewall port, and deploys a live Nginx container — safely re-runnable without side effects.
- `ansible-galaxy` used to pull in the `community.docker` and `ansible.posix` collections rather than relying on raw shell commands for Docker/firewalld management.

---

## Prerequisites

| Requirement | Notes |
|---|---|
| **VMware Workstation/Fusion** (or any hypervisor) | Master and each Worker are separate VMs — each Worker needs a unique static IP, meaning a genuinely separate VM instance per worker (cloning the same VM without re-generating its IP will not work) |
| **Ubuntu VM** (Master / control node) | Ansible is installed here only — never on the workers |
| **RHEL 9 or Rocky Linux 9 VM** (Worker / managed node) | Target for Docker + container deployment |
| **SSH key pair** | Generated on the Master, public key copied to each Worker's `~/.ssh/authorized_keys`, enabling passwordless authentication |
| **Python 3** on both Master and Worker | Ansible's remote execution model requires a Python interpreter on the managed node |
| **Network connectivity** | Master must be able to reach each Worker's IP directly (same VMware virtual network/NAT config) |

Install Ansible on the **Master only** — using the official PPA rather than the default `apt` package avoids the version-mismatch errors referenced in the Engineering Log below:

```bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible
ansible --version
```

---

## Quick Start Guide

```bash
# 1. Clone the repository (on the Ubuntu Master)
git clone <repository-url>
cd Automated-Remote-Docker-Deployment-Ansible

# 2. Generate an SSH key pair on the Master, if you don't already have one
ssh-keygen -t ed25519 -C "ansible-master"

# 3. Copy the public key to each Worker (repeat per worker)
ssh-copy-id your_ssh_user@192.168.x.x

# 4. Confirm passwordless SSH works before involving Ansible at all
ssh your_ssh_user@192.168.x.x

# 5. Create your real inventory from the template
cp inventory/hosts.example inventory/hosts
nano inventory/hosts        # fill in real IPs, SSH user, and key path

# 6. Install required Ansible Galaxy collections
ansible-galaxy collection install -r requirements.yml

# 7. Confirm Ansible can reach the worker(s)
ansible docker_workers -m ping

# 8. Run the playbook
ansible-playbook playbooks/deploy_docker.yml

# 9. Verify from the Master
curl http://<worker-ip>:8080
```

A successful run ends with Ansible reporting `ok`/`changed` for each task and zero `unreachable`/`failed` counts in the final PLAY RECAP. `curl` against the worker's IP on port `8080` should return Nginx's default welcome page HTML.

---

## Engineering Log & Troubleshooting

### 1. RHEL 9 Subscription Wall (No Red Hat Subscription Available)

**Symptom:** `dnf install` commands on the RHEL 9 worker failed or returned no repositories, because a fresh RHEL install requires an active Red Hat subscription (`subscription-manager register`) before its official repos are usable — not something available in a personal/lab VM setup.

**Resolution — two viable paths:**

**Option A: Register with a Red Hat Developer subscription** (free tier, if you have/create a Red Hat account):
```bash
sudo subscription-manager register --org="YOUR_ORG_ID" --activationkey="ansible-lab-key"
```

**Option B (used in this project): Switch to Rocky Linux repos** — Rocky Linux is a downstream, binary-compatible rebuild of RHEL with no subscription requirement, so pointing the system at Rocky's public repositories unblocks `dnf` immediately:
```bash
sudo dnf install -y \
  https://download.rockylinux.org/pub/rocky/9/BaseOS/x86_64/os/Packages/r/rocky-release-9.8-1.1.el9.noarch.rpm \
  https://download.rockylinux.org/pub/rocky/9/BaseOS/x86_64/os/Packages/r/rocky-repos-9.8-1.1.el9.noarch.rpm \
  https://download.rockylinux.org/pub/rocky/9/BaseOS/x86_64/os/Packages/r/rocky-gpg-keys-9.8-1.1.el9.noarch.rpm

sudo dnf clean all
sudo dnf makecache
```

> This is why the project's worker is documented as "RHEL/Rocky" throughout — functionally, once Rocky's repos are in place, `dnf`-based playbook tasks behave identically to a subscribed RHEL system.

### 2. Inventory File Extension Quirk (`-i hosts` works, `-i hosts.yml` fails)

**Symptom:** The exact same YAML content, saved once as `hosts` and once as `hosts.yml`, produced a successful `"ping": "pong"` from the extensionless file and a parse failure from the `.yml` version.

**Root cause:** Ansible's inventory loader behaves differently depending on whether a file extension is present:
- **No extension (`-i hosts`):** Ansible doesn't assume a format — it tries its INI parser, then TOML, then YAML, in sequence, until one successfully claims the file. Since the YAML content was valid, the YAML parser silently succeeded on its turn.
- **Explicit `.yml` extension (`-i hosts.yml`):** Ansible skips the guessing game entirely and routes straight to strict YAML validation — which is far less forgiving of a stray trailing space, an accidental tab character, or a subtle copy-paste artifact than the fallback chain is.

**Resolution:** Kept the working inventory file extensionless (`inventory/hosts`), which is why `ansible.cfg` in this repo points at `inventory/hosts` rather than `inventory/hosts.yml`, and why `inventory/hosts.example` is likewise extensionless.

> **Practical takeaway:** if a `.yml`-suffixed inventory throws a validation error, don't assume the YAML content itself is broken — try the same content without the extension first, since Ansible's fallback parser chain is measurably more tolerant of minor formatting artifacts than its strict YAML plugin.

### 3. `ansible-galaxy` Reporting Collections "Already There"

**Symptom:** Running `ansible-galaxy collection install community.docker` reported the collection as already present, despite this being treated as a fresh setup.

**Root cause:** Ansible ships a set of collections bundled with the `ansible` package itself (as opposed to the minimal `ansible-core`), and `community.docker` is commonly included in that bundle depending on install method.

**Resolution:** No action needed — confirmed the bundled version satisfied the `docker_container` module's requirements and proceeded directly to writing the playbook. `requirements.yml` in this repo pins a minimum version regardless, so a differently-provisioned master doesn't silently run against an older bundled collection.

---

## Conceptual Highlights

### Docker Container Isolation vs. VMware VM Isolation

This project runs through **two independent layers of isolation** stacked on top of each other:

| Layer | What It Sandboxes | Technical Boundary |
|---|---|---|
| **VMware (VM)** | An entire operating system | Tricks the Ubuntu/RHEL kernel into believing it owns dedicated RAM, CPU, and disk, when it's actually sharing the host machine's physical hardware |
| **Docker (Container)** | A single application process | The Nginx container believes it's running on its own isolated Linux machine — it cannot see other processes on the RHEL worker, and cannot touch the worker's filesystem unless explicitly granted a port mapping (`8080:80`) |

The VM layer is what makes it safe to experiment with a RHEL worker at all without a physical second machine; the container layer is what makes the Nginx deployment itself portable, disposable, and rebuildable from the image definition alone — the same container would behave identically on a laptop, a VMware cluster, or a cloud VM.

### Why Configuration Management Runs From a Master Node

Manually SSH-ing into a worker and typing installation commands doesn't scale and isn't repeatable — the moment you have two workers, you're either repeating yourself exactly or, more realistically, introducing small inconsistencies between them.

The Master/Worker split solves this structurally:
- **The Master is the brain** — it holds the playbook (the single source of truth for "what should be installed and configured"), the inventory (the list of who it applies to), and the credentials to reach them.
- **The Workers are the muscle** — their only job is to consume CPU/RAM running the actual containerized workload; they hold no orchestration logic of their own.

Scaling this pattern from 1 worker to 100 is a matter of appending 99 more entries to `inventory/hosts` and re-running the exact same playbook — the Master's own workload never changes, and every worker ends up in an identical, playbook-defined state rather than however each one happened to be clicked through by hand.

---

## Repository Structure

```text
Automated-Remote-Docker-Deployment-Ansible/
├── inventory/
│   └── hosts.example          # placeholder-IP template — copy to hosts locally
├── playbooks/
│   └── deploy_docker.yml      # Docker install + firewall + Nginx deployment
├── requirements.yml           # ansible-galaxy collections (community.docker, ansible.posix)
├── ansible.cfg
├── .gitignore
└── README.md
```

---

## Tech Stack

`Ansible` · `ansible-galaxy` (`community.docker`, `ansible.posix`) · `Docker Engine` · `RHEL 9` / `Rocky Linux 9` · `Ubuntu` · `VMware` · `firewalld` · `SSH (key-based auth)`
