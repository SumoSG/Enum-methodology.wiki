Different **Nmap** commands are used for specific known ports based on their services, protocols, and the depth of enumeration you need. 

Here are some **targeted Nmap commands** for different ports:

---

### **1. FTP (Port 21)**
```bash
nmap -p 21 --script=ftp-anon,ftp-bounce,ftp-syst <target>
```
- `ftp-anon`: Checks for anonymous access.
- `ftp-bounce`: Detects FTP bounce attacks.
- `ftp-syst`: Retrieves system details.

---

### **2. SSH (Port 22)**
```bash
nmap -p 22 --script=ssh-auth-methods,ssh-hostkey,sshv1 <target>
```
- `ssh-auth-methods`: Lists supported authentication methods.
- `ssh-hostkey`: Extracts SSH host key fingerprint.
- `sshv1`: Checks for SSH version 1 vulnerabilities.

---

### **3. HTTP/HTTPS (Ports 80, 443)**
```bash
nmap -p 80,443 --script=http-title,http-server-header,http-enum <target>
```
- `http-title`: Gets the web server title.
- `http-server-header`: Identifies the web server type.
- `http-enum`: Enumerates directories and files.

For **deeper enumeration**:
```bash
nmap -p 80,443 --script=http-methods,http-robots.txt,http-vuln-* <target>
```
- `http-methods`: Shows allowed HTTP methods.
- `http-robots.txt`: Extracts disallowed paths.
- `http-vuln-*`: Checks for HTTP-based vulnerabilities.

---

### **4. SMB (Ports 139, 445)**
```bash
nmap -p 139,445 --script=smb-os-discovery,smb-enum-shares,smb-vuln-* <target>
```
- `smb-os-discovery`: Detects the OS version.
- `smb-enum-shares`: Lists available SMB shares.
- `smb-vuln-*`: Checks for known SMB vulnerabilities.

For **null session enumeration**:
```bash
nmap -p 139,445 --script=smb-enum-users,smb-enum-groups --script-args=smbuser='',smbpass='' <target>
```

---

### **5. LDAP (Port 389, 636)**
```bash
nmap -p 389,636 --script=ldap-search,ldap-rootdse <target>
```
- `ldap-search`: Extracts information from LDAP.
- `ldap-rootdse`: Fetches LDAP domain root details.

For **Active Directory enumeration**:
```bash
nmap -p 389,636 --script=ldap-search --script-args=ldap.qfilter='(objectClass=*)',ldap.base='dc=example,dc=com' <target>
```

---

### **6. DNS (Port 53)**
```bash
nmap -p 53 --script=dns-zone-transfer --script-args=dns-zone-transfer.domain=<target_domain> <target>
```
- `dns-zone-transfer`: Checks if a DNS zone transfer is allowed.

For **subdomain enumeration**:
```bash
nmap -p 53 --script=dns-brute <target>
```

---

### **7. SMTP (Port 25, 587, 465)**
```bash
nmap -p 25,587,465 --script=smtp-commands,smtp-enum-users,smtp-vuln* <target>
```
- `smtp-commands`: Lists supported SMTP commands.
- `smtp-enum-users`: Tries to enumerate users.
- `smtp-vuln*`: Checks for SMTP-related vulnerabilities.

---

### **8. MySQL (Port 3306)**
```bash
nmap -p 3306 --script=mysql-info,mysql-users,mysql-empty-password <target>
```
- `mysql-info`: Extracts MySQL version and details.
- `mysql-users`: Attempts to enumerate MySQL users.
- `mysql-empty-password`: Checks for accounts with no passwords.

---

### **9. MSSQL (Port 1433)**
```bash
nmap -p 1433 --script=ms-sql-info,ms-sql-empty-password <target>
```
- `ms-sql-info`: Extracts SQL Server details.
- `ms-sql-empty-password`: Checks for weak credentials.

For **brute-forcing**:
```bash
nmap -p 1433 --script=ms-sql-brute <target>
```

---

### **10. RDP (Port 3389)**
```bash
nmap -p 3389 --script=rdp-enum-encryption,rdp-vuln-ms12-020 <target>
```
- `rdp-enum-encryption`: Checks for RDP encryption support.
- `rdp-vuln-ms12-020`: Detects MS12-020 vulnerability.

---

## **Aggressive Scan for Multiple Ports**
If you want a **full aggressive scan** with scripts and OS detection:
```bash
nmap -p 21,22,25,53,80,139,443,445,3389 -A <target>
```
- `-A`: Enables OS detection, version detection, script scanning, and traceroute.

---

## **Conclusion**
Different **Nmap commands** are used for different known ports, depending on the service running on them. For deeper enumeration, using **Nmap scripts (`--script`)** tailored for each port can help find vulnerabilities and gather more information.
