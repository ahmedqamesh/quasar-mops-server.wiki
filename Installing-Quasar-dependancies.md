Quasar framework requires some dependencies which are described in details at [Quasar dependencies](https://htmlpreview.github.io/?https://github.com/quasar-team/quasar/blob/master/Documentation/quasar.html)<br />
before building the libraries, one needs to  check the exact kernel architecture of the device using <code>uname -m</code>or to find the processor model in <code>vi /proc/cpuinfo</code> **For example**: The processor part of the used ZedBoard has a  **Linux system CentOS7 Kernel 4.14.0-xilinx on an armv7hl-32**:<br />

For **CentOS** Users (x86_64 or _32):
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

For **CentOS** Users (x86_64 or _32):

5. Download [KDiff3](http://kdiff3.sourceforge.net/) program
*  Unzip the downloaded file:`tar xvfz kdiff3-0.9.98.tar.gz`
* from the KDiff3 source directory run: `./configure kde4` or `./configure qt4`.



7. If you have access to the UA SDK, install it (the evaluation version works fine). Quasar should work with UA SDK versions 1.3.2 up to 1.5.5. If you don't have the UA SDK, you can run Quasar with open62541, through open62541-compat module which is off-the-shelf available in Quasar. Documentation : ...

8. Download [UaExpert](https://www.unified-automation.com/products/development-tools/uaexpert.html) for an universal test&dev tool for OPC-UA.


# Cloning and building quasar project
1. *Cloning quasar from github*<pre><code>git clone git@github.com:quasar-team/quasar.git -b v1.3.11 --recursive</code></pre>
2. *Create a quasar project*<pre><code>cd quasar
./quasar.py create_project ~/tmp/opcua-server</code></pre>

3. Now, create git repo , make initial commit of this project:<pre><code>cd ~/tmp/opcua-server
git init .
git add *
git commit -a -m 'initial commit'</code></pre>
4. *Configure the build and build it*
We will use an open-source components for OPC-UA: the [open62541](https://open62541.org/doc/open62541-0.3.pdf) library and its 'adapter' library called [open62541-compat](https://github.com/quasar-team/open62541-compat). And for that we need to use a file called **build config**:<pre><code>cp ~/tmp/quasar/open62541_config.cmake .
git add open62541_config.cmake
./quasar.py set_build_config open62541_config.cmake
./quasar.py enable_module open62541-compat v1.2.0</code></pre>

5. Lets commit the changes till now<pre><code>git commit -a -m "adding Open62541 backend"</code></pre>

6. Finally, let's build the server:<pre><code>./quasar.py build</code></pre>

# **Run the quasar OPCUA server**:
Run the following commands<pre><code>cd ~/tmp/opcua-server/build/bin
./OpcUaServer</code></pre>

# Rebuild the project from source
1. clone the project from Github.
2. clone the last version of quasar
3. inside the quasar main directory run:<pre><code>./quasar.py upgrade_project ../quasar-mops-server</code></pre>
4. git add open62541_config.cmake<pre><code>./quasar.py set_build_config open62541_config.cmake
./quasar.py enable_module open62541-compat v1.2.0</code></pre>
