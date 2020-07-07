## Login using *SSH* as a root user.:
When a secure SSH connection is established, a shell session will be started, and you will be able to manipulate the server by typing commands within the client on your local computer.
1. check the IP address of the Zedboard in your terminal`ping 132.195.109.26`, if it is responding, you should get a message as the following 
> PING 132.195.109.26 (132.195.109.26) 56(84) bytes of data. <br />
64 bytes from 132.195.109.26: icmp_seq=1 ttl=64 time=0.173 ms <br />
2. Run `ssh root@132.195.109.26`.

## Login using [picocom](https://centos.pkgs.org/7/epel-x86_64/picocom-2.2-2.el7.x86_64.rpm.html)
[picocom](https://centos.pkgs.org/7/epel-x86_64/picocom-2.2-2.el7.x86_64.rpm.html)  is a minimal dumb-terminal emulation program.
1. Find Port Number on Linux by Opening a terminal and type: `ls -l /dev/ttyA*`.
2. Use [picocom](https://centos.pkgs.org/7/epel-x86_64/picocom-2.2-2.el7.x86_64.rpm.html) as an interactive tool to login. Run:<pre><code>sudo picocom /dev/ttyACM0 -b 115200 -l -r</code></pre>
**Note**: the port number in my case here is `/dev/ttyACM0`.
3. Start the application by running the command<pre><code>go addr - start</code></pre>
4. **Run the operating system [Centos7]:**<br/>
a. Login as a **root** user :<br/>
by entering the login: **root** and Password **centos**
b. Login as a normal user, in that case you will need to create a user name [e.g **dcs**] and password from the root login (**RECOMMENDED**)

## Important commands:
There are several commands that can be used to display info about the device itself (Before logging in into the Linux system)
*  list  available devices<code>mmc list</code><br />
> sdhci@e0100000: 0 (SD) <br />
mmc info - display info of the current MMC device<br />
Device: sdhci@e0100000 <br />
Manufacturer ID: 3 <br />
OEM: 5344 <br />
Name: SL16G  <br />
Tran Speed: 50000000 <br />
Rd Block Len: 512 <br />
SD version 3.0 <br />
High Capacity: Yes <br />
Capacity: 14.8 GiB <br />
Bus Width: 4-bit <br />
Erase Group Size: 512 Bytes <br />
* To Open a device(interface) you need to show or set current mmc device:<code>mmc dev</code><br />
* Lists available partition on current mmc device<code>mmc part</code><br />
* To access  partition 2 On device 0 use<code>ls mmc 0:2</code><br />