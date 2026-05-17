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
- 
  

  
