#### Auto installation of dependencies

```sudo bash bootstrap.sh```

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

