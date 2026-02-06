# Defensive-Security-Lab-Splunk-Based-Threat-Detection

## Objective ##
  - The objective of this project was to design and build a hands-on SOC analyst lab to understand how real-world cyber attacks generate security logs and how those logs are detected, analyzed, and classified using a SIEM. Using a virtual machine in a virtualized environment, I simulated both attacker and defender roles to gain practical experience with threat detection, log ingestion, and incident analysis. This project focused on configuring a network of virtual machines consisting of a Windows system, a Ubuntu Linux server running Splunk SIEM, and a Kali Linux attacker machine. The lab was designed to replicate common enterprise environments where security teams must monitor internal network activity and respond to suspicious behavior.

## TOOLS USED ###

 **VirtualBox** - Used to create and manage a 3 virtual machine lab environment simulating the internal network

 **Splunk Enterprise(Free version)** - Used as the SIEM platform for log ingestion, indexing, searching, and security event analysis
 
**Splunk Universal Forwarder** - Installed on Windows and Linux systems to forward system, authentication, and firewall logs to the Splunk SIEM

**Windows Virtual Machine** - Used as the "victim" machine that would be attacked by the attacker machine

**Kali Linux** - Used as the attacker machine to generate reconnaissance and credential access activity

**Ubuntu Linux VM** - Used as the machine that would have the SIEM and monitor activity from the Windows and Kali Linux VM

**Nmap** - Used to simulate network reconnaissance and service discovery against the Windows target system

**Hydra** - Used to simulate SSH brute-force authentication attempts for credential access detection

**Windows Firewall with Advanced Security** - Configured on Windows VM and Ubuntu Linux VM to log inbound and outbound network traffic for detection and analys

## Networking & Analysis ##

**TCP/IP Networking** - Used to analyze source/destination IPs, ports, and protocols in Splunk events

**DNS** - Observed and analyzed DNS queries (UDP port 53) during normal system and scan activity

**SSH** - Used as a secure remote access protocol and as a target for brute-force detection

## What Ive Learned ##
This project was challenging to set up, but it turned into a valuable learning experience. I had a lot of fun working through the challenges and putting myself in the mindset of a hacker, a SOC analyst, and a victim to better understand each perspective.

**SIEM Deployment & Log Ingestion** - Learned how to deploy Splunk as a SIEM and configure Windows and Ubuntu Linux systems to forward and ingest logs, to make sure there was visibility across multiple endpoints.

**Attack Detection Through Logs** - Observed how common attacks like Nmap scans and SSH brute-force attempts generate recognizable patterns in authentication, firewall, and network logs.

**Endpoint & Network Visibility** - Learned how different operating systems log security events and how source IPs, destination ports, and protocols appear during attacks.

**Troubleshooting & Configuration** - Resolved real-world issues involving networking, firewall rules, permissions, and forwarder connectivity to ensure accurate log collection.

**SOC Investigation Skills** - Practiced using SPL searches to investigate suspicious activity and map observed behavior to MITRE ATT&CK techniques.


------------LAB SETUP--------------------------------

The first part of the lab was installing Oracle VirtualBox and then on, adding a Windows VM, a Ubuntu Linux VM and a Kali Linux VM. The idea was that the Ubuntu server would be one that would host the SIEM (Splunk) so that we could view all of the logs coming in from the Windows VM which is our victim while we attack that machine from our Kali linux VM. After we install all of these VMs, in the settings go to network and make sure all of them have 2 adapters, adapter one on the internal network so all of the VMs are connected to each other and can ping each other and adapter 2 so that they can connected to the internet and can update and download software as needed.

For convienince, i set all of the addresses of the VMs to be similiar so i could ping them and know which one is which. For the Kali linux VM i changed the address to 10.10.10.40 using the command - sudo nano /etc/network/interfaces 
<img width="636" height="361" alt="image" src="https://github.com/user-attachments/assets/48210b0a-fc32-4713-b89c-94d01a1b0f25" />

For the Ubuntu Linux server, i changed the address to 10.10.10.30 using the command sudo nano /etc/netplan/01-network-manager-all.yaml
<img width="327" height="139" alt="image" src="https://github.com/user-attachments/assets/572278a9-0b15-4009-8b2b-4c986e49c910" />

For the Windows VM, i went to settings > network settings and manually changed the address from there.

KALI - 10.10.10.40 - WINDOWS 10.10.10.50  - UBUNTU LINUX - 10.10.10.30

After all of the Static IP addresses for the VMs were set, i pinged each machine from each server to make sure that they were connected and could communicated with each other. For example, from the Kali machine i pinged the Windows and Ubuntu Machine. From the Windows Machine, i pinged the Kali and Ubuntu Machine and from the Ubuntu Machine, i pinged the Kali and Windows Machine. 
<img width="707" height="444" alt="image" src="https://github.com/user-attachments/assets/1a386757-467a-4966-9f30-d5be1864144a" /> , <img width="497" height="414" alt="image" src="https://github.com/user-attachments/assets/b517e180-848a-4506-bc3a-d3efdd31a5dc" />

<img width="569" height="345" alt="image" src="https://github.com/user-attachments/assets/135c7c62-4a8b-4798-ac6b-98a510694d64" />

Now that i know that all of the VMs are connected, i installed Splunk using the command - wget -O splunk-9.deb "https://download.splunk.com/products/splunk/releases/9.3.0/linux/splunk-9.3.0-7bccd8339c0f-linux-2.6-amd64.deb"

After accessing Splunk, i installed Splunk Universal forwarder on the Windows VM then used commands sudo ufw allow 8000/tcp and sudo ufw allow 9997/tcp. These commands configure the firewall to send logs to Ubuntu's Splunk on port 9997. 

In Splunk Web server i went to Settings > Data Inputs > Forwarded Data > to verify its receiving logs.

<img width="1085" height="560" alt="image" src="https://github.com/user-attachments/assets/5d07775b-203f-4e9c-b246-5fcab403275b" />

added rules to the firewall to allow pings to come in when the firewall is up


In the Windows VM, in Powershell, the command - netsh advfirewall firewall add rule name="Splunk Outbound 9997" dir=out action=allow protocol=TCP remoteport=9997 - makes sure the forwarder can send logs to Ubuntu Splunk Server

On the Ubuntu Server, i added port 9997 so that Splunk can now listen for incoming forwarder traffic
<img width="1199" height="109" alt="image" src="https://github.com/user-attachments/assets/6ff44f4d-e04c-485f-8de6-7eebd25c9c18" />

Ubuntu doesnt include the netstat command so to install it, use the command "sudo apt install net-tools -y" .Using "sudo netstat -tulnp", you can check to see if splunk is listening on port 9997. Which it is.
<img width="1021" height="95" alt="image" src="https://github.com/user-attachments/assets/22d77f6c-9379-4bbf-a335-e6a015892b37" />

next we are going to tell the ubuntu vm which is our splunk indexer, where to send the logs.The ip on my ubuntu VM is 10.10.10.30. On the Windows VM, change directories to the splunk forwarder directory and add the ubuntu indexer as a forward target.
<img width="1018" height="53" alt="image" src="https://github.com/user-attachments/assets/3bc70276-b4b2-4882-9992-f989d7e0b2c4" />

while verifying the connection, i see that its inactive. im going to allow the firewall on the ubuntu VM to allow the 9997 port.
<img width="698" height="98" alt="image" src="https://github.com/user-attachments/assets/756bfae6-97f7-47e7-ace1-863f9219182d" />

i then started splunk  then verifyied that the forwarder is connected
<img width="524" height="137" alt="image" src="https://github.com/user-attachments/assets/130195b2-4aca-4a4d-a157-4a26ebe5bb55" />
<img width="1224" height="764" alt="image" src="https://github.com/user-attachments/assets/aec4daee-e3dc-4d25-9231-5efa780df9dc" />
when i go to splunk and seach the network logs, i see input coming in but its only from the splunk server and not the windows vm.its showing me that host = justin-VirtualBox
source = /opt/splunk/var/log/splunk/...
sourcetype = splunkd, splunkd_access, metrics, etc. I have to go to the windows vm and add windows event logs so that it will monitor ALL logs


After during some research, I found that the problem was that i was running Splunk Universal Forwarder 10.0.1, not Splunk Enterprise. I went to WIndows PowerShell on the windows VM, created a file called inputs.conf and added a configure to fix to the problem.
<img width="831" height="585" alt="image" src="https://github.com/user-attachments/assets/9ae5f502-6876-4cf7-9cb8-7f2a9175f646" />

 After checking the Splunk logs, we can see that the windows VM (DESKTOP 50L4054) can now be viewed
<img width="1065" height="497" alt="image" src="https://github.com/user-attachments/assets/951c7583-17f5-4c85-acaf-a35585b6ae60" />

---------This is a key milestone in this project as the windows VM can now be seen through the SIEM on the Ubuntu VM. As of this point this is just a SIEM pipeline. The idea for this project was that the Windows VM would be an endpoint that generates logs like logins, failures and firewall events etc. while the Ubuntu VM would act as a log server that runs Splunk and lets you visualize events. Next is to add a Kali Linux VM that can simulate these attacks, create suspicious activity that gets logged on the windows VM-----------------------------------------------------------


-------------------------NMAP Scanning---------------------------------------

Now i am going to begin the "hacking" part of the project. I am going to replicate a simple nmap scan on the Windows VM from the Kali Linux VM to be seen on the Ubuntu VM which is where splunk is at. 
<img width="1289" height="261" alt="image" src="https://github.com/user-attachments/assets/0242dcbc-e651-4c2d-8b19-a25dc8e6956f" />


this is what an Nmap scan would look like from splunk
<img width="934" height="600" alt="image" src="https://github.com/user-attachments/assets/637217ae-f83b-4655-a2df-57163e7d4660" />


---------ANALYZING LOGS-----------------


Allow (ACTION) TCP (PROTOCOL )means that our Windows VM (10.10.10.50/SOURCE IP ) is sending logs to our Ubuntu VM (10.10.10.30/DESTINATION). The source port is 50611 and the Destination port is 9997 which is splunks recieving port.

Allow UDP 10.0.3.15 which is my Windows VM talking to my DNS Servers, 60743 is a source port on my windows vm and 53 is the destination port which is the DNS port 

DROP( Firewall blocked it)  TCP (PROTOCOL) 10.10.10.40( Kali Linux VM scanning ) 10.10.10.50 (Windows VM) port 135 (RPC) and 445 (SMB)


------------ALERT-------------------
For the purpose of the project, I was using the free version of Splunk. Splunk Free does not support real-time alerting. Instead, detection logic was implemented using SPL queries and saved searches to simulate SOC alert conditions.


--------------------- SSH Brute Force testing-------------------------------------

This is to simulate a ssh brute force attack so it can be seen on the SIEM. First on the Ubuntu VM, we are going to check and see if port 22 is open by using the command sudo ss -tulpn | grep 22. For the purpose of the simulation i am going to purposefully make sure its open and leave it open so that the attack can be done.

[SOURCE] - https://unix.stackexchange.com/questions/381122/grepping-only-ssh-connections-with-netstat#:~:text=I%20would%20approach%20it%20with%20this%20test:,the%20end%20of%20the%20field%20$%20.
<img width="1208" height="78" alt="image" src="https://github.com/user-attachments/assets/7f29cf3f-8ec4-4ed6-ba11-235a7ba43508" />

putting myself in the position of an attacker, on the Kali Linux VM, Which is the attacker VM, we can use nmap to see if port 22 is open so we can perform this ssh brute force attack
<img width="1246" height="193" alt="image" src="https://github.com/user-attachments/assets/0592740c-2b11-49be-aa07-4bb46b49faf4" />


once port 22 is scanned and iknow the port is open, i can continue on with the attack

Again for the purpose of the simulation, i have created a user called "testinguser"  to bruteforce against and the password is "password123" which is the most simple and predictable password

Next, to test the ssh connection, Im going to use the command 'ssh testinguser@10.10.10.30' to confirm the connection works
<img width="1054" height="486" alt="image" src="https://github.com/user-attachments/assets/cd80faac-3655-4a2b-b044-3d7701b3e695" />
<img width="1037" height="75" alt="image" src="https://github.com/user-attachments/assets/dbc3afb1-1251-45a0-b031-9b881eb04223" />

we can see that it worked becuase i am now the "testinguser" account that i created on the Ubuntu VM, on the Kali Linux VM.

[SOURCE] - https://www.cyberly.org/en/how-do-i-test-ssh-connectivity-to-a-server/index.html

Based on the information and documentation from the hydra github repository and kali linux documentation, i can do the command hydra -l testinguser -P /usr/share/wordlists/rockyou.txt ssh://10.10.10.40 -t 5   .  The wordlist rockyou.txt is a built in word list so that is something we can use but after realizing it has over 14 million words which would take forever to try all password combinations, I created a text file called passwords and with one of the lines being the password for the 'testinguser'  user from the Ubuntu VM and tried that file.

[SOURCE] - https://github.com/vanhauser-thc/thc-hydra
[SOURCE] - https://www.kali.org/tools/hydra/

<img width="1696" height="258" alt="image" src="https://github.com/user-attachments/assets/2e5d77bf-59a7-4174-98ef-746d38a0da80" />

you see that it works becuase it shows the testinguser and its password

<img width="932" height="238" alt="image" src="https://github.com/user-attachments/assets/1023676f-2377-454a-9c0b-1967ba006160" />

on the splunk logs, we can see that there is failed password attempts

<img width="938" height="123" alt="image" src="https://github.com/user-attachments/assets/4e3a989a-e66b-48c9-b24e-3fda7cd0b5ca" />

then when the password is cracked, there is the log that says its accepted

-------ANALYZING LOGS-----------------------------------------

For the failed attempts, the first part of this is the time stamp, 2026 - 01-10t02:03:10

justin-VirtualBox is the target machine

sshd[6080] and [6081] is the id

Failed Password for testinguser is showing that there was a failed attempt and testinguser was the user being attacked

from 10.10.10.40 which is my Kali Linux VM

port 46548 is the port being used by the attacker ( Kali linux VM)

ssh2 is the sshe protocol version

Now the same thing for the Accepted password except, it says accepted password and it shows port 46564 which since it has accepted the password created a new ssh session

-----------ALERTS----------------

 For the purpose of the project, I was using the free version of Splunk. Splunk Free does not support real-time alerting. Instead, detection logic was implemented using SPL queries and saved searches to simulate SOC alert conditions.
 
 ---------------------------------------------------------------------

------------------------MITRE ATT&CK Mapping---------------------------------------------------

<img width="794" height="157" alt="image" src="https://github.com/user-attachments/assets/64fc9409-537e-47dc-97a4-634cdc72e8d3" />

 
 























