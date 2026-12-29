# Practical 02 — Deploy a Node.js Application on Linux

**Author:** Radhesh Bhuva  
**Date:** 29 December 2026  
**Category:** Cloud Computing · Linux Administration · DevOps  
**Environment:** Ubuntu Server 26.04.1 LTS running in Oracle VirtualBox  
**Status:** Core application deployment, endpoint testing, systemd enablement, logging and controlled stop/start verified from screenshots. Startup following a full reboot is not independently confirmed.

**Objective:** Install the Node.js runtime, create an Express application, expose a local HTTP endpoint and a health endpoint, and deploy the application as a persistent Linux service using systemd.

This report follows my established documentation format: setup, performed/practiced commands, and troubleshooting/research. Screenshot-backed results are clearly distinguished from the reproducible setup commands and further verification suggestions.

## Contents

- [1. How I Set Up the Server and Application](#1-how-i-set-up-the-server-and-application)
- [2. Commands I Performed and Practiced](#2-commands-i-performed-and-practiced)
- [3. Troubleshooting and Research](#3-troubleshooting-and-research)
- [Appendix — Screenshot Evidence, Results and Learning](#appendix--screenshot-evidence-results-and-learning)

---

## 1. How I Set Up the Server and Application

### 1.1 Environment and prerequisites

I reused the Ubuntu virtual machine created during Practical 01 rather than provisioning another server.

| Component | Configuration / evidence |
|---|---|
| Host operating system | Windows |
| Hypervisor | Oracle VirtualBox 7.x |
| Virtual machine | `Ubuntu-DevOps` (window title) |
| Guest OS | Ubuntu 26.04.1 LTS (login banner) |
| Linux kernel | `7.0.0-56-generic` (login banner) |
| Architecture | x86_64 |
| Hostname | `radhesh-ubuntu` |
| Ubuntu user | `radhesh_bhuva` |
| Guest IPv4 | `10.0.2.15` on `enp0s3` |
| Node.js runtime | Node.js 22 LTS was the selected installation target; exact installed version not captured |
| Package manager | npm; exact version not captured |
| Web framework | Express |
| Project directory | `/home/radhesh_bhuva/node-app` |
| Application entry point | `app.js` |
| Node executable | `/usr/bin/node` (systemd status output) |
| Bind address | `127.0.0.1` |
| Application port | `3000` |
| Service | `node-app.service` |

The application runs locally inside the VM. No AWS resource, public website, or externally accessible port is claimed in this practical.

### 1.2 Deployment architecture

```mermaid
flowchart TD
    A[Windows host] --> B[Oracle VirtualBox]
    B --> C[Ubuntu Server]
    C --> D[systemd: node-app.service]
    D --> E[Node.js with Express]
    E --> F[127.0.0.1:3000]
    F --> G[GET /]
    F --> H[GET /health]
    I[curl in Ubuntu] --> F
    D --> J[system journal]
```

A loopback listener is suitable for a backend that will later sit behind Nginx. Host-to-guest networking and external access are separate concerns. The Windows host's own 127.0.0.1 is not the guest's loopback interface.

### 1.3 Update package information and prepare Node.js

The lab procedure used APT to update packages, then the NodeSource 22.x installer. Earlier setup troubleshooting confirms that curl was installed and executable, and the later screenshots prove Node.js and Express were functioning. The complete APT/NodeSource installation transcript and the final Node/npm version strings were not supplied.

The recommended reproducible installation approach is to download the official setup script as a file, inspect it, and execute it only after reviewing it. This is preferable to piping unreviewed network content directly to a privileged shell.

### 1.4 Create the Express application

I created a project under my home directory, initialized an npm project, added Express, and wrote a small server in `app.js`. The source and manual execution are visible in [Screenshot 1](screenshots/1.webp).

Application source, transcribed from the screenshot with formatting normalized:

```javascript
const express = require('express');

const app = express();
const PORT = 3000;

app.get('/', (req, res) => {
    res.send('Hello! Node.js Application running on Radhesh’s Ubuntu Linux.');
});

app.get('/health', (req, res) => {
    res.json({
        status: 'healthy',
        service: 'Node.js Application'
    });
});

app.listen(PORT, '127.0.0.1', () => {
    console.log(`Server running on port ${PORT}`);
});
```

| Code | Purpose |
|---|---|
| `require('express')` | Imports the Express framework |
| `express()` | Creates the application |
| `app.get('/')` | Defines a root HTTP GET endpoint |
| `res.send()` | Sends a textual response |
| `app.get('/health')` | Defines a health-check endpoint |
| `res.json()` | Returns a JSON response with an appropriate content type |
| `app.listen()` | Starts the HTTP listener on the specified address and port |

The health endpoint checks that the application can respond to a request; it does not test a database, downstream dependency or complete production readiness.

Expected project layout (npm metadata files are not shown independently in the images):

```text
node-app/
├── app.js
├── package.json
├── package-lock.json
└── node_modules/
```

The lockfile is useful for reproducible installations. When committing application source, exclude `node_modules/`, secrets and local environment files; preserve `package.json` and `package-lock.json`.

### 1.5 Run and verify the application manually

I displayed `app.js` with cat, started it using Node.js, and observed the server startup message. I then logged into a second virtual terminal (tty2) and tested both HTTP endpoints while Node.js was running in tty1.

- Root endpoint returned the personalized greeting.
- Health endpoint returned a JSON status.
- A request with headers showed HTTP/1.1 200 OK.
- Socket inspection showed Node listening only on `127.0.0.1:3000`.
- Process inspection showed the Node process.

Evidence: [Screenshot 1](screenshots/1.webp), [Screenshot 2](screenshots/2.png).

### 1.6 Deploy continuously with systemd

I moved the application from an interactive terminal to a systemd service. The service file was located at:

```text
/etc/systemd/system/node-app.service
```

The personalized configuration used in the lab guidance is reproduced below. The status screenshot verifies the loaded service, the executable/application path, and startup behavior; the complete file contents (including the restart policy and environment variable) were not captured separately.

```ini
[Unit]
Description=Node.js Application
After=network.target

[Service]
Type=simple
User=radhesh_bhuva
WorkingDirectory=/home/radhesh_bhuva/node-app
ExecStart=/usr/bin/node /home/radhesh_bhuva/node-app/app.js
Restart=always
RestartSec=5
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

| Directive | Purpose |
|---|---|
| `Description` | Human-readable service label |
| `After=network.target` | Orders startup after the network target, not a guarantee of internet connectivity |
| `Type=simple` | Manages the foreground Node process as the service |
| `User=radhesh_bhuva` | Uses a non-root account |
| `WorkingDirectory` | Sets the application directory |
| `ExecStart` | Provides the absolute runtime and entry-point paths |
| `Restart=always` | Requests automatic restart following process exit, except intentional systemd stops and applicable limits |
| `RestartSec=5` | Requests a five-second restart delay |
| `Environment` | Exposes production mode to the Node process |
| `WantedBy=multi-user.target` | Defines the normal boot target association for enablement |

Before starting a service on the same port, stop the foreground Node process with Ctrl+C in its original terminal. The later listener PID proves systemd was running a separate Node process, but the exact foreground termination command was not captured.

I verified the service file with systemd-analyze, reloaded systemd, enabled the service and started it. The screenshot confirms `active (running)`, `enabled` and the expected application command. A later screenshot confirms a controlled stop followed by successful startup and a healthy response.

Evidence: [Screenshot 3](screenshots/3.png), [Screenshot 4](screenshots/4.png), [Screenshot 5](screenshots/5.png).

---

## 2. Commands I Performed and Practiced

The commands in this section are organized by deployment phase. Entries explicitly identified as observed are supported by screenshots or the earlier reported terminal issue. Other entries reproduce the lab procedure or provide verification commands without fabricating execution evidence.

### 2.1 Operating system preparation and Node.js installation

Lab procedure:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl
curl --version
```

The earlier troubleshooting screenshot showed curl 8.18.0. No complete update output is available; the later login banner reported zero immediately available updates at the time shown.

Recommended NodeSource setup sequence:

```bash
cd ~
curl -fsSL https://deb.nodesource.com/setup_22.x -o nodesource_setup.sh
ls -lh nodesource_setup.sh
less nodesource_setup.sh
# Review the script and press q to exit less before continuing.
sudo -E bash nodesource_setup.sh
sudo apt install -y nodejs
node -v
npm -v
```

| Command / option | Purpose |
|---|---|
| `apt update` | Refreshes the local package catalog |
| `apt upgrade -y` | Upgrades eligible installed packages and answers confirmation automatically; review changes first in production |
| `apt install` | Installs a package with its dependencies |
| `curl -f` | Fails on HTTP errors |
| `curl -sS` | Suppresses progress while retaining error reporting |
| `curl -L` | Follows redirects |
| `curl -o` | Writes the response to a file |
| `less` | Inspects a file interactively |
| `sudo -E bash` | Runs the reviewed setup script with elevated privileges, requesting preservation of the permitted environment |
| `node -v`, `npm -v` | Verify installed runtime and package manager versions |

**Expected, not recorded:** Node version starts with `v22.`; npm prints its version. The running application and systemd executable path are verified independently of the exact version.

### 2.2 Project initialization and source inspection

Lab procedure:

```bash
mkdir -p ~/node-app
cd ~/node-app
npm init -y
npm install express
nano app.js
```

The Nano save sequence is Ctrl+O, Enter, Ctrl+X. Use npm as the regular user for project dependencies rather than installing project files as root.

Observed in Screenshot 1:

```bash
cat app.js
node app.js
```

**Observed output:**

```text
Server running on port 3000
```

| Command | Purpose |
|---|---|
| `mkdir -p` | Creates the project directory if needed |
| `cd` | Changes the current working directory |
| `npm init -y` | Initializes package metadata with defaults |
| `npm install express` | Installs Express locally and updates dependency metadata |
| `nano` | Creates or edits the JavaScript file |
| `cat` | Prints the saved file for inspection |
| `node app.js` | Starts the application in the foreground |

### 2.3 Endpoint, HTTP, socket and process verification

Observed in Screenshot 2 (second Ubuntu terminal):

```bash
curl http://127.0.0.1:3000
curl http://127.0.0.1:3000/health
curl -i http://127.0.0.1:3000/health
sudo ss -ltnp | grep ':3000'
ps aux | grep '[n]ode'
```

**Actual root response:**

```text
Hello! Node.js Application running on Radhesh’s Ubuntu Linux.
```

**Actual health response:**

```json
{"status":"healthy","service":"Node.js Application"}
```

**Actual HTTP response details (selected lines, not the entire header block):**

```http
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8
Content-Length: 52
```

**Actual listening socket summary:** `LISTEN` on `127.0.0.1:3000`, Node PID **2960** during manual execution. The PID is a historical observation and will differ on later runs.

| Command | Purpose |
|---|---|
| `curl URL` | Sends an HTTP request and displays the response body |
| `curl -i URL` | Includes response headers, including HTTP status |
| `ss -ltnp` | Lists listening TCP sockets with numeric addresses/ports and process details |
| `grep ':3000'` | Filters output to the application port |
| `ps aux` | Displays processes and their runtime information |
| `grep '[n]ode'` | Matches Node process lines without usually matching the grep command itself |

### 2.4 Create, validate and start the systemd service

Setup guidance (verify actual username/path before using):

```bash
whoami
which node
cd ~/node-app
pwd
ls -la
sudo nano /etc/systemd/system/node-app.service
```

Correct commands observed in Screenshot 3:

```bash
sudo systemd-analyze verify /etc/systemd/system/node-app.service
sudo systemctl daemon-reload
sudo systemctl enable node-app
sudo systemctl start node-app
sudo systemctl status node-app
```

**Observed enablement output:**

```text
Created symlink '/etc/systemd/system/multi-user.target.wants/node-app.service' → '/etc/systemd/system/node-app.service'.
```

**Observed status summary (selected fields):**

```text
node-app.service - Node.js Application
Loaded: loaded (/etc/systemd/system/node-app.service; enabled; preset: enabled)
Active: active (running)
Main PID: 3459 (node)
Tasks: 7
Memory: 12.6M (peak: 17.5M)
CPU: 279ms
CGroup: /system.slice/node-app.service
        /usr/bin/node /home/radhesh_bhuva/node-app/app.js
```

The service started at 09:15:12 UTC in the captured session. Resource values are a point-in-time observation rather than benchmark results.

| Command | Purpose |
|---|---|
| `systemd-analyze verify` | Checks unit-file configuration and dependencies |
| `systemctl daemon-reload` | Reloads service definitions after file changes |
| `systemctl enable` | Configures normal boot-time startup |
| `systemctl start` | Starts the service immediately |
| `systemctl status` | Displays service state, process and recent logs |

### 2.5 Verify application availability under systemd

Observed in Screenshot 4:

```bash
curl http://127.0.0.1:3000
curl http://127.0.0.1:3000/health
sudo ss -ltnp | grep :3000
systemctl is-active node-app
systemctl is-enabled node-app
```

**Actual output summary:**

```text
active
enabled
```

The socket showed PID **3459**, matching the service status. Both endpoints returned the same successful responses as during manual execution.

### 2.6 View application logs

Observed in Screenshot 4:

```bash
sudo journalctl -u node-app
sudo journalctl -u node-app -n 20 --no-pager
sudo journalctl -u node-app -f
# Ctrl+C exits live monitoring.
sudo journalctl -u node-app -b
```

**Actual log messages (selected):**

```text
Started node-app.service - Node.js Application.
Server running on port 3000
```

| Option | Purpose |
|---|---|
| `-u node-app` | Restricts journal entries to this systemd unit |
| `-n 20` | Requests the latest 20 entries |
| `--no-pager` | Prints directly rather than opening a pager |
| `-f` | Follows new journal entries in real time |
| `-b` | Restricts messages to the current system boot |

Systemd captures the app's standard output and error streams in the journal using the default logging configuration. This provides diagnostic evidence without keeping an interactive Node terminal open.

### 2.7 Test service stop and startup

Observed in Screenshot 4:

```bash
sudo systemctl stop node-app
curl http://127.0.0.1:3000
```

**Actual result while stopped:**

```text
curl: (7) Failed to connect to 127.0.0.1 port 3000 after 0 ms: Could not connect to server
```

I then started the service again:

```bash
sudo systemctl start node-app
curl http://127.0.0.1:3000/health
```

**Actual recovery result:**

```json
{"status":"healthy","service":"Node.js Application"}
```

This verifies a controlled stop/start recovery; it does not by itself prove automatic crash recovery.

Other service management commands for further practice (not shown as executed):

```bash
sudo systemctl restart node-app
systemctl is-active node-app
sudo systemctl status node-app --no-pager
```

`restart` performs a stop/start cycle. Use `systemctl disable node-app` only if boot-time startup should be removed; keep the service enabled for this lab.

### 2.8 Login-session and boot persistence checks

Observed in Screenshot 5 after logging into tty1:

```bash
systemctl is-active node-app
curl http://127.0.0.1:3000/health
```

**Actual output:**

```text
active
{"status":"healthy","service":"Node.js Application"}
```

The service is confirmed alive during the captured login session and boot-time enablement is verified in Screenshots 3 and 4. However, the screenshot does not show the reboot command or prove the boot ID changed, so I have not marked a full reboot test as independently verified.

To establish that proof, record the boot ID, reboot intentionally, log in again and repeat the tests:

```bash
cat /proc/sys/kernel/random/boot_id
systemctl is-enabled node-app
sudo reboot
# After reboot and logging in again:
cat /proc/sys/kernel/random/boot_id
systemctl is-active node-app
curl -i http://127.0.0.1:3000/health
```

Confirm that the boot ID changed, the service automatically returned to active, and the health endpoint returned HTTP 200 without manually starting Node or systemd.

---

## 3. Troubleshooting and Research

### 3.1 Bash continued prompting with >

**Observed:** During NodeSource setup, the regular shell prompt was replaced by `>`. Subsequent commands were typed at that prompt rather than being executed independently.

**Likely cause:** Bash was waiting for unfinished shell syntax (for example an unmatched quote). The exact initial character is not established.

**Recovery guidance:** Cancel the unfinished command with Ctrl+C to return to the normal prompt, then execute each installation command one at a time. Inspect the downloaded script and wait for the command to finish before entering the next line.

**Outcome:** The later application screenshots verify that the runtime and application eventually worked. The specific installation retry output is not recorded.

### 3.2 Misspelled systemd-analyze command

**Observed in Screenshot 3:**

```text
sudo systemd-analyse verify /etc/systemd/system/node-app.service
sudo: 'systemd-analyse': command not found
```

**Cause:** The executable uses the spelling `systemd-analyze`, with a z.

**Corrected command:**

```bash
sudo systemd-analyze verify /etc/systemd/system/node-app.service
```

**Outcome:** The corrected command ran and displayed warnings about existing XFS-related system units (see next incident). The application service subsequently started.

### 3.3 CPUAccounting warnings during service verification

**Observed in Screenshot 3:** XFS-related systemd units emitted warnings that support for the option `CPUAccounting=` had been removed and that it was ignored.

**Interpretation:** These warnings refer to existing system-supplied XFS units rather than an error shown for `node-app.service`. They did not prevent the demonstrated service startup.

**Action:** I proceeded with daemon-reload, enablement and service startup, and verified the active status.

**Outcome:** Deployment proceeded successfully. No XFS package file was modified or warning resolution claimed. Do not edit distribution-owned unit files simply to remove unrelated warnings; investigate separately if they affect a real service.

### 3.4 Used system instead of systemctl

**Observed in Screenshot 3:**

```text
sudo system status node-app
sudo: 'system': command not found
```

**Cause:** The Linux service-management executable is `systemctl`.

**Correction:**

```bash
sudo systemctl status node-app
```

**Outcome:** Verified active and running, with Node PID 3459.

### 3.5 Malformed HTTP URL and curl error 6

**Observed in Screenshot 4:**

```text
curl http://127.0.0.1.3000
curl: (6) Could not resolve host: 127.0.0.1.3000
```

**Cause:** A period was used between the IP address and port. curl interpreted the malformed address as a hostname.

**Correction:**

```bash
curl http://127.0.0.1:3000
curl http://127.0.0.1:3000/health
```

**Outcome:** Both requests succeeded. This was a URL syntax issue, not evidence of a general DNS outage.

### 3.6 Unmatched quote while filtering socket output

**Observed in Screenshot 4:** A command similar to `sudo ss -ltnp | grep 3000"` left Bash at its continuation prompt. The screenshot shows cancellation with Ctrl+C followed by a successful corrected command.

**Correction:**

```bash
sudo ss -ltnp | grep ':3000'
```

**Outcome:** The listener was displayed at `127.0.0.1:3000`, with the systemd-managed Node PID.

### 3.7 journalctl spelling, option and argument errors

**Observed in Screenshot 4:**

| Incorrect command | Observed error / cause |
|---|---|
| `sudo journal -u node-app 20 --no-paper` | Command not found; executable is journalctl |
| `sudo journalctl -u node-app 20 --no-paper` | Unrecognized option; use --no-pager |
| `sudo journalctl -u node-app 20 --no-pager` | Failed to add match '20': Invalid argument; missing -n |
| `sudo journalctl stop node-app` | Failed to add match 'stop': Invalid argument; journalctl reads logs, not service lifecycle |

**Corrected commands:**

```bash
sudo journalctl -u node-app -n 20 --no-pager
sudo systemctl stop node-app
```

**Outcome:** The corrected journal query displayed startup logs. The corrected service-management command stopped the application. This taught me to distinguish log inspection from service control and to give numeric arguments the correct option.

### 3.8 Connection failure during controlled stop test

**Observed:** curl returned error 7 after `systemctl stop node-app`.

**Interpretation:** This failure was intentionally induced. The service was stopped, so port 3000 was no longer accepting the request. It was not an unexpected application deployment failure.

**Recovery:** I started the unit with `sudo systemctl start node-app` and retested the health endpoint.

**Outcome:** The JSON healthy response returned. This is direct evidence of successful recovery.

### 3.9 Additional diagnostic runbook (reference, not observed incidents)

| Symptom | First checks / possible remedy |
|---|---|
| EADDRINUSE | Use ss to identify the process occupying 3000; stop the correct foreground app or service, not unrelated processes |
| status=203/EXEC | Verify the executable path, file executable permissions and unit ExecStart |
| status=217/USER | Check the specified user exists |
| status=200/CHDIR | Verify WorkingDirectory is present and accessible |
| Cannot find module 'express' | Check package metadata and install dependencies from the application directory as the regular user |
| Unit not found | Check the unit filename and reload systemd |
| Unexpected connection refusal | Check systemctl status, journalctl and the listener |
| Healthy locally but unreachable externally | Remember the app is bound to guest loopback; configure the planned reverse proxy instead of blindly opening ports |

Diagnostic commands:

```bash
sudo systemctl status node-app --no-pager
sudo journalctl -u node-app -n 50 --no-pager
sudo ss -ltnp | grep ':3000'
curl -i http://127.0.0.1:3000/health
```

---

## Appendix — Screenshot Evidence, Results and Learning

### Screenshot folder and evidence index

The five output screenshots are separate files. Keep them in a directory called `screenshots/` next to this Markdown report, with the original filenames and extensions. The relative links then work when viewed on GitHub.

```text
02-NodeJS-Deployment/
├── Practical-02-NodeJS-Deployment.md
└── screenshots/
    ├── 1.webp
    ├── 2.png
    ├── 3.png
    ├── 4.png
    └── 5.png
```

| Evidence | What it proves |
|---|---|
| [1.webp](screenshots/1.webp) | Source code displayed and manual Node server startup |
| [2.png](screenshots/2.png) | Second terminal login, successful root and health responses, HTTP 200, listening socket and process |
| [3.png](screenshots/3.png) | Unit verification warnings/typos, daemon reload, enablement, active running service and process path |
| [4.png](screenshots/4.png) | URL/command errors and corrections, healthy endpoints, active/enabled state, journal logs, controlled service stop/start and recovery |
| [5.png](screenshots/5.png) | Active service and healthy response during a subsequent login session; not standalone proof of reboot |

#### Screenshot 1 — Application implementation and manual startup

![Node.js and Express source code with manual server startup](screenshots/1.webp)

#### Screenshot 2 — Endpoint, HTTP and process verification

![Successful local HTTP requests and Node listening on port 3000](screenshots/2.png)

#### Screenshot 3 — systemd deployment

![Systemd service enabled and actively running the Node.js application](screenshots/3.png)

#### Screenshot 4 — Logging, troubleshooting and service recovery

![Corrected commands, application logs and successful stop-start recovery](screenshots/4.png)

#### Screenshot 5 — Subsequent service health verification

![Active service and healthy endpoint during subsequent Ubuntu login](screenshots/5.png)

Review screenshots before public publication. They reveal a local username, hostname, IP addresses and system details, but no entered passwords are shown in the supplied images. Remove any details you do not wish to publish. The earlier curl installation/continuation-prompt screenshot was discussed in the lab history but is not one of these five numbered repository files.

### Progress and evidence checklist

- [x] Ubuntu VM available and login verified
- [x] curl available
- [x] Node.js and Express functional
- [x] Application source inspected and manual startup verified
- [x] Root and health endpoints respond successfully
- [x] HTTP 200 for health endpoint verified
- [x] Loopback listener and Node PID verified
- [x] systemd service loaded, active and enabled
- [x] Application logs inspected
- [x] Controlled stop/start and recovery verified
- [x] Healthy service on subsequent login verified
- [ ] Record numeric Node.js and npm versions
- [ ] Capture full service file contents and confirm restart policy
- [ ] Verify boot-ID change across reboot and automatic service startup
- [ ] Test automatic restart after a controlled process crash, if needed

### Learning outcomes and AWS relevance

| Practical skill | Professional relevance |
|---|---|
| APT and runtime installation | Provisioning dependencies on Linux/EC2 |
| Express HTTP application | Application hosting and backend deployment |
| Local HTTP health checks | Load balancer health checks and availability concepts |
| Loopback binding | Internal application listeners and reverse proxies |
| systemd service management | Process supervision and boot-time initialization |
| Journal logs | Incident diagnosis and centralized logging concepts |
| Port and process inspection | Reliability and connectivity troubleshooting |
| Stop/start recovery | Controlled service restoration and operational testing |

These are conceptual AWS/cloud parallels. No deployment to AWS, Load Balancer, or public environment was performed as part of this local experiment.

### References

- [NodeSource distributions](https://github.com/nodesource/distributions) — Node.js installation packages and setup instructions.
- [Node.js documentation](https://nodejs.org/docs/latest-v22.x/api/) — Runtime documentation.
- [Express documentation](https://expressjs.com/) — Framework and HTTP routes.
- [systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/) — Service unit configuration, systemctl and journalctl.
- Primary evidence: my five supplied screenshots and the preceding practical troubleshooting conversation.

### Result and next practical

I successfully ran a personalized Node.js/Express application on Ubuntu and deployed it as a systemd service. Screenshots establish HTTP availability, service activation/enablement, local port listening, journal logging and recovery after an intentional service stop.

Automatic full-reboot startup and crash-triggered recovery require separate verification. This is a local production-style deployment lab, not a fully hardened production deployment.

**Next experiment: Practical 03 — Configure Nginx as a Reverse Proxy.** Reuse this working backend at `127.0.0.1:3000` and keep it bound to loopback while configuring Nginx to forward requests.
