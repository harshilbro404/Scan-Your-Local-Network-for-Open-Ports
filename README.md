# Scan-Your-Local-Network-for-Open-Ports
Task 1: Scan Your Local Network for Open Ports

Overview
This project involves performing a network reconnaissance of my local network using Nmap. The goal is to identify connected devices, open ports, and running services, analyze potential security risks, and document the findings.

Repository Structure
CopyRun
Task1-PortScan/
├─ README.md
├─ scripts/
│  └─ scan.sh
├─ results/
│  ├─ scan_results.txt
│  └─ scan_results.xml
├─ screenshots/
│  ├─ nmap_output.png
│  └─ wireshark_capture.png
└─ LICENSE


Prerequisites
A computer with administrator or root access.
Nmap installed (https://nmap.org/download.html)
(Optional) Wireshark installed (https://www.wireshark.org/)
Git and a GitHub account
Step-by-step Instructions
1. Verify Nmap Installation
CopyRun
nmap --version
Ensure Nmap displays its version info, confirming installation.


2. Find Your Local IP and Network Range
Use your system's network command:

Windows: ipconfig
Linux/Mac: ifconfig or ip a
Suppose your IP is 192.168.0.105 with a subnet mask 255.255.255.0. Your network range would typically be 192.168.0.0/24.



3. Run a TCP SYN Scan (Stealth Scan)
CopyRun
nmap -sS 192.168.0.0/24 -oN results/scan_results.txt
-sS: TCP SYN scan
-oN: Save output in normal text format
Optional: Perform version detection and OS identification

CopyRun
nmap -sS -sV -O 192.168.0.0/24 -oN results/scan_results_with_services.txt


4. Save Scan Results in XML Format
CopyRun
nmap -sS 192.168.0.0/24 -oX results/scan_results.xml



5. (Optional) Capture Packets with Wireshark
Launch Wireshark and select the network interface.
Start capturing packets.
Run the Nmap scan.
Stop capturing and save the screenshot as screenshots/wireshark_capture.png or the capture file as .pcap.
Note: Wireshark will show the SYN packets sent during the scan, providing insights into network activity.

6. Analyze Results
Open results/scan_results.txt to review detected devices, open ports, and services. For each device, note:

IP address
Hostname (if available)
Open ports and associated services
Potential security concerns (e.g., exposed services, outdated software)
Create a summary table like the example below to document findings:

IP Address	Hostname	Open Ports (Port/Service)	Likely Service	Risk Level	Recommendations
192.168.0.1	router.local	22/ssh, 80/http, 443/https	Router admin, SSH	Medium	Disable SSH if not needed; update firmware; strong password
192.168.0.105	Desktop-PC	3389/rdp, 21/ftp, 8080/http-alt	Windows Remote Desktop	High	Close unused ports; update OS and services; enable firewall



Example Nmap Output Snippet
CopyRun
Nmap scan report for 192.168.0.1
Host is up (0.0031s latency).
PORT    STATE SERVICE
22/tcp  open  ssh
80/tcp  open  http
443/tcp open  https

Nmap scan report for 192.168.0.105
Host is up (0.0054s latency).
PORT      STATE SERVICE
3389/tcp open  ms-wbt-server
21/tcp   open  ftp
8080/tcp open  http-proxy
