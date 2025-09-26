# Hello, I'm Tien Tran, a cybersecurity student at the Community College of Philadelphia
<a href="http://linkedin.com/in/tien-tran-8414312b1"><img src="https://img.shields.io/badge/-LinkedIn-0072b1?&style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="https://www.youtube.com/@TienTran-cyber"><img src="https://img.shields.io/badge/-YouTube-FF0000?&style=for-the-badge&logo=youtube&logoColor=white" /></a>


# Cisco Packet Tracer SSH Lab 

This repo documents a hands-on **Cisco Packet Tracer lab** where I configured **SSH (Secure Shell)** between two Cisco 1841 routers.  
It’s part of my journey to master **CompTIA Network+** and build toward **CCNA**. 

---

## Why SSH?
- Uses **TCP port 22**
- Encrypts both logins & commands
- Safer replacement for Telnet

---

## Lab Topology
- **2 x Cisco 1841 Routers**  
- Connected via crossover cable on `fa0/0`  
- IPs:  
  - Router1 → `192.168.1.1 /24`  
  - Router2 → `192.168.1.2 /24`  

---

## Step-by-Step Configuration

### 1. Basic Setup
```bash
enable
configure terminal
hostname R1
interface fa0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit

(Repeat on R2 with 192.168.1.2)

Verify:

show ip interface brief
ping 192.168.1.2

2. Enable SSH
ip domain-name example.com
crypto key generate rsa
  # Choose 2048
ip ssh version 2

3. Create Local User
username admin secret StrongP@ssw0rd

4. Configure VTY Lines
line vty 0 15
 transport input ssh
 login local

5. Harden Security (Optional)
ip ssh authentication-retries 2
ip ssh time-out 120
service password-encryption
enable secret MyStrongEnablePw

6. Test SSH

From Router1 → Router2:

ssh -l admin 192.168.1.2

Verification Commands
show ip ssh
show running-config | section line vty
show crypto key mypubkey rsa

Key Takeaways

Always use SSHv2 instead of Telnet.

Use username ... secret with login local for stronger security.

Consider ACLs to restrict management access in real environments.
