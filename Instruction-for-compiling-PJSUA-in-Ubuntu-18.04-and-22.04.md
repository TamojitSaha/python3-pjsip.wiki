

# Download PJSIP
Download PJSIP source code from [here](https://github.com/pjsip/pjproject/releases).

You can also download by `wget https://github.com/pjsip/pjproject/archive/refs/tags/2.13.zip`

 - Extract it :
   - `unzip 2.13.zip`(for zip format) or 
   - `tar -xzf 2.13.tar.gz`

At the time of writing, 2.13 was latest.

# Build PJSIP
```bash
sudo apt install git build-essential python3-dev libasound2-dev make gcc pkg-config

cd pjproject-2.13

export CFLAGS="-fPIC"

./configure #For compiling on Ubuntu 22.04 -> ./configure --enable-shared

sudo make dep

sudo make

sudo make install
```

# Get Python3 bindings
```bash
cd pjsip-apps/src/

git clone https://github.com/mgwilliams/python3-pjsip.git
```

# Install Python3.10 (optional)
In Ubuntu 18.04 default version is `3.6.x`
Python 3.10 is not available in Ubuntu’s default repositories. So, we have to add an additional repository named [deadsnakes](https://launchpad.net/~deadsnakes/+archive/ubuntu/ppa) 
```bash
sudo add-apt-repository ppa:deadsnakes/ppa

sudo apt-get update
```

Verify the updated Python packages list
```bash
apt list | grep python3.10
```

By running the above command, the terminal should print like:
```bash
idle-python3.10/bionic,bionic 3.10.9-1+bionic1 all
libpython3.10/bionic,now 3.10.9-1+bionic1 amd64 [installed,automatic]
libpython3.10-dbg/bionic 3.10.9-1+bionic1 amd64
libpython3.10-dev/bionic,now 3.10.9-1+bionic1 amd64 [installed,automatic]
libpython3.10-minimal/bionic,now 3.10.9-1+bionic1 amd64 [installed,automatic]
libpython3.10-stdlib/bionic,now 3.10.9-1+bionic1 amd64 [installed,automatic]
libpython3.10-testsuite/bionic,bionic 3.10.9-1+bionic1 all
postgresql-plpython3-10/bionic-updates,bionic-security 10.22-0ubuntu0.18.04.1 amd64
python3.10/bionic,now 3.10.9-1+bionic1 amd64 [installed]
python3.10-dbg/bionic 3.10.9-1+bionic1 amd64
...
```
Install Python 3.10 
```bash
sudo apt-get install python3.10
```

Add Python 3.6.x & Python 3.10 to update-alternatives
```bash
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.6 1
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.10 2
```

Running `python3 -V` will show version to be 3.6.x but python3.10 is desired
```bash
sudo update-alternatives --config python3
```
**Output:**
```bash
There are 2 choices for the alternative python3 (providing /usr/bin/python3).

  Selection    Path                 Priority   Status
------------------------------------------------------------
  0            /usr/bin/python3.10   2         auto mode
  1            /usr/bin/python3.10   2         manual mode
* 2            /usr/bin/python3.6    1         manual mode

Press <enter> to keep the current choice[*], or type selection number:
```

Select the appropriate option for **python3.10**. In this case it is `1`

Finally, test the current version of python by typing this : `python3 -V`

Python 3.10 should be the output version. 


# Installing PJSIP for Python3
```bash
cd python3-pjsip

sudo apt install python3.10-distutils

sudo apt install python3.10-dev

sudo python3 setup.py build

sudo python3 setup.py install

```
## Building on Ubuntu 22.04
Navigate to `pjproject-2.13` folder and run the following commands
```bash
export LD_LIBRARY_PATH=pjsip/lib/:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=pjlib/lib/:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=pjnath/lib/:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=pjmedia/lib/:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=pjlib-util/lib/:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=third_party/lib/:$LD_LIBRARY_PATH
sudo ldconfig /usr/local/lib
```


The operation of pjsua can directly be tested in python:
```bash
tamojit@ubuntu:~/VCCS$ python3
Python 3.10.9 (main, Dec  7 2022, 01:11:56) [GCC 7.5.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import pjsua
>>> 
```

If it complains about being unable to find a .so file like
```python
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/usr/local/lib/python3.10/dist-packages/pjsua-2.13-py3.10-linux-x86_64.egg/pjsua.py", line 60, in <module>
    import _pjsua
ImportError: libpjsua.so.2: cannot open shared object file: No such file or directory
```
run `sudo ssssssssssssssssssssssssssssssssssssssssssssssssldconfig /usr/local/lib`

# Building PJSUA2
With reference from [here](https://docs.pjsip.org/en/latest/pjsua2/building.html),
the PJSUA2 C++ library is built by default by PJSIP build system. Standard C++ library is required.

Install [SWIG](http://www.swig.org/)

For Debian based distributions (such as Ubuntu):

```bash
sudo apt-get install swig
```

Build:
```bash
cd pjsip-apps/src/swig/python

make && make install

python3 setup.py install 
```
Test the installation:

```bash
tamojit@ubuntu:~/VCCS$ python3
Python 3.10.9 (main, Dec  7 2022, 02:11:56) [GCC 7.5.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import pjsua2
>>> 
```














