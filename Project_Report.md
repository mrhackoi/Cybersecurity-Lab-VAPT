# Mini Project 1: Cybersecurity Lab

**Submitted by:** Dhoni Kumar Shah  
**Programme:** SURE ProEd Cybersecurity & Ethical Hacking (VAPT) Internship  
**GitHub Repository:** https://github.com/mrhackoi/Cybersecurity-Lab-VAPT

## Introduction

In this project, I created a small cybersecurity lab on my computer using Oracle VirtualBox. The main purpose was to learn how a security lab is set up and how basic vulnerability assessment is done in a safe environment.

I used Kali Linux as my testing machine and Metasploitable 2 as the target machine. Metasploitable is made for practice, so it already has many weak and old services. All the work was done inside my own lab. I did not test any outside system.

## Lab Setup

My VirtualBox lab has these machines:

- Kali Linux
- Metasploitable 2
- DVWA
- Windows 10
- Windows Server 2022

For this project, I mainly used Kali Linux and Metasploitable.

Kali Linux was given 2 virtual CPUs, 3 GB RAM and about 50 GB disk space. I checked the system details, CPU, memory, disk space and network settings before starting the practical work.

## Network Setup

I used two network adapters in Kali Linux.

The first adapter was NAT. It gave Kali internet access for updates. Its IP address was `10.0.2.15`.

The second adapter was an internal network called `intnet`. This was only for lab communication. Kali got the IP address `192.168.10.2`, and Metasploitable got `192.168.10.4`.

This setup is good because the lab traffic stays separate from the internet.

## System Update and Tools

First, I updated Kali Linux using:

```bash
sudo apt update
sudo apt upgrade
```

The update downloaded the latest package information. It showed that 1,520 packages could be upgraded.

After that, I checked whether my main security tools were installed:

```bash
which nmap wireshark burpsuite nikto
```

Nmap, Wireshark, Burp Suite and Nikto were all available. In this project, I mainly used Nmap.

## Firewall Hardening

I checked the firewall and SSH service in Kali. In the beginning, the UFW firewall was inactive. The SSH service was also disabled and inactive.

Then I configured UFW with these commands:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

After this, the firewall became active. Incoming traffic was blocked by default, outgoing traffic was allowed, and the firewall was enabled on system startup.

I also checked my user account, groups and sudo permission. My user name is `kali`, and it has full sudo access.

## Connectivity Check

Before scanning, I checked which machines were active in the lab network:

```bash
nmap -sn 192.168.10.0/24
```

Only two machines were up:

- Kali Linux: `192.168.10.2`
- Metasploitable: `192.168.10.4`

Then I tested the connection with ping:

```bash
ping -c 4 192.168.10.4
```

All 4 ping replies came back. There was 0% packet loss, so the lab network was working properly.

## Nmap Scanning

I scanned the Metasploitable machine using Nmap in three ways.

First, I checked the services and their versions:

```bash
nmap -sV 192.168.10.4
```

Second, I tried OS detection:

```bash
nmap -O 192.168.10.4
```

Third, I ran the default Nmap scripts:

```bash
nmap -sC 192.168.10.4
```

The scan found 23 open TCP ports on the target. This shows that Metasploitable has a very large attack surface, which is expected because it is made for security practice.

## Important Findings

Some important things I found during the scan were:

- FTP was open and anonymous login was allowed.
- Telnet was open, which is an old and unsafe protocol.
- A root bindshell was open on port 1524.
- Old versions of Apache, Tomcat, MySQL and PostgreSQL were running.
- SMB guest access information was visible, and SMB message signing was disabled.
- RPC and NFS services were open.
- VNC, X11 and IRC services were also open.
- SSLv2 and weak ciphers were supported.
- The SSL certificate was very old and expired in 2010.

These findings show why old software and unnecessary open services are risky in a real network.

## What I Learned

From this project, I learned how to:

- Create and manage virtual machines in VirtualBox.
- Set up NAT and internal network adapters.
- Check Linux system, network and user information.
- Update Kali Linux and verify security tools.
- Configure the UFW firewall.
- Find live hosts in a network.
- Use Nmap for service detection, OS detection and script scanning.
- Read scan results and identify weak services.

I also created a VirtualBox snapshot named `kaalivapt`. This works as a restore point if something goes wrong in the lab later.

## Conclusion

This project helped me understand the basic process of setting up a cybersecurity lab and doing vulnerability assessment. I configured Kali Linux, hardened its firewall, checked the lab network and scanned Metasploitable using Nmap.

The target had 23 open ports and many old or weak services. This clearly showed me why regular updates, strong configuration and closing unnecessary services are important for security.

All screenshots and project files are available in my GitHub repository:

https://github.com/mrhackoi/Cybersecurity-Lab-VAPT
