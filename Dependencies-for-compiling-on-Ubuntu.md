**IMPORTANT: unless you are going to edit the source code, the recommended way to install the application on Ubuntu is to use the provided [portable binaries](http://airdcpp-web.github.io/docs/installation/dependencies-ubuntu.html)**

### Install tools

`$ sudo apt-get install gcc g++ git cmake npm python pkg-config`

### Install libraries

`$ sudo apt install pkg-config libbz2-dev zlib1g-dev libssl-dev libstdc++6 libminiupnpc-dev libnatpmp-dev libtbb-dev libmaxminddb-dev libboost1.71-dev libboost-regex1.71.0 libboost-thread1.71.0 libboost-system1.71.0 libleveldb-dev libwebsocketpp-dev`

The installation command is targeted for Ubuntu 20.04 LTS. For installation on newer distributions, please see the [Notes](#notes) section below.

### Compiling

You should follow the generic [compiling instructions](https://airdcpp-web.github.io/docs/installation/compiling.html).

#### Notes

* `libtbb-dev` is an optional dependency as it's not available for all processor architectures (such as armv6).
* The version number of `libboost-*` packages generally differs in each Ubuntu release. If you get installation errors related to libboost packages, use the command `apt-cache search libboost` to check the latest version available for your system and replace all versions numbers in the installation command accordingly. 