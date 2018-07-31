# Installation

For the agent installation you need:
- [Eclipse Cyclone DDS](https://github.com/eclipse/cyclonedds)
- [Python Cyclone DDS API Bindings](https://github.com/atolab/python-cdds)
- [DStore API](https://github.com/atolab/python-dstore)

---

Configuration Dependency:

- user should be able to use sudo without password (`echo "username  ALL=(ALL) NOPASSWD: ALL"  >> /etc/sudoers`)
- user should be able to create files and directories under /opt/


---

Installing:

After the installation of the required packages the installation is pretty straightforward:

```
$ git clone https://github.com/eclipse/fog05/
$ cd fog05
$ sudo python3 setup.py install
```

It will also install all the required python packages.
