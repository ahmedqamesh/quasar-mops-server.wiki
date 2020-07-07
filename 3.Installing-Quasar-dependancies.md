Quasar framework requires some dependencies which are described in details at [Quasar dependencies](https://htmlpreview.github.io/?https://github.com/quasar-team/quasar/blob/master/Documentation/quasar.html).<br />
Before building the libraries, one needs to  check the exact kernel architecture of the device using <code>uname -m</code>or to find the processor model in <code>vi /proc/cpuinfo</code><br /> **For example**: The processor part of the used ZedBoard has a  **Linux system CentOS7 Kernel 4.14.0-xilinx on an armv7hl-32**:<br />

## For **CentOS** Users (x86_64 or _32):
1. Get [Eclipse](www.eclipse.org), preferably the C/C++ Developers version (e.g. https://www.eclipse.org/downloads/)
Once installed, install Eclipse add-ons for XML editors.

2. Issue this to install software from the official CC7 RPM repos:<pre><code>sudo yum install gcc-c++ gdb  python-devel  python3-devel boost-devel boost-regex boost-program-options boost-signals jre cmake graphviz valgrind doxygen rpm-build subversion xsd openssl-devel libxml2-devel xerces-c-devel python2-pip libgit2 libgit2-devel bzip2 libxslt-devel libevent-devel kdiff3 python-cffi libffi-devel </code></pre>

3. Installing **CMake**:<br />.
There are pre-compiled binaries available on the [Download](https://cmake.org/download/) page for some UNIX platforms. One may alternatively download and build CMake from source. The Download page provides source releases.<pre><code> wget https://github.com/Kitware/CMake/releases/download/v3.18.0-rc2/cmake-3.18.0-rc2.tar.gz
tar xvfz cmake-3.18.0-rc2.tar.gz
./bootstrap --prefix=/path/to/build/directory
sudo gmake
make install</code></pre>(**Note**: the make install step is optional, **cmake** will run from the build directory.)

4. **Recommended Python libraries**
* While pip alone is sufficient to install from pre-built binary archives, up to date copies of the **setuptools** and **wheel** projects are useful to ensure you can also install from source archives:<pre><code>python -m pip install --upgrade pip setuptools wheel</code></pre>
*  Other requirements for quasar:<pre><code>sudo pip install enum34 pygit2==0.26.4 colorama Jinja2 lxml</code></pre>
**WARNING:** the version of pygit2 should match the version of libgit2-devel! At the time of writing it was 0.26.4.

5. Install **Artistic Style** Libraries:
* Download [astyle](https://sourceforge.net/projects/astyle/files/) program
*  Unzip the downloaded file:`tar xvfz astyle_3.1_linux.tar.gz`
* To build the console release version:`mkdir  as-gcc-exe
cd  as-gcc-exe
cmake  ../
make`
* To build the shared debug version:`mkdir  --parents  as-gcc-so
cd  as-gcc-so
cmake  -DBUILD_SHARED_LIBS=1  -DCMAKE_BUILD_TYPE=Debug  ../
make`
* To build the Java release version using the Clang compiler:`mkdir  as-clang-java
cd  as-clang-java
CXX=clang++  CC=clang  cmake  -DBUILD_JAVA_LIBS=1  ../
make`
6. Download [UaExpert](https://www.unified-automation.com/products/development-tools/uaexpert.html) for an universal test&dev tool for OPC-UA.

## For **CentOS** Users (armv7hl-32):
1. repeat the first 5 steps used in the first section (For **CentOS** Users (x86_64 or _32)). Some libraries will be missing during installation and we need to install in differently [All the needed libraries for armv7hl-32 are available on [armhfp/epel](http://repos.tilab.tuwien.ac.at/public/el7/armhfp/epel/)].  

2. Issue this to install software from the official CC7 RPM repos:
<pre><code>sudo yum install -y  libxml2 libxml2-devel libxml2-python libxslt libxslt-devel</code></pre>

3. Install  [**KDiff3**](http://kdiff3.sourceforge.net/) program:
* Download [KDiff3](http://kdiff3.sourceforge.net/) program
* Unzip the downloaded file:`tar xvfz kdiff3-0.9.98.tar.gz`
* from the KDiff3 source directory run: `./configure kde4` or `./configure qt4`.

4. Install **XSD** Libraries:<br/>
Simply run the attached file <code>/packages/xsd-4.0.0-25.el7.armv7hl.sh</code>

5. Install [**libssh**](https://www.libssh.org/) Libraries:<br/>
libssh is a C library that is needed to  write a program that uses the SSH protocol. 
<pre><code>wget https://www.libssh2.org/download/libssh2-1.9.0.tar.gz
tar xzf  libssh2-1.9.0.tar.gz
cd libssh2-1.9.0
mkdir bin
cd bin
cmake ..
cmake --build . </code></pre>
**Or** 
<pre><code>./configure
make 
make install</code></pre>

5. Install **libgit2** Libraries:<br/>
[libgit2](https://libgit2.org/) is a portable, pure C implementation of the Git core methods provided as a re-entrant linkable library with a solid API, allowing you to write native speed custom Git applications in any language which supports C bindings.
* Download<pre><code>wget https://github.com/libgit2/libgit2/archive/v0.26.0.tar.gz
tar xzf v0.26.0.tar.gz</code></pre>
* Build the libraries<pre><code>cd libgit2-0.26.0 
mkdir libgit_build
cd libgit_build
cmake ..
cmake --build .</code></pre>
* Install:<pre><code>mkdir libgit_install
export LIBGIT2=/root/Installation/libgit2-0.26.0/libgit_install
cmake .. -DCMAKE_INSTALL_PREFIX=$LIBGIT2
cmake --build . --target install</code></pre>
* check the installation:<pre><code>whereis libgit2
libgit2: /usr/lib/libgit2.so  /usr/local/lib/libgit2.so</code></pre>

* set the enviroment:<br/>
<code>env LIBGIT_BUILD=/root/Installation/libgit2-0.26.0/libgit_build</code><br/>
This should give<br/>
> XDG_SESSION_ID=1<br/>
HOSTNAME=localhost<br/>
TERM=vt220<br/>
SHELL=/bin/bash<br/>
HISTSIZE=1000<br/>
QT_GRAPHICSSYSTEM_CHECKED=1<br/>
USER=root<br/>
LS_COLORS=<br/>
MAIL=/var/spool/mail/root<br/>
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin:/usr/local/bin:/root/bin<br/>
PWD=/root/Installation/libgit2<br/>
LANG=en_US.UTF-8<br/>
HISTCONTROL=ignoredups<br/>
SHLVL=1<br/>
HOME=/root<br/>
LOGNAME=root<br/>
LESSOPEN=||/usr/bin/lesspipe.sh %s<br/>
XDG_RUNTIME_DIR=/run/user/0<br/>
_=/bin/env<br/>
OLDPWD=/root/Installation/libgit2/libgit_build<br/>

6. Install [**pygit2**](https://buildmedia.readthedocs.org/media/pdf/pygit2/stable/pygit2.pdf):<br/>
Pygit2 is a set of Python bindings to the libgit2 shared library, libgit2 implements the core of Git. The version number of pygit2 is composed of three numbers separated by dots « major.minor.micro », where the first two numbers « major.minor » match the first two numbers of the libgit2 version. [Here we will use libgit2-0.26.0 with pygit2-0.26.0]
<pre><code>export LDFLAGS="-Wl,-rpath='$LIBGIT2/lib',--enable-new-dtags $LDFLAGS"
pip install pygit2==0.26.0</code></pre>



