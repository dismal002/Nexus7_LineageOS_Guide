# Nexus 7 ROM Installation Guide

**I am not responsible for bricked devices, dead SD cards, thermonuclear war, or you getting fired because the alarm app failed. Please do some research if you have any concerns about features included in the products you find here before flashing it\! YOU are choosing to make these modifications.**

## Setting up your installation environment:

###  Download all of the following files

* [Android 10 ROM](https://archive.org/download/lineage_flox-ota-eng.dismal/lineage_flox-ota-eng.dismal.zip)  
* [Recovery Image](https://archive.org/download/lineage_flox-ota-eng.dismal/recovery_revc_v4.img)  
* [Repartition Package](%20https://xdaforums.com/attachments/sysrepart-flox-zip.5173241/)  
* [Root package](https://github.com/topjohnwu/Magisk/releases/download/v30.6/Magisk-v30.6.apk) (Rename from .apk to .zip after you are done downloading)

### Linux (Recommended)

Note for this section, we will be assuming you will be using the latest version of Debian 13 it will probably work on your distro of choice; however, we will only be showing the steps for Debian.

Installing ADB and Fastboot  
```sudo apt update```

```sudo apt install adb fastboot```

Setting up your udev rules  
```wget https://raw.githubusercontent.com/M0Rf30/android-udev-rules/refs/heads/main/51-android.rules```

```sudo cp \-v 51-android.rules /etc/udev/rules.d/51-android.rules```

```sudo chmod a+r /etc/udev/rules.d/51-android.rules```
```sudo udevadm control \--reload-rules```

```sudo systemctl restart systemd-udevd.service```

### 

### Windows (Not recommended)

The use of Windows is not recommended, as some users have had issues with their device not being detected. However, you are free to use Windows if you wish. Download and extract the latest version of [platform-tools](https://dl.google.com/android/repository/platform-tools-latest-windows.zip).  
Then cd into the folder where you have extracted platform tools and run ./adb devices. If your device is not detected, try running Command Prompt as administrator or installing the [Google USB Drivers](https://dl.google.com/android/repository/usb_driver_r13-windows.zip).

### MacOS

Install Homebrew if it has not already been installed  
```/bin/bash \-c "$(curl \-fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"```

```brew install android-platform-tools```

## Enabling Developer Options and Unlocking the Bootloader

Power on your device and set up with a wifi network. Do not worry about signing into a Google account, as everything will be wiped when the custom firmware is installed.

Open settings and “About Device”  
![Android 6.0 Main Settings Page]([image-url-or-path](https://raw.githubusercontent.com/dismal002/Nexus7_LineageOS_Guide/refs/heads/main/image-0014.png)

Tap the Build Number 7 times until it says “You are now a Developer\!”  
![Toast showing "You are now a Developer!"]([image-url-or-path](https://raw.githubusercontent.com/dismal002/Nexus7_LineageOS_Guide/refs/heads/main/image-0021.png)
Then Open Developer Options  
![Main Settings page now having Developer Options Enabled](https://raw.githubusercontent.com/dismal002/Nexus7_LineageOS_Guide/refs/heads/main/image-0024.png)
Then, enable the toggle for OEM Unlocking  
![Enabling OEM Unlocking](https://raw.githubusercontent.com/dismal002/Nexus7_LineageOS_Guide/refs/heads/main/image-0025.png)
Then Power off the device

Then boot the device into bootloader mode by holding the power and volume down buttons until you see this screen  
![Nexus 7 Bootloader Menu](https://raw.githubusercontent.com/dismal002/Nexus7_LineageOS_Guide/refs/heads/main/image-0028.png)

Then attach the device to your PC and run

```fastboot devices```
It should return something like  
0af98dca	 fastboot  
If a device isn't detected, make sure your udev rules are correct, or if on windows that the Google USB driver is installed.

Then run the command  
```fastboot oem unlock``` 
The use the volume up and down buttons to select “Yes”. Then the device will reboot and perform a factory reset. Once the device powers off or goes to the setup screen, go back into the bootloader by holding power and volume down.  
![Bootloader Unlock Confirmation]([image-url-or-path](https://raw.githubusercontent.com/dismal002/Nexus7_LineageOS_Guide/refs/heads/main/image-0031.png)

### Repartitioning the device, installing the custom recovery, and installing the custom ROM.

Once back in the bootloader mode, run the command  
```fastboot boot /path/to/recovery\_revc\_v4.img  ```
If successful, you should be on this “No Command” screen.  
![No Command Screen](https://raw.githubusercontent.com/dismal002/Nexus7_LineageOS_Guide/refs/heads/main/image-0032.png)
Then press power and volume up until you get into this recovery menu  
![Android Recovery main menu](https://raw.githubusercontent.com/dismal002/Nexus7_LineageOS_Guide/refs/heads/main/image-0035.png)
From there select “Apply Update”

Then select “Apply from ADB”  
![Alt text for the image](https://raw.githubusercontent.com/dismal002/Nexus7_LineageOS_Guide/refs/heads/main/image-0036.png)
Then run   
```adb sideload /path/to/sysrepart-flox.zip```  
You will then be shown a warning saying that the package is not signed using a LineageOS signature. Select “Yes” to continue. This is because this repartition is not officially developed by LineageOS.

Once it is complete, you should be back to the main recovery menu. If so, then select the “Reboot to Bootloader” option.

If not, then use volume up until nothing is highlighted and use power to navigate back to a menu. Once back to the main recovery menu select the “Reboot to Bootloader” option.

Once back in the bootloader, flash the recovery image, run  
```fastboot flash recovery /path/to/recovery\_revc\_v4.img ``` 
Then use the volume rocker to select “Recovery Mode” from the bootloader menu. Once back at the “No Command” screen, use power and volume up to access the recovery. Select “Apply Update” then “Apply from ADB”.  
Then, to install the Android 10 Image, run  
```adb sideload /path/to/lineage\_flox-ota-eng.dismal.zip```  
Once the installation is complete go back to the main menu, select “Factory Reset” then “Format data/factory reset”

If you do not wish to root your device, you can stop here, reboot the device, and use the system as is.

Note: This ROM does not come with Google Apps as for legal reasons, they are not allowed to be included in custom ROMS. If you wish to use Google Apps you can download them [here](https://sourceforge.net/projects/opengapps/files/arm/20220215/open_gapps-arm-10.0-pico-20220215.zip/download) or you can use [MicroG](https://github.com/microg/GmsCore/wiki). Just know that using either GAPPS or Micro G will cause a significant degradation to performance and battery life.

## Installing Magisk Root

Select “Apply Update” then “Apply from ADB”.  
Then to install Magisk run   
adb sideload /path/to/Magisk-v30.6.zip  
You will see a warning saying the package doesn't have an expected signature as this is a third-party package, you must hit yes to continue.  
Your device is now rooted and ready for use.  
