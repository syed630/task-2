# Task 2: Nmap Scan Analysis - Metaspoitable2

-> Target IP Address: 192.168.1.3
->Scannng Machine: Kali Linux VM

The Nmap command executed was: nmap -sS -sV -O 192.168.1.3

-> -sS: stealth SYN scan
-> -sv: detect service versions
-> -O: detect operating system


**Raw Nmap output**

PORT     STATE SERVICE     VERSION
21/tcp   open  ftp         vsftpd 2.3.4
22/tcp   open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
23/tcp   open  telnet      Linux telnetd
25/tcp   open  smtp        Postfix smtpd
53/tcp   open  domain      ISC BIND 9.4.2
80/tcp   open  http        Apache httpd 2.2.8 ((Ubuntu) DAV/2)
111/tcp  open  rpcbind     2 (RPC #100000)
139/tcp  open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
445/tcp  open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
512/tcp  open  exec        netkit-rsh rexecd
513/tcp  open  login       OpenBSD or Solaris rlogind
514/tcp  open  tcpwrapped
1099/tcp open  java-rmi    GNU Classpath grmiregistry
1524/tcp open  bindshell   Metasploitable root shell
2049/tcp open  nfs         2-4 (RPC #100003)
2121/tcp open  ftp         ProFTPD 1.3.1
3306/tcp open  mysql       MySQL 5.0.51a-3ubuntu5
5432/tcp open  postgresql  PostgreSQL DB 8.3.0 - 8.3.7
5900/tcp open  vnc         VNC (protocol 3.3)
6000/tcp open  X11         (access denied)
6667/tcp open  irc         UnrealIRCd
8009/tcp open  ajp13       Apache Jserv (Protocol v1.3)
8180/tcp open  http        Apache Tomcat/Coyote JSP engine 1.1


->  **Key Open Ports and Services:**


The scan revealed a significant number of open TCP ports, indicating various services running on the target. Notable findings include:
-> **Port 21 (FTP):** Running 'vsftpd 2.3.4'. This specific version is known to have a backdoor vulnerability, making it a prime target for exploitation.
-> **Port 22 (SSH):** Running OpenSSH 4.7p1 Debian 8ubuntu1'. This is an older version of OpenSSH, which might contain exploitable vulnerabilities.
-> **Port 23 (Telnet):** Running 'Linux telnetd. Telnet transmits data, including credentials, in plaintext, posing a significant security risk.
-> **Port 80 (HTTP);** Running Apache httpd 2.2.8 ( (Ubuntu) DAV/2)*. An outdated version of Apache, likely susceptible to various web server vulnerabilities.
-> **Ports 139 & 445 (SMB/NetBIOS);** Running Samba smbd 3.X - 4.X*. Samba services are often targeted for vulnerabilities like remote code execution.
-> **Port 1524 (Bindshe11):** Identified as "Metasploitable root shell. This is a critical vulnerability, as it provides a direct root-level shell access if exploited.
-> **Port 3306 (MySQL):** Running MySQL 5.0.51a-3ubuntu5.An older version of MySQL, potentially vulnerable to known exploits and weak authentication.
-> **Port 5432 (PostgreSQL):** Running ®PostgreSQL DB 8.3.0 - 8.3.7. Another outdated database service.
-> **Port 8180 (HTTP):** Running Apache Tomcat/Coyote JSP engine 1.1°. An older Tomcat version, likely having web application vulnerabilities.
