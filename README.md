# Obscura: A Multi-Stage Vulnerable CTF Lab

## Overview

**Obscura** is a custom-built Boot-to-Root (B2R) vulnerable Linux machine designed to simulate realistic attack paths commonly encountered in enterprise environments. The lab provides a hands-on experience covering the complete penetration testing lifecycle, including reconnaissance, web exploitation, lateral movement, and Linux privilege escalation.

---

## Lab Architecture

| Component                   | Details                   |
| --------------------------- | ------------------------- |
| **Target Operating System** | Ubuntu Server 22.04.5 LTS |
| **Deployment Platform**     | Oracle VirtualBox         |
| **Network Configuration**   | Segregated NAT Network    |
| **Exposed Services**        | Apache2, PHP, OpenSSH     |

---

## Objective

The objective of this challenge is to successfully compromise the target system by progressing through multiple attack stages. Participants must:

* Gain initial access to the target machine.
* Pivot from the compromised web service to a standard user account.
* Escalate privileges to obtain **root** access.
* Capture all **three hidden flags** throughout the engagement.

---

# Attack Lifecycle

### 1. Reconnaissance

Perform enumeration against the target web application to identify hidden directories, endpoints, and exposed resources while distinguishing legitimate attack paths from intentional distractions.

### 2. Initial Access

Exploit steganographically hidden information to obtain administrative credentials, then leverage an arbitrary file upload vulnerability to achieve **Remote Code Execution (RCE)**.

### 3. Lateral Movement

Enumerate the compromised system as a low-privileged service account to discover internal credentials and transition to a standard user account.

### 4. Privilege Escalation

Identify and exploit a misconfigured privileged system binary to obtain a root shell and complete the challenge.

---

# Setup Instructions

## Prerequisites

* Oracle VirtualBox
* A penetration testing distribution (e.g., Kali Linux)
* Both virtual machines connected to the same NAT Network

## Installation

1. Download the provided **Obscura** virtual machine image (.OVA or .ISO).
2. Import the virtual machine into Oracle VirtualBox.
3. Configure the VM network adapter to use the same **NAT Network** as the attacker machine.
4. Start the virtual machine.
5. Discover the target IP address using tools such as:

   * `netdiscover`
   * `arp-scan`

---

# Walkthrough (Spoilers)

> **Warning:** The following section contains the intended solution path and should only be referenced if you are unable to progress independently.

## Step 1 — Directory Enumeration

Use **Gobuster** to enumerate hidden directories.

Discovered endpoints:

* `/secret/`
* `/admin/`

---

## Step 2 — Steganography

* Download the images hosted under `/secret/`.
* Inspect the image metadata using **ExifTool**.
* Locate the embedded MD5 hash within the image comment.
* Crack the hash to recover the administrator password.

---

## Step 3 — Remote Code Execution

* Authenticate to:

  `/admin/dashboard.php`

* **Flag 1** can be found within the page source.

* Access the hidden upload functionality.

* Bypass the upload restrictions using a dual-extension payload such as:

  `shell.jpg.php`

* Execute arbitrary commands as the **www-data** user.

---

## Step 4 — Lateral Movement

Inspect the following file:

`/var/www/html/admin/notes.txt`

The file contains plaintext SSH credentials.

Use them to authenticate via SSH and obtain **Flag 2** from:

`/home/dev/user.txt`

---

## Step 5 — Privilege Escalation

Run:

`sudo -l`

A **NOPASSWD** misconfiguration permits execution of:

`/usr/bin/find`

Escape to a root shell using:

`sudo find . -exec /bin/bash \; -quit`

Finally, retrieve **Flag 3** from:

`/root/root.txt`

---

# Disclaimer

This laboratory has been developed exclusively for educational purposes and authorized penetration testing practice. It is intended to help learners understand common security vulnerabilities and exploitation techniques within a controlled environment.

Do **not** use the knowledge or techniques demonstrated in this lab against systems or networks without explicit authorization. The author assumes no responsibility for any misuse of the material.
