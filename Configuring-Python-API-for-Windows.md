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






## Reference site:
https://pysdr.org/content/usrp.html