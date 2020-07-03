MoPS Hub should manage a large number 32  individual CAN buses to the MOPS chips
Task: 
1. Control the readout of the MOPS chips. 
2. Aggregate measurements from the MOPS chips. 
3. Send out all measurements to DCS control station.

# Software: 
**FPGA part**:<br />
The CAN logic for the CAN communication on the FPGA is avalable on  [MOPSHub](https://gitlab.cern.ch/Wuppertal/mopshub)
**Processor part(with Linux system CentOS7)**:<br />
1. **Installing Miniconda Python**:<br />
First: Download and install Miniconda by following this link:[Miniconda installer archive](https://repo.anaconda.com/miniconda/)
Note: We strongly recommend installing armv7l version which is suitable for 32 bit processor [e.g [Miniconda3-3.16.0-Linux-armv7l.sh](https://repo.anaconda.com/miniconda/Miniconda3-3.16.0-Linux-armv7l.sh)].
<pre><code>bash https://repo.anaconda.com/miniconda/Miniconda3-3.16.0-Linux-armv7l.sh
Source ~/.bashrc
conda config --add channels rpi</code></pre>


# Running the Linux system
*On CentOS7*:
## login using [picocom-minimal dumb-terminal](https://centos.pkgs.org/7/epel-x86_64/picocom-2.2-2.el7.x86_64.rpm.html) emulation program: 
1. Find Port Number on Linux by Opening a terminal and type: `ls -l /dev/ttyA*`.
2. Use [picocom-minimal dumb-terminal](https://centos.pkgs.org/7/epel-x86_64/picocom-2.2-2.el7.x86_64.rpm.html) emulation program as an interactive tool to login. Run:<pre><code>sudo picocom /dev/ttyACM0 -b 115200 -l -r</code></pre>
**Note**: the port number in my case here is `/dev/ttyACM0`.
3. Start the application by running the command<pre><code>go addr - start</code></pre>
5. run the operating system [The operating system Centos7] by entering the login: *root* and Password *centos*
## login using *SSH*:
When a secure SSH connection is established, a shell session will be started, and you will be able to manipulate the server by typing commands within the client on your local computer.
1. check the IP address of the Zedboard in your terminal`ping 132.195.109.26`, if it is responding, you should get a message as the following 
> PING 132.195.109.26 (132.195.109.26) 56(84) bytes of data. <br />
64 bytes from 132.195.109.26: icmp_seq=1 ttl=64 time=0.173 ms <br />
64 bytes from 132.195.109.26: icmp_seq=2 ttl=64 time=0.200 ms <br />
64 bytes from 132.195.109.26: icmp_seq=3 ttl=64 time=0.170 ms <br />
2. Run `ssh root@132.195.109.26`.

# Documentation
1. [zynq-setup-flow-vivado](https://de.slideshare.net/shtaxxx/debian-linux-on-zynq-setup-flow-vivado-20154)

