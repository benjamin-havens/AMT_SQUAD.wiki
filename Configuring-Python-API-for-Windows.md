# Installation instructions:
## 1. Preliminary steps
#### Install Ubuntu 20.04 from the Microsoft store
https://www.microsoft.com/store/productId/9N6SVWS3RX71

#### Install python within Ubuntu 20.04 (we used python 3.8)
https://pbpython.com/wsl-python.html

#### You will probably want to set up VS Code within Ubuntu 20.04
https://docs.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode

## 2. Install necessary libraries
Run these in Ubuntu:
```
sudo apt-get install git cmake libboost-all-dev libusb-1.0-0-dev python3-docutils python3-mako python3-numpy python3-requests python3-ruamel.yaml python3-setuptools build-essential
cd ~
git clone https://github.com/EttusResearch/uhd.git
cd uhd/host
mkdir build
cd build
cmake -DENABLE_TESTS=OFF -DENABLE_C_API=OFF -DENABLE_MANUAL=OFF ..
make -j8
sudo make install
sudo ldconfig
```
It will take a long time


In theory, the process should be done. You can test to see if it worked by running this in Ubuntu:
```
python3
import uhd
usrp = uhd.usrp.MultiUSRP()
samples = usrp.recv_num_samps(10000, 100e6, 1e6, [0], 50)
print(samples[0:10])
```
None of us found success at this point.
if you run that, depending on what folder you are in, you will probably an error saying either "no module 'uhd' found" or "module uhd has no attribute 'usrp'"

 





## Reference site:
https://pysdr.org/content/usrp.html