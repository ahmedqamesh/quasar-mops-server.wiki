MoPS Hub should manage a large number 32  individual CAN buses to the MOPS chips
Task: 
1. Control the readout of the MOPS chips. 
2. Aggregate measurements from the MOPS chips. 
3. Send out all measurements to DCS control station.
## login using *SSH* as a root user.:
When a secure SSH connection is established, a shell session will be started, and you will be able to manipulate the server by typing commands within the client on your local computer.
1. check the IP address of the Zedboard in your terminal`ping 132.195.109.26`, if it is responding, you should get a message as the following 
> PING 132.195.109.26 (132.195.109.26) 56(84) bytes of data. <br />
64 bytes from 132.195.109.26: icmp_seq=1 ttl=64 time=0.173 ms <br />
64 bytes from 132.195.109.26: icmp_seq=2 ttl=64 time=0.200 ms <br />
64 bytes from 132.195.109.26: icmp_seq=3 ttl=64 time=0.170 ms <br />
2. Run `ssh root@132.195.109.26`.

## login using [picocom-](https://centos.pkgs.org/7/epel-x86_64/picocom-2.2-2.el7.x86_64.rpm.html) minimal dumb-terminal emulation program: 
1. Find Port Number on Linux by Opening a terminal and type: `ls -l /dev/ttyA*`.
2. Use [picocom-](https://centos.pkgs.org/7/epel-x86_64/picocom-2.2-2.el7.x86_64.rpm.html) minimal dumb-terminal emulation program as an interactive tool to login. Run:<pre><code>sudo picocom /dev/ttyACM0 -b 115200 -l -r</code></pre>
**Note**: the port number in my case here is `/dev/ttyACM0`.
There are several commands that can be used to display info about the device itself
*  list  available devices<pre><code>mmc list</code></pre>
> sdhci@e0100000: 0 (SD) <br />
mmc info - display info of the current MMC device <br />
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
* To Open a device(interface) you need to show or set current mmc device:<pre><code>mmc dev</code></pre>
> switch to partitions #0, OK <br />
mmc0 is current device <br />

* Lists available partition on current mmc device<pre><code>mmc part</code></pre>
> Part	Start Sector	Num Sectors	UUID		Type <br />
  1	2048      	204800    	d4bec3a6-01	06 Boot <br />
  2	206848    	30909440  	d4bec3a6-02	83 <br /> 

**For example**: To access  partition 2 On device 0 use<pre><code>ls mmc 0:2</code></pre>

3. Start the application by running the command<pre><code>go addr - start</code></pre>
4. Run the operating system [The operating system Centos7]:
a. you can login as a **root** user :<br/>
by entering the login: **root** and Password **centos**
b. as a normal user, in that case you will need to create your user name [e.g **dcs**] and password from the root login (RECOMMENDED)

# Software: 
**FPGA part**:<br />
The CAN logic for the CAN communication on the FPGA is avalable on  [MOPSHub](https://gitlab.cern.ch/Wuppertal/mopshub)<br />
**Processor part(with Linux system CentOS7 Kernel 4.14.0-xilinx on an armv7l)**:<br />
We are running a **On CentOS7** Linux system on the processor part of the board
1. **Installing yum Libraries**
yum is the primary tool for getting, installing, deleting, querying, and managing Red Hat Enterprise Linux RPM software packages from official Red Hat software repositories, as well as other third-party repositories.
* **Update the environment**:<br />
In order to make sure that we are working with the most up to date environment possible in terms of our packages, we can run the following command<pre><code>yum update -y</code></pre>
* **Installing Python Libraries**:<br />
Python 2.7 is the default Python version in your current CentOS7. **Python2.7** version can’t be removed as other applications depend on it (even **yum** itself).<br /> 
In order to install **python3.6** is run the following command.<pre><code>yum install python3</code></pre>Now, set the python environment to **python3.6**<pre><code>sudo ln -fs /usr/bin/python3.6 /bin/python</code></pre>Since **yum** itself does not support Python3. You can edit the file <code>/usr/bin/yum</code> using the command <code>vi /usr/bin/yum</code>.<br />Change the line<code>/usr/bin/python</code>to<code>/usr/bin/python2</code>in first line. Thus you can run the command yum by Python2 instead of Python3.

2. **Installing Miniconda Python**:<br />
* Download and install Miniconda by following this link:[Miniconda installer archive](https://repo.anaconda.com/miniconda/)<br />
**Note**: We strongly recommend installing armv7l version which is suitable for 32 bit processor [e.g [Miniconda3-3.16.0-Linux-armv7l.sh](https://repo.anaconda.com/miniconda/Miniconda3-3.16.0-Linux-armv7l.sh)].<pre><code>wget https://repo.anaconda.com/miniconda/Miniconda3-3.16.0-Linux-armv7l.sh
bash Miniconda3-3.16.0-Linux-armv7l.sh -p $HOME/Installation/miniconda</code></pre>If the directory<code>$HOME/Installation/miniconda</code>already exists, add the optional argument<code>-p</code> is to define the installation <code>prefix/path</code>.<br />
After the installation is done, Open a console and type one by one:<pre><code>conda update conda
conda update all</code></pre> conda is now installed!
To install a new package<pre><code>conda install [package name]</code></pre>
*  **Installing Python Packages using Minconda**<br />
First: we need to add the [Berryconda](https://github.com/jjhelmus/berryconda) package manager by jjhelmus (kind of an up-to-date version of the armv7l version of Miniconda) this will help installing missing packages in **linux-armv7l** channels using the command<pre><code>conda config --add channels rpi</code></pre>Now the next libraries are required:<pre><code>conda install python=3.6 bitarray contextlib2 cython ipython matplotlib mock nose numba numpy pyqt pyserial pytables pyyaml pyzmq qtpy scipy</code></pre>

3. **Installing Pip Package**
Once you’ve confirmed that Python is correctly installed, you can proceed with installing Pip.
* Download [get-pip.py](https://bootstrap.pypa.io/get-pip.py) to a folder on your computer [Alternatively, <code>you can use curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py"</code> ].
* Open a command prompt and navigate to the folder containing get-pip.py.
* Run the following command:<pre><code>python get-pip.py</code></pre>Pip is now installed!
To install a new package<pre>pip install [package name]</pre>
* **Installing Python Packages**<pre>pip install lxml tqdm kafe seaborn aenum verboselogs qtawesome coloredlogs termcolor progressbar-latest pyvisa pyvisa-py pyqtgraph</pre>
# Documentation
1. [zynq-setup-flow-vivado](https://de.slideshare.net/shtaxxx/debian-linux-on-zynq-setup-flow-vivado-20154)

