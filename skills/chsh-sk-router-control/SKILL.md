---
name: chsh-sk-router-control
description: Use when writing Wi-Fi reconnection tests, simulating network failures, auditing AP-generated traffic (ARP, multicast) that wakes nRF7x stations, or controlling lab routers (ASUS RT-BE92U, Zyxel EX5700, GL.iNet GL-BE10000) over SSH.
---

# Router Control

## Available Routers

| Key | Model | System | IP | Used SSID |
|-----|-------|--------|----|-----------|
| `asus-rt-be92u` | RT-BE92U | Asuswrt-Merlin | 192.168.92.1 | BE92U_5G |
| `zyxel-ex5700` | Zyxel EX5700 (Telenor) | OpenWrt 25.12.4 | 192.168.75.1 | EX75_5G |
| `gl-be10000` | GL.iNet GL-BE10000 | GL.iNet 4.8.8 (OpenWrt 21.02, MediaTek MT7990) | 192.168.100.1 | GL-5G (`rai0`, ch 40, DTIM 10) |

## Connection

Load connection details from `config.json` in this skill's directory.
**First use**: copy `config.json.template` to `config.json` and fill in your router credentials.

```python
import json
import paramiko
from pathlib import Path


def load_router_info(router="asus-rt-be92u"):
    path = Path.home() / ".claude" / "skills" / "chsh-sk-router-control" / "config.json"
    routers = json.loads(path.read_text())
    return routers[router]

def router_ssh(router="asus-rt-be92u"):
    info = load_router_info(router)
    ssh = paramiko.SSHClient()
    ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
    ssh.connect(info["host"], username=info["username"], password=info["password"], timeout=10,
                look_for_keys=False, allow_agent=False)
    return ssh

def run(ssh, cmd):
    _, stdout, stderr = ssh.exec_command(cmd)
    return stdout.read().decode().strip() or stderr.read().decode().strip()
```

---

## Interface Map — ASUS RT-BE92U

| Interface | SSID | Band | Notes |
|-----------|------|------|-------|
| `wl0` | *(encrypted backhaul)* | 2.4 GHz | Do not touch |
| `wl0.1` | `BE92U_2.4G` | 2.4 GHz | User-facing 2.4G |
| `wl0.2` | `BE92U_IoT` | 2.4 GHz | IoT SSID (currently disabled) |
| `wl1` | *(encrypted backhaul)* | 5 GHz | Do not touch |
| `wl1.1` | `BE92U_5G` | 5 GHz | User-facing 5G ← **primary test target** |
| `wl1.2` | `BE92U_IoT` | 5 GHz | IoT SSID (currently disabled) |
| `wl2` | *(encrypted backhaul)* | 6 GHz | Do not touch |
| `wl2.1` | `BE92U_6G` | 6 GHz | User-facing 6G |

---

## Enable / Disable a Specific SSID

### Instant (no wireless restart, ~0s) — preferred for tests

```bash
# Disable BE92U_5G
wl -i wl1.1 bss down

# Enable BE92U_5G
wl -i wl1.1 bss up

# Check state  →  prints "up" or "down"
wl -i wl1.1 bss
```

This takes effect immediately. Other SSIDs are unaffected.

### Python helper

```python
import time

def ssid_down(ssh, iface="wl1.1"):
    run(ssh, f"wl -i {iface} bss down")

def ssid_up(ssh, iface="wl1.1"):
    run(ssh, f"wl -i {iface} bss up")

def ssid_state(ssh, iface="wl1.1"):
    return run(ssh, f"wl -i {iface} bss")   # "up" or "down"

# Usage — simulate 5s AP outage
ssh = router_ssh()
ssid_down(ssh)
time.sleep(5)
ssid_up(ssh)
assert ssid_state(ssh) == "up"
ssh.close()
```

### Persistent (survives reboot, ~10s wireless restart)

Use only when you want the change to survive a router power cycle:

```bash
# Persist disabled
nvram set wl1.1_bss_enabled=0
nvram commit
service restart_wireless   # ~10s, all clients reconnect

# Persist enabled
nvram set wl1.1_bss_enabled=1
nvram commit
service restart_wireless
```

---

## Enable / Disable Entire Radio Band

Kills all SSIDs on that band (backhaul + user SSIDs). Useful for severe failure simulation.

```bash
# Disable 5GHz radio
wl -i wl1 radio off

# Enable 5GHz radio
wl -i wl1 radio on

# Check  →  0x0000 = ON, 0x0001 = OFF
wl -i wl1 radio
```

---

## Simulate AP Reboot

```python
def restart_wireless(ssh):
    """Full wireless restart — all clients disconnect and reconnect (~10s)."""
    run(ssh, "service restart_wireless")
```

---

## Block / Unblock a Specific Client

```bash
# Block by MAC address
iptables -A FORWARD -m mac --mac-source AA:BB:CC:DD:EE:FF -j DROP

# Unblock
iptables -D FORWARD -m mac --mac-source AA:BB:CC:DD:EE:FF -j DROP
```

---

## Verify SSID State

```python
def check_all_ssids(ssh):
    for iface in ["wl0.1", "wl1.1", "wl2.1"]:
        ssid  = run(ssh, f"nvram get {iface}_ssid")
        state = run(ssh, f"wl -i {iface} bss")
        print(f"{iface}: {ssid!r:20} → {state}")
```

---

## Quick Test Patterns

### Reconnection test loop

```python
import time

def reconnect_stress(ssh, cycles=5, down_secs=5):
    for i in range(cycles):
        print(f"Cycle {i+1}: bringing BE92U_5G down")
        ssid_down(ssh)
        time.sleep(down_secs)
        ssid_up(ssh)
        time.sleep(3)  # allow reconnect
        assert ssid_state(ssh) == "up", "SSID failed to come back"
        print(f"Cycle {i+1}: OK")
```

### Teardown guard (always restore on test exit)

```python
import contextlib

@contextlib.contextmanager
def ssid_down_ctx(iface="wl1.1"):
    ssh = router_ssh()
    try:
        ssid_down(ssh, iface)
        yield ssh
    finally:
        ssid_up(ssh, iface)
        ssh.close()

# Usage
with ssid_down_ctx() as ssh:
    # device under test should detect disconnect here
    time.sleep(10)
# BE92U_5G is guaranteed back up here
```

---

## Notes

- `wl -i <iface> bss down/up` is instantaneous and safe — no nvram write, no service restart.
- `nvram commit` writes to flash — avoid running it frequently (flash wear).
- The router SSH session persists; reuse one `paramiko.SSHClient` per test session.
- `service restart_wireless` disconnects **all** wireless clients including the development Mac if it's on Wi-Fi.

---

## Power-Save Audit (RT-BE92U)

Use when an nRF7x station draws more current on this AP than on another AP at the same DTIM.
The usual cause is AP-generated broadcast/multicast traffic: every buffered group frame keeps the
station awake after the DTIM beacon (see WZN-10643, comment 2387999). All commands are read-only.

```bash
wl -i wl1.1 bi; wl -i wl1.1 dtim                   # beacon interval / DTIM actually in use
wl -i wl1.1 assoclist                              # nRF OUI is F4:CE:36
wl -i wl1.1 sta_info <MAC>                         # "tx mcast/bcast pkts" vs "tx ucast pkts"
nvram get lan_stp; brctl showstp br0 | head -8     # STP on => BPDU every hello time (2 s)
ps w | grep -E 'lldpd|infosvr|avahi|wsdd2|nmbd|cfg_server|amas_'
nvram show | grep -E '^wl1(\.1)?_(wmf|igs|mcast_regen|txbf|itxbf|mumimo|sta_retry_time)'
wl -i wl1 txbf; wl -i wl1 scb_activity_time         # beamforming, idle-station probe timer
```

Sample `tx mcast/bcast pkts` for each station twice, 120 s apart, and convert to per-minute.
Baseline 2026-10-29 (default settings): about 43 group frames/min to each idle station, with STP
on (2 s hello), lldpd/infosvr/wsdd2/avahi/nmbd running, WMF + IGS + unicast IGMP query on,
txbf/itxbf/MU-MIMO on, and `scb_activity_time=5`. The router has no `tcpdump`, so use the sniffer
to identify frame types.

## GL-BE10000 (GL.iNet, OpenWrt)

SSH as `root`. The SSIDs are `ra0` (`GL`, 2.4 GHz), `rai0` (`GL-5G`, 5 GHz ← test target) and
`rax0` (`GL-6G`), all bridged on `br-lan` (router MAC on the LAN side: `94:83:c4:e2:aa:9b`;
`rai0` BSSID: `94:83:c4:e2:aa:9d`). `tcpdump` is installed. Wi-Fi settings live in UCI:
`uci show wireless | grep -E 'ssid|dtim|channel'`.

### Stop the periodic ARP polling of clients (fixed 2026-12-02)

Symptom: the sniffer shows the router sending unicast `who-has <DK IP> tell 192.168.100.1` every
**10.24 s** to every station, which wakes a power-saving nRF7x every ~10 DTIMs.
Source: GL.iNet kernel module `gl_sdk4_tertf` (client tracking for the web UI's Clients page). It
calls `arp_send()` every TTL/3 for each client in `/proc/oui-tertf/term`. `/etc/init.d/gl-tertf`
(boot link `S60gl-tertf`) registers `br-lan` and `br-guest` with it, and default TTL is 30.

```bash
tcpdump -i br-lan -nn -e arp and src host 192.168.100.1   # confirm: ~10.24 s cadence
cat /proc/oui-tertf/subnet /proc/oui-tertf/config         # registered bridges and TTL

# Disable (persists across reboot, verified after a power cycle)
/etc/init.d/gl-tertf disable
echo "d br-lan"   > /proc/oui-tertf/subnet   # apply now without reboot
echo "d br-guest" > /proc/oui-tertf/subnet

# Milder alternative: keep tertf, probe every ~TTL/3 s
uci set gl-tertf.@tertf[0].ttl=3600 && uci commit gl-tertf && /etc/init.d/gl-tertf restart

# Revert to factory behaviour
/etc/init.d/gl-tertf enable && /etc/init.d/gl-tertf start
```

Alternative persistent fix that keeps tertf running for other bridges:
`uci del_list gl-tertf.@tertf[0].local_network='br-lan' && uci commit gl-tertf`.
Investigation history (sniffer method, decryption, clean baseline): wiki page
`concepts/wifi-power-save-listen-interval.md`, section "AP-generated wake traffic at DTIM10".

Side effect of disabling: the GL web UI's Clients list and traffic stats stop updating. WiFi, DHCP
and routing are unaffected. GUI: GL panel → System → Advanced Settings → **Go to LuCI** →
System → Startup → `gl-tertf` → Disabled (then reboot; `/cgi-bin/luci` opened directly returns 403).
LuCI has no page for the TTL or subnets.

Things ruled out (don't re-investigate): `gl_clients_update` (killing it did not stop the ARP),
kernel neighbour refresh (stock `base_reachable_time_ms=30000`, and probes continued with a
`nud permanent` entry), userspace raw sockets (only `hostapd` EAPOL), the `mptun` cron
`get_arp_scan_ret` (runs only when `mptun.global.enable=1`, which is 0).

### Find any other AP-originated traffic source

```bash
cat /proc/net/packet                                   # raw sockets; map inode → PID via /proc/*/fd
for m in $(find /lib/modules -name '*.ko'); do         # kernel modules that can send ARP
  strings $m | grep -qE '^(arp_send|arp_create)$' && echo $m; done
logread | grep -E 'garp|trigger_garp'                  # MTK driver sends a GARP on station connect
```

## Gotchas
- GL-BE10000: BusyBox `timeout N tcpdump …` does not kill `tcpdump`, so a scripted SSH session
  hangs and leaves `tcpdump` running. Use `tcpdump … & P=$!; sleep N; kill $P`, or `tcpdump -c N`.
- GL-BE10000: an `expect` script sent the correct password and was rejected twice, but paramiko and
  `SSH_ASKPASS` with the same password worked. Before concluding the password is wrong, retry with
  paramiko. Don't run a recursive `grep -r /lib …` over SSH there either: it takes minutes.
- RT-BE92U: SSH login is `nRF7x`, not `root` or `admin` (Asuswrt uses the web-admin account name); dropbear
  accepts only `password`/`publickey` auth. Don't retry wrong credentials: Asuswrt has SSH
  brute-force protection.
- Per-station `tx mcast/bcast pkts` in `sta_info` is the most direct measure of group traffic;
  `wl counters` `txdatabcast`/`txdatamcast` stayed at 0 on `wl1.1` and are not useful.

## Self-Update Policy

At the **end of each conversation**, review what was discovered and check
whether any facts in this skill are new, corrected, or outdated (e.g. router
firmware updates, new SSH commands, SSID name changes, network topology changes).

If updates are warranted:
1. Collect all proposed changes with a brief rationale for each.
2. Present a summary to the user and ask for approval using `AskQuestion`.
3. Apply approved updates to this file immediately.

Do **not** modify this skill mid-conversation unless the user explicitly asks.
