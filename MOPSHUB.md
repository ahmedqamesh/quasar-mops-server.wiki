
# Software: 
**FPGA part**:<br />
The CAN logic for the CAN communication on the FPGA is avalable on  [MOPSHub](https://gitlab.cern.ch/Wuppertal/mopshub)<br />
**Processor part (with Linux system CentOS7 Kernel 4.14.0-xilinx on an armv7hl-32)**:<br />
(Note: To see whether your system supports 64-bit binaries, check the kernel architecture using <code>uname -m</code>or to find the processor model in <code>vi /proc/cpuinfo</code>)<br />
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