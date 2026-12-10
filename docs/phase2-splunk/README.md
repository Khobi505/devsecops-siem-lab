# Phase 2: Splunk

[Back to project overview](../../README.md)

**Goal:** install Splunk Enterprise, ship `bbms`'s logs to it with a Universal Forwarder, and detect the same failed SSH logins that Wazuh caught in Phase 1.

## Licence note

A first Splunk Enterprise download comes with a 60-day trial licence that includes all features and a 500 MB/day indexing limit. After the trial it can convert to a Free licence, but switching to Free removes authentication and user management. This lab stays on the trial, which runs out around early February 2027, so Splunk Web will lose its login page after that unless the licence is replaced.

## 1. Prepare the `splunkserver` VM

- Powered off `wazuhserver` to free RAM, since the host cannot run every VM at once. This phase runs only `splunkserver` and `bbms`.
- Cloned the base VM into `splunkserver` with new MAC addresses, gave it 4 GB RAM and grew the disk to 40 GB, then extended the partition and filesystem.
- Made the clone unique, as in Phase 1:

```bash
sudo hostnamectl set-hostname splunkserver
sudo rm -f /etc/machine-id && sudo systemd-machine-id-setup
sudo systemctl set-default multi-user.target
```

- Took a `pre-splunk` snapshot before installing anything.

## 2. Install Splunk Enterprise

```bash
wget -O splunk.deb "<download link copied from splunk.com after signing in>"
sudo dpkg -i splunk.deb
sudo -u splunk /opt/splunk/bin/splunk start --accept-license
```

The `.deb` installs to `/opt/splunk`. The first start asks for a local admin username and password, which are kept in a password manager and **not** committed here. Splunk Web is then available at `http://192.168.56.19:8000` from the Windows host.

![Splunk server started and VM overview](splunk_working_now.png)

## 3. Open a receiving port

In Splunk Web: **Settings > Forwarding and receiving > Configure receiving > New Receiving Port**, port `9997`. This is where forwarders send their data.

## 4. Install the Universal Forwarder on `bbms`

```bash
wget -O splunkforwarder.deb "<forwarder link copied from splunk.com>"
sudo dpkg -i splunkforwarder.deb
sudo /opt/splunkforwarder/bin/splunk start --accept-license
sudo /opt/splunkforwarder/bin/splunk add forward-server 192.168.56.19:9997
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/auth.log -sourcetype linux_secure
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/syslog -sourcetype syslog
sudo /opt/splunkforwarder/bin/splunk list forward-server
```

`list forward-server` shows `192.168.56.19:9997` under **Active forwards**, which confirms the connection to the indexer.

The forwarder runs as a dedicated `splunkfwd` user. Because `/var/log/auth.log` is readable only by root and the `adm` group, that user needs group access to read it:

```bash
sudo -u splunkfwd head -n 1 /var/log/auth.log     # test read access
sudo usermod -aG adm splunkfwd                    # only if the test is denied
sudo /opt/splunkforwarder/bin/splunk restart
```

## 5. Detection: failed SSH logins in Splunk

From the Windows host (`192.168.56.7`), I made several failed SSH attempts against `bbms` using a non-existent username. A search over the last 15 minutes returns them:

```
index=main source="/var/log/auth.log" "Failed password"
```

The result was 6 events, all with `host=bb-MS`, `source=/var/log/auth.log` and `sourcetype=linux_secure`, showing "Failed password for invalid user ..." from `192.168.56.7`.

![Splunk search showing failed SSH logins](splunk_sshbruteforce.png)

Useful follow-up searches:

```
index=main source="/var/log/auth.log" "Failed password"
| rex "from (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})"
| stats count by src_ip
```

```
index=main source="/var/log/auth.log" "Failed password"
| timechart span=5m count
```

`rex` extracts a field with a regular expression, `stats` aggregates events, and `timechart` plots counts over time.

| Simulated activity | Splunk search | MITRE ATT&CK |
|---|---|---|
| Repeated failed SSH logins | `index=main source="/var/log/auth.log" "Failed password"` | T1110 Brute Force |



## 6. Dashboard

Saved the searches above as a dashboard called "SSH Failed Logins" with panels for failed logins by source IP and failed logins over time. The dashboard definition is exported to `splunk/dashboards/ssh-failed-logins.json`.

![SSH Failed Logins dashboard1](ssh_failed_logins_dashboard01.png)
![SSH Failed Logins dashboard2](ssh_failed_logins_dashboard02.png)


## Troubleshooting notes

**Problem:** `splunk add forward-server` kept answering `Login failed`.

**Cause:** the prompt asks for the *local* Splunk account on that machine, created the first time the forwarder started. I had been entering my splunk.com account details. The forwarder, the Splunk server and the splunk.com website each have separate credentials.

**Fix:** log in with the local forwarder admin account. If that password is lost, stop the forwarder and create a new admin with a `user-seed.conf` file, then restart. After logging in correctly, `list forward-server` showed the server as an active forward.

**Note:** the `chown -R splunkfwd:splunkfwd` warnings that appear when running Splunk commands with `sudo` are expected. Splunk resets file ownership to its service user.

## Lessons learned

- A forwarder connection that shows as active only proves the network path. Searching for the actual events proves the whole pipeline, including file permissions.
- Splunk and Wazuh answer the same question differently. Wazuh matches events against ready-made rules, while Splunk gives me the raw logs to search and shape myself.
- Services should run as their own low-privilege user and be granted only the access they need, such as read access to specific logs through a group.

## Security notes

- No Splunk passwords, `user-seed.conf` files or licence files are stored in this repo.
- Splunk Web runs over plain HTTP in this lab. That is acceptable on an isolated host-only network, but not for anything exposed beyond it.



## Next: Phase 3 (Docker)
 
Wazuh and Splunk are both watching `bbms`, so the lab now has monitoring but little to monitor. Phase 3 adds something worth defending: a containerised application.
 
**Goal:** run a deliberately vulnerable web app in Docker and learn the container basics that the later phases build on.
 
- Create a new `k8s-node` VM (4 GB RAM, about 50 GB disk) and install Docker Engine. This VM will also host k3s, Jenkins and Floci in later phases.
- Run OWASP Juice Shop, an intentionally insecure web app, as a container.
- Write my own `Dockerfile` and build an image, to understand layers, ports, volumes and container networking.
- Install the Wazuh agent and Splunk Universal Forwarder on the new VM so container activity shows up in both SIEMs. Wazuh has a Docker monitoring module for container events.
 
**Why this comes next:** the Docker image built here is what Phase 6 will scan for vulnerabilities in CI, what Phase 5 will deploy to Kubernetes, and what Phase 9 will attack from Kali.
 
With 16 GB of RAM, Phase 3 will run only `wazuhserver` and `k8s-node` together, and leave `splunkserver` and `bbms` powered off unless needed.
 
Full write-up with screenshots: [Moving to Phase 3](/docs/phase3-docker/README.md)