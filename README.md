# metasploitable2-SMB-Attack-Chain

# OVERVIEW 

SMB stands for the Server Message Block , which operates between ports 139 over NetBIOS and 445 Directly over TCP. It is commonly used for sharing resources between computers, especially on Windows networks

The exercise to be performed shows how an attacker can gain access to a device over a bad SMB version. 

# Disclaimer

Please do not re-construct the process on actual networks as it would go against the set up law. STAY ETHICAL !!

# 1 INFORMATION GATHERING

* Tools used :

* nmap

* ping

* Target :

* metasploitable2

* port 139,445 - SMB

* Attacker

* Kali Linux

The target was first pinged to see whether it would respond over the network by running  (ping -c 4 <target-ip)
After a successful ping with 0% packet loss nmap [network mapper] was then used to identify the specified port along with its services , the state of the port whether open, closed or filtered

(nmap -p139,445 -sV -sC <target-ip>)

* Results

* Port - 139/tcp State - open Service - netbios - ssn Version - Samba smbd 3.x - 4.x

* Port - 445/tcp State - open Service - netbios - ssn Version - samba smbd 3.0.20 - Debian

* smb security mode :

  * account used - guest
 
  * authentication level - user
 
  * challenge response - supported
 

# ENUMARATION


This meant I could then test the smb with the smbclient tool since a guest account can be used , just to test the scope of what could be done .

(smbclient -L //<target-ip>/ -N)

* Results :

  * sharename -print$  Type - Disk  Comment - Printer Drivers
 
  * sharename - tmp Type - Disk Comment - oh now!
 
  * sharename - opt Type - Disk Comment -
 
  * sharename - IPC$ Type - IPC Comment - IPC service samba 3.0.20
 
  * sharename - ADMIN$ Type - IPC Comment -

I then tried to gain access to one of the shares such as the tmp (smbclient //<target-ip>/tmp -N

After a successful entry i tried different commands such as to request for specific files in the  directory such as get <filename> but guest users are not authorized to get files but only view them

(smbmap -H <target - ip> ) was tested but failed 

# EXPLOITATION

I then used searchsploit to see whether the version had previous exploits (searchsploit samba 3.0.20)

