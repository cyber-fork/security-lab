| Port | Service | Version | Notes |
|---|---|---|---|
| 21 | ftp | vsftpd 2.3.4 | Anonymous login allowed; known backdoor (searchsploit) |
| 22 | ssh | OpenSSH 4.7p1 | Very old (2008); username enumeration (searchsploit); weak 1024-bit DSA key |
| 23 | telnet | Linux telnetd | Plain-text login, passwords can be sniffed |
| 25 | smtp | Postfix smtpd | SSLv2 supported (weak, from nmap); VRFY enabled, reveals valid users |
| 53 | domain | ISC BIND 9.4.2 | Very old DNS server; reveals its version |
| 80 | http | Apache 2.2.8 | Apache 2.2.8 / PHP 5.2.4 (both ~15 years old); exposes phpMyAdmin, phpinfo.php, TWiki, WebDAV and a /test folder; directory listing enabled |
| 111 | rpcbind | RPC | Lists other RPC services to anyone who asks |
| 139 | netbios-ssn | Samba 3.X-4.X | File sharing exposed; see port 445 |
| 445 | netbios-ssn | Samba 3.0.20 | In range for a known command-execution flaw (searchsploit); SMB signing disabled |
| 512 | exec | rexecd | Old remote-execution service, no encryption |
| 513 | login | rlogind | Old remote login, plain text |
| 514 | shell | rshd | Old remote shell, plain text and trust-based |
| 1099 | java-rmi | GNU Classpath | Java RMI registry exposed; to check |
| 1524 | bindshell | Metasploitable root shell | Service name says root shell, no login |
| 2049 | nfs | NFS 2-4 | Network file sharing; check what is exported |
| 2121 | ftp | ProFTPD 1.3.1 | Old FTP server; run searchsploit |
| 3306 | mysql | MySQL 5.0.51a | Very old database exposed to the network |
| 3632 | distccd | distcc 4.2.4 | distccd exposed with no authentication; known remote command execution (searchsploit: DistCC Daemon - Command Execution) |
| 5432 | postgresql | PostgreSQL 8.3.x | Old database; SSL cert expired in 2010 |
| 5900 | vnc | VNC (protocol 3.3) | Remote desktop with old password-only login |
| 6000 | X11 | X11 | Exposed, but access denied |
| 6667 | irc | UnrealIRCd 3.2.8.1 | Known backdoor in this version (searchsploit: Backdoor Command Execution), allows remote command execution with no login; DoS and config issues listed apply to Windows builds |
| 6697 | irc | UnrealIRCd | Same software as 6667 |
| 8009 | ajp13 | Apache Jserv | Tomcat connector exposed |
| 8180 | http | Tomcat 5.5 | Old Tomcat; check for admin pages |
| 8787 | drb | Ruby DRb | Ruby remote service exposed; to check |
| 37115 | mountd | RPC | Helper for NFS |
| 46419 | status | RPC | RPC status service |
| 49487 | java-rmi | GNU Classpath | Second Java RMI service |
| 55003 | nlockmgr | RPC | NFS lock service |
