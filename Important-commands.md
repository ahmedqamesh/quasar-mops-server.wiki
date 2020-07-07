There are several commands that can be used to display info about the device itself (Before logging in into the Linux system)
* Lets list all the can connected<code>ip addr</code>
* List  available devices<code>mmc list</code><br />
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

## Set ipAddress 
* open the configuration file <code>/etc/sysconfig/network-scripts/ifcfg-eth0</code>.<pre><code>cd /etc/sysconfig/network-scripts/
vi ifcfg-eth0</code><pre />
* add the following lines<pre><code>DEVICE=eth0
BOOTPROTO=dhcp
ONBOOT=yes
</code><pre />
* Update the configurations, by typing the following lines in the terminal<pre><code>ifdown eth0
ifup eth0
Ifconfig</code><pre />