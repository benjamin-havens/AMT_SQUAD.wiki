
# Installation Instructions:
## 1. Preliminary steps
#### Install Ubuntu 20.04 from the Microsoft store
https://www.microsoft.com/store/productId/9N6SVWS3RX71

#### Install python within Ubuntu 20.04 (we used python 3.8)
https://pbpython.com/wsl-python.html

#### You will probably want to set up VS Code within Ubuntu 20.04
https://docs.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode




## 2. Install necessary libraries
Run these in Ubuntu:
2.1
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
It will take a long time.

In theory, the process should be done. You can test to see if it worked by running this in Ubuntu:
2.2
```
python3
![no module uhd](https://user-images.githubusercontent.com/99163918/170547716-7b377749-bdd2-40c5-be42-d7f474959441.png)
usrp = uhd.usrp.MultiUSRP()
samples = usrp.recv_num_samps(10000, 100e6, 1e6, [0], 50)
print(samples[0:10])
```
None of us found success at this point.
When you run that, depending on what folder you are in, you will probably get one of two errors:
1. No module named 'uhd'  
![no module uhd](https://user-images.githubusercontent.com/99163918/170547771-0dcbe0ca-928c-4800-9d2b-0307a8e79476.png)

2. Module 'uhd' has no attribute 'usrp'
![no attribute usrp](https://user-images.githubusercontent.com/99163918/170548388-51a8d6cf-dfd6-4aa5-83c3-2004886a3c92.png)




 ## 3. Fix path issues 
(If you didn't get either of the previous errors you may be able to skip this step)

What's going on is that the installation guide installs the module in a nonstandard location and python can't find the files. The installer also placed a 'uhd' folder in your home directory so if python is run while you are there, it will find the uhd folder, but not the files it expects to find inside of it. 

To fix this, when you run the python API, you need to include a few lines of code that tell it where to find the module. 
Try running this code in Ubuntu:

3.1
```
python3
import sys
sys.path.insert(0, "/usr/local/lib/python3.8/site-packages")
import uhd
usrp = uhd.usrp.MultiUSRP()
```

This time an error should occur showing that the images for the fpga in the device have not been installed. The path to the images downloader python script should be given to you in the error message. The path should look something along the lines of this: /home/user.name/uhd/host/utils/uhd_images_downloader.py

You should then run this command in Ubuntu:

3.2
```
python3 /home/user.name/uhd/host/utils/uhd_images_downloader.py
```

Remember to replace the path with the one given in the error message. If this doesn't work, trying adding sudo before the command and running it again.

If you try running code block 3.a again there will be another error, but this time it should say "No devices found".
![Empty device](https://user-images.githubusercontent.com/99163918/170550195-1a950ca4-4c17-403d-95bc-fdca83825c7f.png)

At this point, the pathing is should be correct. The error comes because Ubuntu doesn't have access to the USB ports of our computer.




## 4. Attaching USB ports to Ubuntu 
You will want to connect the radio to your computer if you haven't already.


Download and run the .msi file found at https://github.com/dorssel/usbipd-win/releases

Then, run these commands in Ubuntu:
```
sudo apt install linux-tools-virtual hwdata
sudo update-alternatives --install /usr/local/bin/usbip usbip /usr/lib/linux-tools/*/usbip 20
```

In some instances we got an error when running the second one.

Running this instead seemed to fix the problem
`sudo update-alternatives --install "/usr/local/bin/usbip" "usbip" "/usr\lib\linux-tools\5.4.0-77-generic\usbipd" 20`

To attach the USB drive, open Windows Powershell as an administrator and run 

`usbipd wsl list`

This should display a list of all devices connected to your computer with a BUSID for each device
![usb wsl list](https://user-images.githubusercontent.com/99163918/170554386-56a56c89-5e54-4113-9c21-516312288120.png)

To attach the radio, find the "Ettus" device, note the busid, and run:

`usbipd wsl attach --busid <busid>`

![usb attatch](https://user-images.githubusercontent.com/99163918/170554825-c6280f0c-892a-4537-8b3b-96e20629fb71.png)

You can check to see if it worked by running `lsusb` in Ubuntu. If it worked, you should see an "Ettus" device listed.
![attached drive](https://user-images.githubusercontent.com/99163918/170555391-93807a3b-42a1-4b9b-9fb4-3e963413a5e2.png)

To detach a drive, simply run `usbipd wsl detach --busid <busid>` in the administrator Powershell window

You will need to attach and detach your USB port _every time_ you connect to the radio




## 5. Other issues
Describe problems with sudo not finding things and how to build a 
uhd_params.py doc



## Reference site:
https://pysdr.org/content/usrp.html