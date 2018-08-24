# Installation

## Prerequisite

For the agent installation you need:
- [Eclipse Cyclone DDS](https://github.com/eclipse/cyclonedds)
- [Python Cyclone DDS API Bindings](https://github.com/atolab/python-cdds)
- [DStore API](https://github.com/atolab/python-dstore)

You can download from [here](https://drive.google.com/open?id=1gfLtGMm76Z5SirOQHAjovz75DrkAqmEH)
the compressed file that contains the deb packages for your architecture (x86_64 or ARM)

[Here](https://www.dropbox.com/s/9lmcrgvms0oow75/cyclonedds_win64.zip?dl=0) you can find the Eclipse Cyclone DDS binaries for Win64 

## Agent/API installation

Installation is pretty straightforward:

```
$ git clone https://github.com/eclipse/fog05/
$ cd fog05
$ sudo python3 setup.py install
```

It will also install all the required python packages.


## Initial configuration

Export the environment variable `CYCLONEDDS_URI` to `file://<path_of_fog05_repo>/etc/cyclonedds.xml`

Edit the the section **_autoload_** in `agent.ini` file under `<path_of_fog05_repo>/etc/` with the name of the plugin you want to autoload (OS plugins are loaded automatically)
 
On Unix:
- user should be able to use sudo without password (`echo "username  ALL=(ALL) NOPASSWD: ALL"  >> /etc/sudoers`)
- user should be able to create files and directories under /opt/

On Windows:
- user should be in the Administrator group

---
