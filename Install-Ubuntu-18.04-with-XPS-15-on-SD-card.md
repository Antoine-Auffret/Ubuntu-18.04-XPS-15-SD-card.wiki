# Table of Contents
* [What you need](#what-you-need)
* [Laptop specs](#laptop-specs)
* [Prepare the live Ubuntu USB key](#prepare-the-live-ubuntu-usb-key)
* [Configure BIOS settings](#configure-bios-settings)
* [Install Ubuntu on the SD card](#install-ubuntu-on-the-sd-card)
* [Boot on the SD card](#boot-on-the-sd-card)
* [Install NVIDIA drivers](#install-nvidia-drivers)

## What you need
* Dell XPS 15 9560
* SD card (32 GB or more)
* USB key (2 GB or more)
* Internet connection

## Laptop specs
* 7th Generation Intel® Core™ i7-7700HQ Quad Core Processor (6M cache, up to 3.8 GHz)
* NVIDIA® GeForce® GTX 1050 Mobile with 4GB GDDR5
* 16GB, 2400MHz, DDR4; up to 32GB (additional memory sold separately)
* 512GB PCIe Solid State Drive
* 15.6" 4K Ultra HD (3840 x 2160) InfinityEdge touch display
* Killer 1535 802.11ac 2x2 WiFi (Drivers pre-installed on Ubuntu)
* Bluetooth 4.1
* Stereo Speaker, Dual Microphones
* Widescreen HD (720p) webcam with dual array digital microphones
* 1 HDMI 1.4
* 2 USB 3.0 with PowerShare
* 3.5mm headset jack
* 5 LEDs battery indicator
* 1 Thunderbolt™ 3 (2 lanes of PCI Express Gen 3)
* SD Card Reader (SD, SDHC, SDXC)
* Kensington Lock Slot
* Full size, backlit chiclet keyboard; 1.3mm travel
* Fingerprint Reader (Doesn't works on Linux)
* Precision touchpad, seamless glass integrated button
* 97WHr 6 cells battery
* Windows 10 Home 64-bit

## Prepare the live Ubuntu USB key
1. Boot on Windows
2. Press the Windows key  + R
3. Type "msinfo32"
4. Search for the item "BIOS Mode" and check its value "UEFI"
5. Download and install [Rufus](https://rufus.akeo.ie/downloads/) (a utility that helps format and create bootable USB flash drives compatible with UEFI)
6. Download [Ubuntu 18.04](https://www.ubuntu.com/download/desktop)
7. Plug your USB key in your computer
8. In Rufus, select your USB key in the "Device" section
9. In Rufus, select "MBR partition scheme for BIOS or UEFI"
10. In Rufus, select your ISO image by clicking on the CD-ROM icon
11. In Rufus, click on the "Start" button

## Configure BIOS settings
1. Reboot your PC and press F2 at boot up
2. In "System Configuration", "Miscellaneous Devices", tick "Secure Digital (SD) Card Boot" and "Enable Secure Digital (SD) Card"
![Miscellaneous Settings](https://github.com/Antoine-Auffret/Ubuntu-18.04-XPS-15-SD-card/blob/master/img/miscellaneous-settings.jpg "Miscellaneous Settings")
3. In "Secure Boot", "Secure Boot Enable", select "Disabled"
![Secure Boot](https://github.com/Antoine-Auffret/Ubuntu-18.04-XPS-15-SD-card/blob/master/img/secure-boot.jpg "Secure Boot")
4. In "POST Behavior, "Fastboot", select "Thorough"
![Fastboot](https://github.com/Antoine-Auffret/Ubuntu-18.04-XPS-15-SD-card/blob/master/img/fastboot.jpg "Fastboot")
5. Click on the "Apply" button, then "Save as Custom User Settings?" and "Exit"

## Install Ubuntu on the SD card
1. Press F12 at boot up
2. Select in the menu your USB key and press Enter
![Boot USB key](https://github.com/Antoine-Auffret/Ubuntu-18.04-XPS-15-SD-card/blob/master/img/boot-usb-key.jpg "Boot USB key")
3. When the grub appear, quickly hover the option "Install Ubuntu" and press E
![Grub USB key](https://github.com/Antoine-Auffret/Ubuntu-18.04-XPS-15-SD-card/blob/master/img/grub-usb-key.jpg "Grub USB key")
4. Add "nomodeset" after the keyword "splash"
![Edit grub USB key](https://github.com/Antoine-Auffret/Ubuntu-18.04-XPS-15-SD-card/blob/master/img/edit-grub-usb-key.jpg "Edit grub USB key")
5. Press F10 to boot on your USB key
6. When the install comes in, select your language, your keyboard layout, connect to your network
7. Select "Install third-party software for graphics and Wi-Fi hardware and additional media formats"
![Install software drivers](https://github.com/Antoine-Auffret/Ubuntu-18.04-XPS-15-SD-card/blob/master/img/install-software-drivers.jpg "Install software drivers")
8. Select "Erase disk and install Ubuntu" and "Install Now"
9. Before pressing "Continue", double check that partition #1 is MMC/SD card #1 (mmcblk0) as ESP and check that partition 2 is MMC/SD card #1 (mmcblk0) as ext4
![Format partitions SD card](https://github.com/Antoine-Auffret/Ubuntu-18.04-XPS-15-SD-card/blob/master/img/format-partitions-sd-card.jpg "Format partitions SD card")
10. Select your time zone and fill in the form for creating your account
11. Once the installation is finished, reboot your PC and remove your USB key

## Boot on the SD card
1. Press F2 at boot up
2. In "General", "Boot Sequence", click on "Add Boot Option"
3. In "Boot Option Name" choose a name form your SD card, for instance "ubuntu"
4. In "File Name", select "..." on the right
5. In your "File System" dropdown menu, select one of them and try to find this path "EFI\ubuntu\grubx64.efi"
![Boot selection](https://github.com/Antoine-Auffret/Ubuntu-18.04-XPS-15-SD-card/blob/master/img/boot-selection.jpg "Boot selection")
6. When you found the correct path, press "OK" two times
7. In the "Boot Sequence" list on the top right hand corner, select your new boot name, for instance "ubuntu" and click on the top arrow to move "ubuntu" all the way up (next time you will boot up your PC, if the SD card  is inserted ubuntu will start otherwise it will be windows, no longer need to press F12 anymore to choose your operating system)
![Top Ubuntu boot order](https://github.com/Antoine-Auffret/Ubuntu-18.04-XPS-15-SD-card/blob/master/img/top-ubuntu-boot-order.jpg "Top Ubuntu boot order")
8. Click on the "Apply" button, then "Save as Custom User Settings?" and "Exit"
9. Once your PC have rebooted and you see a purple screen, press quickly ESC once
10. When the grub appear, hover the option "Ubuntu" and press E
11. Add "nomodeset" after the keyword "splash"
![Edit grub SD card](https://github.com/Antoine-Auffret/Ubuntu-18.04-XPS-15-SD-card/blob/master/img/edit-grub-sd-card.jpg "Edit grub SD card")
12. Press F10 to boot on your SD card
13. When the login screen appear, type your password

## Install NVIDIA drivers
1. Connect to your network and click on the bottom left hand corner to open the menu
2. Search and open the "Software & Updates"
3. Select "Additional Drivers" tab
4. Select "Using NVIDIA driver metapackage from nvidia-driver-390" and "Apply Changes"
![Install NVIDIA driver](https://github.com/Antoine-Auffret/Ubuntu-18.04-XPS-15-SD-card/blob/master/img/install-nvidia-driver.jpg "Install NVIDIA driver")
5. Reboot your PC with your SD card inserted, you should boot directly on Ubuntu and see the login screen