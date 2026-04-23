# Wazuh Agent Setup & Troubleshooting Documentation
**Author:** j Atreyu Kemp  
**Date:** April 23, 2026  
**Environment:** Proxmox LXC (Wazuh Manager) + Windows Endpoint (Wazuh Agent)  
**Status:** ✅ Resolved

---

## Table of Contents
1. [What is Wazuh?](#what-is-wazuh)
2. [Architecture Overview](#architecture-overview)
3. [My Lab Environment](#my-lab-environment)
4. [The Problem](#the-problem)
5. [Root Cause](#root-cause)
6. [Why This Happened](#why-this-happened)
7. [Step-by-Step Resolution](#step-by-step-resolution)
8. [Key Concepts Learned](#key-concepts-learned)
9. [Security Notes](#security-notes)

---

## What is Wazuh?

Wazuh is a free, open-source **Security Information and Event Management (SIEM)** and **Extended Detection and Response (XDR)** platform. It is used to monitor endpoints, detect threats, and respond to security incidents in real time.

Wazuh has two main components:

| Component | Role | Where It Lives |
|----------|------|----------------|
| **Wazuh Manager** | The server/brain — collects, analyzes, and stores security data | Hosted on a server (in this case, a Proxmox LXC container) |
| **Wazuh Agent** | Installed on endpoints — collects logs and events and sends them to the manager | Installed on every machine you want to monitor |

Think of it like this:
- The **Manager** is the security camera recorder sitting in a secure room.
- The **Agent** is the camera installed in each room — it records and sends footage back to the recorder.

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────────┐
│                        PROXMOX HYPERVISOR                        │
│                                                                  │
│   ┌────────────────────────────────────┐                         │
│   │    LXC Container (Wazuh Manager)   │                         │
│   │    IP: 192.168.0.79                │                         │
│   │    - Wazuh Server                  │                         │
│   │    - Wazuh Indexer                 │                         │
│   │    - Wazuh Dashboard               │                         │
│   └────────────────┬───────────────────┘                         │
└────────────────────│─────────────────────────────────────────────┘
                     │ Port 1514 (agent data)
                     │ Port 1515 (agent enrollment)
                     │
         ┌───────────▼────────────────────┐
         │       Windows Machine           │
         │   NIC 1: 192.168.0.x (LAN)     │ ◄── Wazuh agent traffic goes here
         │   NIC 2: 10.20.30.x (Isolated) │ ◄── Ethical hacking lab traffic
         │   Wazuh Agent installed here   │
         └────────────────────────────────┘
```

### Important Ports
| Port | Protocol | Purpose |
|------|----------|---------|
| 1514 | TCP/UDP | Agent to Manager — ongoing data communication |
| 1515 | TCP | Agent enrollment — one-time registration |
| 443 | TCP | Wazuh Dashboard (web UI) |

---

## My Lab Environment

| Component | Details |
|-----------|---------|
| Hypervisor | Proxmox VE (3-node cluster) |
| Wazuh Manager | Installed via Proxmox Helper Script inside an LXC container |
| Manager IP | `192.168.0.79` |
| Windows Box | Dual-NIC machine — `192.168.0.x` (LAN) and `10.20.30.x` (isolated lab) |
| Purpose | Monitor a Windows ethical hacking lab machine while keeping lab traffic isolated |

### Why a Dual-NIC Setup?

The Windows machine is used for **ethical hacking practice**. The goal was to:
- Keep all hacking/lab traffic on the **isolated 10.20.30.x network** so it doesn't interfere with other home lab devices
- Route **only Wazuh monitoring data** through the **192.168.0.x network** back to the manager
- This way, anything tested on the isolated network stays contained — but security telemetry still reaches the Wazuh server

This is a solid and intentional architecture. The problem was not the design — it was a misconfiguration during agent setup.

---

## The Problem

After installing the Wazuh agent on the Windows machine using the Wazuh dashboard deploy wizard, the Wazuh dashboard continued to show:

```
This instance has no agents registered.
Please deploy agents to begin monitoring your endpoints.
```

Even after:
- Running the install command from the dashboard wizard
- Starting the Wazuh service (`NET START WazuhSvc`)
- Confirming the service was running

The dashboard still showed no agents.

---

## Root Cause

When checking the Wazuh agent logs on Windows (`ossec.log`), the following error repeated constantly:

```
ERROR: (1208): Unable to connect to enrollment service at '[10.20.30.10]:1515'
INFO: Requesting a key from server: 10.20.30.10
```

### What This Means

The agent was trying to **enroll and send data to `10.20.30.10`** — the isolated internal network — instead of `192.168.0.79` — where the Wazuh manager actually lives.

The agent was installed using the **wrong manager IP** during the deploy wizard setup. Because the Windows machine has two network interfaces, it was configured to talk to the wrong one.

**Installing the agent ≠ Registering the agent.**

These are two separate steps:
1. **Install** — drops the agent software onto the machine
2. **Enroll/Register** — the agent introduces itself to the manager and gets a unique key so the manager trusts it

The agent was installed successfully but enrollment kept failing because it was pointing at the wrong IP.

---

## Why This Happened

During the Wazuh dashboard **deploy wizard**, it asks:

```
Wazuh server address: [          ]
```

The `10.20.30.x` IP was entered here instead of `192.168.0.79`. This got written into the agent config file:

```
C:\Program Files (x86)\ossec-agent\ossec.conf
```

Inside that file, the `<client>` block controls where the agent sends data:

```xml
<client>
  <server>
    <address>10.20.30.10</address>  ← WRONG — this is the isolated network
    <port>1514</port>
    <protocol>tcp</protocol>
  </server>
</client>
```

Since `10.20.30.10` has no Wazuh manager running on it, every enrollment attempt failed silently — and the dashboard stayed empty.

---

## Step-by-Step Resolution

### Step 1 — Confirm the Agent Log Error

Open PowerShell as Administrator and run:

```powershell
type "C:\Program Files (x86)\ossec-agent\ossec.log"
```

Look for lines like:
```
ERROR: Unable to connect to enrollment service at '[10.20.30.10]:1515'
```

This confirms the agent is pointing at the wrong IP.

---

### Step 2 — Open and Edit the Agent Config File

Open PowerShell **as Administrator** and run:

```powershell
notepad "C:\Program Files (x86)\ossec-agent\ossec.conf"
```

Find the `<client>` block and change the address to your **Wazuh manager IP**:

```xml
<client>
  <server>
    <address>192.168.0.79</address>  ← Your Wazuh Manager IP
    <port>1514</port>
    <protocol>tcp</protocol>
  </server>
</client>
```

Save the file and close Notepad.

---

### Step 3 — Stop the Wazuh Service

```powershell
NET STOP WazuhSvc
```

---

### Step 4 — Re-enroll the Agent

This registers the agent with the manager and generates a trust key:

```powershell
cd "C:\Program Files (x86)\ossec-agent"
.\agent-auth.exe -m 192.168.0.79
```

Expected output:
```
INFO: Using agent name as: DESKTOP-XXXXXXX
INFO: Waiting for server reply
INFO: Valid key received
```

If you see `Valid key received` — the agent is now registered. If you get a connection error, check Step 6.

---

### Step 5 — Start the Wazuh Service

```powershell
NET START WazuhSvc
```

---

### Step 6 — Verify Ports Are Open (If Still Failing)

Test that the Windows machine can reach the Wazuh manager on the required ports:

```powershell
Test-NetConnection -ComputerName 192.168.0.79 -Port 1514
Test-NetConnection -ComputerName 192.168.0.79 -Port 1515
```

Both should return `TcpTestSucceeded: True`.

If they return `False`, the firewall on either the Windows machine or the Wazuh LXC container is blocking the connection.

**To allow ports on the Wazuh manager (run inside the LXC container):**

```bash
iptables -A INPUT -p tcp --dport 1514 -j ACCEPT
iptables -A INPUT -p tcp --dport 1515 -j ACCEPT
iptables -A INPUT -p udp --dport 1514 -j ACCEPT
```

---

### Step 7 — Verify on the Manager Side

SSH into your Wazuh LXC container and run:

```bash
/var/ossec/bin/manage_agents -l
```

You should see your Windows machine listed. If it shows `No agent available` — enrollment did not complete. Recheck Steps 3 and 4.

---

### Step 8 — Confirm in the Dashboard

Open your browser and go to:

```
https://192.168.0.79
```

Navigate to **Agents** — your Windows machine should now appear with status **Active**.

---

## Key Concepts Learned

| Concept | Explanation |
|---------|-------------|
| **Install ≠ Register** | Installing the agent software does not automatically enroll it. You must run `agent-auth.exe` to register |
| **ossec.conf** | The agent's main config file. Controls where data is sent, what logs to collect, and more |
| **agent-auth.exe** | The enrollment binary. Run once to register the agent with the manager |
| **Port 1514** | Ongoing communication between agent and manager |
| **Port 1515** | One-time enrollment port — only needed during registration |
| **Dual-NIC routing** | When a machine has two NICs, traffic goes out whichever interface matches the destination. Always verify which NIC Wazuh is using |
| **ossec.log** | Your first stop for debugging. Always check this when the agent is not showing up |

---

## Security Notes

This lab setup follows a solid security principle called **network segmentation**:

- **192.168.0.x** — management/monitoring plane (Wazuh data, Proxmox access)
- **10.20.30.x** — isolated lab plane (hacking tools, attack traffic, vulnerable targets)

By separating these two networks:
- Attack traffic generated during ethical hacking practice cannot accidentally affect real devices on the main LAN
- Wazuh can still monitor the Windows machine via the management NIC
- If a tool behaves unexpectedly on the isolated network, the blast radius is contained

This mirrors how real enterprise environments separate **management networks** from **production/user networks** — a principle enforced in frameworks like **CIS Controls**, **NIST SP 800-171**, and **ISO 27001**.

---

## References

- [Wazuh Official Documentation](https://documentation.wazuh.com)
- [Wazuh Agent Enrollment Guide](https://documentation.wazuh.com/current/user-manual/agent-enrollment/index.html)
- [Proxmox Helper Scripts](https://tteck.github.io/Proxmox/)
- [CIS Controls v8](https://www.cisecurity.org/controls/v8)

---

*Documentation written as part of home lab setup and security learning journey.*
