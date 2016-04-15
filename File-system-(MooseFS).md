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