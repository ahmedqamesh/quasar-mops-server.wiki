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