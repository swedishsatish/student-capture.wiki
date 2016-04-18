# File System Research Report
## MooseFS
MooseFS is a network distributed file system. It spreads data over several servers which are visible to a user as one resource.

MooseFS uses a master server that stores metadata for every file in the system.  (information on size, attributes and file location(s), including all information about non-regular files, i.e. directories, sockets, pipes and devices)

Chunk servers are connected to the master server. These servers will store data files and synchronize with each other.

![](https://raw.githubusercontent.com/student-capture/student-capture/master/img/mooseRead.png)

![](https://raw.githubusercontent.com/student-capture/student-capture/master/img/mooseWrite.png)

### Why MooseFS?
MooseFS uses multiple chunk servers to split files into “chunks”. The chunks are distributed over multiple servers which allows for even distribution of files as well as optimal bandwidth. This prevents single servers to be overloaded if a certain popular file is on it, instead the file will be divided into chunks on multiple servers. 

### Problems with MooseFS
Because MooseFS divides files into chunks and distributes across multiple servers, if one chunk server crashes it can cause big damage. This could possibly be fixed by backing up hard drives on the servers, possibly by using RAID 1 (Mirrors the content of one harddrive to another one). But we are still not sure if this is possible.

### Installation
#### Preparation
Add the MooseFS key as a trusted key in order to authenticate the MooseFS packages:  
`wget -O - http://ppa.moosefs.com/moosefs.key | apt-key add -`  
Add the given version to a file called `/etc/apt/sources.list.d/moosefs.list`. You can either create the file manually or just run the command below.  
**Debian** version *8.0 Jessie*, replace `Jessie` with your version if you're running something else.  
`echo "deb http://ppa.moosefs.com/stable/apt/debian/jessie jessie main" > /etc/apt/sources.list.d/moosefs.list`  
**Ubuntu** version *14.04 LTS Trusty*, replace `trusty` with your version if you're running something else.  
`echo "deb http://ppa.moosefs.com/stable/apt/ubuntu/trusty trusty main" > /etc/apt/sources.list.d/moosefs.list`  
Finally run `apt-get update`.
#### Master
    apt-get install moosefs-master
    apt-get install moosefs-cli
#### Chunkserver
    apt-get install moosefs-chunkserver
#### Metalogger
    apt-get install moosefs-metalogger
#### Client
    apt-get install moosefs-client

### Setup
#### Master
Only one **Master** server is needed in the system. It keeps track of where the files are distributed on the **Chunkserver**s and what **Client**s are allowed to reach the file system.

1. Edit the `/etc/hosts` file and add a row so that `mfsmaster` points to your IP-address. On this format: `192.168.1.1 mfsmaster ` where `192.168.1.1` is your IP.  
2. Start the **Master** by issuing `/usr/sbin/mfsmaster start`.  
3. Start the monitoring with `/usr/sbin/mfscgiserv` which means you can now check the status of the system on `http://192.168.1.1:9425` in a web browser where `192.168.1.1.` is the IP of the **Master** server.  

#### Chunkserver
The **Chunkserver** is where the files are actually stored. Adding a **Chunkserver** is simple and thus makes the file system easily horizontally scalable.

1. Create a dedicated partition for the **Chunkserver**, in this example located in `/mnt/mfschunks1`.  
2. Edit the file `mfshdd.cfg` in `/etc/mfs/` and define the location(s) of the chunk storage in the following format: `/mnt/mfschunks1` 

#### Metalogger
The **Metalogger** is used to back up the meta data from the **Master** in order to quickly set up a replacement if the **Master** fails.  

1. TODO


#### Client
The **Client** is used to retreive and store the files in the file system.

1. Create a directory to use as the virtual file system, `mkdir -p /mnt/mfs` for example.  
2. Edit your `/etc/hosts` file and add the row `192.168.1.1 mfsmaster` where `192.168.1.1` is the ip of the **Master**.  
3. On the **Master** server edit the file `/etc/mfs/mfsexports.cfg` and add an entry for the new **Client** on the format `192.168.1.2/24 / rw,alldirs,maproot=0` where `192.168.1.2/24` is the **Client** IP.  
4. Restart the **Master** server by first issuing `/usr/sbin/mfsmaster stop` and then `/usr/sbin/mfsmaster start`.  
5. Start the **Client** by issuing `/usr/bin/mfsmount /mnt/mfs -H mfsmaster`.

### Security:  
General security for file system and server:  
https://www.digitalocean.com/community/tutorials/7-security-measures-to-protect-your-servers  
https://www.digitalocean.com/community/tutorials/an-introduction-to-securing-your-linux-vps  
http://www.cyberciti.biz/tips/linux-security.html  
http://www.tecmint.com/linux-server-hardening-security-tips/  

Filesystem encryption: dm-crypt/luks for linux  
Tutorial:https://help.ubuntu.com/community/EncryptedFilesystemHowto  
Disk:   
this is Overkill, not all the files must be encrypted, for example teacher videos?    
There may be some impact on the performance if the whole drive is encrypted but more   
Secure. The other big negative thing about encrypting the drive is that it is hard to restore   
the data if somethings goes wrong, but there is not a problem because we have to use   
backups on the data.  
      
https://wiki.archlinux.org/index.php/Dm-crypt/Drive_preparation  
First of all secure erasure of the hard disk drive and overwrite the drive with random data,   
then when the encrypted files is inserted to the drive it is almost impossible for   
a hacker to distinguish what data that is the file.  

File:   
[7 ways to encrypt a file in linux](http://www.tecmint.com/linux-password-protect-files-with-encryption/)  
Affects performance, maybe same way as disc encryption.  
There are several ways to encrypt a file in linux, One example is GnuPG.  
To make it more secure it is safer to have a file with the encryption key stored and   
encrypted on the drive, then when the system want to access a file it have to decrypt the   
encrypted key with a master key to decrypt the file. This makes it harder for   
hackers to just have a password generator and try all combinations.   

  
GnuPG Example:  

Install GnuPG:   
    $ sudo apt-get install gnupg  
    # yum install gnupg  
  
Encrypt file:  
    $ gpg -c ~/yourFile.txt  
It will prompt for a password that you have to repeat to encrypt the file.  
Then a copy of the file is created but encrypted and in gpg format.  
  
Decrypt file  
    $ gpg ~/yourFile.txt.gpg  
It will prompt for the password to decrypt it.   
If the password is correct then the file will be decrypted.  

![Security Overview](https://raw.githubusercontent.com/student-capture/student-capture/master/img/Screenshot%20from%202016-04-13%2013%3A03%3A56.png)  

----------------------------------------------------------------------------------------------------------------------  
More security  
----------------------------------------------------------------------------------------------------------------------  
SSH keys:  
More secure, so that only the server can access the files from the file-system.  

SFTP instead of FTP:  
More secure, using the same base as security protocol as ssh.  

Firewall:  
Only accept HTTP or SQL, don’t accept data from other ports.  
Example for unix/linux system: UFW firewall  
HTTP (port 80)  
MySQL (port 3306)  
  
Update often:  
Always be updated when new updates for firewall and other programs, may fix security holes and protect from new threats.  

Download/install:  
Always be sure when downloading new software, take from official site, is it necessary to download? And what ports is it using, may be holes in the program.  

Ports:  
Close all ports that isn't used, more secure if the system isn't listening on other ports.  
Check what ports the programs are using to minimize them (open ports).  

Root login:  
Disable root login after configuring sudo access. Popular target for hackers and malware.  

malware:  
Search often for malware in the system to be sure if something exists that should not.  

Boot:  
Disable programs that start when system boots, to make it more secure from holes in programs, and of course faster system.

X Windows:  
Disable to make it little more secure from other users.  

Integrity checking:  
Very good way to detect local (and also network) attacks on your system is to run an integrity checker like Tripwire, Aide or Osiris.  

Turn off ipv6:  
If the ipv6 protocol isn't used then disable it, the less things open the more secure it is.  

Secure open ssh: http://www.cyberciti.biz/tips/linux-unix-bsd-openssh-server-best-practices.html  

File permissions!!  

Backup:   
3 times a week depending on how often the files is stored and so on.  

USB:  
Restrict usb access so that copying files onto usb is not allowed.  

Network security:  
Ignore ICMP or Broadcast Request.  

