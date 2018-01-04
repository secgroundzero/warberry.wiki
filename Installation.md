#### Auto installation of dependencies

## First clone the report

```sudo git clone https://github.com/secgroundzero/warberry.git ```

```sudo bash setup.sh```

#### Manual Installation of dependencies

Optional: Change the hostname of the RaspberryPi to **WarBerry** 

```sudo nano /etc/hosts```

```sudo nano /etc/hostname```

Reboot the WarBerry for the changes to take effect

Optional: Create a directory under /home/pi

```sudo mkdir WarBerry```

Create the Results subdirectory in /WarBerry

```sudo mkdir Results```
 
Download WarBerry by cloning the Git repository:

```sudo git clone https://github.com/secgroundzero/warberry.git```


#### Dependencies

- sudo apt-get install nbtscan 
- sudo apt-get install python-scapy 
- sudo apt-get install tcpdump 
- sudo apt-get install nmap 
- sudo pip install python-nmap 
- sudo apt-get install python-bluez
- sudo pip install optparse-pretty
- sudo pip install netaddr
- sudo pip install urlib3
- sudo pip install ipaddress 
- sudo apt-get install ppp 
- sudo apt-get install xprobe2
- sudo apt-get install sg3-utils 
- sudo apt-get install netdiscover 
- sudo apt-get install macchanger 
- sudo apt-get install unzip
- sudo wget http://seclists.org/nmap-dev/2016/q2/att-201/clamav-exec.nse -O /usr/share/nmap/scripts/
 
#### Optional and Mandatory Tools for Post Exploitation. Install in ../WarBerry/Tools/ directory

- sudo git clone https://github.com/DanMcInerney/net-creds.git
- sudo apt-get install onesixtyone
- sudo apt-get install nikto
- sudo apt-get install hydra
- sudo apt-get install john
- sudo apt-get install bridge-utils
- sudo apt-get install w3af-console
- sudo apt-get install ettercap-text-only
- sudo apt-get install cryptcat
- sudo apt-get install ike-scan 
- sudo git clone https://github.com/sqlmapproject/sqlmap.git 
- sudo git clone https://github.com/CoreSecurity/impacket.git
- sudo git clone https://github.com/samratashok/nishang.git
- sudo git clone https://github.com/SpiderLabs/Responder.git
- sudo git clone https://github.com/PowerShellMafia/PowerSploit.git
- sudo git clone https://github.com/offensive-security/exploit-database.git
- sudo wget https://download.sysinternals.com/files/SysinternalsSuite.zip

- wget https://labs.portcullis.co.uk/download/enum4linux-0.8.9.tar.gz -O /home/pi/WarBerry/Tools/
- tar -zxvf enum4linux-0.8.9.tar.gz
- mv enum4linux-0.8.9 enum4linux

