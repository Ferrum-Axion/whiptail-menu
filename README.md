# Task: Guided System Configuration Tool with `whiptail`

## Role
Junior DevOps Engineer

## Objective
Build an interactive, menu-driven Bash script that walks an operator through the
initial configuration of a Linux server. The entire user experience must be
delivered through `whiptail` dialogs (no raw `read` prompts in the main flow).

## Scope
The tool must guide the user through the following configuration steps:

1. **Set Hostname**
   - Prompt the user for a new hostname using a `whiptail --inputbox`.
   - Validate the input (RFC 1123: letters, digits, hyphens; no leading/trailing hyphen).
   - Apply with `hostnamectl set-hostname` and update `/etc/hosts` accordingly.

2. **Configure IP Address**
   - Offer a `whiptail --menu` choice between **DHCP** and **Static**.
   - For static: collect IP, netmask/CIDR, and gateway via `--inputbox` dialogs.
   - Validate each value (IPv4 octet ranges, valid CIDR `/0`–`/32`).
   - Persist the configuration using the distro's network manager
     (e.g. `nmcli`, `netplan`, or `/etc/network/interfaces` — pick one and document it).

3. **Configure DNS**
   - Use `whiptail --inputbox` to gather one or more DNS servers
     (comma- or space-separated).
   - Validate each entry as a valid IPv4 address.
   - Write them to `/etc/resolv.conf` or via the network manager equivalent.

4. **Install Web Server**
   - Present a `whiptail --radiolist` to pick **nginx** or **apache2**.
   - Install via the distro's package manager (`apt`, `dnf`, etc.).
   - Enable and start the service via `systemctl`.
   - Show progress with `whiptail --gauge` if feasible.

5. **Configure Self-Signed TLS Certificate**
   - Collect certificate metadata (CN, O, OU, C, validity days) via `whiptail` dialogs.
   - Generate a 2048-bit (or stronger) self-signed cert using `openssl req`.
   - Store key/cert under the standard path for the chosen web server
     (e.g. `/etc/ssl/private/`, `/etc/ssl/certs/`).
   - Update the web server's default site to listen on **443** with the new cert
     and reload the service.

6. **Summary & Confirmation**
   - On exit, display a `whiptail --msgbox` summarizing every change applied,
     including file paths touched and services restarted.

## Functional Requirements
- Single entry point: `./configure.sh` (or similar) with a top-level
  `whiptail --menu` listing each step.
- Each step must be **independently runnable** from the main menu.
- Script must run with `set -euo pipefail` and trap errors gracefully —
  surface failures to the user via `whiptail --msgbox`, never via raw stderr.
- All destructive actions (hostname change, network reconfigure, package
  install, cert overwrite) require a `whiptail --yesno` confirmation.
- Must be re-entrant: running the script twice on the same host must not
  break previous configuration.

## Non-Functional Requirements
- Must run as **root** — check `EUID` at startup and exit with a `whiptail`
  error if not.
- Must pass `shellcheck` with no warnings.
- Code style: follow the project conventions in `03_scripting_intro/0_style.sh`.
- All user-facing dialog text must fit within 24 rows × 78 columns.

## Deliverables
- `configure.sh` — main script.
- `lib/` directory with one helper file per step (e.g. `lib/hostname.sh`,
  `lib/network.sh`, `lib/dns.sh`, `lib/webserver.sh`, `lib/tls.sh`).
- `README.md` — usage instructions, supported distros, screenshots
  (or ASCII captures) of each `whiptail` dialog.

## Acceptance Criteria
- [ ] Running `./configure.sh` opens a top-level menu with all 5 steps + Exit.
- [ ] Each step can be completed end-to-end without leaving the dialog UI.
- [ ] Invalid input is rejected with a clear `whiptail --msgbox` and the user
      is returned to the relevant prompt.
- [ ] After a full run on a fresh VM, the host has the new hostname, the
      configured IP/DNS, the chosen web server running on 443 with the
      self-signed cert, and `curl -k https://<host>` returns the default page.
- [ ] `shellcheck configure.sh lib/*.sh` exits 0.

## Hints
- `whiptail --inputbox "Prompt" 8 60 "default" 3>&1 1>&2 2>&3` captures the
  entered value into a variable.
- Use `whiptail --backtitle "Server Setup"` for a consistent title bar.
- For the gauge, pipe integer percentages on stdout to
  `whiptail --gauge "Installing..." 6 60 0`.

## Out of Scope
- Firewall (ufw/firewalld) configuration.
- Multi-NIC bonding or VLAN setup.
- Let's Encrypt / ACME — this task is **self-signed only**.
