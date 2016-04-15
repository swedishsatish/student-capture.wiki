#File System Research Report
##MooseFS
MooseFS is a network distributed file system. It spreads data over several servers which are visible to a user as one resource.

MooseFS uses a master server that stores metadata for every file in the system.  (information on size, attributes and file location(s), including all information about non-regular files, i.e. directories, sockets, pipes and devices)

Chunk servers are connected to the master server. These servers will store data files and synchronize with each other.

![](https://raw.githubusercontent.com/student-capture/student-capture/master/img/mooseRead.png)

![](https://raw.githubusercontent.com/student-capture/student-capture/master/img/mooseWrite.png)

###Why MooseFS?
MooseFS uses multiple chunk servers to split files into “chunks”. The chunks are distributed over multiple servers which allows for even distribution of files as well as optimal bandwidth. This prevents single servers to be overloaded if a certain popular file is on it, instead the file will be divided into chunks on multiple servers. 

###Problems with MooseFS
Because MooseFS divides files into chunks and distributes across multiple servers, if one chunk server crashes it can cause big damage. This could possibly be fixed by backing up hard drives on the servers, possibly by using RAID 1 (Mirrors the content of one harddrive to another one). But we are still not sure if this is possible.