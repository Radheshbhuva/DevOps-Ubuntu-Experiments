# Practical 01 — Ubuntu Server Setup and Linux Administration

**Author:** Radhesh Bhuva 

**Environment:** Windows host, Oracle VirtualBox 7.x, Ubuntu Server guest  

**Status:** Practical 1.01–1.07 practiced; selected Nano, SSH and APT troubleshooting observations documented from my supplied Google search conversation. The initial keyboard fix and successful SSH/paste verification remain unconfirmed.  
**Last documentation update:** 27 December 2026

**Aim:** Set up an Ubuntu Server virtual machine as a local, no-cloud-cost environment for Linux administration, DevOps and cloud infrastructure practice.

**Documentation standard:** This three-part structure is the default for my future Cloud Computing and DevOps practical reports until I request a change: (1) How I set up the server/service, (2) Commands I performed or practiced, and (3) All troubleshooting and research. Reported execution, reference commands, and unconfirmed recovery actions are kept distinct.

**Contents**

- [1. How I Set Up the Server](#1-how-i-set-up-the-server)
- [2. Commands I Performed and Practiced](#2-commands-i-performed-and-practiced)
- [3. Troubleshooting and Research](#3-troubleshooting-and-research)
- [Appendix — Progress, Learning and References](#appendix--progress-learning-and-references)

---

## 1. How I Set Up the Server

### 1.1 Requirements and configuration

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox 7.x |
| Installation media | Downloaded Ubuntu ISO |
| Intended VM name | Ubuntu-DevOps-Lab |
| RAM target | 4 GB |
| CPU target | 2 virtual CPUs |
| Virtual disk | 30 GB |
| Installation method | Manual installation |
| Guest hostname observed | `radhesh-ubuntu` |
| Network target | Automatic IPv4 configuration (DHCP) |
| Guest IPv4 reported in research | `10.0.2.15` (VirtualBox NAT context) |
| Guest login used in SSH attempts | `radhesh_bhuva` |

The RAM, CPU and DHCP values are the intended settings from the lab instructions. The supplied search conversation identifies the guest IPv4 address and username above; NAT is consistent with this address, but the actual adapter configuration and DHCP status have not been independently verified. The exact Ubuntu release and ISO filename have not been recorded.

### 1.2 Installation procedure

#### 1.2.1 Create the virtual machine

1. Opened VirtualBox and selected the downloaded Ubuntu ISO in the VM creation wizard.
2. Encountered the Unattended Guest OS Installation screen instead of the expected manual installer.
3. Returned to the previous screen and located **Skip Unattended Installation**.
4. Proceeded to the manual Ubuntu installation workflow. The recommended hardware configuration was 4096 MB RAM, two CPU cores and a 30 GB virtual disk.

#### 1.2.2 Ubuntu Server installer

The following selections were recommended during the guided installation. Individual selections were not independently recorded unless noted below.

| Installer stage | Recommended selection |
|---|---|
| Language | English |
| Keyboard | Appropriate keyboard layout |
| Installation type | Ubuntu Server, not minimized |
| Network | Automatic DHCP |
| Storage | Use entire virtual disk; guided LVM layout |
| Encryption | Disabled for this beginner lab |
| User profile | Personal username and strong password |
| SSH | Install OpenSSH Server; no imported identity |
| Featured Server Snaps | Leave optional packages unchecked |

#### 1.2.3 Storage configuration

The storage summary displayed a 30 GB virtual disk with a guided LVM configuration. The approximate values recorded during the session were:

| Item | Size / format |
|---|---|
| Root (`/`) | 13.996 GB, ext4 |
| Boot (`/boot`) | 2 GB, ext4 |
| Volume group | `ubuntu-vg` |
| Unallocated LVM capacity | Approximately 14 GB |

The guided configuration was retained. Free capacity within an LVM volume group is not the same as free space inside the root filesystem.

#### 1.2.4 Optional packages and reboot

Reached the Featured Server Snaps screen. The guidance was to skip optional packages such as microk8s, AWS CLI and Prometheus and install them later as required.

After installation, I checked VirtualBox **Settings → Storage** because the Devices menu was not visible. The virtual optical drive was already **Empty**, confirming that no ISO needed to be removed. The virtual hard disk was retained.

#### 1.2.5 First boot

Ubuntu booted to the console login screen. The observed hostname was `radhesh-ubuntu`. The boot output indicated cloud-init completion and SSH host key generation. This demonstrates that the guest reached the login stage, but does not establish that SSH connectivity or authenticated login works.

---

## 2. Commands I Performed and Practiced

The following sections describe Practical 1.03–1.07, which I reported practicing. The commands are grouped by topic with explanations and verification. Unless explicitly stated, individual execution and exact outputs were not recorded. The actual SSH errors and recovery recommendations are in Section 3, not presented here as successful administration commands.

**Explicitly reported:** Nano editing, unsuccessful paste shortcuts, inspecting network addresses and attempting SSH, and running `apt list --installed`. The Linux user/group command list was discussed in my personal research conversation; final account state was not recorded. Other examples are reproducible practice references for the topics completed.

### 2.1 Practical 1.03 — Linux system information and verification

**Objective:** Identify basic operating system, hardware, network and storage information on an unfamiliar server.

**Status:** Practiced (self-reported); command-by-command output not supplied.

```bash
whoami
hostname
hostnamectl
lsb_release -a
uname -r
uname -a
lscpu
nproc
free -h
lsblk
df -h
ip a
uptime
```

| Command | Purpose / expected information |
|---|---|
| whoami | Current authenticated user's name |
| hostname / hostnamectl | Hostname and system metadata |
| lsb_release -a | Ubuntu distribution and release |
| uname -r / uname -a | Kernel release / broader system information |
| lscpu / nproc | CPU architecture and available logical processors |
| free -h | Human-readable memory and swap statistics |
| lsblk | Block devices, partitions and logical volumes |
| df -h | Mounted filesystem capacities and utilization |
| ip a | Network interfaces and IP addresses |
| uptime | Running time and load averages |

**Validation:** Compare the reported CPU count, RAM, hostname and disk arrangement against the VM configuration. Available memory can be slightly smaller than configured RAM. The root filesystem is smaller than the full virtual disk because of other partitions and unallocated LVM capacity.

**Industry application:** Initial inspection of AWS EC2 instances and production Linux servers.

### 2.2 Practical 1.04 — Linux file system and directory management

**Objective:** Navigate the Linux filesystem and create, edit, search, copy and organize files.

**Status:** Practiced (self-reported), with Nano editing mentioned explicitly.

| Directory | Purpose |
|---|---|
| / | Filesystem root |
| /home | Ordinary users' home directories |
| /root | Root user's home |
| /etc | System configuration |
| /var/log | Common system and application log location |
| /tmp | Temporary data |
| /usr | Installed programs and libraries |
| /opt | Optional application software |
| /proc | Virtual process and kernel information |
| /boot | Boot-related files |
| /dev | Device files |
| /srv | Data served by services |

Reproducible practice workflow, using a dedicated test directory rather than system directories (individual execution not independently recorded):

```bash
pwd
ls -la
cd ~
mkdir -p devops-lab/{app,config,logs,backups}
cd ~/devops-lab
touch app/index.txt
nano app/index.txt
cat app/index.txt
less app/index.txt
cp app/index.txt backups/index.txt
mv backups/index.txt backups/index-backup.txt
find . -type f
grep -n "DevOps" app/index.txt
du -sh .
ls -l backups
```

In Nano, enter a test line containing the word DevOps; press Ctrl+O, Enter, then Ctrl+X. Press q to exit less. grep prints matching lines only.

| Command | Purpose |
|---|---|
| pwd / cd | Show / change current working directory |
| ls -la | List files, including hidden entries |
| mkdir -p | Create directories including necessary parents |
| touch | Create an empty file or update timestamps |
| nano | Terminal-based text editing |
| cat / less | Display file contents / browse interactively |
| cp / mv | Copy / move or rename files |
| find / grep | Locate files / find matching text |
| du -sh | Summarize actual disk usage |

Optional cleanup of a test file only: `rm -i backups/index-backup.txt`. Do not use recursive or forced deletion on unfamiliar directories.

**Validation:** Confirm the application, config, logs and backups directories exist and inspect the sample file contents.

**Industry application:** Managing deployment directories, configuration, application assets, logs and backups.

### 2.3 Practical 1.05 — User and group management

**Objective:** Understand Linux multi-user access and role-based group membership.

**Status:** Practiced (self-reported). My search conversation discusses creating the developer account and devops group, verification commands, and renaming developer. The final account/group configuration and whether a rename occurred are not independently established.

Example lab accounts (create only if they do not already exist):

```bash
getent group devops
sudo groupadd devops
sudo adduser developer
sudo adduser operator
sudo adduser auditor
sudo usermod -aG devops developer
sudo usermod -aG devops operator
id developer
groups developer
getent passwd developer
getent group devops
```

If the group already exists, skip groupadd. adduser prompts for passwords interactively; keep them private. Use `-aG` together to append group membership rather than replace existing supplementary groups. New groups may require a new login session before taking effect.

| User | Intended lab responsibility |
|---|---|
| developer | Work with application files |
| operator | Assist with server/application operations |
| auditor | View explicitly authorized evidence |

These roles are instructional; creating the users alone does not enforce a full least-privilege policy. Do not give the test accounts sudo access by default.

#### Commands researched in my Google search

```bash
sudo adduser developer
sudo groupadd devops
sudo usermod -aG devops developer
id developer
groups developer
getent passwd
getent group
```

| Command | Explanation |
|---|---|
| `sudo adduser developer` | Creates a user account, normally including a home directory and prompting for a password and optional profile details |
| `sudo groupadd devops` | Creates a group for shared permissions |
| `sudo usermod -aG devops developer` | Appends the existing user to the supplementary group; -a preserves other memberships, -G specifies supplementary groups |
| `id developer` | Displays UID, primary GID and group memberships |
| `groups developer` | Shows the user's group names; expected to include devops after successful assignment |
| `getent passwd` | Lists account records from configured name-service databases, including local and system users |
| `getent group` | Lists group records from configured name-service databases |

The commands were discussed in my supplied search conversation; no actual UID/GID or complete output was provided. Rather than assuming a new entry is at the bottom of the output, use `getent passwd developer` or `getent group devops`.

For related user-renaming research, see Section 3.3.

**Validation:** id and getent should show the configured test accounts and group membership. Keep the original administrative account unchanged.

**Industry application:** OS-level identity and group administration, least privilege and separation of duties.

### 2.4 Practical 1.06 — File permissions and ownership

**Objective:** Understand permission bits, file ownership, group access and least privilege.

**Status:** Practiced (self-reported); permission output not supplied.

Linux permission classes are owner, group and others. Read = 4, write = 2, execute = 1. Add these values independently for each class.

| Mode | Symbolic form | Typical use |
|---|---|---|
| 755 | rwxr-xr-x | Executable script or traversable directory |
| 644 | rw-r--r-- | Ordinary non-sensitive file |
| 640 | rw-r----- | Group-readable private configuration |
| 600 | rw------- | Owner-only file |
| 750 | rwxr-x--- | Restricted directory or executable |

Create sample files in the lab directory:

```bash
cd ~/devops-lab
touch script.sh config.txt private.txt
chmod 755 script.sh
chmod 644 config.txt
chmod 600 private.txt
ls -l
stat private.txt
umask
chmod g-w config.txt
```

The script is a placeholder until it has valid content; setting execute permission alone does not create a runnable program.

If the test user and group from Practical 1.05 exist, change ownership on a disposable test file:

```bash
touch ownership-demo.txt
sudo chown developer:devops ownership-demo.txt
sudo chmod 640 ownership-demo.txt
ls -l ownership-demo.txt
```

To demonstrate role-bound access, use a separate shared directory with suitable parent-directory traversal permissions:

```bash
sudo mkdir -p /srv/devops-permissions-lab
sudo chown root:devops /srv/devops-permissions-lab
sudo chmod 750 /srv/devops-permissions-lab
sudo touch /srv/devops-permissions-lab/example.txt
sudo chown developer:devops /srv/devops-permissions-lab/example.txt
sudo chmod 640 /srv/devops-permissions-lab/example.txt
sudo -u developer test -w /srv/devops-permissions-lab/example.txt && echo "Developer can write"
sudo -u operator test -r /srv/devops-permissions-lab/example.txt && echo "Operator can read"
sudo -u auditor test -r /srv/devops-permissions-lab/example.txt || echo "Auditor cannot read this file"
```

These checks assume the membership shown in Practical 1.05. Never apply chmod 777 as a blanket solution, and do not modify permissions recursively on system paths.

**Validation:** Inspect owner, group and permission strings using ls -l or stat. The expected role test messages above are illustrative, not recorded results.

**Industry application:** Protecting credentials, SSH keys, application configuration and service files.

### 2.5 Practical 1.07 — Package management using APT

**Objective:** Learn how Ubuntu installs, updates, inspects and removes software using its package manager.

**Status:** Practiced (self-reported). Execution of `apt list --installed` and difficulty stopping its output are explicitly reported in the supplied search conversation; other exact command results and package versions remain unrecorded.

```bash
sudo apt update
apt list --upgradable
sudo apt upgrade
sudo apt install tree
sudo apt install htop
apt list --installed
apt search nginx
apt show nginx
tree --version
htop --version
dpkg -l tree htop
sudo apt remove tree
```

Review prompts before confirming upgrades or removals. Run htop interactively if installed (`htop`, then q to exit).

| Command | Purpose |
|---|---|
| sudo apt update | Refresh local package indices |
| apt list --upgradable | List packages with updates available |
| sudo apt upgrade | Upgrade installed packages, subject to APT's dependency rules |
| sudo apt install PACKAGE | Install a selected package and dependencies |
| apt list --installed | List installed packages |
| apt search KEYWORD | Find packages matching a keyword |
| apt show PACKAGE | Inspect package metadata |
| dpkg -l PACKAGE | Inspect package status and installed version |
| sudo apt remove PACKAGE | Uninstall package, generally retaining system configuration |
| sudo apt purge PACKAGE | Remove package and its package-managed configuration (use only intentionally) |
| sudo apt autoremove | Remove unneeded automatically installed packages; review the list |
| sudo apt clean | Clear cached downloaded package files |

APT resolves dependencies and communicates with configured repositories; dpkg provides lower-level package operations. Updating the package index is not the same as upgrading packages.

#### Research notes — tree, htop and Nginx metadata

- `tree`: displays a hierarchical view of directories and files, useful when documenting project structures.
- `htop`: interactive process and CPU/RAM monitor, useful for Practical 1.08.
- `apt search nginx` and `apt show nginx`: package discovery and inspection, without installing Nginx.
- `sudo apt remove tree`: removes an installed package; package-managed configuration can remain. Purging intentionally removes package-managed configuration too.

For the long-output incident, paging, filtering and package recovery commands, see Section 3.4.

**Validation:** Record package version and installation status before removal; verify package removal separately if performed.

**Industry application:** Provisioning Linux servers, dependency installation, security patching and reproducible infrastructure setup.

---

## 3. Troubleshooting and Research

This section collects all observed problems, attempted actions, research findings and proposed recovery methods in one place. A reported error is evidence; suggested remedies are not marked successful until a retest confirms recovery. Installation issues, console/input behavior, SSH, account renaming and APT are organized separately below.

### 3.1 VirtualBox installation, boot and keyboard issues

| Issue | Action / guidance | Outcome |
|---|---|---|
| Unexpected unattended installation screen | Returned to the wizard and located Skip Unattended Installation | Manual installer reached |
| ISO removal menu not visible | Checked VM Storage settings instead | Optical drive already empty |
| Physical keyboard did not type at login | Click inside console, capture keyboard, release with Right Ctrl and recapture; alternate console suggested | Input issue persisted; individual attempts not separately confirmed |
| VM restart | Closed VM and followed restart guidance | User reported issue persisted |
| VirtualBox Soft Keyboard | Tested virtual keyboard through Input → Keyboard → Soft Keyboard | Confirmed unsuccessful |

#### Additional keyboard/boot diagnostic steps suggested (not confirmed performed)

1. Check **Machine → Pause** and resume if paused.
2. Try switching to another virtual terminal using `Ctrl+Alt+F2` through the Soft Keyboard.
3. Attempt **Machine → ACPI Shutdown**. Force power-off only if graceful shutdown fails; it can cause data loss or filesystem corruption.
4. Restart the Windows host and reopen VirtualBox.
5. Verify VM settings: Linux/Ubuntu 64-bit, 4096 MB RAM, two CPUs, VMSVGA graphics, 3D acceleration disabled, existing virtual disk attached and optical drive empty. These are baseline settings, not a proven keyboard fix.
6. Boot and retest the login prompt. If still blocked, collect screenshots of System, Display and Input settings and inspect VirtualBox logs.

**Root cause:** Not established. Both physical and soft keyboard input failed during the initial boot. I subsequently reported practicing through Practical 1.07, so the initial input problem no longer appears to prevent progress. The specific recovery action has not been documented; do not infer that a restart or any other diagnostic step fixed it.

### 3.2 Nano clipboard and SSH connectivity troubleshooting

**Problem encountered:** While creating and editing a text file with Nano in my VirtualBox Ubuntu Server VM, I wanted to paste copied text from Windows into the black terminal, where mouse-pointer-based interaction was unavailable or not working.

**Research query:** [How to paste copied text into Ubuntu VM when using Nano on a black terminal screen](https://www.google.com/search?q=How+to+paste+the+copied+text+in+the+VirtualMachine+Ubuntu+when+the+cursor+is+not+working+on+the+black+terminal+screen%2C+I+am+creating+and+writing+the+text+by+nano+file)

This section is based on my supplied Google search conversation (exported as `Pasted text.txt`), which includes my follow-up questions and two actual Windows PowerShell SSH errors. The earlier reference material is retained for technical context. I distinguish my reported observations from Google's proposed troubleshooting steps and correct misleading suggestions where necessary.

#### Actual troubleshooting timeline

| Order | My observation or action | Result / interpretation |
|---|---|---|
| 1 | Researched how to paste copied Windows text into Nano without a working mouse pointer | Keyboard shortcuts and VirtualBox Shared Clipboard were suggested |
| 2 | Tried Ctrl+V and Ctrl+Shift+V | Reported the message `Cutbuffer is empty` and that Ctrl+Shift+V was ineffective |
| 3 | Investigated SSH and ran/inspected `ip a`; reported seeing multiple inet addresses | Search response identified guest IPv4 `10.0.2.15` and username `radhesh_bhuva`; `127.0.0.1` is loopback |
| 4 | Tried direct SSH from Windows to the guest IP | Connection timed out |
| 5 | Tried the suggested localhost SSH port-forwarding endpoint | Connection refused |
| 6 | Researched checking the forwarding rule and starting OpenSSH | Corrective steps proposed; successful connection/paste not reported |

The search conversation does not establish whether Guest Additions were installed, the shared clipboard was enabled, the port-forwarding rule was saved, or the SSH service was started.

#### Why this happens

Ubuntu Server normally uses a text console (TTY) rather than a graphical desktop. A text console is primarily keyboard-driven and does not provide the same graphical clipboard and mouse selection features as a terminal emulator. VirtualBox Shared Clipboard requires Guest Additions and a supported guest clipboard environment; enabling it alone does not make the plain Linux TTY accept Windows clipboard text. A missing graphical mouse pointer in a text console does not necessarily mean the mouse or VM is broken.

Nano maintains its own internal cutbuffer, separate from the Windows clipboard.

| Shortcut | In Nano |
|---|---|
| Arrow keys | Move the editing cursor without a mouse |
| Ctrl+O, Enter | Write the current file to disk |
| Ctrl+X | Exit Nano |
| Ctrl+K | Cut a line or selected text to Nano's cutbuffer |
| Alt+6 | Copy a line or selection to the cutbuffer |
| Ctrl+U | Paste from Nano's cutbuffer, not from Windows |
| Ctrl+6 | Begin or end marking text |
| Ctrl+W | Search in the file |
| Ctrl+G | Open help |

Ctrl+V in Nano normally performs a page-down operation; it is not the Windows paste shortcut. My report of `Cutbuffer is empty` is retained as observed, but the precise key binding or Nano version responsible was not verified. Ctrl+Shift+V and Shift+Insert are often terminal-emulator shortcuts, but are not a guaranteed paste solution in the VirtualBox text console.

#### Shared clipboard settings researched (not verified applied)

The search suggested VirtualBox **Devices → Shared Clipboard → Bidirectional** and installing Guest Additions if required. In a graphical guest with supported clipboard integration, Host to Guest is enough for one-directional text transfer. For a plain Ubuntu Server TTY, Guest Additions and Bidirectional mode alone generally do not provide a graphical clipboard, so SSH is the more suitable route. VMware-specific instructions from the search are omitted because this lab uses VirtualBox.

#### Method A — Keyboard-only file editing (no host clipboard needed)

```bash
mkdir -p ~/devops-lab
nano ~/devops-lab/notes.txt
```

Type a short test line directly, save using Ctrl+O then Enter, and exit with Ctrl+X. Verify with:

```bash
cat ~/devops-lab/notes.txt
```

For copying text already in Nano, mark the desired text, copy with Alt+6, move the editing cursor and use Ctrl+U.

#### Method B — Recommended workflow: SSH from Windows Terminal

This workaround was researched and attempted from Windows; both recorded connection attempts below failed. It requires an accessible and running SSH server inside the VM. If the console is completely unresponsive and SSH was not installed earlier, first regain console access.

**Attempt 1 — actual PowerShell transcript supplied:**

```text
PS C:\Users\RADHESH> ssh radhesh_bhuva@10.0.2.15
ssh: connect to host 10.0.2.15 port 22: Connection timed out
```

The guest address is consistent with the default VirtualBox NAT network. Direct host-to-guest access normally needs forwarding (or another reachable network mode). This is a likely explanation for the timeout, not a confirmed root cause.

**Attempt 2 — actual PowerShell transcript supplied:**

```text
PS C:\Users\RADHESH> ssh -p 2222 radhesh_bhuva@127.0.0.1
ssh: connect to host 127.0.0.1 port 2222: Connection refused
```

The second attempt addressed the Windows localhost forwarding port, not the guest directly. Refusal indicates the endpoint was not accepting the connection; possible causes include an inactive/missing forwarding rule, wrong port, stopped VM or a guest SSH service that was not listening. No single cause has been confirmed.

**Proposed recovery steps (not confirmed executed):**

Inside Ubuntu:

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
systemctl status ssh --no-pager
ip a
ip -br addr
sudo ss -ltnp
```

If UFW is active, verify that SSH on the actual guest port is allowed before trying to connect. Do not enable or change the firewall unnecessarily.

With the VM shut down gracefully, open VirtualBox Settings > Network > Adapter 1. If using NAT, open Advanced > Port Forwarding (layout can vary by 7.x version). Add a rule:

| Field | Value |
|---|---|
| Name | SSH (or lab-ssh) |
| Protocol | TCP |
| Host IP | 127.0.0.1 |
| Host Port | 2222 |
| Guest IP | 10.0.2.15 (as suggested in the search), or blank for default NAT DHCP |
| Guest Port | 22 |

Start the VM. In Windows Terminal or PowerShell, test whether the forwarded port accepts connections before retrying SSH:

```powershell
Test-NetConnection -ComputerName 127.0.0.1 -Port 2222
ssh -p 2222 radhesh_bhuva@127.0.0.1
```

A successful TCP test would show `TcpTestSucceeded : True` (expected, not observed). If false, recheck VM state, NAT rule settings, guest IP and SSH service/listener. The guest IP field can be blank for ordinary NAT DHCP, but keep the **Host IP set to 127.0.0.1** rather than blank to restrict access to the local Windows host. Bridged networking was another suggestion in the search; it is unnecessary for this local workflow and may expose the VM on the LAN.

On first connection, verify the host key fingerprint using a trusted console (for example, `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`) before accepting it. Enter the Ubuntu password when prompted; it will not be echoed.

Once connected, open Nano:

```bash
nano ~/devops-lab/notes.txt
```

Copy plain text on Windows and paste using the Windows Terminal paste shortcut (Ctrl+Shift+V, Ctrl+V or Shift+Insert depending on configured bindings). Review pasted content before saving, especially multi-line scripts. Use Ctrl+O, Enter and Ctrl+X to save and exit. This works through the host terminal rather than relying on a graphical clipboard inside Ubuntu.

Binding the host port to 127.0.0.1 keeps the forwarded SSH endpoint local to the Windows host. Do not expose the port publicly for this lab.

#### Method C — Transfer a file instead of pasting text

Once SSH works, create a text file on Windows, then transfer it to Ubuntu. Run the following from the Windows directory containing the file:

```powershell
scp -P 2222 notes.txt radhesh_bhuva@127.0.0.1:~/
```

Inside Ubuntu, verify and edit the uploaded file:

```bash
ls -l ~/notes.txt
cat ~/notes.txt
nano ~/notes.txt
```

Use uppercase `-P` for the SCP port and lowercase `-p` for the SSH port. This approach is especially useful for configuration files and scripts. Windows-created scripts may have CRLF line endings; check with `file filename` and convert to LF if necessary before execution.

#### Diagnostic checklist

| Symptom | Next check |
|---|---|
| No keyboard input anywhere in the VM | Check VM pause state and the original console recovery steps |
| Typing works, but pasting into TTY does not | Use Nano internal shortcuts or SSH |
| SSH connection refused | Check SSH service, listening port and NAT forwarding |
| SSH connection times out | Check VM state, networking, forwarding and firewall |
| Permission denied | Verify the username and valid authentication method |
| Pasted script runs incorrectly | Review the saved text, permissions and line endings |

**Result:** The supplied log confirms that the two SSH connection attempts failed (timeout and refusal). The troubleshooting procedure is documented, but the SSH session and host-to-Nano paste are not yet confirmed successful. The original keyboard issue and the clipboard issue are separate incidents.

### 3.3 User account renaming — follow-up research

I asked how to change the username after creating `developer`. From a different administrative account, check that the target user exists and has no active session/processes, and choose an unused new username. Take a backup of important data. Example using the illustrative new name `devuser`:

```bash
id developer
getent passwd devuser
pgrep -a -u developer
sudo usermod -l devuser developer
sudo usermod -d /home/devuser -m devuser
# Optional: only if the matching private group exists and is safe to rename
sudo groupmod -n devuser developer
id devuser
getent passwd devuser
ls -ld /home/devuser
```

- `-l` changes the login name without moving its home directory.
- `-d` sets the new home path and `-m` moves home-directory contents.
- `groupmod -n` renames the matching group without changing its numeric GID.
- Check application configurations and scripts for old username or home-directory references afterward.
- Do not delete an existing user's home directory just to rename an account. The search also suggested deleting and recreating a brand-new test account; that would remove its home data and change ownership/identity, so it is not the recommended pathway.
- If the username was changed, use its new name in subsequent membership and permission commands.

**Result:** Renaming was researched, not confirmed performed. The name devuser is illustrative, not the user's actual selected replacement.

### 3.4 APT long-output incident and package troubleshooting

**Observed action:** I executed:

```bash
apt list --installed
```

**Observed issue:** The installed-package list appeared to keep printing and I asked how to exit and return to the shell prompt.

**Explanation:** A typical Ubuntu installation has hundreds of packages. The command may print a long list directly; it is not guaranteed to open a pager automatically. The exact terminal state was not recorded.

**Recovery suggestions from my search:**

- If output is still actively printing, Ctrl+C interrupts the foreground command.
- If working inside a pager such as less, press q to quit.
- If the shell prompt is already visible, the command has finished; no interruption is needed.

**Better output management for future practice:**

```bash
apt list --installed | less
# Inside less: Space advances, /nginx searches, q exits.
apt list --installed tree
apt list --installed htop
dpkg -l tree htop
apt list --installed | grep -i nginx
```

The narrower queries make package verification easier without reading the full list. This incident teaches output pagination, filtering, and interrupting foreground commands. The successful exit key was not reported.

#### Other APT troubleshooting (reference only)

- If package downloads fail, verify `ip a`, `ip route` and DNS resolution (for example, `getent hosts archive.ubuntu.com`).
- If another package manager holds an APT lock, wait for it to complete; do not delete lock files or kill package processes casually.
- If an interrupted installation reports an unconfigured package, inspect the error first, then use `sudo dpkg --configure -a` if appropriate.
- If APT reports broken dependencies, inspect the proposed changes from `sudo apt --fix-broken install` before confirming.
- Never disable package signature verification to bypass repository errors.

---

## Appendix — Progress, Learning and References

### Progress and evidence

| ID | Practical | Status |
|---|---|---|
| 1.01 | Ubuntu Server installation | Installed and booted |
| 1.02 | Keyboard/boot troubleshooting | Investigated; later progressed, exact fix unrecorded |
| 1.03 | System information | Practiced |
| 1.04 | Filesystem and Nano editing | Practiced |
| 1.05 | Users and groups | Practiced |
| 1.06 | Permissions and ownership | Practiced |
| 1.07 | Package management | Practiced |
| 1.08–1.20 | Processes, services, networking, firewall, storage, logs, backup, automation, security and advanced infrastructure | Planned; not claimed complete |

The practical status above is based on my reported progress. My supplied Google search conversation includes actual failed SSH command transcripts, the Nano paste symptom, and the long APT output incident. The remaining commands in Section 2 are reproducible references, not verified execution logs.

- [x] Manual installer reached
- [x] Guided storage summary observed
- [x] Featured Server Snaps screen reached
- [x] Optical drive confirmed empty
- [x] Ubuntu booted to login prompt
- [x] Initial Soft Keyboard failure reported
- [x] Reported practice through 1.07
- [x] Nano clipboard issue researched and reported shortcut failure documented
- [x] Direct guest SSH timeout and forwarded localhost SSH refusal documented
- [x] Linux user renaming and membership verification researched
- [x] APT long-output incident documented
- [ ] Record exact initial keyboard recovery action
- [ ] Verify NAT rule and SSH service, then confirm successful SSH and clipboard paste
- [ ] Verify final user/group configuration and whether rename was performed
- [ ] Record how the APT output was exited
- [ ] Add sanitized command-output screenshots or transcripts for 1.03–1.07
- [ ] Verify package versions and update status

For each future entry, record the exact command, actual output, interpretation, encountered issue, action and verification. Screenshots previously shared are not embedded in this file. Before committing to a public repository, review screenshots and logs for passwords, tokens, private keys, personal identifiers, IP addresses or other data not intended for publication.

### AWS and career relevance

| Linux lab skill | AWS / industry connection |
|---|---|
| Virtual machine setup | EC2 instance provisioning |
| System inventory | Baseline checks on cloud instances |
| Filesystem management | Application deployment and configuration |
| Users and groups | OS access control, distinct from IAM |
| Permissions | Least privilege and application security |
| APT | Infrastructure bootstrapping and patch management |
| SSH terminal workflow | Remote Linux server administration |
| Troubleshooting | Incident triage, evidence collection and recovery |

These are conceptual connections, not claims that AWS infrastructure was provisioned in this practical. The local lab builds a foundation for DevOps, SRE and cloud architecture work, including my DeployFixLab project.

### Result and next steps

I installed Ubuntu Server in VirtualBox, investigated initial console input issues, and practiced Linux administration topics through Practical 1.07. The Nano clipboard problem prompted research into terminal behavior, clipboard boundaries and remote server administration. I also documented two separate failed SSH attempts, investigated user renaming and group management, and encountered long package-list output. Successful SSH connectivity, clipboard paste, final user details and the APT recovery action remain to be verified.

Next: Practical 1.08 — Process Management. Retain actual outputs for future exercises and verify the clipboard workaround before marking it resolved.
