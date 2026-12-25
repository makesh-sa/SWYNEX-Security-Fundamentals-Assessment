As part of my SWYNEX internship, I performed a basic security assessment using an intentionally vulnerable training environment.
The main objective was to identify exposed network services, understand potential security risks, collect technical evidence and recommend suitable security improvements.

- I used Kali Linux as the assessment machine and Metasploitable 2 as the target machine.
- Prepared Kali Linux and Metasploitable 2 in Oracle VirtualBox.      
- Used subnet scanning to discover active devices on the local lab network.
- Identified the Metasploitable 2 target IP address from the scan results.            
- Used Nmap to discover open TCP ports and identify running services.
- Opened the target web server in a browser.
- Reviewed the discovered services to identify potential security risks.
- Prepared mitigation recommendations.
- The Nmap command used was: nmap -sT -sV 192.168.1.7

### Network Scan Results
The scan identified 22 open TCP ports.
| Port | Service | Version / Information |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 23 | Telnet | Linux telnetd |
| 25 | SMTP | Postfix smtpd |
| 53 | DNS | ISC BIND 9.4.2 |
| 80 | HTTP | Apache 2.2.8 |
| 111 | RPC | rpcbind |
| 139 | Samba | NetBIOS |
| 445 | Samba | SMB |
| 512 | rexec | netkit-rsh |
| 513 | rlogin | Remote login |
| 514 | TCP | tcpwrapped |
| 1099 | Java RMI | GNU Classpath rmiregistry |
| 1524 | Bindshell | Metasploitable root shell |
| 2049 | NFS | Network File System |
| 2121 | FTP | ProFTPD 1.3.1 |
| 3306 | MySQL | 5.0.51a |
| 5432 | PostgreSQL | 8.3.0–8.3.7 |
| 5900 | VNC | Protocol 3.3 |
| 6000 | X11 | Access denied |
| 6667 | IRC | UnrealIRCd |
| 8180 | Unknown | Version not identified |

##  Identified Security Risks

### Finding 1: Telnet Service

**Affected Component:** TCP Port 23  
**Preliminary Risk:** High

The scan identified a Telnet service. Telnet does not encrypt communication by default, which can expose login credentials and other transmitted information to network monitoring.

**Evidence:**

`23/tcp open telnet Linux telnetd`

**Recommended Mitigation:**

- Disable Telnet if it is not required.
- Replace it with SSH.
- Restrict remote access.
- Use strong authentication.

### Finding 2: Exposed Bindshell

**Affected Component:** TCP Port 1524  
**Preliminary Risk:** Critical – Potential

Nmap identified a service reported as a Metasploitable root shell.

An exposed privileged shell could create a serious security risk if it allows unauthenticated access.

The scan alone does not confirm the actual authentication requirements.

**Evidence:**

`1524/tcp open bindshell Metasploitable root shell`

**Recommended Mitigation:**

- Disable the bindshell service.
- Remove unnecessary remote shell services.
- Restrict access using firewall rules.
- Monitor unexpected network connections.

### Finding 3: Legacy FTP Software

**Affected Component:** TCP Port 21  
**Preliminary Risk:** High 

The scan detected vsftpd version 2.3.4. This legacy version is associated with a publicly documented backdoor issue.

The detected version alone does not prove that the vulnerable condition is present.

**Evidence:**

`21/tcp open ftp vsftpd 2.3.4`

**Recommended Mitigation:**

- Upgrade to supported software.
- Disable unused FTP services.
- Prefer secure file transfer such as SFTP.
- Restrict access to authorized users.

### Finding 4: Outdated Apache Web Server

**Affected Component:** TCP Port 80  
**Preliminary Risk:** Medium 

The scan identified Apache HTTP Server version 2.2.8.

This is an outdated release and may contain security weaknesses that have been addressed in later versions.

The web server was also accessed through a browser, confirming that a website was responding.

**Evidence:**

`80/tcp open http Apache httpd 2.2.8 ((Ubuntu) DAV/2)`

**Recommended Mitigation:**

- Upgrade to a supported Apache version.
- Apply security patches.
- Review enabled modules.
- Check WebDAV configuration.
- Disable unnecessary features.

### Finding 5: Exposed Database Services

**Affected Components:** TCP Ports 3306 and 5432  
**Preliminary Risk:** High 

The scan identified MySQL and PostgreSQL database services.

Unnecessary network exposure, weak authentication and outdated database software can increase the risk of unauthorized database access.

The scan confirms that the services are listening but does not establish whether unauthorized access is possible.

**Evidence:**

`3306/tcp open mysql MySQL 5.0.51a-3ubuntu5`

`5432/tcp open postgresql PostgreSQL DB 8.3.0 - 8.3.7`

**Recommended Mitigation:**

- Upgrade database software.
- Restrict access to authorized systems.
- Enforce strong authentication.
- Apply least-privilege permissions.
- Use encrypted connections where appropriate.

##  General Security Recommendations

Based on the assessment, the following improvements are recommended:

1. Disable unnecessary network services.
2. Replace insecure remote access protocols.
3. Update outdated software.
4. Restrict database network access.
5. Configure firewall rules.
6. Use strong authentication.
7. Regularly review service configurations.
8. Monitor unexpected network activity.

##  Conclusion

This practical assessment helped me understand how network discovery and service identification are used in cybersecurity.

The Nmap scan revealed multiple exposed services and highlighted potential security concerns involving remote access, legacy software and database exposure.

I also learned that discovering an open port is only the beginning of a security assessment. Each potential issue needs proper verification, evidence and a suitable mitigation recommendation.

This exercise improved my understanding of basic network security assessment and technical report writing.

##  Tools Used

- Kali Linux
- Metasploitable 2
- Oracle VirtualBox
- Nmap
- Firefox Web Browser

##  Authorization

All assessment activities were limited to my own intentionally vulnerable training environment. No unauthorized systems were tested.

**End of Report**
