http://dev.t7.ai/jetson/opencv/

https://docs.opencv.org/3.3.1/d6/d15/tutorial_building_tegra_cuda.html

Setting up Jetson list card:
Max performance is enabled by a systemd service (high-performance.service) that calls a shell script (/home/ubuntu/high_performance.sh)

Cygnal Integrated Products, Inc. CP210x UART Bridge / myAVR mySmartUSB light

http://elinux.org/Jetson/TX2_DTB
https://devtalk.nvidia.com/default/topic/1001443/jetson-tx2/extlinux-conf-fdt-no-longer-used-for-dtb-file-specification-/1

https://developer.nvidia.com/embedded/develop/software

DTB stuff on July 16:
https://devtalk.nvidia.com/default/topic/1001771/jetson-tx2/no-usb-support-on-custom-base-carrier-board/2

dtc -I dtb -o dts extracted.dts /boot/tegra186-quill-p3310-1000-c03-00-base.dtb

The guys device tree compiler commands are wrong but the idea is correct

https://devtalk.nvidia.com/default/topic/1001264/jetson-tx2/tx2-uarts/post/5125725/#5125725

i2c May 31:
sudo usermod -aG i2c ubuntu

and reboot to access the i2c device

You HAVE TO USE sudo i2cdetect -y -r 1 on the jetson. You have to have the -r

You also need to own the serial port or something. chown works but there must be a better solution

http://elinux.org/Jetson/TX1_SPI#Patching_the_New_DTS

tegra210-jetson-tx1-p2597-2180-a01-devkit.dtb

dtc -I dtb -O dts -o ~/i2c_change/extracted.dts /boot/tegra210-jetson-tx1-p2597-2180-a01-devkit.dtb

dtc -I dts -O dtb -o ~/i2c_change/modified-i2c-100Khz.dtb ~/i2c_change/edited100Khz_i2c1.dts

sudo cp /home/ubuntu/i2c_change/modified-i2c-100Khz.dtb /boot/tegra210-jetson-tx1-p2597-2180-a01-devkit-i2c-100Khz.dtb

Change dtb to new one
sudo vim /boot/extlinux/extlinux.conf
sudo reboot

http://connecttech.com/resource-center/cti-l4t-nvidia-jetson-board-support-package-release-notes/