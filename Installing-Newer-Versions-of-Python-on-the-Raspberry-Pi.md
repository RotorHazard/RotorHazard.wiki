On older versions of the Raspberry Pi OS (before "Bullseye"), the available version of 'python3' is Python v3.7.  Newer versions of python can be installed, but they need to be compiled from the source code.  See [this doc](http://www.rotorhazard.com/files/python/Python3.8onRaspberryPi.txt) for the commands I used to build Python v3.8.7 and v3.9.1 on the Pi.

The main caveat is that the build can take 20+ minutes to complete.  I've posted my post-build directories, so a faster way to install these versions is to download my builds and then run "sudo make altinstall" to install them, like this:

For Python 3.8.7:
```
wget http://www.rotorhazard.com/files/python/python-3.8.7_etRPiBuild_20210108.tar.gz
tar -xzf python-3.8.7_etRPiBuild_20210108.tar.gz
cd python-3.8.7
sudo make altinstall
```
To verify the installation, run:  `python3.8 --version`

To make it the default version of Python, enter these commands:
```
sudo rm /usr/bin/python
sudo ln -s /usr/local/bin/python3.8 /usr/bin/python
sudo rm /usr/bin/pip
sudo ln -s /usr/local/bin/pip3.8 /usr/bin/pip
```

For Python 3.9.1:
```
wget http://www.rotorhazard.com/files/python/python-3.9.1_etRPiBuild_20210108.tar.gz
tar -xzf python-3.9.1_etRPiBuild_20210108.tar.gz
cd python-3.9.1
sudo make altinstall
```
To verify the installation, run:  `python3.9 --version`

To make it the default version of Python, enter these commands:
```
sudo rm /usr/bin/python
sudo ln -s /usr/local/bin/python3.9 /usr/bin/python
sudo rm /usr/bin/pip
sudo ln -s /usr/local/bin/pip3.9 /usr/bin/pip
```

Note that to run RotorHazard on these versions you'll need to repeat the installation of the requirements using the 'pip' command.  If you have not made the new Python version be the default then you'll need to install the requirements with commands like `sudo pip3.8 install -r requirements.txt` or `sudo pip3.9 install -r requirements.txt`, and use the specific version of Python to run the server (i.e., `python3.8 server.py` or  `python3.9 server.py`).

The builds were done on Raspberry Pi OS 32-bit.

***

**Update:** For Python 3.12.1:
```
wget http://www.rotorhazard.com/files/python/python-3.12.1_etRPiBuild_20231211.tar.gz
tar -xzf python-3.12.1_etRPiBuild_20231211.tar.gz
cd Python-3.12.1
sudo make altinstall
```
To verify the installation, run:  `python3.12 --version`

To make it the default version of Python, enter these commands:
```
sudo rm /usr/bin/python
sudo ln -s /usr/local/bin/python3.12 /usr/bin/python
sudo rm /usr/bin/pip
sudo ln -s /usr/local/bin/pip3.12 /usr/bin/pip
```