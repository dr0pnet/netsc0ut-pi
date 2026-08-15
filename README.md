# NetSc0ut Pi

NetSc0ut Pi is an **open-source Raspberry Pi network and RF monitoring dashboard** that combines Wi-Fi, LAN, Bluetooth, system, VPN, and optional radio tools into a single browser-based interface.

It can be used from a normal web browser or configured to launch automatically in Chromium kiosk mode for a dedicated touchscreen appliance.

> **Authorized use only:** Some included tools support monitor-mode capture, WPA handshake collection, and deauthentication testing. Use these functions only on networks and equipment you own or have explicit permission to test.

---

## What NetSc0ut Does

NetSc0ut provides one interface for common network and RF tasks that would otherwise require several separate command-line tools.

The dashboard runs locally with Flask and is available at:

```text
http://<raspberry-pi-ip>:5055
```

On the Raspberry Pi itself:

```text
http://127.0.0.1:5055
```

### Main Features

- **Dashboard** — system, network, scan, and device overview.
- **Wi-Fi Scanner** — nearby SSIDs, signal strength, channels, frequencies, and security information.
- **Channel Analyzer** — visual Wi-Fi channel activity and congestion overview.
- **RF Radar** — radar-style visualization of nearby Wi-Fi signals based on RSSI.
- **LAN Discovery** — finds devices on the local network and reports IP, MAC, and available vendor information.
- **Device Radar** — visual representation of discovered LAN devices.
- **Bluetooth / BLE Scanner** — discovers nearby Bluetooth and BLE devices.
- **Bluetooth Radar** — signal-oriented view of detected Bluetooth devices.
- **Adapter Management** — detects Wi-Fi adapters and can switch supported interfaces between managed and monitor mode.
- **VPN Controls** — status/connect/disconnect/restart controls for a WireGuard `wg0` interface.
- **System Monitor** — Raspberry Pi system information, network status, storage, and SDR detection.
- **Speed Test** — basic internet speed testing using `speedtest-cli`.
- **Terminal** — embedded local terminal support through `ttyd`.
- **Tool Console** — launches supported tools and streams their output into the NetSc0ut interface.

> RF radar views estimate relative proximity from signal strength. They are not precise physical-location systems.

---

## Included Tools

NetSc0ut loads optional tools from the `bin/` directory using simple `tool.json` manifests.

### BlueHound
Scans for nearby Bluetooth and BLE devices and repeated beacon activity.

### ESP Watch
Passive detector for nearby ESP32/Espressif-related Wi-Fi and BLE activity, including beacon/probe traffic and other recognizable activity patterns.

### Wireless Sniffer
Runs monitor-mode wireless capture and streams results to the NetSc0ut console.

### Handshake Capture
Captures WPA handshake activity using a compatible monitor-mode Wi-Fi adapter for authorized wireless testing.

### Cellular / SDR Tools
Provides basic cellular and RF signal awareness when a compatible RTL-SDR receiver is attached.

### Deauthentication Tool
Provides deauthentication testing for controlled lab environments and networks where testing is explicitly authorized.

Not every tool requires or supports the same hardware. NetSc0ut checks certain interface, monitor-mode, Bluetooth, and SDR requirements before launching tools.

---

# Hardware Requirements

## Recommended

- Raspberry Pi 5
- Raspberry Pi OS 64-bit
- microSD card or SSD
- Reliable USB-C power supply
- Ethernet or Wi-Fi network connection

A Raspberry Pi 4 may run much of the project, but the Pi 5 is the recommended platform.

## Optional Touchscreen

A display is not required because the dashboard can be opened remotely from another computer or phone.

For a dedicated NetSc0ut appliance, a Raspberry Pi-compatible touchscreen can be used with Chromium kiosk mode.

## Wi-Fi Adapter

The normal Raspberry Pi network connection can remain on:

```text
wlan0
```

Several advanced wireless tools are currently configured to use:

```text
wlan1
```

For these features, use a Linux-compatible USB Wi-Fi adapter that supports **monitor mode**. Packet injection support is also required for tools that transmit test frames.

## Bluetooth

The Raspberry Pi's built-in Bluetooth can normally be used. The current ESP Watch configuration expects:

```text
hci0
```

## RTL-SDR

A compatible RTL-SDR USB receiver is optional and is only required for SDR/cellular-related functions.

---

# Software Requirements

Core software includes:

- Raspberry Pi OS or another compatible Debian-based Linux distribution
- Python 3
- Python `venv` and `pip`
- NetworkManager / `nmcli`
- `iw`
- `iproute2`
- `nmap`
- BlueZ / `bluetoothctl`

Optional features use:

- `speedtest-cli`
- WireGuard / `wg-quick`
- `rtl-sdr`
- `ttyd`
- Chromium

Python dependencies are listed in:

```text
requirements.txt
```

---

# Installation

## 1. Update Raspberry Pi OS

```bash
sudo apt update
sudo apt upgrade -y
```

## 2. Install Core Packages

```bash
sudo apt install -y \
  python3 python3-venv python3-pip \
  network-manager iw iproute2 nmap bluez \
  speedtest-cli wireguard-tools rtl-sdr curl
```

For kiosk and embedded terminal support:

```bash
sudo apt install -y chromium ttyd
```

Package names may vary slightly between Raspberry Pi OS releases.

## 3. Install NetSc0ut

The current tool configuration expects NetSc0ut at:

```text
/home/pi/netscout-pi
```

Clone the repository:

```bash
cd /home/pi
git clone https://github.com/dr0pnet/netscout-pi.git
cd netscout-pi
```

If using a downloaded ZIP, extract the project so the final directory is:

```text
/home/pi/netscout-pi
```

## 4. Create the Python Environment

```bash
cd /home/pi/netscout-pi
python3 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Note about `stcgal`

The current `requirements.txt` contains a local `stcgal` package reference. If that local path does not exist on your installation, it may need to be installed separately or removed from the requirements file if the related functionality is not being used.

## 5. Test NetSc0ut

```bash
cd /home/pi/netscout-pi
source venv/bin/activate
python3 app.py
```

Open:

```text
http://127.0.0.1:5055
```

Or from another device on the same network:

```text
http://<raspberry-pi-ip>:5055
```

---

# Running as a Service

A systemd service is included in:

```text
systemd/netscout.service
```

**Check the paths before installing it.** The service currently references `/opt/netscout-pi`, while several tool manifests reference `/home/pi/netscout-pi`.

For the recommended `/home/pi/netscout-pi` installation, use:

```ini
WorkingDirectory=/home/pi/netscout-pi
ExecStart=/home/pi/netscout-pi/venv/bin/python3 /home/pi/netscout-pi/app.py
```

Then install and enable the service:

```bash
sudo cp systemd/netscout.service /etc/systemd/system/netscout.service
sudo systemctl daemon-reload
sudo systemctl enable netscout
sudo systemctl start netscout
```

Check status:

```bash
sudo systemctl status netscout
```

Restart:

```bash
sudo systemctl restart netscout
```

---

# Kiosk Mode

The project includes a kiosk startup script that waits for NetSc0ut to become available and then opens Chromium to:

```text
http://127.0.0.1:5055
```

This is useful for a dedicated touchscreen build.

Desktop startup configuration differs between Raspberry Pi OS versions, so the included script may need to be connected to the current desktop session or a dedicated startup service.

---

# Wi-Fi Adapter Setup

Check available wireless interfaces with:

```bash
iw dev
```

A typical NetSc0ut configuration is:

```text
wlan0 = normal network connection
wlan1 = USB Wi-Fi adapter used for monitor-mode tools
```

If your adapter receives a different interface name, update the applicable tool configuration files under `bin/`.

---

# WireGuard VPN

VPN controls expect a WireGuard interface named:

```text
wg0
```

A standard configuration can be stored at:

```text
/etc/wireguard/wg0.conf
```

NetSc0ut uses the normal `wg` and `wg-quick` utilities to display status and control the tunnel.

WireGuard is optional.

---

# Terminal

The Terminal page currently expects a local `ttyd` instance on port:

```text
7681
```

Example:

```bash
ttyd -p 7681 bash
```

For a permanent appliance, `ttyd` should be run as a controlled service and should not be exposed to untrusted networks without authentication or other access restrictions.

---

# Permissions

Some functions require elevated privileges, including:

- changing Wi-Fi adapter mode
- monitor-mode tools
- WireGuard control
- stopping privileged tool processes
- restarting NetSc0ut
- rebooting or shutting down the Raspberry Pi

A dedicated installation can use a limited `/etc/sudoers.d/` configuration for the specific commands NetSc0ut needs.

Avoid granting unrestricted passwordless sudo when a narrower rule will work.

---

# Project Structure

```text
netscout-pi/
├── app.py              # Flask backend/API
├── requirements.txt    # Python dependencies
├── scanner/            # Wi-Fi, LAN, Bluetooth and system scanners
├── web/                # Dashboard interface
├── bin/                # Optional tools and tool manifests
├── systemd/            # Service file
├── logs/               # Runtime logs/database
└── docs/               # Project reference information
```

Each compatible tool can provide a `tool.json` manifest describing its name, command, category, required interface, and monitor-mode requirements. This makes it easier to add additional tools without placing all tool configuration directly in the main application.

---

# Basic Troubleshooting

### NetSc0ut does not load

```bash
sudo systemctl status netscout
```

Or run it manually:

```bash
cd /home/pi/netscout-pi
source venv/bin/activate
python3 app.py
```

### Wi-Fi scan is not working

```bash
nmcli dev status
iw dev
```

Make sure NetworkManager is running and the expected Wi-Fi adapter exists.

### Bluetooth is not working

```bash
bluetoothctl show
```

### RTL-SDR is not detected

```bash
rtl_test -t
```

### WireGuard controls are not working

```bash
sudo wg show
sudo wg-quick up wg0
```

### A tool will not start

Verify that its required Wi-Fi interface, monitor mode, Bluetooth adapter, SDR hardware, permissions, and supporting binaries are available.

---

# Security

The Flask application currently listens on:

```text
0.0.0.0:5055
```

That makes the dashboard reachable from other systems on the same accessible network unless a firewall or other network controls prevent it.

Because NetSc0ut can expose privileged functions such as terminal access, VPN control, RF tools, reboot, and shutdown, it should **not be exposed directly to an untrusted network** without additional authentication and access controls.

A private management network or VPN is recommended for remote access.

---

# Open Source

NetSc0ut Pi is an **open-source project**, not a commercial product. It is intended for learning, experimentation, network administration, RF exploration, and authorized security testing.

The supplied project archive does not currently contain a `LICENSE` file. Adding an appropriate open-source license is recommended before formal redistribution so that the permissions for use, modification, and distribution are clearly defined.

Contributions, hardware support, bug fixes, new tool modules, and UI improvements are welcome.

---

## Disclaimer

NetSc0ut is provided without warranty. Hardware and feature compatibility can vary depending on Raspberry Pi model, operating-system version, Linux drivers, Wi-Fi chipset, Bluetooth adapter, and SDR hardware.

Users are responsible for following applicable laws, radio regulations, network policies, and authorization requirements. Active wireless testing must only be performed against systems for which explicit permission has been granted.
