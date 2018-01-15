# Crazyflie installation

## Install cflib
You need cflib. cfclient is a good thing to have as well.

Install cflib first, make sure to modify the below command to your username.

    sudo pip install cflib && \
    sudo pip3 install cflib

Add yourself to the plug dev group.

    sudo groupadd plugdev && \
    sudo usermod -a -G plugdev <username>

Create udev rules

    sudo bash -c "echo \"SUBSYSTEM==\"usb\", ATTRS{idVendor}==\"1915\", ATTRS{idProduct}==\"7777\", MODE=\"0664\", GROUP=\"plugdev\"\" >> /etc/udev/rules.d/99-crazyradio.rules" && \
    sudo bash -c "echo \"SUBSYSTEM==\"usb\", ATTRS{idVendor}==\"0483\", ATTRS{idProduct}==\"5740\", MODE=\"0664\", GROUP=\"plugdev\"\" >> /etc/udev/rules.d/99-crazyflie.rules";

You probably need to reboot after this

## Install cfclient

    cd ~/iarc7 && \
    sudo apt-get install python3 python3-pip python3-pyqt5 -y && \
    git clone https://github.com/bitcraze/crazyflie-clients-python.git && \
    cd crazyflie-clients-python && \
    sudo pip3 install -e .

Instructions derived from [here](https://github.com/bitcraze/crazyflie-clients-python#linux).