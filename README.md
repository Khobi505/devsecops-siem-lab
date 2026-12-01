# devsecops-siem-lab
# DevSecOps Pipeline with SIEM Monitoring and Attack Detection

A hands-on home lab, built step by step while learning, that combines a secure CI/CD pipeline with SIEM monitoring. Code is scanned and deployed to a Kubernetes cluster, and simulated attacks against it are detected and visualised in Wazuh and Splunk.

> **Status:** Phase 1 complete (Wazuh SIEM deployed, agent connected, first detection confirmed). Later phases are in progress.

## Tools

Wazuh · Splunk · Floci (local AWS emulator) · Kubernetes (k3s) · Docker · Ansible · Jenkins · Terraform · Git / GitHub Actions · Oracle VirtualBox

## Roadmap

| Phase | Focus | Tools | Status |
|---|---|---|---|
| 0 | Lab setup | VirtualBox, Git | Done |
| 1 | SIEM #1 | Wazuh | Done |
| 2 | SIEM #2 | Splunk | Planned |
| 3 | Containers | Docker | Planned |
| 4 | Automation | Ansible | Planned |
| 5 | Orchestration | Kubernetes (k3s) | Planned |
| 6 | CI | GitHub Actions (Trivy, Semgrep) | Planned |
| 7 | Cloud IaC | Terraform + Floci, Checkov | Planned |
| 8 | CD | Jenkins | Planned |
| 9 | Attack and detect | Kali Linux | Planned |
| 10 | Documentation | All | Planned |

Floci is a free local AWS emulator. Terraform builds the "cloud" resources (S3, IAM, security groups) inside it, so no real AWS account or bill is involved. It is an emulator, so it does not behave exactly like real AWS.

## Lab environment

| Item | Detail |
|---|---|
| Host | Windows, 16 GB RAM |
| Hypervisor | Oracle VirtualBox |
| Storage | 500 GB external USB 3.0 HDD for VM disks and ISOs |
| Guest OS | Ubuntu 22.04 LTS |
| Wazuh version | 4.14 |

### Network

Each VM has two adapters: a NAT Network for internet access, and a Host-only adapter so the Windows host can reach the VMs.

| Machine | Host-only IP | Role |
|---|---|---|
| `bbms` | 192.168.56.17 | Monitored endpoint (Wazuh agent) |
| `wazuhserver` | 192.168.56.18 | Wazuh manager, indexer and dashboard |

```mermaid
flowchart LR
    W["Windows host<br/>browser + SSH"] -->|"HTTPS 443"| S
    W -->|"SSH 22"| B
    B["bbms<br/>192.168.56.17<br/>Wazuh agent"] -->|"agent events 1514"| S["wazuhserver<br/>192.168.56.18<br/>manager + indexer + dashboard"]
```

---

## Phase 0: Lab setup

- Disabled Hyper-V and related Windows virtualisation features, which conflict with VirtualBox.
- Pointed VirtualBox's default machine folder at the external HDD and turned on host I/O cache for better performance on spinning disk.
- Created a base Ubuntu VM with a clean snapshot, then cloned it for each lab machine.
- Set up SSH from Windows to the VMs over the host-only network.
- Created this repository with a `.gitignore` that excludes disk images, ISOs, keys, `.env` files and Terraform state.

## Phase 1: Wazuh SIEM

**Goal:** deploy Wazuh, connect an endpoint, and confirm that a real event is detected.

### 1. Prepare the server VM

- Cloned the base VM into `wazuhserver` with new MAC addresses.
- Resized the virtual disk and extended the partition and filesystem (the Wazuh docs recommend about 50 GB for a small deployment).
- Gave the VM more RAM. The Wazuh docs recommend 8 GiB for a quickstart deployment, so this is a lab-sized compromise on a 16 GB host.
- Regenerated `/etc/machine-id` and set a unique hostname. Cloned machines share a machine ID by default, which can lead to duplicate DHCP leases.

```bash
sudo hostnamectl set-hostname wazuhserver
sudo rm -f /etc/machine-id && sudo systemd-machine-id-setup
sudo systemctl set-default multi-user.target   # boot without the desktop to save RAM
```

### 2. Install Wazuh (all-in-one)

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

This installs the manager, indexer and dashboard on a single host. The generated admin credentials are stored securely and are **not** committed to this repository.

After installation, the Wazuh package repository was disabled to prevent accidental upgrades:

```bash
sudo sed -i "s/^deb/#deb/" /etc/apt/sources.list.d/wazuh.list
sudo apt update
```

### 3. Verify the services

```bash
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard --no-pager
```

All three services report `active (running)`. In this lab the manager used about 1.0 GB of RAM and the indexer about 1.4 GB.

![wazuh-manager and wazuh-indexer running](docs/phase1-wazuh/wazuh_installation_1.png)

![wazuh-indexer and wazuh-dashboard running](docs/phase1-wazuh/wazuh_installation_2.png)

### 4. Open the dashboard

The dashboard is available at `https://192.168.56.18` from the Windows host. Wazuh uses a self-signed certificate, so the browser shows a warning that has to be accepted for a lab setup.

![Wazuh overview dashboard](docs/phase1-wazuh/wazuh_dashboard.png)

### 5. Deploy the agent on `bbms`

Used **Agents > Deploy new agent** in the dashboard (Linux, DEB amd64, server address `192.168.56.18`) and ran the generated commands on `bbms`. The agent (v4.14.11) enrolled and shows as **active**.

![Agent summary showing bbms active](docs/phase1-wazuh/Agent_Summary.png)

### 6. First detection: failed SSH logins

From the Windows host, I attempted SSH logins to `bbms` with a wrong password several times. The agent forwarded the log lines to the server, where the failed logins were matched by a built-in rule.

| Simulated activity | Wazuh rule | Description | MITRE ATT&CK |
|---|---|---|---|
| Repeated failed SSH logins | 2502 | syslog: User missed the password more than one time | T1110 Brute Force (Credential Access) |

The rule also maps to compliance controls such as PCI DSS 10.2.4 / 10.2.5 and NIST 800-53 AU.14 / AC.7.

![Rule 2502 details with MITRE mapping](docs/phase1-wazuh/Wazuh_Alert.png)

## Troubleshooting notes

**Problem:** the dashboard was unreachable from the Windows host even though all three Wazuh services were running.

**How I narrowed it down, working outwards from the VM:**

1. Confirmed the services were healthy with `systemctl status`.
2. Confirmed the dashboard was listening: `sudo ss -tlnp | grep 443` showed port 443 open on `0.0.0.0`.
3. Confirmed it responded locally: `curl -k -I https://localhost` returned a `302` redirect to the login page.
4. Since the server was healthy, the fault had to be between the host and the VM, so I tested connectivity from Windows with `ping` and `Test-NetConnection 192.168.56.18 -Port 443`.

**Root cause and fix:** _TODO: add what turned out to be the cause (for example: wrong IP address, host-only adapter settings, or browser issue) and what fixed it._

**Lesson:** test from the inside out. If the service answers locally but not remotely, the problem is networking, not the application.

## Lessons learned

- Clones are identical copies, so hostnames, machine IDs and IPs must be made unique.
- The official hardware recommendations are a guide; a lab can run smaller but will be slower.
- A SIEM is only useful once an agent is feeding it, and a quick controlled test (failed logins) proves the whole path works.

## Security notes

- No passwords, tokens or the Wazuh install archive are stored in this repo.
- The lab runs on an isolated host-only network and is not exposed to the internet.
- Intentionally vulnerable apps used in later phases will only run inside the lab.
