# Practical 03 — Configure Nginx as a Reverse Proxy

**Author:** Radhesh Bhuva  
**Practical period:** 29–31 December 2026  
**Category:** Cloud Computing · DevOps · Linux Administration · Networking · SRE  
**Environment:** Windows host, Oracle VirtualBox 7.x, Ubuntu Server, Node.js/Express, Nginx  
**Result:** Completed — internal reverse proxy and Windows-to-Ubuntu access through NAT port forwarding verified.

**Objective:** Configure Nginx to receive HTTP requests on port 80 and forward them to the Node.js application from Practical 02, listening on port 3000. Verify the complete request path from Windows, investigate a real connection failure, restore connectivity, and capture evidence of the successful deployment.

The report follows my established three-section documentation format. Commands and outputs backed by screenshots are distinguished from reproducible setup guidance and optional diagnostics for which individual execution was not captured.

## Contents

- [1. How I Set Up the Server and Application](#1-how-i-set-up-the-server-and-application)
- [2. Commands I Performed and Practiced](#2-commands-i-performed-and-practiced)
- [3. Troubleshooting and Research](#3-troubleshooting-and-research)
- [Appendix — Screenshot Evidence, Progress and Learning](#appendix--screenshot-evidence-progress-and-learning)

---

## 1. How I Set Up the Server and Application

### 1.1 Existing infrastructure from Practical 02

I reused the Ubuntu VM and the previously deployed Node.js application rather than creating another server or exposing the application directly.

| Component | Configuration / evidence |
|---|---|
| Host OS | Windows |
| Hypervisor | Oracle VirtualBox 7.x |
| VM name | Ubuntu-DevOps |
| Guest OS | Ubuntu 26.04.1 LTS, recorded in Practical 02 |
| Guest hostname | radhesh-ubuntu |
| Ubuntu account | radhesh_bhuva |
| Guest IPv4 | 10.0.2.15 (observed) |
| Guest network | VirtualBox NAT (port forwarding used) |
| Node.js project | /home/radhesh_bhuva/node-app |
| Backend service | node-app.service |
| Backend listener | 127.0.0.1:3000 (observed) |
| Reverse proxy | Nginx 1.28.3 (Ubuntu), observed in HTTP Server header |
| Nginx IPv4 listener | 0.0.0.0:80 (observed) |
| Nginx IPv6 listener | [::]:80 (observed) |
| Final Windows endpoint | http://127.0.0.1:8080 |
| Health endpoint | http://127.0.0.1:8080/health |

The Node.js application provides a root greeting and a JSON health route. Systemd manages the backend, so I did not need to keep a Node terminal open. Node.js remains bound to guest loopback; it is not directly exposed to Windows or the LAN.

### 1.2 Reverse proxy architecture

Before this practical, a local Ubuntu client accessed the application directly using port 3000. After adding Nginx, the client can use HTTP port 80 inside Ubuntu, and Windows can access it through VirtualBox's host port 8080.

```mermaid
flowchart TD
    W["Windows / Opera<br/>127.0.0.1:8080"] --> V["VirtualBox NAT<br/>TCP 8080 to guest 80"]
    V --> N["Ubuntu Nginx<br/>0.0.0.0:80"]
    N -->|"proxy_pass HTTP"| A["Node.js + Express<br/>127.0.0.1:3000"]
    A --> R["GET / : personalized greeting"]
    A --> H["GET /health : healthy JSON"]
    S["systemd: node-app.service"] --> A
    N --> L["Nginx access and error logs"]
```

Nginx accepts the request, forwards the path to the backend, receives the response and returns it to the client. The browser does not need to know the backend port. This lab implements HTTP reverse proxying; load balancing, TLS termination and production hardening are not implemented or claimed.

### 1.3 Install and initialize Nginx

The lab procedure was to update APT, install Nginx, start it and enable it at boot. The Nginx version, listener and HTTP response are independently evidenced; the complete installation log and startup enablement command output were not supplied.

I then explored the Ubuntu Nginx configuration model:

| Path | Purpose |
|---|---|
| /etc/nginx/nginx.conf | Main configuration and included files |
| /etc/nginx/sites-available/ | Site configuration definitions |
| /etc/nginx/sites-enabled/ | Active site configuration links |
| /etc/nginx/conf.d/ | Additional configuration files |
| /var/log/nginx/access.log | HTTP request records |
| /var/log/nginx/error.log | Proxy and server diagnostic messages |

### 1.4 Configure the reverse proxy

The prescribed lab configuration was stored in `/etc/nginx/sites-available/node-app`. The following is the configuration from the lab guidance, not a verbatim transcription of my saved file (no cat/configuration screenshot was supplied). The observed IPv4/IPv6 listeners and successful proxy response are consistent with it.

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name _;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

| Directive | Purpose |
|---|---|
| listen 80 / listen [::]:80 | Listen for IPv4 and IPv6 HTTP connections |
| default_server | Select this block for unmatched host names on that address and port |
| server_name _ | Placeholder server name; not a wildcard by itself |
| location / | Match paths under the root |
| proxy_pass | Forward requests to the local Node backend, preserving the requested path |
| proxy_http_version 1.1 | Use HTTP/1.1 to communicate with the backend |
| Host | Pass the request host to the application |
| X-Real-IP | Pass the address of the connecting client |
| X-Forwarded-For | Forward the client-address chain |
| X-Forwarded-Proto | Forward the incoming protocol scheme |

A backend application should only trust forwarded identity/scheme information from known trusted proxies. No Express trust-proxy or production security configuration is claimed here.

### 1.5 Enable the server block and load the configuration

The recommended sequence was to create a symbolic link in sites-enabled, disable the stock default site link, validate configuration with nginx -t, then reload Nginx.

Disabling the stock link avoids duplicate default-server configuration and preserves the original file under sites-available. A graceful reload applies configuration changes without needlessly interrupting ongoing requests.

The localhost health response containing `Server: nginx/1.28.3 (Ubuntu)` and `X-Powered-By: Express` proves the reverse proxy worked. The actual symlink and syntax test transcripts were not supplied; the commands are included for reproducibility in Section 2.

**Evidence:** [Ubuntu endpoint and listeners](screenshots/image%283%29.webp).

### 1.6 Expose Nginx to the Windows host using NAT

The Windows browser initially could not connect to `127.0.0.1:8080`. I investigated the Windows port and guest listener, then removed the old VirtualBox forwarding rule and added a new one.

Final configuration shown in the screenshot:

| VirtualBox field | Final value |
|---|---|
| Rule name | HTTP |
| Protocol | TCP |
| Host IP | 127.0.0.1 |
| Host port | 8080 |
| Guest IP | Empty |
| Guest port | 80 |

Navigation: VirtualBox → Machine → Settings → Network → Adapter 1 → Port Forwarding (under Advanced or Expert settings, depending on the 7.x wizard layout).

Binding the forwarded port to host loopback restricts access to the Windows host rather than listening on every host network interface. With standard NAT and DHCP, the guest IP field can remain blank. The backend continues to listen on guest loopback, and no forwarding rule for port 3000 is needed.

**Actual final rule:**

![Recreated VirtualBox HTTP forwarding rule, host 8080 to guest 80](screenshots/image%286%29.webp)

### 1.7 Final browser validation

After saving the recreated rule, I accessed both routes in Opera on Windows.

**Root endpoint — http://127.0.0.1:8080**

![Successful application greeting in Windows Opera](screenshots/4.webp)

**Health endpoint — http://127.0.0.1:8080/health**

![Healthy JSON response in Windows Opera](screenshots/5.webp)

Both screenshots confirm end-to-end connectivity. The final browser screenshots do not display raw HTTP headers; the exact HTTP 200 status is independently observed in the earlier Ubuntu curl response.

---

## 2. Commands I Performed and Practiced

### 2.1 Verify the existing Node.js deployment

Lab verification commands:

```bash
systemctl is-active node-app
sudo systemctl status node-app --no-pager
curl -i http://127.0.0.1:3000/health
```

If the backend is inactive, start it using `sudo systemctl start node-app` before testing again. In the supplied Ubuntu screenshot, the direct backend returned healthy JSON and a Node process was listening on port 3000.

Observed health body:

```json
{"status":"healthy","service":"Node.js Application"}
```

### 2.2 Install and manage Nginx

Reproducible setup commands (individual installation/version-command output not captured):

```bash
sudo apt update
sudo apt install nginx -y
nginx -v
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx --no-pager
curl http://127.0.0.1
```

| Command | Explanation |
|---|---|
| sudo apt update | Refresh package metadata |
| sudo apt install nginx -y | Install Nginx and dependencies |
| nginx -v | Print installed Nginx version |
| systemctl start | Start a service |
| systemctl enable | Configure normal boot-time startup |
| systemctl status | Inspect service state and logs |
| curl | Send HTTP requests and display responses |

The stock welcome page test is recommended before replacing the default site. No screenshot of that page or boot-time enablement was supplied. The observed Nginx version is confirmed by its response header, not by an independent nginx -v transcript.

### 2.3 Inspect, create and enable configuration

Reproducible commands from the practical guidance:

```bash
cd /etc/nginx
ls -la
ls -l sites-available/
ls -l sites-enabled/
less /etc/nginx/nginx.conf
sudo nano /etc/nginx/sites-available/node-app
cat /etc/nginx/sites-available/node-app
```

In Nano, save with Ctrl+O, Enter, then Ctrl+X. Exit less with q.

Next, on a dedicated lab VM with the standard Ubuntu default site:

```bash
sudo ln -s /etc/nginx/sites-available/node-app /etc/nginx/sites-enabled/node-app
ls -l /etc/nginx/sites-enabled/
ls -l /etc/nginx/sites-enabled/default
```

Only if the default entry is a symbolic link pointing to the standard default site:

```bash
sudo unlink /etc/nginx/sites-enabled/default
sudo nginx -t
```

If nginx -t reports success, reload:

```bash
sudo systemctl reload nginx
sudo systemctl status nginx --no-pager
```

| Command | Explanation |
|---|---|
| nano | Edit the server block |
| cat / less | Inspect configuration |
| ln -s | Create a symbolic link |
| unlink | Remove the default site's link, retaining its target file |
| nginx -t | Verify syntax and referenced resources |
| systemctl reload | Gracefully apply updated configuration |

If a link already exists, inspect it before changing it. Do not reload a failing configuration. The actual saved file and syntax output were not supplied, so these steps document the setup workflow and are not represented as captured command transcripts.

### 2.4 Verify HTTP reverse proxy response

Observed in the Ubuntu screenshot:

```bash
curl -i http://127.0.0.1/health
```

Selected actual response lines:

```http
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Content-Type: application/json; charset=utf-8
Content-Length: 52
Connection: keep-alive
X-Powered-By: Express
```

Actual response body:

```json
{"status":"healthy","service":"Node.js Application"}
```

The request goes to port 80 by default. Nginx returns the Node backend's response. Directly requesting port 3000 and requesting port 80 via Nginx are two different network paths reaching the same backend.

Compare them for future checks:

```bash
curl -i http://127.0.0.1:3000/health
curl -i http://127.0.0.1/health
curl -i http://10.0.2.15/health
```

The last command checks the guest network interface rather than its loopback interface; that particular result was requested during troubleshooting but not separately supplied.

### 2.5 Verify sockets, IP addresses and processes

Observed in the Ubuntu screenshot:

```bash
sudo ss -ltnp | grep -E ':80 |:3000 '
hostname -I
pgrep node
```

Selected socket/process observations:

| Listener | Process / PID from capture |
|---|---|
| 0.0.0.0:80 | nginx, PIDs 2201 and 2199 visible |
| [::]:80 | nginx, PIDs 2201 and 2199 visible |
| 127.0.0.1:3000 | node, PID 2541 |
| Guest IPv4 | 10.0.2.15 |
| pgrep node | 2541 |

The PIDs are snapshots and can change when services restart. The `0.0.0.0:*` in the peer-address column is not an additional listening port.

- ss -ltnp: listening TCP sockets, numeric addresses and process details.
- grep -E: extended regular expression filtering.
- hostname -I: host's network addresses.
- pgrep node: process IDs matching the supplied name.

**Actual evidence:**

![Ubuntu Nginx HTTP 200 and listening sockets together with Windows Node process output](screenshots/image%283%29.webp)

### 2.6 Inspect logs and manage services

Lab practice/reference commands; no Nginx log screenshot or complete service state transcript was supplied for this experiment:

```bash
systemctl is-active nginx
systemctl is-active node-app
systemctl is-enabled nginx
systemctl is-enabled node-app
sudo tail -n 10 /var/log/nginx/access.log
sudo tail -n 20 /var/log/nginx/error.log
sudo journalctl -u nginx -n 20 --no-pager
sudo tail -f /var/log/nginx/access.log
```

Press Ctrl+C to stop live log following. Access logs record requests; error logs provide upstream/configuration failure evidence; journalctl shows service events.

### 2.7 Windows PowerShell connectivity and process investigation

The following were actually performed and are recorded in the troubleshooting conversation and screenshot evidence.

```powershell
Test-NetConnection -ComputerName 127.0.0.1 -Port 8080
curl.exe -i http://127.0.0.1:8080/health
netstat -ano | findstr :8080
Get-NetTCPConnection -LocalPort 8080 -State Listen
(Get-Process node).Id
Get-Process -Id 22824
Get-Process -Id 5716
Get-Process -Id 5716 | Select-Object Id, ProcessName, Path
```

| Command | Explanation |
|---|---|
| Test-NetConnection | Tests TCP connectivity to the destination port |
| curl.exe -i | Sends HTTP request using the actual curl executable, avoiding PowerShell's curl alias |
| netstat -ano | Lists endpoints, numeric addresses and owning PIDs |
| findstr :8080 | Filters the output for port 8080 |
| Get-NetTCPConnection | Shows TCP sockets and their state |
| Get-Process | Resolves a PID or named process |
| Select-Object | Displays chosen process properties |

The failure and process identification output are documented in Section 3. PIDs 22824 and 5716 are historical; use the current listener PID in a later test.

After saving the corrected NAT configuration, the browser was retested successfully. These are recommended final PowerShell checks, not claimed captured successes:

```powershell
Test-NetConnection -ComputerName 127.0.0.1 -Port 8080
curl.exe -i http://127.0.0.1:8080/health
netstat -ano | findstr :8080
```

Expected success: TcpTestSucceeded True; healthy HTTP response; listener associated with VirtualBox on the intended host address. The final screenshots establish browser access, but a new successful PowerShell transcript was not supplied.

---

## 3. Troubleshooting and Research

### 3.1 Incident overview

**Incident:** Windows could not access the Node.js application through the VirtualBox-forwarded HTTP endpoint.

**Initial symptoms:**

- Opera displayed ERR_CONNECTION_REFUSED on the root endpoint and /health.
- Windows Test-NetConnection reported TCP failure on port 8080.
- Windows curl returned error 7.
- Ubuntu later demonstrated an active Nginx listener and a healthy backend response.

**Impact:** The local Ubuntu reverse proxy was eventually verified, but the Windows host could not reach it until the NAT rule was recreated.

### 3.2 Browser connection failure (29 December)

The first attempts from Windows failed at both endpoints:

```text
http://127.0.0.1:8080/
http://127.0.0.1:8080/health
ERR_CONNECTION_REFUSED
127.0.0.1 refused to connect.
```

![Root endpoint initially refused in Opera](screenshots/image%281%29.webp)

![Health endpoint initially refused in Opera](screenshots/image%282%29.webp)

The developer-tools console warning shown in the browser is unrelated to diagnosing this TCP failure. The browser error indicates a connection problem, not an Express route error or established HTTP 502 response.

### 3.3 Reproduce outside the browser

I tested the same host endpoint using Windows PowerShell.

```powershell
Test-NetConnection -ComputerName 127.0.0.1 -Port 8080
curl.exe -i http://127.0.0.1:8080/health
```

Selected actual output:

```text
WARNING: TCP connect to (127.0.0.1 : 8080) failed
ComputerName     : 127.0.0.1
RemoteAddress    : 127.0.0.1
RemotePort       : 8080
PingSucceeded    : True
TcpTestSucceeded : False
```

curl reported error 7, failing to connect to 127.0.0.1:8080.

![Windows PowerShell confirms TCP and curl connection failure](screenshots/image%284%29.png)

Interpretation: successful ping of Windows loopback only proves that the local IP stack responded; it does not establish TCP reachability or VM health. Failure in both Opera and curl points away from a browser-only problem.

### 3.4 Check listener ownership instead of guessing a port conflict

Initial Windows netstat output shared on 29 December:

```text
TCP    0.0.0.0:8080    0.0.0.0:0    LISTENING    14372
```

This proved a host listener existed at that time, but its owner was not established. The earlier failure and later listener checks are different snapshots, so the listener output does not disprove the original failed TCP test.

I paused the practical and resumed on 31 December. Rechecking the port was necessary because PIDs may change.

### 3.5 Isolate guest application and reverse proxy layers

I verified the application in Ubuntu rather than reinstalling software or changing its existing configuration.

```bash
curl -i http://127.0.0.1/health
sudo ss -ltnp | grep -E ':80 |:3000 '
hostname -I
pgrep node
```

Observed evidence:

- HTTP/1.1 200 OK through Nginx.
- Server header: nginx/1.28.3 (Ubuntu).
- Express returned the healthy JSON response.
- Nginx listened on IPv4 and IPv6 port 80.
- Node.js listened on 127.0.0.1:3000.
- The guest IPv4 was 10.0.2.15.

This narrowed the investigation to the host-to-guest path. It did not yet establish exactly why forwarding failed. See [original Ubuntu output](screenshots/image%283%29.webp).

### 3.6 Identify the correct Windows process

A Windows Node.js process was identified using:

```powershell
(Get-Process node).Id
Get-Process -Id 22824
```

Actual Node process PID: **22824**.

A fresh listener check showed:

```text
TCP    0.0.0.0:8080    0.0.0.0:0    LISTENING    5716
```

The port owner's PID was **5716**, not 22824. The existence of a local Node process alone was not evidence of a port conflict.

![Windows Node process and the distinct port 8080 listener PID](screenshots/image%284%29.webp)

I then resolved the owning PID:

```powershell
Get-Process -Id 5716
Get-Process -Id 5716 | Select-Object Id, ProcessName, Path
```

Actual result:

```text
Id    ProcessName   Path
5716  VirtualBoxVM  C:\Program Files\Oracle\VirtualBox\VirtualBoxVM.exe
```

![VirtualBoxVM identified as the process owning port 8080](screenshots/image%285%29.webp)

**Finding:** VirtualBox itself owned the listening endpoint. A different Windows Node application was not occupying port 8080 at this capture. There was no reason to kill Node or VirtualBox, change the backend port, or reinstall Nginx.

### 3.7 Corrective action — recreate the NAT forwarding rule

I removed the previous VirtualBox HTTP forwarding rule and created it again with:

- Name: HTTP.
- Protocol: TCP.
- Host IP: 127.0.0.1.
- Host port: 8080.
- Guest IP: blank.
- Guest port: 80.

The old listener had been shown on 0.0.0.0:8080. The new rule explicitly binds to Windows loopback. That change limits exposure and was part of the successful corrective action.

See [the actual recreated rule](screenshots/image%286%29.webp).

No termination of VirtualBox or Windows Node process, firewall disabling, Nginx reinstallation, or Node.js source modification is recorded. A proposed alternate host port (8081) was unnecessary once the actual owner was found.

### 3.8 Verify recovery with the original failing endpoints

I retested the original endpoints in Opera:

| Endpoint | Before | After |
|---|---|---|
| http://127.0.0.1:8080 | ERR_CONNECTION_REFUSED | Personalized Node.js greeting |
| http://127.0.0.1:8080/health | ERR_CONNECTION_REFUSED | Healthy JSON |

Recovery screenshots:
- [Working root endpoint](screenshots/4.webp)
- [Working health endpoint](screenshots/5.webp)

**Resolution:** End-to-end Windows → VirtualBox → Nginx → Node.js access was restored after recreating the NAT rule. Both final browser responses are directly evidenced.

**Root cause assessment:** The incident was isolated to the host-to-guest connectivity path. Recreating the forwarding rule resolved the symptom, but the exact original defect (stale or unapplied configuration, incorrect mapping, or another forwarding state issue) was not conclusively established. The prior rule's full settings were not captured. The wildcard host binding alone is not proof of the cause because a wildcard listener can normally accept loopback connections. Document the observed remedy rather than invent a definitive cause.

### 3.9 Incident timeline and evidence-based diagnosis

| Stage | Evidence | Finding / decision |
|---|---|---|
| Detection | Browser failures on / and /health | External host endpoint unreachable |
| Reproduction | TCP test failed; curl error 7 | Not a browser-only failure |
| Listener check | PID 14372 initially reported | Process identity unknown at first |
| Resumption | New PID 5716 owns 8080 | PIDs changed; rechecked rather than assuming |
| Guest verification | HTTP 200, nginx header, Node health and sockets | Guest HTTP stack functional |
| Process investigation | Windows Node PID 22824 differs from listener PID 5716 | Node conflict hypothesis not supported |
| Owner resolution | VirtualBoxVM.exe owns PID 5716 | Investigate forwarding rather than unrelated process |
| Corrective action | New localhost 8080 → guest 80 rule | Recreated forwarding configuration |
| Verification | Root greeting and healthy JSON in Opera | Connectivity recovered |

This approach is relevant to my DeployFixLab project: gather evidence at each layer, distinguish hypotheses from confirmed causes, apply a focused recovery action, and verify using the originally failing request.

### 3.10 Additional Nginx troubleshooting runbook (reference only)

| Symptom | Diagnostic | Possible action |
|---|---|---|
| HTTP 502 Bad Gateway | Check node-app service, port 3000, Nginx error log | Restore the backend |
| HTTP 504 Gateway Timeout | Inspect upstream performance and logs | Diagnose backend response delay |
| Nginx welcome page instead of app | Check enabled sites and loaded configuration | Enable correct site then validate/reload |
| Duplicate default server | nginx -t; inspect sites-enabled | Remove conflicting default link after verifying target |
| Config syntax error | nginx -t reports file/line | Correct the indicated directive before reload |
| Port 80 already occupied | ss -ltnp | Identify owning process before making changes |
| Host forwarding failure | netstat, Get-NetTCPConnection, guest curl and NAT rule | Verify host binding, target port and firewall state |
| No access log entry | Check correct log path and networking | Investigate whether request reached Nginx |

Useful diagnostics:

```bash
sudo nginx -t
sudo systemctl status nginx --no-pager
sudo systemctl status node-app --no-pager
sudo ss -ltnp
sudo tail -n 20 /var/log/nginx/error.log
sudo journalctl -u node-app -n 20 --no-pager
```

Optional SRE exercise: in the local lab only, stop node-app and request /health via Nginx to observe a possible 502, inspect logs, start node-app again and verify HTTP 200. This procedure was recommended in the practical guidance but no captured 502 or separate recovery evidence was supplied, so it is not a recorded incident of Practical 03.

```bash
sudo systemctl stop node-app
curl -i http://127.0.0.1/health
sudo tail -n 10 /var/log/nginx/error.log
sudo systemctl start node-app
curl -i http://127.0.0.1/health
```

---

## Appendix — Screenshot Evidence, Progress and Learning

### Screenshot folder structure

All nine supplied evidence screenshots are useful: they show the failure, diagnostics, correction and final recovery. Original filenames/extensions are preserved. The Markdown references are relative to the report; the ZIP package includes the separate screenshots folder.

```text
03-Nginx-Reverse-Proxy/
├── Practical-03-Nginx-Reverse-Proxy.md
└── screenshots/
    ├── image(1).webp
    ├── image(2).webp
    ├── image(4).png
    ├── image(3).webp
    ├── image(4).webp
    ├── image(5).webp
    ├── image(6).webp
    ├── 4.webp
    └── 5.webp
```

| Screenshot | Evidence |
|---|---|
| [image(1).webp](screenshots/image%281%29.webp) | Failed Windows root endpoint |
| [image(2).webp](screenshots/image%282%29.webp) | Failed Windows health endpoint |
| [image(4).png](screenshots/image%284%29.png) | PowerShell TCP test and curl failure |
| [image(3).webp](screenshots/image%283%29.webp) | Healthy Ubuntu proxy, ports, IP and PID |
| [image(4).webp](screenshots/image%284%29.webp) | Different Windows Node and port-owner PIDs |
| [image(5).webp](screenshots/image%285%29.webp) | VirtualBoxVM.exe identified as owning PID |
| [image(6).webp](screenshots/image%286%29.webp) | Recreated NAT forwarding rule |
| [4.webp](screenshots/4.webp) | Successful Windows root endpoint |
| [5.webp](screenshots/5.webp) | Successful Windows health endpoint |

The two similarly named image(4) files have distinct extensions and distinct contents. Do not rename or overwrite either file without updating links. GitHub renders relative image paths when they exist in the repository. Review screenshots before public publication; they contain local usernames, paths, IP addresses, system details and browser UI/profile information. Remove any private details you do not wish to publish.

### Progress tracker

- [x] Existing Node.js backend operational
- [x] Nginx installed and responding
- [x] Nginx reverse proxy implemented
- [x] Local HTTP 200 and health endpoint verified
- [x] Nginx/Node listening addresses and PIDs verified
- [x] Windows connectivity failure reproduced
- [x] Host port and process ownership investigated
- [x] NAT forwarding rule recreated
- [x] Windows browser root and health routes verified after correction
- [x] Actual incident and screenshots documented
- [ ] Capture full saved Nginx configuration, symlink and nginx -t output
- [ ] Capture Nginx enabled status, journal and access/error logs
- [ ] Capture final successful PowerShell TCP/HTTP test if desired
- [ ] Independently capture full reboot persistence or controlled 502 recovery if desired

The unchecked items are evidence gaps or optional verification; they do not negate completion of the core practical.

### Learning outcomes and industry relevance

| Skill acquired | Industry / AWS relevance |
|---|---|
| Nginx reverse proxy | HTTP ingress and routing; conceptual relation to application load balancers |
| Backend loopback binding | Restrict direct service access |
| Port forwarding and guest networking | Controlled network ingress and routing |
| ss, pgrep and netstat | Identify listeners and process ownership |
| HTTP status/header inspection | Health checks and response-path diagnosis |
| Failure reproduction across tools | Evidence-based incident triage |
| Recovery validation | SRE service restoration and incident closure |
| Logs and service management | Observability and operating Linux services |

These are conceptual cloud parallels. No AWS service, internet-facing website, production TLS configuration or external network deployment was performed.

### References

- [Nginx beginner's guide](https://nginx.org/en/docs/beginners_guide.html) — configuration and reload behavior.
- [Nginx HTTP proxy module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) — proxy_pass and forwarded headers.
- [Nginx command-line parameters](https://nginx.org/en/docs/switches.html) — configuration verification.
- [Oracle VirtualBox networking documentation](https://docs.oracle.com/en/virtualization/virtualbox/7.0/user/networkingdetails.html) — standard NAT and port forwarding.
- Primary evidence: my supplied screenshots and Practical 03 troubleshooting conversation.

### Final result and next practical

I successfully configured Nginx as a reverse proxy for my Express backend and restored Windows-to-Ubuntu connectivity by recreating the VirtualBox HTTP forwarding rule. The final Windows endpoints returned the application greeting and healthy JSON without exposing Node's port directly.

The most important learning was not only setting up the proxy, but diagnosing the real connectivity failure layer by layer and confirming the recovery with evidence.

**Next:** Practical 04 — Configure SSH Access.
