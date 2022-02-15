## Client Server Overview
---

Splotch now contains an experimental client-server mode. The traditional batch approach, i.e. where the user submits a job script and waits for the job to be scheduled and run producing a collection of static images, is acceptable for pre-rendered visualisations and movies, however for interactive visualization it is necessary to have access to the resources during job execution.

The new client–server Splotch consists of a rendering server that can run on a remote HPC system, which streams visualisation results to a web client running on a user machine. The data to be visualised is stored on the high-performance back-end, and only
compressed images are sent to the client. The server receives input asynchronously from the client in the form of interaction events such as user connection, key and mouse events, and remote procedure calls (RPCs), all processed in order of receipt during an event handling stage at the beginning of each frame. The scene is updated accordingly, and results are generated, compressed, and streamed to the web client as JPEG images.

The client is a stand-alone web application written entirely in Javascript, embedded in a HTML web page with CSS formatting.
A default interface consisting of an image window and debugging console is defined on the client while any further user interface
elements are generated on-the-fly from an interface descriptor received from the server. The default interface is built using a quick and simple UI library, however the design is such that implementors can and would override this using any other user interface library.

The key feature of this client is that it is thin, there is minimal processing happening on the user machine and as much
as possible is relegated to the high-performance server. Communication is handled via the WebSocket protocol. A primary WebSocket
provides two-way binary streaming for images and high-frequency events (mouse and keyboard), and a secondary WebSocket provides
text-based JSON request-response message passing (for RPC calls). The rendering server and interaction client both act as simultaneous RPC client–servers, i.e. on either end of communication RPC requests can be both sent and received. These are
formatted in a simple and portable manner through the JSON-RPC protocol.

The structure of the Splotch client–server implementation allows a thin web client to be embedded in a web service, connecting a web-based user to an interactive visualisation environment. Alternatively the user can run both client and server on their
laptop or a desktop with or without GPU for local visualisation of smaller data sets that do not necessitate a high-performance system.

## Install
---
Follow the steps below to install Splotch and dependencies. Ideally git submodules + build script would do all of this, currently it is a more manual process.

### Repositories

On the server machine download Splotch-Server and make a subdir for dependencies called dep.

```
git clone git@gitlab.com:tdykes/splotch-server.git

cd splotch-server/splotch; mkdir dep
```

Now install WSRTI in the dep folder

```
cd dep

git clone git@github.com:RemoteRTI/WSRTI.git

cd WSRTI; git submodule update --init --recursive; cd ..
```


Now install and build the websockets library in the dep folder.
If you dont have an SSL library handle, build without SSL: cmake -DLWS_WITH_SSL=0, this should be sufficient, but if there are strange messaging related errors (e.g. rapidjson cannot parse json due to garbled message) try checkout out most recent stable release

```
git clone git@github.com:warmcat/libwebsockets.git
cd libwebsockets; cmake -DLWS_WITH_SSL=0; make; cd ..
```

Now install and build libjpeg-turbo, we use an older version currently.
If you have the nasm library --without-simd isnt necessary.
```
git clone --branch 1.5.0 https://github.com/libjpeg-turbo/libjpeg-turbo.git

./autogen.sh; ./configure --without-simd; make install exec_prefix=$(pwd)/install; cd ..
```

Now install rapidjson, we svn export to get a lightweight include-only directory from the git repository.

```
svn export https://github.com/Tencent/rapidjson/trunk/include/rapidjson
```

On client machine get the app client and checkout the splotch branch

```
git clone git@gitlab.com:tdykes/webappclient.git
cd webappclient;git fetch; git checkout splotch
```

To build with MPI, run git fetch on the splotch repository and change to mpi branch. Temporary until I finish testing and merge in MPI changes.

---
### Makefile
---
#### Mac

Head to the mac section of the Makefile (CTRL+F "ifeq ($(SYSTYPE),"mac")" )

**If you want to build with OpenMP**

Uncomment the -fopenmp flag near top of Makefile, and update these variables:

*CLANG_PATH* : Should point to a directory containing an OpenMP capable implementation of Clang

*OMP_RUNTIME_PATH* : Should point to a directory containing an OpenMP runtime library.
 
**If you have libwebsockets or libturbojpeg in a directory other than dep:**
In the CLIENT_SERVER section, update these variables:

*LWS_PATH* : Should point to your install directory for libwebsockets, 

*LIBTURBOJPEG_PATH* : Should point to your install directory for libturbojpeg

#### Cray

For a Cray machine (XC), start from the DAINT section of the Makefile (CTRL+F "ifeq ($(SYSTYPE),"DAINT")" )

Similar advice re. libwebsockets and libturbojpeg applies, if you create your own build section for a new SYSTYPE, note the forced dynamic linking for both these libraries.

---
## Running
---
If you havent a file to test with, download the example small data file [tao.2013.0.hdf5](https://drive.google.com/file/d/0B82Ga6qkxBLQODkzNktyRUVyX1U/view?usp=sharing) and [parameter file](https://drive.google.com/open?id=0B82Ga6qkxBLQVHI3NkloWms2Tzg). The .par file is simply a text file, open with text editor and modify the infile directory to match where you saved the data file. You will also need the [default parameter file](https://drive.google.com/file/d/0B82Ga6qkxBLQcjNaUXBRLTZsOVU/view?usp=sharing) to launch Splotch with, this should be included with the release.

If you move the executable from the splotch folder, you should also update all other paths (e.g. color palettes) to be absolute.

Remember to export to LD_LIBRARY_PATH (or DYLD_LIBRARY_PATH on mac) any paths needed for dynamic linking. This might include libwebsockets, libjpeg-turbo, and an OpenMP runtime if you are using one. On a Cray we force dynamic linking to websockets and libjpeg-turbo so exporting at least websockets and jpeg-turbo would likely be necessary (example below).

```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$(pwd)/dep/libwebsockets/lib:$(pwd)/dep/libjpeg-turbo/install/lib
```

In a terminal, run Splotch passing the parameter file as the only argument, e.g. from the splotch/ directory on a mac: ``` ./Splotch6-mac server_default.par ```, and then open the client in a web browser ```webappclient/appclient/appclient.html```. (Only tested on Chrome and Firefox). You can then paste in the full name and path of the parameter file you want to load in the user settings box and click load. To unload all data, simply load the server_default.par again, or to change the name of the input file and click load again.

#### Compute node server

 If the server is running on a compute node, you can forward the ports via SSH tunneling to allow the server and client to connect to each other, on the client machine run:

```
 ssh -fL local_port0:hostname:remote_port0 -L local_port1:hostname:remote_port1 -N intermediate_host
```

In this case, local_port0 and remote_port0 refer to the local and remote ports for image streaming, defaulting to 8881. Local_port1 and remote_port1 refer to the ports used for event streaming, defaulting to 8882. The hostname is the compute node ID, which can be obtained by running 'hostname' at the start of your job (e.g. ```aprun -N1 -n1  hostname```), and the intermediate host is the public facing login node of the cluster.

An example, where we use the same ports locally and remotely for node ID ```nid00295``` with a public facing login node ```loginNode.domain```

````
ssh –fL 8881:nid00295:8881 –L 8882:nid00295:8882 –N user@loginNode.domain
```

 Start up the server on the compute node. The optimal way to run Splotch on a cluster is usually running one MPI task per memory domain, and then 1 OpenMP thread per core (or virtual core in the case of hyperthreading). e.g. to run on four nodes with pbs/torque resource management, each with 2 memory domains (dual socket) and 22 available threads per domain: 

```
export OMP_NUM_THREADS=22
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/users/user/libwebsockets/lib64:/home/users/user/libjpeg-turbo-1.5.0/lib64
aprun -N2 -n8 -S1 -d22 Splotch6-DAINT default.par
```

(again note LD_LIBRARY_PATHS might need modifying)

Then open the client in a web browser ```splotch/dep/webappclient/appclient/appclient.html```. 