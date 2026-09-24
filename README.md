# hyper-v-sec-lab
A hands-on Hyper-V lab documenting my journey learning networking, Linux, Windows administration, and cybersecurity through isolated virtual machines.

# Hyper-V SEC-LAB

> **A hands-on virtual lab for learning networking, Linux, Windows administration, and cybersecurity through practical challenges and troubleshooting.**

This repository documents my journey building and working with an isolated **Hyper-V networking and cybersecurity lab**.

The goal of this lab is not simply to learn networking concepts from theory, but to **understand what actually happens between machines by testing, breaking, troubleshooting, and rebuilding the environment**.

The lab uses virtual machines connected through a **Private Hyper-V Virtual Switch**, allowing the machines to communicate with each other without connecting the lab directly to the physical network.

---

## Repository Description

**A hands-on Hyper-V lab documenting my journey learning networking, Linux, Windows administration, and cybersecurity through isolated virtual machines.**

---

## Lab Environment

The lab currently consists of:

* **Windows 11 Pro Host**
* **Hyper-V**
* **Ubuntu Server VM**
* **Windows VM**
* **Private Hyper-V Virtual Switch**
* **SQL/Database concepts — planned**
* **Networking and security experiments — ongoing**

### Network Design

The virtual machines communicate through a private network:

```text
                 Windows 11 Host
                       │
                  Hyper-V Manager
                       │
                ┌──────┴──────┐
                │   SEC-LAB   │
                │ Private     │
                │ Virtual     │
                │ Switch      │
                └──────┬──────┘
                       │
             ┌─────────┴─────────┐
             │                   │
       Ubuntu Server          Windows VM
       192.168.50.10        192.168.50.x
```

The `SEC-LAB` switch is configured as a **Private Virtual Switch**, meaning the virtual machines can communicate with each other but are isolated from the Windows host and physical network.

---

# Learning Approach

I wanted this lab to be more than following tutorials step-by-step.

My approach is to create **small challenges**, attempt to solve them myself, and then use explanations and troubleshooting when I get stuck.

For example:

> **Challenge:** How do two computers find each other on a local network?

This question led me to investigate:

* IP addresses
* MAC addresses
* ARP
* Switches
* Routers
* Subnets
* Firewalls
* Packets
* Ports
* DNS

The purpose of this repository is therefore to document not only **what I configured**, but also **what I discovered while troubleshooting it**.

---

# Hyper-V Networking

## 6 September 2026 — Setting Up Hyper-V

### Steps Completed

1. Installed **Hyper-V Manager**.
2. Opened Hyper-V Manager.
3. Learned about the three Hyper-V virtual switch types.
4. Created a **Private Virtual Switch** called `SEC-LAB`.
5. Started investigating how two computers communicate with each other on a local network.

### Hyper-V Virtual Switch Types

| Switch Type  | Purpose                                                                                                                         |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| **External** | Connects virtual machines to the physical network through the host's network adapter.                                           |
| **Internal** | Allows communication between VMs and the Windows host, but does not directly connect the VMs to the physical network.           |
| **Private**  | Allows communication between VMs only. The VMs cannot communicate with the Windows host or physical network through the switch. |

I chose **Private** because I wanted the lab to remain isolated while I learned.

---

# Understanding Networking Through an Analogy

## 7 September 2026

I recapped the networking concepts I had learned using a city analogy.

| Networking Concept  | City Analogy                             |
| ------------------- | ---------------------------------------- |
| **IP Address**      | House address                            |
| **Subnet Mask**     | Defines the neighbourhood                |
| **MAC Address**     | Network-interface identifier             |
| **ARP**             | Asking who owns an address               |
| **Switch**          | Connects houses within the neighbourhood |
| **Router**          | Connects different neighbourhoods        |
| **Default Gateway** | Exit from your neighbourhood             |
| **DNS**             | Phone book                               |
| **Port**            | Specific door/service                    |
| **Packet**          | Package being delivered                  |
| **Firewall**        | Security guard controlling traffic       |

This analogy helped me understand that networking is not just a collection of commands. Each component has a specific role in getting data from one machine to another.

---

# Ubuntu Server

## 7 September 2026 — Ubuntu Installation

I installed **Ubuntu Server** and connected it to the `SEC-LAB` private virtual switch.

The VM initially refused to boot.

### Troubleshooting

I checked:

* Whether the DVD drive was connected to the correct Ubuntu ISO.
* Whether Secure Boot was enabled.
* Which Secure Boot template was selected.

The ISO path appeared to be correct, but the Secure Boot template was set to:

```text
Microsoft Windows
```

The correct template for the Ubuntu installation was:

```text
Microsoft UEFI Certificate Authority
```

After correcting the template, Ubuntu was able to proceed with the installation.

---

## 8 September 2026 — Ubuntu Network Configuration

I continued configuring the Ubuntu Server network.

I attempted to complete the installation and network configuration but reached a point where I needed additional troubleshooting.

This became part of the learning process: instead of simply configuring the machine successfully, I began paying attention to **why something failed and what information could be gathered to diagnose it**.

---

## 9 September 2026 — Kernel Panic and Memory Troubleshooting

I finally completed the Ubuntu installation after several difficulties.

During the boot process, I encountered a **kernel panic/deadlock**.

After rebooting, another problem appeared:

```text
Out of memory
```

The VM had initially been assigned **2 GB of RAM**.

I increased the allocation to:

```text
4 GB RAM
```

After increasing the memory allocation, Ubuntu successfully booted.

I then configured:

* Name
* Username
* Computer name
* Password
* Network configuration

This was my first major lesson that virtualization problems are not always caused by the operating system itself. **The VM's assigned resources can also affect whether the operating system boots successfully.**

---

# Windows VM

## 10 September 2026 — Setting Up the Second Machine

I downloaded a Windows ISO and moved it into my Hyper-V ISO directory.

I then created the second VM, which I called:

```text
Windows-SEC-LAB
```

The purpose of this machine was to provide a second computer on the same private network so that I could start experimenting with **real machine-to-machine communication**.

At this point, the lab consisted of:

```text
Ubuntu VM  <──────>  Windows VM
                  │
              SEC-LAB
           Private Switch
```

This was the point where the lab started becoming much more than a virtual installation exercise.

---

# Windows Boot Troubleshooting

## 13 September 2026

The Windows VM initially refused to boot.

I tried:

* Changing the boot order
* Enabling and disabling Secure Boot
* Checking the ISO
* Deleting and recreating the VM
* Moving the VHDX and VM files onto the same drive

Eventually, I discovered that the issue was related to the **VM generation**.

The VM was initially created as:

```text
Generation 2
```

I recreated it as:

```text
Generation 1
```

The new VM booted successfully.

### Another Problem

After completing the Windows installation, I accidentally closed the VM window.

When I started the VM again without the ISO attached, Windows would not boot correctly.

I entered the Windows recovery environment and used `diskpart` to investigate the disk.

I discovered that the disk had no usable partitions and appeared empty.

I restarted the installation process and eventually completed the installation successfully.

### Lesson

This experience taught me that when troubleshooting a VM, I should not immediately assume that the ISO or operating system is the problem.

The issue could be related to:

* VM generation
* Boot configuration
* Virtual disk configuration
* Secure Boot
* ISO configuration
* Disk partitions
* VM hardware allocation

---

# First VM-to-VM Communication

## 14 September 2026

The first commands I used to investigate the network were:

### Windows

```cmd
ipconfig
```

### Ubuntu

```bash
ip addr
```

I then used `ping` to test connectivity between the machines.

### Windows → Ubuntu

The Windows VM successfully pinged Ubuntu.

The result showed:

```text
4 packets sent
4 packets received
0% packet loss
```

However:

### Ubuntu → Windows

Ubuntu initially received:

```text
100% packet loss
```

This was my first real networking troubleshooting problem.

---

# Investigating ARP

I used:

```bash
ip neigh
```

to inspect Ubuntu's neighbour table.

The Windows IP address appeared in the table, but its state was:

```text
STALE
```

I then ran:

```bash
ping -c 1 <windows-ip-address>
```

Immediately afterwards, I checked the neighbour table again:

```bash
ip neigh
```

The state had changed to:

```text
REACHABLE
```

This helped me understand that **ARP was actually working**.

Ubuntu was able to determine the MAC address associated with the Windows IP address on the local network.

---

# Windows Firewall Investigation

The problem was not Ubuntu's ARP process.

The Windows firewall had ICMP-related inbound rules disabled.

I enabled the appropriate ICMPv4 rule and tested the connection again.

The result was:

```text
0% packet loss
```

The Ubuntu VM could now successfully ping Windows.

This was an important lesson:

> A successful network path does not necessarily mean that an application or protocol will be allowed through the destination machine's firewall.

---

# Linux vs Windows Ping Options

I also learned that the command-line options for `ping` differ between Linux and Windows.

### Linux / Ubuntu

```bash
ping -c 1 <ip-address>
```

`-c` specifies the number of packets to send.

### Windows

```cmd
ping -n 1 <ip-address>
```

`-n` specifies the number of packets to send.

---

# ARP Challenge

## 20 September 2026

I cleared the ARP cache using:

```bash
arp -d *
```

This removed the existing ARP information.

I was then given the following challenge:

> **What do you think Windows will have to do before it can actually deliver the ping over the local network?**

My initial answer was:

> Windows first has to ask who has this IP address, and Ubuntu will reply that it belongs to it and then provide its MAC address.

The terminology needed refinement.

The more precise description is:

> **Ubuntu sends an ARP Reply containing its MAC address, telling Windows that `192.168.50.10` is associated with that MAC address.**

This helped me understand that an IP address alone is not enough for local Ethernet communication.

---

# ARP Communication

The process can be represented as:

```text
Windows
   │
   │ ARP Request:
   │ "Who has 192.168.50.10?"
   │
   ▼
SEC-LAB Switch
   │
   ▼
Ubuntu
   │
   │ ARP Reply:
   │ "192.168.50.10 is associated
   │  with my MAC address."
   │
   ▼
Windows
   │
   │ Now knows Ubuntu's MAC address
   │
   ▼
ICMP Echo Request
   │
   ▼
Ubuntu
```

This was one of the first moments where I could connect the networking theory I had studied with something I could actually observe inside my own lab.

---

# DNS Investigation

I also began investigating DNS and local services.

One of the commands I used was:

```bash
sudo ss -tulpn | grep ':53'
```

This helped me investigate which services were listening on **port 53**, the standard port associated with DNS.

I encountered local DNS listeners such as:

```text
127.0.0.53:53
127.0.0.54:53
```

This opened up another area of investigation into:

* DNS
* Localhost
* `systemd-resolved`
* Listening sockets
* UDP/TCP
* Ports
* Network services

---

# Commands Learned So Far

## Network Configuration

### Windows

```cmd
ipconfig
```

Displays Windows network configuration.

### Linux

```bash
ip addr
```

Displays network interfaces and IP addresses.

---

## Connectivity Testing

```bash
ping <ip-address>
```

Tests network reachability.

```bash
ping -c 1 <ip-address>
```

Sends one ICMP packet on Linux.

```cmd
ping -n 1 <ip-address>
```

Sends one ICMP packet on Windows.

---

## ARP / Neighbour Discovery

```bash
ip neigh
```

Displays the Linux neighbour table.

```bash
arp -d *
```

Clears ARP cache entries.

---

## Listening Network Services

```bash
sudo ss -tulpn | grep ':53'
```

Used to investigate services listening on port 53.

---

# Key Concepts Learned

Through the lab so far, I have worked with:

* IP addressing
* Subnet masks
* MAC addresses
* ARP
* ICMP
* Ping
* Ethernet communication
* Virtual switches
* Private networks
* Firewalls
* Network ports
* DNS
* Localhost
* Network interfaces
* Neighbour tables
* Listening sockets
* Hyper-V virtualization
* Virtual hard disks
* Secure Boot
* UEFI
* VM generations
* Linux troubleshooting
* Windows troubleshooting

---

# What I Have Learned From Troubleshooting

One of the most valuable parts of this lab has been learning that troubleshooting is a process of **finding evidence rather than guessing**.

For example, when Ubuntu could ping Windows in one direction but not the other, I did not simply assume that the network was broken.

I investigated:

```text
Ping
  ↓
Neighbour table
  ↓
ARP state
  ↓
Windows firewall
  ↓
ICMP rule
  ↓
Ping again
```

This changed the way I think about networking.

Instead of asking:

> "Why isn't it working?"

I am learning to ask:

> **"What evidence can I collect that tells me where the communication is failing?"**

---

# Current Lab Status

| Component                      | Status         |
| ------------------------------ | -------------- |
| Hyper-V                        | ✅ Configured   |
| Private SEC-LAB switch         | ✅ Configured   |
| Ubuntu Server                  | ✅ Installed    |
| Ubuntu networking              | ✅ Configured   |
| Windows VM                     | ✅ Installed    |
| VM-to-VM connectivity          | ✅ Working      |
| ARP investigation              | ✅ Completed    |
| ICMP troubleshooting           | ✅ Completed    |
| Windows firewall investigation | ✅ Completed    |
| DNS investigation              | 🔄 In progress |
| Further networking challenges  | 🔄 Ongoing     |
| Cybersecurity experiments      | 🔜 Planned     |

---

# Future Learning

The lab will continue expanding into practical exercises involving:

* TCP and UDP
* Ports and services
* DNS
* DHCP
* Routing
* Windows networking
* Linux networking
* Firewalls
* Network scanning
* Service enumeration
* Authentication
* Access control
* Network security
* System hardening
* Logs and monitoring
* Vulnerability analysis

The intention is to continue learning through **small practical challenges rather than theory alone**.

---

# Why I Built This Lab

I wanted a safe environment where I could experiment with networking and cybersecurity without affecting my physical network.

More importantly, I wanted to understand **what is actually happening underneath the commands**.

Instead of only learning:

```bash
ping 192.168.50.10
```

I want to understand:

```text
What happens when I run ping?
        ↓
How does the machine know where to send it?
        ↓
Is the destination on the same subnet?
        ↓
Does it need ARP?
        ↓
What MAC address is associated with the IP?
        ↓
Does the switch know where to send the frame?
        ↓
Does the destination firewall allow ICMP?
        ↓
What happens when the reply comes back?
```

That is the purpose of **SEC-LAB**.

---

## Learning Philosophy

> **Build it. Break it. Investigate it. Understand it.**

This lab is an ongoing record of my progress toward developing stronger practical skills in **networking, operating systems, infrastructure, and cybersecurity**.
