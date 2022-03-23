Welcome to the pik8s wiki!

# Install
(using Windows) install Ubuntu2004lts image (from here: ) using Raspberry Pi imager (from here: )
Once complete, unplug the SD card and immediately plugged it back in.
sdcard shows up as drive.
Adjust and drag in two files from this repo, 
1. user-data, changes ubuntu's default password
2. network-config, connects to an access point, sets a static IP for the sdcard
plug in the sdcard to the pi, and leave it alone for a few minutes (it doesn't show up when I scan my nw, i don't know why)
restart the same pi and this time after it's booted up, it shows up on your lan on the expected static IP.
This first pi is now running.

# Install MicroK8s master - do once
ssh onto it using the ubuntu account 
follow this guide to install microk8s, but in short...
sudo echo "cgroup_enable=memory cgroup_memory=1 net.ifnames=0 dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=LABEL=writable rootfstype=ext4 elevator=deadline rootwait fixrtc" > /boot/firmware/cmdline.txt
sudo vi /boot/firmware/cmdline.txt
sudo reboot
sudo snap install microk8s --classic

# Install MicroK8s worker
Repeat the master setup
then... 
    1  sudo nano /boot/firmware/cmdline.txt
    2  sudo reboot
    3  sudo snap install microk8s --classic
    4  sudo microk8s join 192.168.1.91:25000/d9a2b2e009b634c0ff87841c3ec7da94/04ce47cd112c --worker

