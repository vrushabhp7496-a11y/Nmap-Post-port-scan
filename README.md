### In previous repo of Nmap we have seen 
- Nmap
- Nmap basic port scan
- Nmap advanced port scan

### Now we will see **Nmap post posrt scan**
- Here we will see following things
  1. Detect OS
  2. Detect version
  3. Traceroute
  4. script
  5. write output

 ### Lets start :

 ---

 1. Detect Version :
- once nmap discover the open ports its essential to know which service and version of that service running on that port for further steps.
- command for version detection is : nmap -sV target
- version detection is essential because
  1. To check the vulnerabilities if that particular version have
  2. Exploitation
  3. Asset management
  4. Penetration testing
- nmap version detection needs to do TCP 3 way handshake to know the version;without handshake nmap cannot discover the version of the running service.
- for aggressive version detection command is : -sv --version-intensity9
- for light version detection command is : -sv --version-intensity0 

 ---

 2. Detect OS :
- Nmap can detect operaating system of target system
- Command for os detection is : nmap -sS -O target
- nmap cannot tell accurate OS but in 95% cases nmap tell exact os
- Nmap sends different types of packets and comaper their response in databse and show which os is running on target system
- Os detection is important because
   1. Exploit selection
   2. Privileage escalation
   3. Vulnerability assessment
   4. network mapping
   5. Forensics
- It is always recommanded to use os detection while scanning with nmap.

---

3. Traceroute :
- If we wnat to know route between nmap and target system just add Traceroute command
- Command is : nmap -sS --traceroute target ip
- It is essential because we will know following points
  1. To know how many routers are present between nmap and netwrok
  2. To check exact latency
  3. To check which router is dropping packet
  4. To check if any firewall is blocking path
  5. Network mapping

---

4. Script :
- Script is piece of code designed to execute the specific task
- Nmap contains default scripts upto 600.
- we can choose script according to our case of use.
- command for scripting is : nmap --script <script-name> <target>
- Nmap scripts are designed gor tasks like brute force,infornmation leak or to detect vulnerability.
- Every script is designed for specific purpose
- i have added types od scripts and their explaniation in table below

---

# 🧩 Nmap Scripting Engine (NSE) – Complete Categories Guide


---

## 📋 Complete NSE Categories Table

| Category | What It Does | When to Use | Example Script |
|----------|--------------|-------------|----------------|
| **`auth`** | Authentication-related weaknesses (default credentials, anonymous access) | Checking if services have weak or default authentication | `http-auth`, `mysql-empty-password` |
| **`broadcast`** | Sends broadcast probes to discover hosts on local network | Discovering devices without scanning each IP individually | `broadcast-dhcp-discover`, `broadcast-ping` |
| **`brute`** | Brute-force attacks (username/password guessing) | Testing weak passwords on SSH, FTP, HTTP, etc. | `ssh-brute`, `http-form-brute`, `ftp-brute` |
| **`default`** | Safe, commonly used scripts (runs with `-sC` flag) | Quick reconnaissance without risky operations | `smb-os-discovery`, `ssh-hostkey` |
| **`discovery`** | Finds hidden services, databases, and network information | Discovering additional attack surface | `smb-enum-shares`, `dns-zone-transfer` |
| **`dos`** | Checks for Denial of Service vulnerabilities | Identifying services that can be crashed | `smb-flood`, `http-slowloris-check` |
| **`exploit`** | Actively exploits vulnerabilities | Gaining access (use only in authorized labs) | `eternalblue-ms17-010`, `http-shellshock` |
| **`external`** | Uses external services (Shodan, VirusTotal, whois) | Gathering OSINT data about the target | `whois`, `http-google-email` |
| **`fuzzer`** | Sends random/unexpected input to find crashes | Finding input validation bugs | `dns-fuzz`, `http-unsafe-output-escaping` |
| **`intrusive`** | Aggressive scripts that may crash or harm the target | Deep testing (only in your own lab) | `http-form-brute`, `http-enum` |
| **`malware`** | Checks for malware infections or backdoors | Detecting compromised systems | `smb-check-vulns`, `http-malware-host` |
| **`safe`** | Non-intrusive scripts – no risk of crashing the target | Scanning production environments | `ssh-hostkey`, `ssl-cert` |
| **`version`** | Improves service version detection (`-sV`) | Getting accurate software versions | `ssl-enum-ciphers`, `skypev2-version` |
| **`vuln`** | Detects known vulnerabilities (CVEs) | Identifying unpatched systems | `smb-vuln-ms17-010`, `http-vuln-*` |

---

## 🛠️ Most Important Scripts (Must-Know)

| Script Name | Category | Port | Purpose |
|-------------|----------|------|---------|
| `smb-vuln-ms17-010` | vuln | 445 | EternalBlue vulnerability check |
| `smb-enum-shares` | discovery | 445 | List Windows SMB shares |
| `smb-os-discovery` | default | 445 | Detect Windows OS version |
| `ssh-brute` | brute | 22 | SSH password brute force |
| `http-enum` | discovery | 80,443 | Find hidden web directories |
| `http-vuln-*` | vuln | 80,443 | Web vulnerability detection |
| `ssl-enum-ciphers` | version | 443 | Enumerate SSL/TLS ciphers |
| `dns-brute` | brute | 53 | DNS subdomain brute force |
| `whois` | external | 43 | Domain ownership information |

---
  

  
