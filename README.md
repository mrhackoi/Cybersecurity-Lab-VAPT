# Cybersecurity Lab – VAPT Mini Project

## About

This is my SURE Trust Mini Project 1. I created a virtual lab using Kali Linux and Metasploitable 2 to practise basic Vulnerability Assessment and Penetration Testing (VAPT).

I configured the lab, applied basic security settings, checked the network, and used Nmap to collect information about my intentionally vulnerable test machine.

## Lab Setup

I used Oracle VirtualBox for the lab.

| Virtual machine | Purpose |
|---|---|
| Kali Linux | Testing and analysis machine |
| Metasploitable 2 | Intentionally vulnerable test target |
| DVWA | Additional web security lab |
| Windows 10 | Windows lab machine |
| Windows Server 2022 | Server lab machine |

### Kali Linux specifications

- OS: Kali GNU/Linux Rolling 2026.3
- Kernel: `7.1.5+kali-amd64`
- Architecture: x86_64
- CPU allocation: 2 virtual CPUs
- RAM: 3 GB
- Virtual disk: 50.73 GB

## Network Configuration

Kali Linux used two network adapters:

| Adapter | Mode | Purpose |
|---|---|---|
| Adapter 1 | NAT | Internet access |
| Adapter 2 | Internal Network (`intnet`) | Private communication inside the lab |

| Machine | Internal IP |
|---|---|
| Kali Linux | `192.168.10.2` |
| Metasploitable 2 | `192.168.10.4` |

The internal network was used for communication and testing between the two lab machines.

## Tools

- **Nmap:** Used for host discovery, service/version detection, OS detection and default-script scanning.
- **UFW:** Used to configure and check the Kali firewall.
- **APT:** Used for package-list updates and package maintenance.

I also checked that Wireshark, Burp Suite and Nikto were installed. They were not used for the practical activity documented in this project.

## Security Configuration

- **Firewall:** Enabled UFW, set the default incoming policy to deny, and allowed outgoing traffic.
- **Package maintenance:** Ran `apt update` and the package upgrade process.
- **SSH review:** Checked the SSH service. It was already disabled and inactive, so I left it in that state.

I also reviewed the Kali user account, group membership and sudo permissions. The SSH state is recorded as a review, not as a change made by me.

## Configuration Validation

I checked the following:

- UFW status and firewall rules.
- Network interfaces, IP addresses and routing information.
- Current user, groups and sudo permissions.
- Active hosts on the internal network.
- Connectivity between Kali and Metasploitable.

The ping test to `192.168.10.4` received all 4 replies with 0% packet loss.

## Practical Activity – VAPT Reconnaissance

**Target:** Metasploitable 2  
**Target IP:** `192.168.10.4`

I used Nmap for these checks:

- Host discovery: `nmap -sn`
- Service and version detection: `nmap -sV`
- OS detection: `nmap -O`
- Default script scanning: `nmap -sC`

The scans identified 23 open TCP ports on the target. Some observations were:

- Anonymous FTP access was allowed.
- Telnet and legacy remote-access services were exposed.
- Older web server and database versions were detected.
- SMB guest access was available, and SMB message signing was reported disabled.
- RPC/NFS, VNC and IRC services were also detected.

These findings indicate a large exposed attack surface on the intentionally vulnerable target.

**Scope note:** The activity documented here covers host discovery and reconnaissance/enumeration only. No successful exploitation is claimed. All testing was performed against my own local lab target.

## Recovery

I created a VirtualBox snapshot named `kaalivapt` for the Kali VM. It provides a restore point if later lab changes cause problems. A VM snapshot is not a replacement for an independent backup.

## Screenshots and Evidence

The screenshots below are numbered in the same order as my evidence set. All image files should be placed in the `screenshots/` folder and named `1.png` through `24.png`.

### Lab setup and system information

**1. UFW firewall configuration**

![Screenshot 1 – UFW firewall configuration](screenshots/1.png)

**6. VirtualBox VM configuration**

![Screenshot 6 – VirtualBox VM configuration](screenshots/6.png)

**8. Kali system information**

![Screenshot 8 – Kali system information](screenshots/8.png)

**14. CPU information**

![Screenshot 14 – CPU information](screenshots/14.png)

**18. Additional CPU information**

![Screenshot 18 – Additional CPU information](screenshots/18.png)

### Security checks and package maintenance

**7. Initial UFW and SSH status**

![Screenshot 7 – Initial firewall and SSH status](screenshots/7.png)

**9. Installed security tools check**

![Screenshot 9 – Installed security tools](screenshots/9.png)

**11. Package upgrade activity**

![Screenshot 11 – Package upgrade activity](screenshots/11.png)

**13. User groups and sudo permissions**

![Screenshot 13 – User groups and sudo permissions](screenshots/13.png)

**20. APT package-list update**

![Screenshot 20 – APT update](screenshots/20.png)

**21. Package configuration activity**

![Screenshot 21 – Package configuration activity](screenshots/21.png)

**23. Listening sockets, firewall and user information**

![Screenshot 23 – Listening sockets, firewall and user information](screenshots/23.png)

### Network validation

**16. Network interfaces and routes**

![Screenshot 16 – Network interfaces and routes](screenshots/16.png)

**19. Internal network host discovery**

![Screenshot 19 – Internal network host discovery](screenshots/19.png)

**22. Ping connectivity test**

![Screenshot 22 – Ping connectivity test](screenshots/22.png)

### Nmap reconnaissance

**2. Nmap default-script scan output**

![Screenshot 2 – Nmap script scan output](screenshots/2.png)

**3. Additional Nmap script scan output**

![Screenshot 3 – Additional Nmap script scan output](screenshots/3.png)

**4. Nmap default-script scan output**

![Screenshot 4 – Nmap script scan output](screenshots/4.png)

**5. Further Nmap script scan output**

![Screenshot 5 – Further Nmap script scan output](screenshots/5.png)

**12. Nmap OS detection**

![Screenshot 12 – Nmap OS detection](screenshots/12.png)

**15. Additional OS detection output**

![Screenshot 15 – Additional OS detection output](screenshots/15.png)

**17. Nmap service and version detection**

![Screenshot 17 – Nmap service and version detection](screenshots/17.png)

### Recovery evidence

**10. VirtualBox snapshot**

![Screenshot 10 – VirtualBox snapshot](screenshots/10.png)

**24. Saved Kali VM state**

![Screenshot 24 – Saved Kali VM state](screenshots/24.png)

## Conclusion

This project gave me practical experience in setting up a virtual cybersecurity lab, configuring the Kali firewall, checking system and network settings, and performing basic VAPT reconnaissance with Nmap. I also learned how to record findings and keep a VM snapshot as a recovery point.

---

**Project:** SURE Trust – Mini Project 1  
**Specialisation:** Vulnerability Assessment and Penetration Testing (VAPT)  
**Platform:** Oracle VirtualBox  
**Lab machines:** Kali Linux and Metasploitable 2
